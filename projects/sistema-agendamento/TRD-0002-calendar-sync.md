# TRD-0002: Sync com calendário externo vs unidirecional

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na integração)

## Contexto

Profissionais querem ver agendamentos no Google Calendar pessoal. Alguns também querem bloquear horários no nosso sistema quando tem compromisso externo.

Opções:

1. Export unidirecional (nosso sistema -> Google)
2. Sync bidirecional (ambos os lados)

## Opções

### A: Sem integração

- **Prós:** Simples, sem dependência externa
- **Contras:** Profissional precisa checar dois lugares, risco de conflito

### B: Export unidirecional (push para o Google)

- **Prós:** Visualização unificada, implementação simples
- **Contras:** Compromisso pessoal não bloqueia no sistema, conflito possível

### C: Import unidirecional (pull do Google)

- **Prós:** Eventos externos bloqueiam disponibilidade
- **Contras:** Nossos agendamentos não aparecem no Google

### D: Sync bidirecional

- **Prós:** Visão completa em ambos, disponibilidade sempre atualizada
- **Contras:** Conflitos de edição, loop de sync, complexidade alta

## Análise

Sync bidirecional é notoriamente difícil:

- Evento editado dos dois lados ao mesmo tempo
- Qual é a fonte de verdade?
- Latência de sync causa inconsistência temporária
- Google Calendar não foi feito para ser banco de dados

Alternativa pragmática:

- Export para o Google (nossos agendamentos aparecem lá)
- Import como "bloqueio" (eventos externos viram indisponibilidade, não agendamento)

Não é sync verdadeiro, mas resolve o problema real.

## Decisão

### Export + Import assimétrico

Export (nosso -> Google):

- Agendamento criado/atualizado/cancelado -> evento no Google
- Profissional vê tudo em um lugar

Import (Google -> nosso):

- Eventos do Google marcam horário como indisponível
- Não cria agendamento, apenas bloqueia slot
- Sync a cada 15 minutos ou via webhook

Fonte de verdade: nosso sistema. Google é visualização + bloqueio.

## Riscos

- Evento externo não sincronizado a tempo - mitigação: profissional pode bloquear manualmente
- Muitos eventos externos - mitigação: importa apenas calendário selecionado
