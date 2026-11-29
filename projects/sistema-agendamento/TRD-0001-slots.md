# TRD-0001: Slots fixos vs horários flexíveis

- **Status:** Concluída
- **ADR resultante:** [ADR-0001 - Lock otimista para conflitos](ADR-0001-conflito-horario.md)

## Contexto

Como representar disponibilidade de horários?

Exemplo: profissional atende das 8h as 18h. Consulta dura 30min.

## Opções

### A: Slots fixos (grade de horários)

```text
08:00 - disponível
08:30 - disponível
09:00 - ocupado
09:30 - ocupado
...
```

- **Prós:** UI simples (seleciona slot), conflito impossível por design
- **Contras:** Inflexível (e se consulta dura 45min?), desperdício de slots

### B: Horários flexíveis (início + duração)

```text
Agendamento: início=09:15, duração=45min
Disponibilidade: intervalo livre entre agendamentos
```

- **Prós:** Flexível, otimiza ocupação, duração variável
- **Contras:** Cálculo de disponibilidade mais complexo, fragmentação

### C: Híbrido (slots com merge)

Slots de 15min como unidade mínima. Agendamento ocupa N slots consecutivos.

- **Prós:** Flexibilidade com estrutura
- **Contras:** Ainda tem limitação de granularidade

## Análise

Caso real: clínica de estética

- Procedimento A: 30 minutos
- Procedimento B: 1 hora
- Procedimento C: 2 horas

Slots fixos de 30min:

- Procedimento C ocupa 4 slots
- Se alguém agendou 08:30-09:00, próximo slot de 2h só às 09:00
- Fragmentação: 08:00-08:30 fica vazio

Horários flexíveis:

- Procedimento de 2h pode começar 08:00
- Próximo pode começar 10:00
- Sem fragmentação forçada

## Decisão

**Horários flexíveis** com granularidade mínima de 15 minutos.

- Agendamento tem start_time e end_time
- Disponibilidade calculada como gaps entre agendamentos
- UI mostra horários possíveis dado duração do serviço

Query de disponibilidade:

```sql
-- acha gaps entre agendamentos onde cabe duração solicitada
```

## Riscos

- Query de disponibilidade mais lenta - mitigação: índice otimizado, cache de slots disponíveis
- UI mais complexa - mitigação: API retorna horários sugeridos, não gaps raw
