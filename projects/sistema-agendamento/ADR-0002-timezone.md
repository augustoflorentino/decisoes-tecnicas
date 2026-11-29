# ADR-0002: Timezone por estabelecimento com normalização UTC

- **Status:** Aceita
- **Tags:** timezone, data, internacionalização

## Contexto

Sistema atende estabelecimentos em diferentes fusos:

- Clínica em São Paulo (UTC-3)
- Clínica em Manaus (UTC-4)
- Cliente viajando pode agendar de outro fuso

Problemas comuns:

- Agendamento as 14h de SP mostrado como 13h para cliente em Manaus
- Horário de verão muda offset
- Recorrência semanal cruza mudança de horário de verão

## Decisão

Armazenamento em UTC. Timezone do estabelecimento salvo separado. Conversão na exibição.

```sql
appointments (
  start_time TIMESTAMPTZ,  -- sempre UTC
  end_time TIMESTAMPTZ,
  ...
)

establishments (
  timezone TEXT  -- 'America/Sao_Paulo'
)
```

Regras:

- API recebe horário local + timezone (ou assume do estabelecimento)
- Armazena convertido para UTC
- Retorna UTC + timezone do estabelecimento
- Frontend converte para exibição

Recorrência usa timezone do estabelecimento para "14h toda terça" significar 14h local, independente de horário de verão.

## Justificativa

### Armazenar em timezone local

- Intuitivo
- Mas comparação entre fusos é impossível
- Horário de verão quebra queries

### Armazenar offset junto (14h, -03:00)

- Melhor que local puro
- Mas offset muda com horário de verão
- Histórico fica confuso

### UTC + timezone nomeado

- Comparação trivial (tudo em UTC)
- Biblioteca de timezone resolve horário de verão
- "America/Sao_Paulo" sabe quando tem horário de verão

## Consequências

- Queries de disponibilidade funcionam independente do fuso do cliente
- Relatórios agregam corretamente entre estabelecimentos
- Mudança de horário de verão tratada automaticamente
- Frontend precisa de lib de timezone (date-fns-tz)
