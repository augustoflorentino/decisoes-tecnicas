# ADR-0003: Soft delete com anonimização pra LGPD

- **Status:** Aceita
- **Tags:** lgpd, dados, compliance

## Contexto

Usuário pode pedir exclusão de conta. LGPD exige que dados pessoais sejam removidos. Mas:

- Pedidos antigos precisam existir pra contabilidade (5 anos mínimo)
- Vendedor precisa do histórico pra contestar disputas
- Métricas agregadas não podem quebrar

Deletar fisicamente quebra integridade referencial e histórico.

## Decisão

Soft delete + anonimização seletiva.

```
Usuário pede exclusão:
1. Flag deleted_at = now()
2. Job assíncrono anonimiza dados pessoais:
   - nome → "Usuário Removido"
   - email → hash@removed.internal
   - telefone → null
   - endereco → null
3. Pedidos mantêm: id, valores, status, timestamps
4. Avaliações mantêm: nota, texto (se não identificável)
```

Retenção: dados anonimizados ficam 5 anos, depois hard delete.

## Justificativa

**Hard delete imediato**
- Quebra FK dos pedidos
- Perde histórico de vendas
- Auditoria fica impossível

**Soft delete sem anonimizar**
- Dado pessoal continua lá, só escondido
- Não atende LGPD de verdade
- Risco jurídico

**Soft delete + anonimização**
- Atende LGPD (dado pessoal some)
- Mantém integridade referencial
- Histórico preservado sem identificar pessoa

Trade-off: queries precisam filtrar deleted_at. Índice parcial ajuda, mas é mais uma coisa pra lembrar.

## Consequências

- Compliant com LGPD desde o início
- Job de anonimização roda em até 72h (exigência legal)
- Relatórios precisam de lógica pra "Usuário Removido"
- Backup também precisa respeitar (restaurar não pode "ressuscitar" dados)
