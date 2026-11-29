# TRD-0001: Providers próprios vs serviço unificado

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão de criar o serviço)

## Contexto

Temos 4 produtos internos. Cada um integra com providers de notificação diretamente:

- Produto A: SendGrid + Firebase
- Produto B: Mailgun + OneSignal
- Produto C: SendGrid + Twilio
- Produto D: nenhum (quer adicionar)

Problemas:

- Credenciais espalhadas
- Lógica de retry duplicada
- Sem visibilidade consolidada
- Produto D vai reinventar a roda

## Opções

### A: Manter cada produto com seus providers

- **Prós:** Autonomia, sem dependência de serviço central
- **Contras:** Duplicação, inconsistência, custo de manutenção

### B: Biblioteca compartilhada

- **Prós:** Reutiliza código, cada produto ainda é independente
- **Contras:** Versionamento de lib, deploy para atualizar, ainda precisa de credenciais em cada lugar

### C: Serviço centralizado de notificações

- **Prós:** Um lugar para credenciais, métricas consolidadas, evolui uma vez
- **Contras:** Ponto único de falha, dependência entre times, latência adicional

## Análise

Custo atual:

- 3 integrações com SendGrid diferentes (código similar)
- 2 implementações de retry com bugs diferentes
- Nenhuma visibilidade de "quantas notificações enviamos no total"
- Produto D vai levar 2 sprints para integrar do zero

Serviço centralizado:

- Produto D integra em 2 dias (uma API)
- Métricas de todos os produtos em um dashboard
- Troca de provider (ex: SendGrid -> Resend) em um lugar

Risco de ponto único de falha é real. Mitigação: circuit breaker nos produtos, fallback para envio direto em emergência.

## Decisão

**Serviço centralizado de notificações** (este projeto).

API simples:

```text
POST /notifications
{
  "type": "order_update",
  "recipient": {"email": "...", "phone": "..."},
  "channels": ["email", "sms"],
  "data": {"order_id": "123", "status": "shipped"}
}
```

Produtos migram gradualmente. Providers antigos desligados após migração.

## Riscos

- Serviço fora = ninguém envia - mitigação: SLA alto, fallback local
- Gargalo de desenvolvimento - mitigação: API estável, mudanças internas não afetam clientes
