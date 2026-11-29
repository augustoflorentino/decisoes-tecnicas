# ADR-0003: Schema flexível com colunas dinâmicas

- **Status:** Aceita
- **Tags:** schema, flexibilidade, eventos

## Contexto

Clientes enviam eventos com propriedades customizadas:

```json
{"event": "purchase", "properties": {"product_id": "123", "price": 99.90, "coupon": "PROMO10"}}
{"event": "signup", "properties": {"source": "google", "campaign": "black-friday"}}
```

Não dá para prever quais propriedades cada cliente vai usar. Schema rígido quebra.

## Decisão

Colunas fixas para campos comuns + coluna JSON para propriedades dinâmicas.

```sql
CREATE TABLE events (
    tenant_id UInt64,
    event_type LowCardinality(String),
    timestamp DateTime64(3),
    user_id String,
    session_id String,
    -- propriedades dinâmicas
    properties String,  -- JSON
    -- colunas extraidas para queries frequentes
    property_source LowCardinality(String) MATERIALIZED JSONExtractString(properties, 'source'),
    property_value Float64 MATERIALIZED JSONExtractFloat(properties, 'value')
)
```

Colunas materializadas são criadas sob demanda quando cliente usa muito uma propriedade.

## Justificativa

### Schema rígido (todas as colunas pré-definidas)

- Performance ótima
- Mas não suporta propriedades custom
- Cada cliente novo requer migration

### Tudo em JSON (schemaless)

- Flexibilidade total
- Mas queries em JSON são lentas
- Sem type safety
- Compressão ruim

### Colunas dinâmicas do ClickHouse (Map type)

- Flexibilidade boa
- Mas Map não suporta todos os tipos
- Performance inferior a colunas nativas

### Híbrido: fixo + JSON + materialização

- Campos comuns são rápidos
- Propriedades custom funcionam (mais lentas)
- Promoção para coluna nativa quando justifica
- Melhor dos mundos

Trade-off: gestão de quais propriedades viram coluna. Processo manual baseado em métricas de uso.

## Consequências

- Clientes enviam qualquer propriedade sem coordenação
- Queries em propriedades frequentes são rápidas
- Queries em propriedades raras funcionam (JSONExtract)
- Script semanal identifica candidatos a promoção
- Colunas materializadas são populadas retroativamente
