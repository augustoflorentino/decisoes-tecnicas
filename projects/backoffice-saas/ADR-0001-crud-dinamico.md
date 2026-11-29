# ADR-0001: CRUD dinâmico via metadata

- **Status:** Aceita
- **Tags:** crud, admin, produtividade

## Contexto

Cada produto precisa de backoffice para operações internas: ver usuários, editar configs, consultar logs. Hoje cada produto implementa do zero.

Problema: 80% das telas são CRUD simples. Reimplementar tabela com filtro, paginação, formulário de edição toda vez é desperdício.

## Decisão

CRUD gerado dinamicamente a partir de definição de metadata.

```typescript
const entityConfig = {
  name: 'users',
  table: 'users',
  columns: [
    { name: 'id', type: 'uuid', primaryKey: true },
    { name: 'email', type: 'string', searchable: true },
    { name: 'plan', type: 'enum', options: ['free', 'pro'], filterable: true },
    { name: 'created_at', type: 'datetime', sortable: true }
  ],
  actions: ['view', 'edit', 'delete'],
  relations: [
    { name: 'orders', target: 'orders', type: 'one-to-many' }
  ]
}
```

Frontend renderiza tabela, filtros, formulários a partir do metadata. Backend gera queries dinamicamente.

## Justificativa

### CRUD manual por entidade

- Controle total
- Mas tempo de desenvolvimento alto
- Inconsistência entre telas

### Geradores de código (scaffolding)

- Gera uma vez, depois customiza
- Mas atualização do gerador não propaga
- Código gerado vira legacy

### CRUD dinâmico via metadata

- Define uma vez, renderiza automático
- Atualização do framework beneficia todos
- Customização via hooks quando necessário

Trade-off: casos muito custom não cabem no framework. Esses continuam manuais.

## Consequências

- Nova entidade CRUD em 10 minutos (só metadata)
- 15 telas de admin geradas, 3 manuais (casos especiais)
- Bug no componente de tabela corrigido uma vez, todos ganham
- Onboarding rápido (padrão conhecido)
