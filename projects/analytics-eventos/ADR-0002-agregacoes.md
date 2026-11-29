# ADR-0002: Agregações pré-computadas em janelas fixas

- **Status:** Aceita
- **Tags:** analytics, performance, agregação
- **Trade-off:** [TRD-0002 - Agregações pré-computadas vs query-time](TRD-0002-agregacoes-tempo.md)

## Contexto

Dashboard mostra métricas agregadas: usuários ativos, eventos por tipo, conversões. Cada refresh do dashboard dispara queries.

Problema: query sobre 30 dias de dados com 100M eventos é lenta, mesmo no ClickHouse. Usuário espera resposta instantânea.

## Decisão

Agregações pré-computadas em janelas fixas via materialized views.

Janelas:

- Por minuto (últimas 24 horas)
- Por hora (últimos 30 dias)
- Por dia (histórico completo)

```sql
CREATE MATERIALIZED VIEW events_hourly
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(hour)
ORDER BY (tenant_id, event_type, hour)
AS SELECT
    tenant_id,
    event_type,
    toStartOfHour(timestamp) as hour,
    count() as count,
    uniqState(user_id) as users_state
FROM events
GROUP BY tenant_id, event_type, hour
```

Queries do dashboard usam a view agregada, não a tabela raw.

## Justificativa

### Query-time aggregation sempre

- Flexibilidade máxima (qualquer corte de dados)
- Mas lento para dashboards
- Custo de CPU alto
- Não escala com volume

### Cache de queries

- Ajuda em repetição exata
- Mas qualquer parâmetro diferente invalida
- TTL curto para dados real-time

### Pré-agregação em janelas

- Dashboard instantâneo
- Custo de storage marginal (agregado é pequeno)
- Trade-off em flexibilidade (só cortes pré-definidos)

### Cubos OLAP (Druid style)

- Flexibilidade máxima com performance
- Mas complexidade de operação alta
- Overkill para o caso de uso

Trade-off aceito: queries ad-hoc sobre dados raw continuam lentas. Aceitável porque 95% do uso é via dashboard com dimensões conhecidas.

## Consequências

- Dashboard carrega em < 500ms
- Materialized views ocupam ~5% do storage dos eventos raw
- Novas dimensões requerem nova view (planejamento)
- Queries exploratórias vão na tabela raw (usuário sabe que é lento)
