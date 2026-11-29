# TRD-0004: Estratégia de concorrência em estoque

- **Status:** Concluída
- **ADR resultante:** [ADR-0001 - Consistência de estoque em alta concorrência](ADR-0001-consistencia-estoque.md)

## Contexto

Flash sale: 50 unidades de produto, 200 usuários tentando comprar ao mesmo tempo. Race condition clássica.

Cenário real que vai acontecer:

- Usuário A lê estoque = 1
- Usuário B lê estoque = 1
- Usuário A decrementa para 0, salva
- Usuário B decrementa para 0, salva (sobrescreveu)
- Vendemos 2, tínhamos 1. Alguém vai ficar sem produto.

Restrições:

- Postgres como banco principal (não tem DynamoDB ou similar)
- Precisa funcionar em burst de requests
- Experiência do usuário não pode degradar muito

## Opções

### A: Lock pessimista (SELECT FOR UPDATE)

```sql
BEGIN;
SELECT * FROM products WHERE id = ? FOR UPDATE;
-- processa
UPDATE products SET stock = stock - 1;
COMMIT;
```

- **Prós:** Garantia absoluta, simples de entender, funciona em qualquer cenário
- **Contras:** Serializa requests para o mesmo produto, throughput despenca, deadlock possível se lógica complexa

### B: Lock otimista com versão

```sql
UPDATE products
SET stock = stock - 1, version = version + 1
WHERE id = ? AND version = ? AND stock > 0;
-- checa rows affected
```

- **Prós:** Sem lock no banco, retry é barato, escala melhor
- **Contras:** Retry storm em alta concorrência, lógica de retry na aplicação, pode frustrar usuário se retry falhar

### C: Fila de reservas (Redis + processamento sequencial)

- **Prós:** Ordem garantida, sem race condition, pode confirmar reserva async
- **Contras:** Latência adicional, complexidade de infra, usuário espera confirmação

### D: CQRS com evento de reserva

- **Prós:** Escalabilidade extrema, audit trail nativo, desacopla leitura de escrita
- **Contras:** Consistência eventual, complexidade absurda para time pequeno, debugging difícil

## Análise

Testamos A e B em carga simulada (100 requests simultâneos para o mesmo produto):

### Lock pessimista

- p50: 45ms
- p99: 890ms
- Sem erro, mas lento demais no pico

### Lock otimista

- p50: 12ms
- p99: 180ms (com retry)
- ~15% precisou de 1 retry, ~2% precisou de 2

Opção C adiciona ~50ms de latência base. Para flash sale, usuário quer resposta instantânea.

Opção D é overengineering. Time de 3 pessoas não vai manter event sourcing.

## Decisão

**Opção B: Lock otimista com versão**, com ajustes:

1. Retry com backoff exponencial (max 3 tentativas)
2. Se todas falharem, retorna "produto esgotado" (melhor que vender o que não tem)
3. Monitoramento de taxa de retry para detectar problema

Trade-off aceito: em concorrência extrema, alguns usuários vão ver "esgotado" mesmo tendo estoque. Preferível a oversell.

## Riscos identificados

- Retry storm degradar banco - mitigação: circuit breaker, rate limit por usuário
- Usuário frustrado com "esgotado" falso - mitigação: mensagem clara, botão de "avisar quando voltar"
