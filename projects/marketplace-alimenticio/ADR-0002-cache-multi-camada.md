# ADR-0002: Cache multi-camada com invalidação seletiva

- **Status:** Aceita
- **Tags:** cache, performance, redis

## Contexto

Catálogo projetado para ~15k produtos ativos. Cada produto tem: info básica, preço dinâmico (muda conforme proximidade do vencimento), estoque, avaliações.

Desafios previstos:

- Home com 50+ produtos: muitas queries por request
- Preço muda frequentemente, cache ingênuo vai mostrar preço errado
- Picos de acesso em horários específicos

## Decisão

Cache em 3 camadas com TTLs e invalidação diferentes:

```text
L1: In-memory (Node) - 30s - dados quentes
L2: Redis - 5min - catálogo geral
L3: CDN - 1h - assets estaticos
```

Invalidação:

- Preço/estoque: pub/sub Redis → invalida L1 e L2 imediatamente
- Info básica: TTL natural, não invalida
- Imagens: CDN com cache-busting via hash no filename

## Justificativa

### Cache único no Redis

- Simples, mas todo request bate no Redis
- Latência de rede (~2ms) se soma
- Em pico, Redis pode virar gargalo

### Cache só em memória

- Rápido, mas inconsistente entre instâncias
- Invalidação impossível sem coordenação

### Multi-camada

- L1 absorve requests repetidos na mesma instância
- L2 serve quando L1 expira
- Invalidação seletiva: só invalida o que realmente muda

Trade-off: complexidade de operação. Precisa entender onde o dado está em cache para debugar. Documentação do fluxo é obrigatória.

## Consequências

- Banco protegido de picos de leitura
- Latência baixa para dados quentes
- Time precisa entender o modelo mental para debugar problemas de "dado desatualizado"
- Monitoramento de invalidação como métrica crítica
