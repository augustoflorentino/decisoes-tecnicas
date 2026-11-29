# ADR-0003: Rate limiting por instância com sliding window

- **Status:** Aceita
- **Tags:** whatsapp, rate-limit, redis

## Contexto

WhatsApp bane números que enviam muitas mensagens em curto período. Não existe documentação oficial de limites, mas empiricamente:

- ~60 msgs/minuto por número é seguro
- Acima disso, risco de ban temporário
- Muito acima, ban permanente

Sistema vai ter múltiplas instâncias (números) de clientes diferentes. Cada um com seu limite.

## Decisão

Rate limiting com sliding window log no Redis, por instância.

```text
Chave: ratelimit:{instance_id}
Tipo: sorted set
Score: timestamp do envio
```

Antes de enviar:

1. Remove entradas mais velhas que 60s
2. Conta entradas restantes
3. Se < 60, envia e adiciona timestamp
4. Se >= 60, calcula quando próximo slot abre e agenda

## Justificativa

### Fixed window (contador por minuto)

- Problema de borda: 60 msgs no segundo 59, mais 60 no segundo 61 = 120 em 2 segundos
- WhatsApp vê burst, bane

### Token bucket

- Mais complexo de implementar
- Permite burst controlado, mas queremos evitar burst completamente

### Sliding window log

- Janela real de 60 segundos
- Sem problema de borda
- Redis sorted set é eficiente para isso
- Fácil de debugar (vê exatamente quando cada msg foi)

Trade-off: usa mais memória que contador simples. Aceitável para o volume (~1KB por instância ativa).

## Consequências

- Zero bans por rate limit desde implementação
- Mensagens de campanha distribuídas naturalmente ao longo do tempo
- Métricas de "fila de espera" por instância disponíveis
- Sender service é único ponto de saída - rate limit centralizado
