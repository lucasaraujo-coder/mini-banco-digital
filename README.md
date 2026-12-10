# mini-banco-digital
Projeto de Estágio: Mini Banco Digital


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
## Restrições e índices

O diagrama não representa as restrições do banco. Elas estão listadas abaixo e serão implementadas nas migrations do Flyway.

| Tabela | Restrição ou índice | Motivo |
| --- | --- | --- |
| `titular` | `UNIQUE (cpf)` | Verifica dois CPFs iguais |
| `conta` | `UNIQUE (numero)` | Garante uma unica conta  |
| `conta` | `CHECK (saldo >= 0)` | Evita saldo negativo |
| `conta` | índice `(titular_id, status)` | Acelera a listagem de contas e a posição do titular |
| `movimentacao` | índice `(conta_id, data_hora)` | Acelera o extrato e o histórico da conta |
| `movimentacao` | índice `(data_hora, tipo)` | Acelera o relatório diário |
| `movimentacao` | `UNIQUE (transferencia_id, tipo)` | Impede duplicar o envio ou o recebimento de uma transferência |