# TRD-0001: Kafka vs ingestão direta no ClickHouse

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na infra inicial)

## Contexto

API de ingestão recebe eventos dos clientes. Precisa persistir no ClickHouse.

Volume: 100M eventos/dia = ~1.2k eventos/segundo média, picos de 10k/s.

Opções:

1. INSERT direto no ClickHouse
2. Buffer em Kafka, consumer faz batch insert

## Opções

### A: Ingestão direta

```text
SDK -> API -> ClickHouse (INSERT)
```

- **Prós:** Simples, menos infra, latência menor até persistir
- **Contras:** ClickHouse não gosta de muitos INSERTs pequenos, picos podem derrubar

### B: Buffer com Kafka

```text
SDK -> API -> Kafka -> Consumer -> ClickHouse (batch INSERT)
```

- **Prós:** Absorve picos, batch insert é eficiente, replay se consumer falhar
- **Contras:** Mais infra, latência até aparecer no dashboard, complexidade

### C: Buffer em memória na API

```text
SDK -> API (buffer) -> ClickHouse (batch INSERT periódico)
```

- **Prós:** Simples, batch insert eficiente
- **Contras:** Perde dados se API crashar, não escala horizontal bem

## Análise

ClickHouse performa melhor com INSERTs grandes e infrequentes:

- 1000 INSERTs de 1 linha: lento, cria muitas parts
- 1 INSERT de 1000 linhas: rápido, uma part

INSERT direto sob pico de 10k/s = 10k INSERTs/s = ClickHouse sofre.

Kafka permite:

- API retorna 200 rápido (evento no Kafka)
- Consumer acumula por 1 segundo, faz INSERT de 10k linhas
- Se consumer cair, eventos não perdidos

Buffer em memória é frágil. Perder eventos de analytics é inaceitável.

## Decisão

**Kafka como buffer** entre API e ClickHouse.

Configuração:

- Topic particionado por tenant_id (ordenação por cliente)
- Consumer faz batch de 5000 eventos ou 1 segundo (o que vier primeiro)
- Retention de 24h no Kafka (replay de problemas recentes)

Latência aceita: evento demora até 2 segundos para aparecer no dashboard. Ok para analytics.

## Riscos

- Kafka como ponto de falha - mitigação: cluster com replicação, monitoramento
- Lag do consumer crescer - mitigação: alerta, autoescala de consumers
- Ordem de eventos por usuário - mitigação: particionamento por tenant garante ordem por cliente
