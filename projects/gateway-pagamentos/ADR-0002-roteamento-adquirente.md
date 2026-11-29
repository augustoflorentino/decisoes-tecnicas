# ADR-0002: Roteamento dinâmico de adquirente

- **Status:** Aceita
- **Tags:** pagamentos, roteamento, disponibilidade
- **Trade-off:** [TRD-0003 - Estratégia de fallback entre adquirentes](TRD-0003-fallback-adquirente.md)

## Contexto

Sistema integra com 4 adquirentes: Cielo, Rede, Stone, PagSeguro. Cada merchant tem contrato com 1 ou mais.

Problemas a resolver:

- Adquirente X fora do ar, transação tem que passar por outro
- Merchant quer rotear por custo (taxa menor primeiro)
- Algumas bandeiras só funcionam em alguns adquirentes
- Taxa de aprovação varia por adquirente/bandeira/valor

## Decisão

Engine de roteamento com regras em camadas:

```text
1. Filtro de elegibilidade (bandeira suportada, merchant habilitado)
2. Ordenação por prioridade (custo, taxa aprovação, regra custom)
3. Fallback automático se primeiro falhar
```

Configuração por merchant em JSON:

```json
{
  "rules": [
    {"acquirer": "stone", "priority": 1, "conditions": {"brand": ["visa", "master"]}},
    {"acquirer": "cielo", "priority": 2, "conditions": {"brand": ["*"]}}
  ],
  "fallback": {"enabled": true, "max_attempts": 2}
}
```

Health check contínuo dos adquirentes. Se um cair, removido temporariamente do pool.

## Justificativa

### Roteamento fixo (sempre o mesmo adquirente)

- Simples
- Mas se cair, para tudo
- Não otimiza custo

### Round-robin

- Distribui carga
- Mas ignora custo e taxa de aprovação
- Transação pode ir para o adquirente errado

### Roteamento por regras + fallback

- Merchant configura prioridade
- Sistema respeita mas tem autonomia para fallback
- Métricas de cada adquirente alimentam decisão

Trade-off: complexidade de configuração. Mitigado com defaults sensíveis e UI de configuração.

## Consequências

- Uptime efetivo maior que qualquer adquirente individual
- Merchants economizam com roteamento por custo
- Dashboard mostra performance por adquirente (ajuda renegociar contrato)
- Fallback transparente - cliente final não percebe
