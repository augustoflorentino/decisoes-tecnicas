# ADR-0004: Particionamento de tabelas de histórico

- **Status:** Aceita
- **Tags:** banco, performance, histórico

## Contexto

Tabela de logs de preço vai crescer rápido. Cada alteração de preço (automática por validade) gera registro. Estimativa: ~500k linhas/dia.

Sem particionar desde o início, em poucos meses:

- Queries de histórico vão degradar
- Backup vai demorar demais
- VACUUM vai travar a tabela

## Decisão

Particionamento por range de data (mês) no Postgres nativo desde o dia 1.

```sql
-- preco_historico particionado por mês
preco_historico_2025_08
preco_historico_2025_09
...
```

Retenção: partições > 12 meses movidas para cold storage (S3 + Athena), depois dropadas do Postgres.

## Justificativa

### Sharding por produto_id

- Distribui bem, mas query de "todos os preços do mês" fica lenta
- Complexidade de roteamento
- Não resolve o problema de volume total

### Tabela separada por mês (manual)

- Funciona, mas aplicação precisa saber qual tabela consultar
- Migração de dados manual
- Propenso a erro

### Particionamento nativo

- Postgres roteia automático
- DROP PARTITION é instantâneo (sem VACUUM)
- Backup pode ser por partição
- Aplicação não muda (query normal)

Trade-off: schema migration mais chato. Criar partição nova todo mês via job automatizado.

## Consequências

- Queries de histórico rápidas (índice local na partição)
- Backup leve (só partições recentes)
- Job mensal cria partição do próximo mês (cron no primeiro dia)
- Dados antigos acessíveis via Athena quando necessário
- Prisma não entende partição nativamente - raw query para DDL
