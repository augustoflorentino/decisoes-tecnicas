# ADR-0003: Audit log imutável com contexto

- **Status:** Aceita
- **Tags:** auditoria, compliance, segurança

## Contexto

Backoffice manipula dados sensíveis. Regulatório exige saber quem fez o que e quando. Investigação de incidente precisa de trilha completa.

Requisitos:

- Quem fez a ação (usuário, IP, sessão)
- O que foi feito (operação, entidade, campos alterados)
- Quando (timestamp preciso)
- Valores antes e depois

## Decisão

Audit log em tabela append-only com contexto completo.

```sql
CREATE TABLE audit_log (
  id UUID,
  timestamp TIMESTAMPTZ,
  actor_id UUID,
  actor_email TEXT,
  actor_ip INET,
  session_id UUID,
  action TEXT,  -- 'users:update', 'payments:refund'
  resource_type TEXT,
  resource_id TEXT,
  changes JSONB,  -- {"email": {"old": "a@b.com", "new": "x@y.com"}}
  metadata JSONB  -- contexto extra (motivo, ticket relacionado)
)
```

Tabela sem UPDATE ou DELETE. Partição por mês para performance.

Campos sensíveis mascarados no log:

```json
{"password": {"old": "[REDACTED]", "new": "[REDACTED]"}}
```

## Justificativa

### Log em arquivo

- Simples
- Mas busca é difícil
- Rotação pode perder dados

### Trigger de banco

- Automático
- Mas não captura contexto (quem, IP)
- Performance impactada

### Log explícito na aplicação

- Controle total do que logar
- Contexto completo disponível
- Mascaramento de dados sensíveis

Trade-off: precisa lembrar de logar. Mitigado com decorator automático no CRUD dinâmico.

## Consequências

- Investigação de incidente: "quem alterou X?" respondido em segundos
- Compliance: trilha completa para auditores
- Decorator @Audited no controller gera log automático
- Retenção de 5 anos (requisito legal)
- Elasticsearch indexa para busca full-text
