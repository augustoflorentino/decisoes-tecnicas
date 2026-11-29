# TRD-0002: Monolito modular vs Microservices

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na stack inicial)

## Contexto

Três domínios principais: vendedor, cliente, admin. Cada um com regras diferentes.

Questão: separar em serviços desde o início ou começar monolito?

Restrições:

- Time de 3 devs
- Precisa entregar MVP em 3 meses
- Domínios ainda não estão 100% definidos

## Opções

### A: Microservices desde o início

- **Prós:** Escala independente, deploys isolados, fronteiras claras
- **Contras:** Overhead de infra, complexidade de comunicação, latência entre serviços, debugging distribuído

### B: Monolito modular

- **Prós:** Deploy simples, debugging fácil, refatorar barato, time pequeno consegue manter
- **Contras:** Escala junto (tudo ou nada), acoplamento pode crescer se não cuidar

### C: Monolito agora, microservices depois

- **Prós:** Velocidade agora, aprende o domínio, extrai quando tiver certeza
- **Contras:** Migração dolorosa se deixar acoplar demais

## Decisão

**Opção B: Monolito modular** com fronteiras claras entre módulos.

Estrutura de pastas separa vendedor/cliente/admin. Comunicação entre módulos via interfaces, não imports diretos. Quando (se) precisar extrair, os cortes já estão definidos.

## Riscos

- Desenvolvedores ignorarem as fronteiras - mitigação: lint de arquitetura, PR review focado nisso
- Performance de um módulo afetar outros - mitigação: monitoramento por módulo, circuit breaker interno se precisar
