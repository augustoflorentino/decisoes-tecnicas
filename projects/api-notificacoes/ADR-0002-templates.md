# ADR-0002: Template engine com fallback por canal

- **Status:** Aceita
- **Tags:** templates, notificações, conteúdo

## Contexto

Mesma notificação vai por múltiplos canais. Conteúdo precisa adaptar:

- Email: HTML rico, imagens, botões
- SMS: 160 caracteres, texto puro
- Push: título curto + corpo de 2 linhas
- WhatsApp: markdown simples, sem HTML

Manter N versões de cada notificação é trabalhoso.

## Decisão

Template base único com transformadores por canal.

```text
Template base (Handlebars):
"Ola {{nome}}, seu pedido #{{pedido_id}} foi {{status}}. {{#if link}}Acompanhe: {{link}}{{/if}}"

Transformadores:
- email: renderiza HTML, adiciona header/footer, imagens
- sms: trunca em 160 chars, remove links longos
- push: extrai título (primeira frase), corpo (resto)
- whatsapp: converte para markdown, adiciona emojis config
```

Fallback: se template específico do canal existe, usa. Senão, transforma o base.

## Justificativa

### Template por canal (N versões)

- Controle total
- Mas manutenção multiplicada por 4
- Fácil dessincronizar conteúdo

### Template único sem transformação

- Simples
- Mas SMS recebe HTML, push fica truncado errado

### Template base + transformadores

- Um lugar para manter conteúdo
- Cada canal recebe formato apropriado
- Override quando necessário (campanha específica)

## Consequências

- Novo tipo de notificação = 1 template, funciona em 4 canais
- Transformadores são genéricos, reutilizáveis
- Preview por canal no admin antes de enviar
- QA testa uma vez, confia nos transformadores
