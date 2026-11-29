# TRD-0002: Retry por canal vs retry global

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada no design de filas)

## Contexto

Notificação pedida para 3 canais: email, SMS, push. Email falha (SendGrid fora). O que fazer?

Opções de retry:

1. Retry só o email, SMS e push já foram
2. Retry a notificação inteira (reenvia tudo)

## Opções

### A: Retry global (notificação inteira)

- **Prós:** Simples, lógica única
- **Contras:** Reenvia canais que já deram certo, spam

### B: Retry por canal (independente)

- **Prós:** Só retenta o que falhou, sem spam
- **Contras:** Mais complexo, precisa trackear status por canal

### C: Retry por canal com compensação

Se um canal crítico falha após N tentativas, tenta canal alternativo.

- **Prós:** Maximiza chance de entrega
- **Contras:** Pode entregar por canal não preferido

## Análise

Cenário real:

- Notificação importante: email (principal) + push (backup)
- Email falha, push funciona
- Retry global: push duplicado
- Retry por canal: só email retenta

Outro cenário:

- OTP só por SMS
- SMS falha (Twilio fora)
- Retry por canal: tenta 3x, falha
- Com compensação: tenta WhatsApp como fallback

## Decisão

**Retry por canal** com fallback configurável.

Cada canal tem:

- Retry próprio (3 tentativas, backoff exponencial)
- Status independente (sent, failed, pending)
- Fallback opcional (se SMS falhar, tenta WhatsApp)

Notificação só é "failed" se todos os canais falharam.

Configuração por tipo de notificação:

```json
{
  "type": "otp",
  "channels": ["sms"],
  "fallback": {"sms": "whatsapp"},
  "retry": {"attempts": 3, "backoff": "exponential"}
}
```

## Riscos

- Fallback para canal mais caro - mitigação: alerta de custo, limite de fallback por dia
- Complexidade de status - mitigação: estado bem definido, dashboard claro
