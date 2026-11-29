# Backoffice SaaS

Framework de backoffice reutilizável para produtos internos. CRUD dinâmico, permissões granulares, auditoria.

## Stack

- NestJS
- Angular
- PostgreSQL
- Redis (cache de permissões)

## ADRs

- [ADR-0001 - CRUD dinâmico via metadata](ADR-0001-crud-dinamico.md)
- [ADR-0002 - Permissões por recurso e ação](ADR-0002-permissoes.md)
- [ADR-0003 - Audit log imutável com contexto](ADR-0003-auditoria.md)

## Trade-offs

- [TRD-0001 - Framework próprio vs admin genérico](TRD-0001-build-vs-buy.md)
- [TRD-0002 - Permissões em banco vs em código](TRD-0002-permissoes-storage.md)
