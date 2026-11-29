# ADR-0004: Retenção em camadas com downsampling

- **Status:** Aceita
- **Tags:** retenção, storage, custo

## Contexto

Dados de analytics crescem indefinidamente. Storage custa dinheiro. Mas cliente quer ver histórico de anos atrás.

Dilema: guardar tudo para sempre (caro) ou deletar após X dias (perde histórico).

## Decisão

Retenção em camadas com downsampling progressivo.

```text
Camada 1: Raw events
- Retenção: 90 dias
- Granularidade: evento individual
- Storage: ~80% do total

Camada 2: Agregado por hora
- Retenção: 1 ano
- Granularidade: métricas por hora
- Storage: ~15% do total

Camada 3: Agregado por dia
- Retenção: indefinido
- Granularidade: métricas por dia
- Storage: ~5% do total
```

Jobs noturnos:

1. Agregar eventos > 90 dias em hourly, deletar raw
2. Agregar hourly > 1 ano em daily, deletar hourly

## Justificativa

### Retenção única (ex: 1 ano de tudo)

- Simples
- Mas ou guarda demais (caro) ou de menos (perde histórico)
- Não reflete valor dos dados (recente vale mais)

### Compressão agressiva de dados antigos

- Reduz storage
- Mas não reduz volume de linhas
- Queries antigas continuam lentas

### Downsampling em camadas

- Storage otimizado por valor dos dados
- Histórico longo disponível (agregado)
- Queries sobre dados antigos são rápidas (menos linhas)
- Cliente pode pagar por retenção maior de raw se quiser

Trade-off: perde granularidade de evento após 90 dias. Aceitável porque 99% das queries olham últimos 30 dias.

## Consequências

- Storage cresce linear com novos clientes, não com tempo
- Dashboard de 2 anos atrás carrega rápido
- Custo previsível por cliente
- Tier de pricing baseado em retenção de raw
- Jobs de downsampling precisam de monitoramento
