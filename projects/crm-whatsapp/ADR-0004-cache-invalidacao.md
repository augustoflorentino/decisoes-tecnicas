# ADR-0004: Cache-aside com invalidação por evento

- **Status:** Aceita
- **Tags:** cache, redis, performance

## Contexto

CRM mostra lista de conversas com última mensagem, status, contato. Query envolve joins entre tabelas de mensagens e contatos. Em volume alto, fica lento.

Cache óbvio, mas invalidação é o problema. Mensagem nova chega a qualquer momento via webhook.

## Decisão

Padrão cache-aside com invalidação explícita por evento.

### Leitura

1. Busca no Redis
2. Se existe, retorna
3. Se não, busca no banco, salva no Redis com TTL, retorna

### Invalidação

Webhook service publica evento no Redis pub/sub quando mensagem chega. CRM service escuta e invalida cache da conversa específica.

```text
Webhook -> Redis PUBLISH conversa:{id}:nova_msg
CRM     -> Redis SUBSCRIBE conversa:*:nova_msg -> DEL cache:conversa:{id}
```

## Justificativa

### Write-through (escreve no cache junto com banco)

- Webhook teria que conhecer estrutura do cache do CRM
- Acoplamento entre serviços
- Cache pode ficar inconsistente se lógica mudar

### TTL curto sem invalidação

- Simples, mas usuário vê mensagem com delay
- Inaceitável para CRM de atendimento em tempo real

### Cache-aside com invalidação por evento

- Serviços desacoplados (webhook só publica evento genérico)
- CRM decide o que invalidar
- Consistência em < 50ms na prática

Trade-off: complexidade de pub/sub. Redis já está no stack, custo marginal.

## Consequências

- Lista de conversas responde em < 20ms (cache hit)
- Mensagem nova aparece em < 1 segundo
- Menos load no banco de mensagens
- Painel de métricas mostra cache hit rate (~85%)
