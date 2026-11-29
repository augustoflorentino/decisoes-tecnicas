# Gateway Pagamentos

Orquestrador de pagamentos multi-adquirente para e-commerces. Abstrai integração com Cielo, Rede, Stone, PagSeguro.

## Stack

- Go (API principal)
- NestJS (backoffice)
- PostgreSQL
- Redis (cache + idempotência)
- RabbitMQ (eventos)
- Elasticsearch (auditoria)

## ADRs

- [ADR-0001 - Idempotência com chave composta e janela temporal](ADR-0001-idempotencia.md)
- [ADR-0002 - Roteamento dinâmico de adquirente](ADR-0002-roteamento-adquirente.md)
- [ADR-0003 - Event sourcing para transações financeiras](ADR-0003-event-sourcing.md)
- [ADR-0004 - Conciliação assíncrona com tolerância a divergência](ADR-0004-conciliacao.md)

## Trade-offs

- [TRD-0001 - Go vs Node para API de pagamentos](TRD-0001-linguagem-api.md) → ADR implícita na stack
- [TRD-0002 - RabbitMQ vs Kafka para eventos financeiros](TRD-0002-mensageria.md)
- [TRD-0003 - Estratégia de fallback entre adquirentes](TRD-0003-fallback-adquirente.md) → ADR-0002
