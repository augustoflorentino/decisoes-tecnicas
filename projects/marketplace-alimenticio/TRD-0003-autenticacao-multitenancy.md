# TRD-0003: Estratégia de autenticação multi-role

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na stack inicial)

## Contexto

Três tipos de usuário: vendedor, cliente, admin. Cada um acessa partes diferentes do sistema. Vendedor vê seus produtos, cliente vê catálogo, admin vê tudo.

Problema: como separar permissões sem complicar demais? Tem que ser seguro mas sem virar burocracia de enterprise.

Restrições:

- Time pequeno, não dá para manter sistema complexo de permissões
- Precisa funcionar em mobile (app futuro)
- Vendedor pode ter funcionários com acesso limitado

## Opções

### A: JWT com roles no token

- **Prós:** Stateless, fácil de validar, funciona bem com mobile, escala horizontal trivial
- **Contras:** Revogação de token é complicada, token grande se tiver muita claim, refresh token precisa de cuidado

### B: Session tradicional (Redis)

- **Prós:** Revogação instantânea, session data flexível, familiar
- **Contras:** Lookup no Redis em todo request, problema se Redis cair, CORS mais chato

### C: JWT + blacklist no Redis

- **Prós:** Melhor dos dois mundos, revogação funciona, ainda é stateless para o caso comum
- **Contras:** Complexidade adicional, blacklist pode crescer, precisa limpar periodicamente

## Decisão

**Opção A: JWT com roles no token**, aceitando as limitações.

Token estruturado:

```json
{
  "sub": "user_id",
  "type": "vendedor|cliente|admin",
  "store_id": "se vendedor",
  "permissions": ["products:write", "orders:read"],
  "exp": "15min"
}
```

Refresh token com duração longa (7 dias) armazenado em httpOnly cookie. Access token curto (15min) mitiga problema de revogação - no pior caso, acesso indevido dura 15min.

Para casos críticos (vendedor demitido, conta comprometida), endpoint de logout força troca do refresh token no próximo request.

## Riscos

- Token vazado fica válido por 15min - mitigação: tempo curto, monitorar padrões anômalos
- Permissions no token podem ficar desatualizadas - mitigação: refresh token atualiza claims, role changes forçam re-login
- Funcionário de vendedor com escopo errado - mitigação: permissions granulares checadas no backend, nunca confiar só no token

## Notas

Guard no NestJS checa role + permissions. Decorator customizado para simplificar:

```typescript
@RequiresRole('vendedor')
@RequiresPermission('products:write')
updateProduct() { ... }
```

Permissions são aditivas. Vendedor owner tem todas, funcionário tem subset.
