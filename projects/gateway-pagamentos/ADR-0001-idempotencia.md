# ADR-0001: Idempotência com chave composta e janela temporal

- **Status:** Aceita
- **Tags:** pagamentos, idempotência, consistência

## Contexto

Cliente envia requisição de pagamento, timeout na resposta, reenvia. Se não tratado:

- Cobra duas vezes
- Cliente reclama
- Chargeback
- Prejuízo

Idempotência é obrigatório. Mas como implementar sem criar problemas novos?

## Decisão

Chave de idempotência composta: `merchant_id + idempotency_key + operacao`

Armazenamento em Redis com TTL de 24 horas.

```text
Chave: idempotency:{merchant_id}:{idempotency_key}:{operation}
Valor: {status, response, created_at}
TTL: 86400s (24h)
```

Fluxo:

1. Request chega com header `Idempotency-Key`
2. Monta chave composta
3. GET no Redis
4. Se existe e status=completed, retorna response salva
5. Se existe e status=processing, retorna 409 Conflict
6. Se não existe, SET com status=processing, processa, atualiza para completed

## Justificativa

### Idempotency-Key simples (só o header)

- Cliente pode reusar key entre merchants diferentes
- Colisão de chaves
- Falha de segurança (um merchant vê resposta de outro)

### Hash do payload como chave

- Qualquer mudança no payload gera chave nova
- Retry com payload idêntico funciona
- Mas cliente que muda um campo irrelevante (metadata) perde idempotência

### Chave composta com escopo

- Isolamento por merchant
- Cliente controla a chave
- Operação na chave evita reusar key de authorize para capture

Trade-off: Redis como dependência crítica. Se Redis cair, sistema recusa requests até voltar (fail closed).

## Consequências

- Zero cobranças duplicadas desde implementação
- Merchants podem implementar retry agressivo sem medo
- Monitoramento de hit rate de idempotência (detecta clientes com problema)
- TTL de 24h cobre retry humano (usuário tenta de novo no dia seguinte)
