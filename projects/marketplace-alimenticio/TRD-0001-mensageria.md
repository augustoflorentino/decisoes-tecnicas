# TRD-0001: Escolha de sistema de mensageria

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na stack inicial)

## Contexto

Precisa de fila para operações async: notificações, processamento de imagem, emails. Volume estimado: ~10k jobs/dia no início, podendo chegar a 100k.

Restrições:

- Time pequeno, pouca experiência com infra complexa
- Budget limitado para serviços gerenciados
- Redis já vai existir para o cache

## Opções

### A: Bull + Redis

- **Prós:** Já temos Redis, zero custo adicional, API simples, dashboard incluso
- **Contras:** Redis não foi feito para ser message broker, limites de escala

### B: RabbitMQ

- **Prós:** Feito para isso, robusto, dead letter queues nativas, routing flexível
- **Contras:** Mais uma peça de infra, curva de aprendizado, custo de operação

### C: AWS SQS

- **Prós:** Gerenciado, escala infinita, integração com Lambda
- **Contras:** Vendor lock-in, custo por request escala mal, latência maior

## Decisão

### Opção A: Bull + Redis

100k jobs/dia ainda está dentro do que Redis aguenta. Complexidade baixa, time consegue operar. Se precisar migrar para RabbitMQ no futuro, a abstração do Bull ajuda.

## Riscos

- Redis como ponto único de falha (cache + fila) - mitigação: monitoramento agressivo, réplica em standby
- Se escalar além do previsto, vai precisar migrar - mitigação: manter interface abstrata
