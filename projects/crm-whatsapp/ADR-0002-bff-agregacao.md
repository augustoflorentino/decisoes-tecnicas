# ADR-0002: BFF para agregação de serviços

- **Status:** Aceita
- **Tags:** arquitetura, frontend, api

## Contexto

Frontend Angular precisa de dados de vários serviços para montar uma tela. Exemplo: dashboard mostra métricas de chatbot + campanhas + atendimentos.

Opções:

1. Frontend faz N requests paralelos
2. GraphQL federation
3. BFF (Backend for Frontend) que agrega

## Decisão

BFF dedicado em NestJS entre frontend e microsserviços.

```text
Angular -> Nginx -> BFF -> [Core, Chatbot, CRM, Disparador]
```

BFF é responsável por:

- Agregar dados de múltiplos serviços em uma resposta
- Transformar estrutura para o que o Angular espera
- Validar JWT e propagar contexto de usuário
- Cache de agregações frequentes

## Justificativa

### Frontend fazendo N requests

- Latência acumulada (waterfall se tiver dependências)
- Lógica de agregação duplicada no frontend
- Mais difícil cachear

### GraphQL federation

- Complexidade de setup e operação
- Overhead para volume atual

### BFF

- Uma chamada do frontend, resposta pronta
- Lógica de apresentação fica no backend
- Cache trivial (Redis)
- Mesma stack do resto (NestJS)

Trade-off: mais um serviço para manter. Aceitável porque simplifica muito o frontend e centraliza transformações.

## Consequências

- Frontend faz menos requests (melhor UX em mobile)
- Mudanças de estrutura de resposta não quebram frontend imediatamente
- BFF pode virar gargalo se mal dimensionado - monitorar latência
- Serviços internos podem ter API mais "crua", BFF formata
