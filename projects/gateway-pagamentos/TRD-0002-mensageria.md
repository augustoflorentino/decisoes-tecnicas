# TRD-0002: RabbitMQ vs Kafka para eventos financeiros

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na infra inicial)

## Contexto

Sistema precisa de mensageria pra:
- Notificar merchants sobre mudança de status (webhooks)
- Processar conciliação em background
- Sincronizar projeções do event sourcing
- Comunicar entre serviços

Volume estimado: ~50k eventos/dia, picos de 500/segundo.

## Opções

### A: RabbitMQ

- **Pros:** Semântica de fila clássica, acknowledgment por mensagem, dead letter nativo, roteamento flexível
- **Contras:** Mensagens consumidas somem, replay impossível, cluster complexo

### B: Kafka

- **Pros:** Log append-only, replay de eventos, retenção configurável, throughput extremo
- **Contras:** Complexidade operacional, consumer groups, ordering por partição

### C: Redis Streams

- **Pros:** Já temos Redis, consumer groups, simples
- **Contras:** Persistência secundária do Redis, não é o foco do produto, limites de escala

### D: AWS SQS + SNS

- **Pros:** Gerenciado, escala infinita, integração AWS
- **Contras:** Vendor lock-in, latência maior, custo por mensagem escala mal

## Análise

Event sourcing sugere Kafka (eventos são o log). Mas:

- Volume atual não justifica complexidade do Kafka
- Eventos de transação já estão no banco (event store)
- Mensageria aqui é pra integração, não pra ser fonte de verdade
- RabbitMQ cobre o caso de uso com menos overhead

Kafka faz sentido se:
- Volume passar de 1M eventos/dia
- Precisar de replay de eventos de integração
- Múltiplos consumidores do mesmo evento

## Decisão

**RabbitMQ** para mensageria de integração.

Eventos financeiros ficam no event store (Postgres). RabbitMQ distribui notificações derivadas.

```
Transação capturada
  -> Event store (fonte verdade)
  -> RabbitMQ (notifica webhook worker, atualiza projeção, etc)
```

Se perder mensagem do RabbitMQ, pode reprocessar do event store.

## Riscos

- RabbitMQ não escalar pro volume futuro - mitigação: monitorar, migrar pra Kafka se necessário
- Mensagem perdida antes de processar - mitigação: event store permite replay
