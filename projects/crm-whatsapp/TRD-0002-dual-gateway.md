# TRD-0002: Dual gateway externo e interno

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na infra inicial)

## Contexto

Microsserviços precisam de:

1. Ponto de entrada para o mundo externo (frontend, webhooks)
2. Comunicação interna entre serviços

Uma solução ou duas?

## Opções

### A: Gateway único para tudo (Kong/Nginx)

```text
Internet -> Kong -> [BFF, Webhook, Core, Chatbot, ...]
Serviços internos -> Kong -> [outros serviços]
```

- **Prós:** Uma ferramenta, configuração centralizada
- **Contras:** Kong/Enterprise é caro, Nginx não tem service discovery nativo

### B: Mesh completo (Istio/Linkerd)

```text
Tudo via sidecar proxy
```

- **Prós:** Observabilidade total, mTLS automático, traffic management
- **Contras:** Complexidade absurda, overhead de recursos, overkill para o volume

### C: Nginx externo + Traefik interno

```text
Internet -> Nginx -> [BFF, Webhook]
Serviços internos -> Traefik -> [outros serviços]
```

- **Prós:** Cada um otimizado para seu caso, Traefik tem service discovery via labels
- **Contras:** Duas ferramentas, duas configs

## Análise

**Nginx** é imbatível para:

- SSL termination
- Rate limiting de borda
- Configuração estática (endpoints conhecidos)
- Performance com recursos mínimos

**Traefik** é melhor para:

- Service discovery dinâmico (containers sobem e descem)
- Health check automático
- Dashboard de debug
- Configuração via labels no docker-compose

Combinar os dois usa o melhor de cada.

## Decisão

### Opção C: Nginx externo + Traefik interno

```text
Internet -> Nginx (SSL, rate limit) -> BFF/Webhook
BFF -> Traefik -> [Core, Chatbot, CRM, ...]
Serviços -> Traefik -> [outros serviços]
```

Traefik descobre serviços automaticamente. Escalar um serviço não precisa mudar config.

## Riscos

- Duas ferramentas para aprender - mitigação: Nginx config é simples, Traefik é declarativo
- Traefik pode ser ponto único de falha interno - mitigação: health check, réplica em standby
