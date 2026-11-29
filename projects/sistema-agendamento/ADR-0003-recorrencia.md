# ADR-0003: Recorrência como template com instâncias materializadas

- **Status:** Aceita
- **Tags:** recorrência, agendamento, modelo

## Contexto

Paciente faz fisioterapia toda terça 14h por 3 meses. Como modelar?

Opções:

- Criar 12 agendamentos individuais
- Criar regra de recorrência e expandir em runtime

Problemas:

- Paciente quer cancelar só uma sessão
- Profissional quer mudar horário a partir de certa data
- Paciente quer ver histórico de sessões passadas

## Decisão

Template de recorrência + instâncias materializadas.

```sql
recurrence_templates (
  id,
  professional_id,
  patient_id,
  rrule TEXT,  -- 'FREQ=WEEKLY;BYDAY=TU;COUNT=12'
  start_time TIME,
  duration INTERVAL,
  created_at
)

appointments (
  id,
  recurrence_template_id,  -- nullable, link para o template
  start_time TIMESTAMPTZ,
  status,
  ...
)
```

Fluxo:

1. Cria template de recorrência
2. Job expande próximas N semanas em appointments reais
3. Cada appointment pode ser editado/cancelado individualmente
4. Edição no template afeta apenas instâncias futuras não-modificadas

## Justificativa

### Apenas regra (expand em runtime)

- Storage mínimo
- Mas query de disponibilidade precisa expandir toda vez
- Modificação individual impossível
- Performance ruim

### Apenas instâncias (sem template)

- Simples
- Mas "mudar todas as futuras" requer update em N registros
- Sem visão de "qual a regra original"

### Template + instâncias materializadas

- Query de disponibilidade é simples (appointments reais)
- Modificação individual funciona
- Template preserva intenção original
- "Alterar futuras" é bulk update nos não-modificados

## Consequências

- Cancelar uma sessão: update no appointment específico
- Mudar horário de todas: update no template + regenerar futuras
- Histórico preservado (appointments passados não mudam)
- Job diário materializa próximas 8 semanas
