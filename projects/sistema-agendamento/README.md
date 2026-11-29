# Sistema Agendamento

Plataforma de agendamento para clínicas e prestadores de serviço. Reservas, conflitos, recorrência, lembretes.

## Stack

- NestJS
- PostgreSQL
- Redis (locks)
- Bull (lembretes)
- Google Calendar API (sync)

## ADRs

- [ADR-0001 - Lock otimista para conflitos de horário](ADR-0001-conflito-horario.md)
- [ADR-0002 - Timezone por estabelecimento com normalização UTC](ADR-0002-timezone.md)
- [ADR-0003 - Recorrência como template com instâncias materializadas](ADR-0003-recorrencia.md)

## Trade-offs

- [TRD-0001 - Slots fixos vs horários flexíveis](TRD-0001-slots.md) → ADR-0001
- [TRD-0002 - Sync com calendário externo vs unidirecional](TRD-0002-calendar-sync.md)
