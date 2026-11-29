# TRD-0002: Agregações pré-computadas vs query-time

- **Status:** Concluída
- **ADR resultante:** [ADR-0002 - Agregações pré-computadas em janelas fixas](ADR-0002-agregacoes.md)

## Contexto

Dashboard de analytics mostra métricas agregadas. Usuário seleciona período e dimensões.

Exemplo: "Usuários ativos por dia, últimos 30 dias, filtrado por plano=premium"

Questão: computar na hora da query ou pré-computar?

## Opções

### A: Query-time puro

```sql
SELECT toDate(timestamp), uniqExact(user_id)
FROM events
WHERE tenant_id = ? AND timestamp > now() - 30 days AND plan = 'premium'
GROUP BY toDate(timestamp)
```

- **Prós:** Flexibilidade total, qualquer filtro funciona, dados sempre atualizados
- **Contras:** Lento com volume alto, custo de CPU, experiência ruim

### B: Pré-agregação total (cubo OLAP)

Pré-computa todas as combinações de dimensões.

- **Prós:** Queries instantâneas, qualquer corte
- **Contras:** Explosão combinatória de dimensões, storage massivo, complexidade

### C: Pré-agregação seletiva (materialized views)

Pré-computa apenas agregações mais usadas.

- **Prós:** Queries comuns são rápidas, storage controlado
- **Contras:** Queries fora do padrão são lentas, manutenção das views

### D: Cache de resultados

Cacheia resultado de queries frequentes.

- **Prós:** Simples, queries repetidas são instantâneas
- **Contras:** Cache miss é lento, invalidação complexa, parâmetros diferentes = miss

## Análise

Mapeamento de uso real:

- 85% das queries: últimos 7/30 dias, agregado por dia/hora, 3-4 dimensões conhecidas
- 10% das queries: períodos custom, mesmas dimensões
- 5% das queries: exploratório (qualquer coisa)

Pré-agregar para 85% resolve a maioria. Os 15% restantes podem ser lentos.

Cubo OLAP com 10 dimensões de 100 valores cada = 100^10 combinações = inviável.

Materialized views para top 10 queries cobre 85% do uso.

## Decisão

**Pré-agregação seletiva** via materialized views.

Views criadas:

- events_by_day: count, usuários únicos por dia/tenant/event_type
- events_by_hour: mesmo, por hora (últimos 30 dias)
- conversions_by_source: funil por fonte de tráfego

Queries exploratórias vão na tabela raw com warning de latência.

## Riscos

- Dimensão nova popular não tem view - mitigação: monitorar queries lentas, criar view sob demanda
- View desatualizada - mitigação: materialized view é real-time no ClickHouse
