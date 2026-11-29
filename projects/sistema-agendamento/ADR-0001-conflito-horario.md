# ADR-0001: Lock otimista para conflitos de horário

- **Status:** Aceita
- **Tags:** agendamento, concorrência, conflito
- **Trade-off:** [TRD-0001 - Slots fixos vs horários flexíveis](TRD-0001-slots.md)

## Contexto

Dois clientes tentam agendar mesmo horário com mesmo profissional. Race condition clássica.

Cenário:

- Cliente A vê horário 14h disponível
- Cliente B vê horário 14h disponível
- Cliente A confirma 14h
- Cliente B confirma 14h
- Conflito: dois agendamentos no mesmo horário

## Decisão

Lock otimista com verificação de sobreposição no momento do INSERT.

```sql
INSERT INTO appointments (professional_id, start_time, end_time, ...)
SELECT $1, $2, $3, ...
WHERE NOT EXISTS (
  SELECT 1 FROM appointments
  WHERE professional_id = $1
  AND status != 'cancelled'
  AND (start_time, end_time) OVERLAPS ($2, $3)
)
RETURNING id
```

Se retornar 0 linhas, conflito detectado. Retorna erro para o cliente com horários alternativos.

Índice parcial para performance:

```sql
CREATE INDEX idx_appointments_overlap
ON appointments (professional_id, start_time, end_time)
WHERE status != 'cancelled'
```

## Justificativa

### Lock pessimista (SELECT FOR UPDATE)

- Funciona, mas serializa todas as reservas do profissional
- Latência alta em horário de pico

### Lock no Redis antes de tentar

- Rápido, mas adiciona ponto de falha
- Inconsistência se Redis e Postgres divergirem

### Lock otimista com constraint

- Banco garante consistência
- Não serializa requests
- Retry é barato (cliente escolhe outro horário)

## Consequências

- Zero agendamentos duplicados
- UX: cliente recebe erro claro com alternativas
- Query de disponibilidade exclui horários com conflito potencial
- Cancelamento libera slot imediatamente
