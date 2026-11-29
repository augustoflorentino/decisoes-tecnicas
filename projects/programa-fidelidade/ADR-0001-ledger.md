# ADR-0001: Ledger de pontos com double-entry

- **Status:** Aceita
- **Tags:** pontos, financeiro, auditoria
- **Trade-off:** [TRD-0001 - Pontos como moeda vs score](TRD-0001-modelo-pontos.md)

## Contexto

Pontos são acumulados, resgatados, expiram, podem ser estornados. Precisa de:

- Saldo atual correto
- Histórico de movimentações
- Auditoria (de onde veio cada ponto)
- Consistência (não criar pontos do nada)

Modelo simples (saldo como campo) não garante consistência.

## Decisão

Ledger com partidas dobradas (double-entry bookkeeping).

```sql
point_accounts (
  id UUID,
  type TEXT,  -- 'customer', 'campaign', 'expiration', 'redemption'
  owner_id UUID,  -- customer_id ou campaign_id
  balance BIGINT  -- saldo atual (cache, derivado do ledger)
)

point_transactions (
  id UUID,
  debit_account_id UUID,
  credit_account_id UUID,
  amount BIGINT,
  description TEXT,
  reference_type TEXT,  -- 'purchase', 'redemption', 'expiration', 'adjustment'
  reference_id UUID,
  created_at TIMESTAMPTZ
)
```

Regras:

- Toda transação: debita uma conta, credita outra
- Soma de todos débitos = soma de todos créditos (invariante)
- Saldo = créditos - débitos da conta
- Campo balance é cache (recalculável)

Exemplo de acúmulo:

```text
Debit: campaign:blackfriday (origem dos pontos)
Credit: customer:123 (recebe pontos)
Amount: 1000
```

## Justificativa

### Campo saldo simples

- UPDATE balance = balance + X
- Mas se transação falhar no meio, saldo fica errado
- Sem histórico de origem

### Log de eventos (event sourcing)

- Histórico completo
- Mas saldo precisa ser calculado sempre
- Sem garantia de balanço

### Double-entry ledger

- Consistência por design (débito = crédito)
- Histórico completo
- Auditoria trivial
- Padrão de mercado financeiro

## Consequências

- Impossível criar pontos sem origem
- Estorno é transação inversa (não delete)
- Relatório de movimentação trivial
- Reconciliação: soma de saldos = 0
