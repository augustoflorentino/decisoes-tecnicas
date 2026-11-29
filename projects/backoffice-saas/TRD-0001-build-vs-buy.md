# TRD-0001: Framework próprio vs admin genérico

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão de criar o framework)

## Contexto

Precisamos de backoffice para 4 produtos. Opções:

1. Cada produto faz o seu
2. Usar solução pronta (AdminJS, Retool, Forest Admin)
3. Construir framework interno

## Opções

### A: Backoffice por produto

- **Prós:** Autonomia total, sem dependência
- **Contras:** Retrabalho, inconsistência, manutenção multiplicada

### B: AdminJS (open source)

- **Prós:** Pronto, customizável, comunidade
- **Contras:** Adapter limitado para o Prisma, visual não alinhado, customização profunda é difícil

### C: Retool (SaaS)

- **Prós:** Muito rápido para prototipar, drag-and-drop
- **Contras:** Custo por usuário alto ($$$), lock-in, dados sensíveis em terceiro

### D: Forest Admin (SaaS)

- **Prós:** Conecta direto no banco, UI pronta
- **Contras:** Custo alto, nuvem deles, customização limitada

### E: Framework próprio

- **Prós:** Controle total, alinhado com stack, sem custo por usuário
- **Contras:** Tempo de desenvolvimento, manutenção interna

## Análise

Custo de Retool: $50/usuário/mês. Com 20 usuários = $12k/ano.
Tempo para construir framework básico: ~3 meses.
Custo interno: menor que 1 ano de Retool.

Além disso:

- Dados sensíveis (PII, pagamentos) ficam internos
- Customização profunda quando necessário
- Integração nativa com auth existente

## Decisão

**Framework próprio** com CRUD dinâmico.

Escopo inicial:

- CRUD via metadata
- Permissões granulares
- Audit log
- Componentes reutilizáveis (tabela, form, filtros)

Produtos migram gradualmente. Casos muito custom continuam manuais.

## Riscos

- Virar projeto eterno - mitigação: escopo fechado, "bom o suficiente" > perfeito
- Ninguém querer usar - mitigação: dogfooding em produto interno primeiro
