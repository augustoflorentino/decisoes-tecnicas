# ADR-0003: Deduplicação de notificações por janela

- **Status:** Aceita
- **Tags:** deduplicação, spam, experiência

## Contexto

Bug no sistema de pedidos dispara 5 webhooks para o mesmo evento. Cada um gera notificação. Cliente recebe 5 SMS iguais. Reclama. Custo de SMS x5.

Mesmo cenário legítimo: usuário clica 3 vezes no botão de reenviar código. Recebe 3 OTPs, só o último vale.

## Decisão

Deduplicação por chave composta em janela temporal.

```text
Chave: {notification_type}:{recipient}:{content_hash}
TTL: configurável por tipo (default 5 minutos)
```

Fluxo:

1. Notificação chega
2. Gera chave de deduplicação
3. Verifica se existe no Redis
4. Se existe, descarta (log de duplicata)
5. Se não existe, processa e salva chave com TTL

Configuração por tipo:

- OTP: janela de 30 segundos, content_hash inclui código
- Atualização de pedido: janela de 5 minutos
- Marketing: janela de 24 horas

## Justificativa

### Sem deduplicação

- Simples
- Mas spam acidental acontece
- Custo desnecessário

### Deduplicação por ID externo

- Depende do caller enviar ID único
- Se não enviar, não funciona
- Não pega duplicatas legítimas (retry do caller)

### Deduplicação por conteúdo + janela

- Funciona mesmo se caller não colaborar
- Janela configurável por caso de uso
- Content hash pega duplicatas exatas

Trade-off: notificação legítima idêntica dentro da janela é descartada. Raro e aceitável.

## Consequências

- Zero spam por bug de integração
- Custo de SMS/WhatsApp controlado
- Log de duplicatas ajuda debug de integrações problemáticas
- Caller pode forçar envio com flag skip_dedup se necessário
