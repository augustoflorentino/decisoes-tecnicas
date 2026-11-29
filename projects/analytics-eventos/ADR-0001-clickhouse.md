# ADR-0001: ClickHouse para armazenamento de eventos

- **Status:** Aceita
- **Tags:** banco, analytics, time-series

## Contexto

Plataforma vai receber eventos de tracking de produtos SaaS: page views, clicks, conversões, erros. Volume esperado: 100M eventos/dia, crescendo.

Queries típicas:

- "Quantos usuários ativos ontem por plano?"
- "Qual a taxa de conversão da última semana por fonte de tráfego?"
- "Mostre o gráfico de erros por hora nos últimos 30 dias"

Características: append-only, queries agregadas, range de tempo, alta cardinalidade em algumas dimensões.

## Decisão

ClickHouse como banco principal de eventos.

Estrutura:

```sql
CREATE TABLE events (
    tenant_id UInt64,
    event_type LowCardinality(String),
    timestamp DateTime64(3),
    user_id String,
    properties String,  -- JSON
    ...
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (tenant_id, event_type, timestamp)
```

## Justificativa

### PostgreSQL com TimescaleDB

- Familiar, SQL padrão
- Mas performance degrada com volume alto
- Compressão inferior
- Não foi feito para analytics

### Elasticsearch

- Bom para busca full-text
- Queries agregadas são lentas
- Custo de storage alto
- Schema management problemático

### ClickHouse

- Otimizado para queries analíticas (columnar)
- Compressão excelente (~10x)
- Escala horizontal
- SQL familiar
- Particionamento nativo por tempo

### Druid/Pinot

- Mais complexo de operar
- Menos documentação
- Overkill para o volume inicial

Trade-off: ClickHouse não é transacional. Updates são caros. Aceitável porque eventos são imutáveis.

## Consequências

- Queries que levavam 30s no Postgres rodam em 200ms
- Storage de 1TB de eventos comprimido para ~100GB
- Particionamento por mês facilita retenção (drop partition)
- Materialized views para agregações frequentes
- Curva de aprendizado das peculiaridades do ClickHouse
