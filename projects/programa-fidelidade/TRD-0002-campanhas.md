# TRD-0002: Campanhas em engine de regras vs hardcoded

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada no módulo de campanhas)

## Contexto

Marketing quer criar campanhas promocionais:

- "Pontos em dobro no fim de semana"
- "Triple points em compras acima de R$ 200"
- "Bônus de 500 pontos na primeira compra do mês"

Quem cria essas regras? Como são processadas?

## Opções

### A: Hardcoded (dev implementa cada campanha)

- **Prós:** Flexibilidade total, qualquer lógica possível
- **Contras:** Deploy para cada campanha, dev vira gargalo

### B: Engine de regras genérica (tipo Drools)

- **Prós:** Marketing cria regras sem dev, muito flexível
- **Contras:** Curva de aprendizado alta, debug difícil, overkill

### C: Templates de campanha configuráveis

```json
{
  "type": "multiplier",
  "multiplier": 2,
  "conditions": {
    "day_of_week": ["saturday", "sunday"],
    "min_purchase": 0
  },
  "valid_from": "2025-01-01",
  "valid_until": "2025-01-31"
}
```

- **Prós:** UI simples, tipos comuns cobertos, sem dev para maioria
- **Contras:** Campanhas muito custom precisam de novo tipo

## Análise

80% das campanhas são variações de:

- Multiplicador (2x, 3x pontos)
- Bônus fixo (ganhe X pontos)
- Condição de valor mínimo
- Condição de data/horário
- Condição de categoria de produto

Templates cobrem esses casos. Os 20% restantes (campanha maluca do CEO) podem ser hardcoded.

Engine genérica é overhead desnecessário para volume de campanhas (~10/mês).

## Decisão

**Templates de campanha** com tipos pré-definidos.

Tipos iniciais:

- `multiplier`: multiplica pontos por fator
- `bonus`: adiciona pontos fixos
- `first_purchase`: bônus na primeira compra
- `category_boost`: multiplicador por categoria

Condições combináveis:

- Período (data início/fim)
- Dia da semana
- Horário
- Valor mínimo
- Categoria de produto
- Cliente novo vs recorrente

UI de criação de campanha com dropdowns e campos. Deploy zero para casos comuns.

## Riscos

- Marketing pede campanha que não cabe nos templates - mitigação: priorizar implementação de novo tipo, hardcode como exceção
- Regras conflitantes - mitigação: preview de resultado antes de ativar, limite de campanhas simultâneas
