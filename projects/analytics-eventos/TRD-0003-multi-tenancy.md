# TRD-0003: Multi-tenancy por database vs por coluna

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada no schema inicial)

## Contexto

Plataforma SaaS com múltiplos clientes (tenants). Cada um envia eventos próprios e só pode ver os seus.

Questão: como isolar dados entre tenants?

## Opções

### A: Database por tenant

```text
tenant_1.events
tenant_2.events
tenant_3.events
```

- **Prós:** Isolamento total, fácil deletar tenant (drop database), sem risco de vazamento
- **Contras:** Milhares de databases, schema migration em todos, queries cross-tenant impossíveis

### B: Tabela por tenant

```text
events_tenant_1
events_tenant_2
```

- **Prós:** Isolamento bom, drop table para deletar
- **Contras:** Milhares de tabelas, mesmos problemas de schema migration

### C: Coluna de tenant (row-level)

```sql
events (tenant_id, event_type, ...)
WHERE tenant_id = ?
```

- **Prós:** Uma tabela, schema migration simples, queries eficientes com índice
- **Contras:** Risco de bug vazar dados, delete tenant requer DELETE em massa

### D: Row-level security (RLS)

Coluna de tenant + políticas de acesso no banco.

- **Prós:** Isolamento forçado pelo banco, menos risco de bug
- **Contras:** ClickHouse não tem RLS nativo, overhead de performance

## Análise

Volume esperado: 1000+ tenants, cada um com milhões de eventos.

Database por tenant:

- 1000 databases = pesadelo operacional
- ClickHouse não foi feito para isso
- Backup/restore individual complexo

Coluna de tenant:

- Uma tabela grande, ClickHouse gosta disso
- Particionamento por (tenant_id, mês) isola fisicamente
- WHERE tenant_id sempre presente, enforced na API

Risco de vazamento é real. Mitigações:

- Middleware que injeta tenant_id em toda query
- Testes automatizados de isolamento
- Audit log de queries

## Decisão

**Coluna de tenant** (row-level) com enforced via aplicação.

Schema:

```sql
ORDER BY (tenant_id, event_type, timestamp)
PARTITION BY (tenant_id % 100, toYYYYMM(timestamp))
```

Partição por tenant distribui dados. % 100 evita muitas partições.

Toda query passa por middleware que adiciona `AND tenant_id = ?`. Impossível esquecer.

## Riscos

- Bug no middleware vaza dados - mitigação: code review rígido, testes de isolamento, query audit
- DELETE de tenant grande é lento - mitigação: TTL por tenant, soft delete com filtro
- Tenant grande afeta outros - mitigação: monitoramento de queries por tenant, throttling
