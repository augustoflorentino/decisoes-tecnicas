# ADR-0002: Permissões por recurso e ação

- **Status:** Aceita
- **Tags:** permissões, segurança, rbac

## Contexto

Backoffice usado por vários perfis:

- Suporte: vê usuários, não edita pagamentos
- Financeiro: vê e edita pagamentos, não vê dados sensíveis
- Admin: tudo
- Auditor: vê tudo, não edita nada

Sistema simples de roles (admin/user) não cobre esses casos.

## Decisão

Permissões granulares: recurso + ação.

```text
users:view
users:edit
users:delete
payments:view
payments:refund
logs:view
```

Roles agrupam permissões:

```text
role:support = [users:view, orders:view, orders:edit]
role:finance = [payments:*, reports:view]
role:admin = [*:*]
```

Usuário pode ter role + permissões extras (ou revogadas).

Verificação em dois pontos:

1. API: middleware checa permissão antes de processar
2. UI: esconde botões/menus que usuário não pode usar

## Justificativa

### Roles fixas (admin, editor, viewer)

- Simples
- Mas não cobre casos intermediários
- Criação de roles específicas prolifera

### ACL por registro (user X pode ver order Y)

- Granularidade máxima
- Mas complexidade alta
- Performance de checagem ruim

### RBAC com permissões granulares

- Flexibilidade boa
- Performance ok (cache de permissões)
- Modelo mental claro (recurso:ação)

## Consequências

- Novo perfil criado em minutos (combinação de permissões)
- UI reflete permissões (sem botão que vai dar 403)
- Cache de permissões no Redis (checagem em < 1ms)
- Auditoria sabe exatamente o que cada role podia fazer
