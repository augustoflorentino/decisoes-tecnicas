<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/imagens/faixa-escura.svg">
  <img alt="Decisões técnicas: o porquê das decisões de arquitetura de dez sistemas em produção" src="docs/imagens/faixa-clara.svg">
</picture>

[![Conferência](https://github.com/augustoflorentino/decisoes-tecnicas/actions/workflows/conferencia.yml/badge.svg)](https://github.com/augustoflorentino/decisoes-tecnicas/actions/workflows/conferencia.yml)
[![Licença: CC BY 4.0](https://img.shields.io/badge/licen%C3%A7a-CC%20BY%204.0-blue)](LICENSE)

[Como ler](#como-ler) · [Sistemas](#sistemas) · [Por onde começar](#por-onde-começar) · [Modelos](templates/)

**Registro do porquê das decisões de arquitetura de dez sistemas em produção: 35 ADRs e 25 análises de trade-off.**

> [!NOTE]
> Os sistemas estão em produção. Por privacidade, os nomes deles são genéricos.

## Por que existe

O código mostra o que foi feito, mas não o que foi descartado nem por quê. Meses depois, ninguém lembra se o Kafka ficou de fora por custo, por falta de gente para operar ou por engano. Cada decisão aqui registra o contexto, as opções avaliadas, a escolhida e o que ela custou.

## Como ler

Dois tipos de documento, com um modelo para cada:

| Documento | Quando | Leva |
| --- | --- | --- |
| **ADR** (registro de decisão de arquitetura) | a decisão foi tomada | contexto, decisão, justificativa contra as alternativas, consequências |
| **TRD** (análise de trade-off) | as opções ainda estão em avaliação | contexto, opções com prós e contras, decisão, riscos |

Uma análise que termina em decisão aponta para a ADR resultante. Cada sistema tem um README com a pilha e a lista dos seus documentos.

## Sistemas

| Sistema | Domínio | ADRs | TRDs |
| --- | --- | ---: | ---: |
| [gateway-pagamentos](projects/gateway-pagamentos/) | orquestrador de pagamentos com vários adquirentes | 4 | 3 |
| [marketplace-alimenticio](projects/marketplace-alimenticio/) | marketplace B2C de produtos perto da validade | 5 | 4 |
| [analytics-eventos](projects/analytics-eventos/) | analytics de eventos para produtos SaaS | 4 | 3 |
| [integracao-erp](projects/integracao-erp/) | conectores com SAP, TOTVS e Sankhya | 3 | 2 |
| [programa-fidelidade](projects/programa-fidelidade/) | pontos, níveis e campanhas | 3 | 2 |
| [crm-whatsapp](projects/crm-whatsapp/) | chatbot, disparador de campanhas e CRM de conversas | 4 | 3 |
| [api-notificacoes](projects/api-notificacoes/) | envio centralizado por e-mail, SMS, push e WhatsApp | 3 | 2 |
| [backoffice-saas](projects/backoffice-saas/) | backoffice reutilizável com CRUD dinâmico | 3 | 2 |
| [sistema-agendamento](projects/sistema-agendamento/) | reservas para clínicas e prestadores | 3 | 2 |
| [gestao-documentos](projects/gestao-documentos/) | upload, OCR e assinatura digital | 3 | 2 |

## Por onde começar

Cinco decisões que mostram o método de ponta a ponta:

- [Idempotência com chave composta e janela temporal](projects/gateway-pagamentos/ADR-0001-idempotencia.md): por que nem o header sozinho nem o hash do payload servem de chave.
- [Event sourcing para transações financeiras](projects/gateway-pagamentos/ADR-0003-event-sourcing.md), e a análise [RabbitMQ contra Kafka](projects/gateway-pagamentos/TRD-0002-mensageria.md) sobre os mesmos eventos.
- [Ledger de pontos com partidas dobradas](projects/programa-fidelidade/ADR-0001-ledger.md): pontos tratados com a disciplina de dinheiro.
- [Consistência de estoque em alta concorrência](projects/marketplace-alimenticio/ADR-0001-consistencia-estoque.md), com a [análise de concorrência](projects/marketplace-alimenticio/TRD-0004-estrategia-concorrencia-estoque.md).
- [Resolução de conflitos com last-write-wins qualificado](projects/integracao-erp/ADR-0003-conflitos.md): quando o ERP e o sistema alteram o mesmo dado.

## Modelos

Os modelos de [ADR](templates/adr.md) e de [análise de trade-off](templates/tradeoff.md) podem ser copiados para outros projetos.

## Citação e licença

Para citar, use o botão "Cite this repository" (metadados em [CITATION.cff](CITATION.cff)). O texto está sob [CC BY 4.0](LICENSE): pode ser copiado e adaptado com atribuição.
