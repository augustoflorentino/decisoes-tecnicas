# Marketplace Alimentício

Backend de marketplace B2C focado em redução de desperdício. Produtos próximos da validade com desconto.

## Stack

- NestJS
- Prisma + PostgreSQL
- Redis (cache + filas)
- S3 (imagens)

## ADRs

- [ADR-0001 - Consistência de estoque em alta concorrência](ADR-0001-consistencia-estoque.md)
- [ADR-0002 - Cache multi-camada com invalidação seletiva](ADR-0002-cache-multi-camada.md)
- [ADR-0003 - Soft delete com anonimização para LGPD](ADR-0003-soft-delete-lgpd.md)
- [ADR-0004 - Particionamento de tabelas de histórico](ADR-0004-particionamento-historico.md)
- [ADR-0005 - Cálculo de preço dinâmico baseado em validade](ADR-0005-preco-dinamico-validade.md)

## Trade-offs

- [TRD-0001 - Escolha de sistema de mensageria](TRD-0001-mensageria.md)
- [TRD-0002 - Monolito modular vs Microservices](TRD-0002-arquitetura-deploy.md)
- [TRD-0003 - Estratégia de autenticação multi-role](TRD-0003-autenticacao-multitenancy.md)
- [TRD-0004 - Estratégia de concorrência em estoque](TRD-0004-estrategia-concorrencia-estoque.md) → ADR-0001
