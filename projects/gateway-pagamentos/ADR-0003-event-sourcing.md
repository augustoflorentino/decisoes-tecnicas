# ADR-0003: Event sourcing para transações financeiras

- **Status:** Aceita
- **Tags:** pagamentos, auditoria, event-sourcing

## Contexto

Transação financeira passa por vários estados: criada, autorizada, capturada, estornada, cancelada. Regulatório exige audit trail completo. Disputas de chargeback precisam de histórico detalhado.

UPDATE em tabela perde histórico. Trigger de auditoria é gambiarra. Precisa de solução first-class.

## Decisão

Event sourcing para o domínio de transações.

Estado atual é derivado da sequência de eventos. Eventos são imutáveis.

```text
Evento 1: TransactionCreated {id, amount, merchant, card_hash, timestamp}
Evento 2: TransactionAuthorized {id, acquirer, auth_code, timestamp}
Evento 3: TransactionCaptured {id, captured_amount, timestamp}
```

Tabela de eventos append-only. Projeção materializada para queries.

```sql
-- eventos (append-only)
transaction_events (
  event_id, transaction_id, event_type, payload, timestamp
)

-- projeção (reconstruível)
transactions (
  id, status, amount, merchant_id, ...
)
```

## Justificativa

### CRUD tradicional + tabela de auditoria

- Auditoria é cidadã de segunda classe
- Fácil esquecer de logar algo
- Reconstruir estado em ponto no tempo é difícil

### Soft delete + campos de histórico

- Não escala para múltiplas transições
- Campos nullable proliferam
- Lógica de "qual era o estado em X" fica complexa

### Event sourcing

- Eventos são a fonte de verdade
- Auditoria é automática (eventos são o log)
- Replay para debug ou reconstrução
- Projeções podem ser recriadas se precisar de estrutura diferente

Trade-off: complexidade de implementação. Queries simples ficam mais verbosas. Aceitável porque auditoria perfeita é requisito regulatório.

## Consequências

- Auditoria completa sem esforço adicional
- Disputas de chargeback resolvidas em minutos (timeline completa)
- Possível criar projeções novas retroativamente
- Replay de eventos para debug de bugs em produção
- Elasticsearch indexa eventos para busca full-text
