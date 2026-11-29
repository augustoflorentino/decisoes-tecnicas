# ADR-0002: Fila de sincronização com retry e dead letter

- **Status:** Aceita
- **Tags:** sync, filas, resiliência

## Contexto

Sincronização com ERP falha por vários motivos:

- ERP fora do ar (manutenção noturna)
- Timeout (operação pesada)
- Erro de validação (dado inválido no ERP)
- Rate limit

Sistema precisa ser resiliente sem perder dados.

## Decisão

Fila de sincronização com estratégia de retry diferenciada.

```sql
sync_jobs (
  id UUID,
  entity_type TEXT,  -- 'product', 'order', 'inventory'
  entity_id UUID,
  direction TEXT,    -- 'to_erp', 'from_erp'
  payload JSONB,
  status TEXT,       -- 'pending', 'processing', 'completed', 'failed', 'dead'
  attempts INT,
  last_error TEXT,
  next_retry_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ
)
```

Estratégia de retry por tipo de erro:

- Timeout/5xx: retry com backoff (1min, 5min, 30min, 2h)
- Rate limit: retry após janela informada pelo ERP
- Validação (4xx): dead letter imediato (não vai resolver com retry)
- Desconhecido: retry 3x, depois dead letter

Dead letter queue tem dashboard para operador revisar e reprocessar manualmente.

## Justificativa

### Retry infinito

- Nunca perde dado
- Mas fila cresce se ERP fica fora por dias
- Esconde problemas

### Fail fast (sem retry)

- Simples
- Mas perde dado em falha transiente
- Usuário tem que reenviar manualmente

### Retry com limite + dead letter

- Falhas transitórias resolvem sozinhas
- Falhas permanentes vão para análise
- Fila não cresce infinitamente

## Consequências

- 95% dos erros transitórios resolvem com retry
- Dead letter tem < 1% dos jobs
- Dashboard de sync mostra status em tempo real
- Alerta quando dead letter cresce
