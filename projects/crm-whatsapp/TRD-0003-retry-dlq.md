# TRD-0003: Estratégia de retry e dead letter queue

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada no design de filas)

## Contexto

Envio de mensagem pode falhar por vários motivos:

- Evolution API fora do ar
- Número inválido
- WhatsApp do destinatário offline
- Rate limit do WhatsApp

Precisa de retry inteligente sem:

- Perder mensagem
- Spammar um número com erro permanente
- Travar fila por causa de um item problemático

## Opções

### A: Retry infinito com backoff

- **Prós:** Nunca perde mensagem
- **Contras:** Fila cresce infinitamente se erro persistente, item problemático nunca sai

### B: Retry limitado, descarta depois

- **Prós:** Fila não trava
- **Contras:** Perde mensagem, usuário não sabe que falhou

### C: Retry limitado + Dead Letter Queue

- **Prós:** Fila principal flui, mensagens problemáticas separadas para análise
- **Contras:** Precisa de processo para tratar DLQ

### D: Classificação de erro + estratégia por tipo

```text
Erro transitório (timeout, 503) -> retry com backoff
Erro permanente (número inválido) -> DLQ imediato
```

- **Prós:** Não gasta retry em erro que nunca vai resolver
- **Contras:** Precisa classificar erros corretamente

## Análise

Maioria das falhas são transitórias (Evolution reiniciando, rede instável). Retry resolve.

Algumas são permanentes (número não existe). Retry só atrasa o inevitável.

Classificar erros da Evolution API:

- `400 Bad Request` -> permanente (payload errado)
- `404 Not Found` -> permanente (número inválido)
- `429 Too Many Requests` -> transitório (rate limit)
- `500/502/503/504` -> transitório (infra)
- Timeout -> transitório

## Decisão

### Opção D: Classificação de erro + DLQ

```text
Erro transitório:
  - Tentativa 1: imediato
  - Tentativa 2: +5 segundos
  - Tentativa 3: +30 segundos
  - Tentativa 4: +5 minutos
  - Após 4: DLQ

Erro permanente:
  - DLQ imediato
```

DLQ tem dashboard para operador revisar. Pode reprocessar manualmente ou descartar.

## Riscos

- Classificar erro errado (transitório como permanente) - mitigação: log detalhado, errar para o lado de retry
- DLQ crescer sem ninguém olhar - mitigação: alerta quando DLQ > 100 itens
- Usuário achar que mensagem foi enviada quando está na DLQ - mitigação: status "falha" visível no CRM
