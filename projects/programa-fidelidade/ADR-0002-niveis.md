# ADR-0002: Níveis calculados vs armazenados

- **Status:** Aceita
- **Tags:** níveis, gamificação, cache

## Contexto

Programa tem níveis: Bronze, Prata, Ouro, Diamante. Nível determina benefícios (multiplicador de pontos, acesso exclusivo).

Nível baseado em:

- Pontos acumulados nos últimos 12 meses
- Ou valor gasto nos últimos 12 meses

Como determinar nível do cliente?

## Decisão

Nível armazenado com recálculo periódico.

```sql
customer_tiers (
  customer_id UUID,
  current_tier TEXT,
  qualifying_points BIGINT,  -- pontos que contam para o nível
  tier_expires_at DATE,      -- quando nível expira se não renovar
  last_evaluated_at TIMESTAMPTZ
)

tier_rules (
  tier TEXT,
  min_points BIGINT,
  multiplier DECIMAL,
  benefits JSONB
)
```

Recálculo:

- Job noturno avalia todos os clientes
- Cliente com atividade recente: recálculo imediato
- Nível só sobe imediatamente, descida espera fim do período

## Justificativa

### Cálculo em tempo real

- Sempre atualizado
- Mas query pesada (soma 12 meses de transações)
- Latência em toda requisição

### Nível fixo (nunca muda)

- Simples
- Mas cliente perde incentivo de subir
- Não reflete comportamento recente

### Armazenado com recálculo periódico

- Leitura instantânea (campo no banco)
- Atualização controlada
- Regra de "proteção" (nível só cai no fim do período)

Trade-off: nível pode estar 1 dia desatualizado. Aceitável porque:

- Subida é instantânea (webhook de compra dispara recálculo)
- Descida tem período de graça (não surpreende cliente)

## Consequências

- Dashboard mostra nível sem consulta pesada
- Cliente que atinge threshold sobe na hora
- Cliente inativo só desce no fim do ano
- Comunicação antecipada: "faltam X pontos para manter Ouro"
