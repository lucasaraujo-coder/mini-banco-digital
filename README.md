
# mini-banco-digital

## Modelo de domínio

```mermaid

classDiagram
    direction LR

    class Titular {
        +Long id
        +String nome
        +String cpf
        +String email
        +LocalDate dataNascimento
    }
    class Conta {
        +Long id
        +String numero
        +String agencia
        +TipoConta tipo
        +BigDecimal saldo
        +StatusConta status
        +LocalDate dataAbertura
    }

    class Movimentacao {
        +Long id
        +TipoMovimentacao tipo
        +BigDecimal valor
        +Instant dataHora
        +BigDecimal saldoAposOperacao
        +String descricao
    }

    class Transferencia {
        +UUID id
        +BigDecimal valor
        +Instant dataHora
        +String descricao
    }

    class TipoConta {
        <<enumeration>>
        CORRENTE
        POUPANCA
    }

    class StatusConta {
        <<enumeration>>
        ATIVA
        BLOQUEADA
        ENCERRADA
    }

    class TipoMovimentacao {
        <<enumeration>>
        DEPOSITO
        SAQUE
        TRANSFERENCIA_ENVIADA
        TRANSFERENCIA_RECEBIDA
    }

    Conta "0..*" --> "1" Titular : titular
    Movimentacao "0..*" --> "1" Conta : conta
    Movimentacao "2" --> "0..1" Transferencia : transferencia
    Transferencia "0..*" --> "1" Conta : origem
    Transferencia "0..*" --> "1" Conta : destino

    Conta ..> TipoConta
    Conta ..> StatusConta
    Movimentacao ..> TipoMovimentacao
```


## Respostas de Modelagem

### 1. O saldo deve ser armazenado ou calculado?
Utilizei uma abordagem **híbrida** (os dois):
* **Armazenado na conta:** permite validar o saldo disponível de forma imediata antes de autorizar qualquer operação, sem precisar varrer todo o histórico.
* **Registrado a cada movimentação:** cada lançamento guarda o saldo resultante após aquela operação, garantindo rastreabilidade e auditoria.

Se o saldo fosse apenas armazenado, perderíamos o histórico de evolução; se fosse apenas calculado, a consulta ficaria cada vez mais lenta conforme o volume de transações crescesse. O único risco dessa abordagem é os valores divergirem, o que é evitado garantindo que a atualização da conta e o registro da movimentação ocorram sempre dentro da **mesma transação no banco**.



### 2. Como vincular as duas pontas de uma transferência?
As duas movimentações (a saída na conta de origem e a entrada na conta de destino) possuem uma referência para a mesma entidade `Transferencia`, cujo `UUID` funciona como o identificador único que une as duas operações.



### 3. Quais relacionamentos são `LAZY` e como evitar o problema de N+1?
Todos os relacionamentos `@ManyToOne` são configurados como `LAZY` para evitar que o JPA carregue dados desnecessários quando a operação não precisa deles. 
Como isso pode gerar o problema de **N+1 consultas** ao listar entidades relacionadas (por exemplo, listar várias contas acessando o titular, ou movimentações acessando a conta), a solução é usar **projeções via DTO** ou **`@EntityGraph`** nas consultas de listagem para buscar tudo em uma única query.A solução é pedir os dados juntos, só onde forem necessários,



### 4. Quais índices e restrições `UNIQUE` foram aplicados?
### Restrições e índices
O diagrama não representa as restrições do banco. Elas estão listadas abaixo e serão implementadas nas migrations do Flyway.

| Tabela | Restrição ou índice | Motivo |
| --- | --- | --- |
| `titular` | `UNIQUE (cpf)` | Impede o cadastro de dois titulares com o mesmo CPF |
| `conta` | `UNIQUE (numero)` | Garante unicidade do número da conta  |
| `conta` | `CHECK (saldo >= 0)` | Evita saldo negativo |
| `conta` | índice `(titular_id, status)` | Acelera a listagem de contas e a posição do titular |
| `movimentacao` | índice `(conta_id, data_hora)` | Acelera o extrato e o histórico da conta |
| `movimentacao` | índice `(data_hora, tipo)` | Acelera o relatório diário |
| `movimentacao` | `UNIQUE (transferencia_id, tipo)` | Impede duplicar o envio ou o recebimento de uma transferência |



### 5. Como evitar que dois saques simultâneos deixem o saldo negativo?
Aplicando **lock pessimista (`PESSIMISTIC_WRITE`)** no registro da conta dentro da transação. Dessa forma, quando duas requisições chegam ao mesmo tempo, a segunda aguarda a primeira concluir e liberar o registro antes de ler o saldo atualizado e validar o limite diário. 
No caso das transferências (que envolvem duas contas), o bloqueio é sempre adquirido em **ordem crescente de ID** das contas para evitar situações de *deadlock*.



***
