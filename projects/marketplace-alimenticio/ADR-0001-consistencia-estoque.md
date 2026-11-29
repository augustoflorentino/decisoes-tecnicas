# ADR-0001: Consistência de estoque em alta concorrência

- **Status:** Aceita
- **Tags:** estoque, concorrência, redis
- **Trade-off:** [TRD-0004 - Estratégia de concorrência em estoque](TRD-0004-estrategia-concorrencia-estoque.md)

## Contexto

Marketplace com produtos de estoque baixo (1-5 unidades por item tipicamente). Esperamos cenários onde múltiplos usuários tentam comprar o mesmo item simultaneamente.

Risco principal: overselling. Usuário vê "1 disponível", clica comprar, e no momento do checkout já vendeu para outro.

Cenário projetado: promoções relâmpago com ~50 unidades e centenas de requests simultâneos.

## Decisão

Lock otimista com versioning no banco + reserva temporária com TTL no Redis.

Fluxo:

1. Usuário adiciona ao carrinho → reserva no Redis (TTL 10min)
2. Checkout → lock otimista no Postgres com version field
3. Conflito → retry automático até 3x, depois falha graceful

## Justificativa

Alternativas consideradas:

### Lock pessimista (SELECT FOR UPDATE)

- Funciona, mas serializa todas as escritas
- Latência sobe em pico
- Descartado

### Fila única por produto

- Garante ordem, mas complexidade alta
- Precisa de infra adicional (particionamento por produto_id)
- Overkill para o volume inicial

### Lock otimista + reserva

- Redis aguenta pico de leitura
- Postgres só recebe writes que provavelmente vão passar
- Retry transparente para o usuário

Trade-off aceito: usuário pode perder o item se demorar mais de 10min no checkout. Ok para o contexto - o produto está quase vencendo, urgência faz sentido.

## Consequências

- Overselling prevenido desde o início
- Checkout com latência levemente maior (~40ms a mais)
- Redis precisa de monitoramento de memória (reservas acumulam)
- Lógica de retry no código - complexidade adicional no service
