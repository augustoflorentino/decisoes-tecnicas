# TRD-0002: Permissões em banco vs em código

- **Status:** Concluída
- **ADR resultante:** [ADR-0002 - Permissões por recurso e ação](ADR-0002-permissoes.md)

## Contexto

Sistema de permissões precisa de:

- Definição de quais permissões existem
- Atribuição de permissões a roles/usuários
- Verificação em runtime

Onde guardar a definição das permissões?

## Opções

### A: Hardcoded em constantes

```typescript
const PERMISSIONS = {
  USERS_VIEW: 'users:view',
  USERS_EDIT: 'users:edit',
}
```

- **Prós:** Type-safe, autocomplete, sem consulta ao banco
- **Contras:** Deploy para adicionar permissão, não dá para criar roles dinamicamente

### B: Banco de dados

```sql
permissions (id, name, description)
role_permissions (role_id, permission_id)
```

- **Prós:** Dinâmico, admin pode criar roles/permissões
- **Contras:** Typo em nome de permissão não é pego em compile time, lookup em toda checagem

### C: Híbrido (definição em código, atribuição em banco)

Permissões definidas em código (enum/const). Roles e atribuições em banco.

- **Prós:** Permissões são type-safe, roles são dinâmicas
- **Contras:** Nova permissão requer deploy (aceitável)

## Análise

Permissões novas são raras (quando adiciona feature nova). Roles novas são frequentes (cliente quer perfil custom).

Híbrido:

- `users:edit` em código - pego em compile se errar
- Role "Suporte N2" criada pelo admin - flexível

Cache de permissões do usuário no Redis. Lookup sem ir no banco.

## Decisão

**Híbrido**: permissões em código, roles e atribuições em banco.

```typescript
// código - type safe
export const Permissions = {
  users: ['view', 'edit', 'delete'] as const,
  payments: ['view', 'refund'] as const,
}

// banco - dinâmico
roles (id, name, permissions: text[])
user_roles (user_id, role_id)
```

Seed popula roles padrão. Admin cria novas combinando permissões existentes.

## Riscos

- Permissão removida do código mas role ainda referência - mitigação: migration valida consistência
- Cache desatualizado - mitigação: invalidar cache quando role/usuário atualizado
