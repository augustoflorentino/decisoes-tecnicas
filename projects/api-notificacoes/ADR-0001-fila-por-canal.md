# ADR-0001: Fila por canal com prioridade

- **Status:** Aceita
- **Tags:** filas, notificações, escalabilidade

## Contexto

Sistema envia notificações por 4 canais: email, SMS, push, WhatsApp. Cada canal tem características diferentes:

- Email: alto volume, tolerante a delay
- SMS: custo alto, precisa ser rápido
- Push: volume massivo, delivery best-effort
- WhatsApp: rate limit agressivo do provider

Fila única trava se um canal estiver lento.

## Decisão

Fila separada por canal + níveis de prioridade.

```text
queue:email:high
queue:email:normal
queue:email:low
queue:sms:high
queue:sms:normal
...
```

Workers por canal, quantidade proporcional ao volume.

Prioridade definida pelo tipo de notificação:

- High: OTP, confirmação de pagamento, alertas críticos
- Normal: atualizações de pedido, lembretes
- Low: marketing, newsletters

## Justificativa

### Fila única

- Simples
- Mas canal lento bloqueia os outros
- Não permite escalar por canal

### Fila por produto/cliente

- Isolamento entre clientes
- Mas mesmo cliente tem canais diferentes
- Muitas filas para gerenciar

### Fila por canal + prioridade

- Escala independente por canal
- OTP passa na frente de marketing
- Rate limit de WhatsApp não afeta email

## Consequências

- OTP chega em < 5 segundos (fila high, poucos itens)
- Newsletter pode demorar horas (fila low, alto volume)
- Workers de WhatsApp limitados para respeitar rate limit
- Dashboard mostra lag por canal/prioridade
