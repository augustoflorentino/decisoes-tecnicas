# TRD-0001: Microsserviços com banco compartilhado

- **Status:** Concluída
- **ADR resultante:** [ADR-0001 - Separação de bancos por criticidade](ADR-0001-separacao-bancos.md)

## Contexto

Arquitetura de microsserviços, mas qual estratégia de banco?

Restrições:

- 6 serviços (Core, Chatbot, Disparador, CRM, Webhook, Sender)
- Alguns serviços precisam de dados de outros (CRM precisa de contatos do Core)

## Opções

### A: Banco por serviço (isolamento total)

```text
Core     -> postgres_core
Chatbot  -> postgres_chatbot
CRM      -> postgres_crm
...
```

- **Prós:** Isolamento completo, escala independente, schema próprio
- **Contras:** Joins via API (lento), transações distribuídas, 6 instâncias para manter

### B: Banco único compartilhado

```text
Todos -> postgres_principal
```

- **Prós:** Joins nativos, transação ACID, uma instância
- **Contras:** Schema vira bagunça, serviços acoplados no banco, migração coordenada

### C: Banco compartilhado por domínio

```text
Core + CRM + Disparador -> postgres_principal (dados de negócio)
Chatbot + Webhook + Sender -> postgres_mensagens (dados de conversa)
```

- **Prós:** Agrupa por característica (criticidade, volume), menos instâncias
- **Contras:** Ainda tem acoplamento dentro do grupo, migração coordenada por grupo

## Análise

| Critério | A (por serviço) | B (único) | C (por domínio) |
| ---------- | ----------------- | ----------- | ----------------- |
| Complexidade de infra | Alta | Baixa | Média |
| Transações | Sagas | ACID | ACID por grupo |
| Performance de join | Ruim | Ótima | Boa |
| Isolamento de falha | Total | Nenhum | Parcial |
| Custo | Alto | Baixo | Médio |

Operar 6 bancos é overhead desnecessário. Banco único acopla demais. Opção C equilibra.

## Decisão

### Opção C: Banco compartilhado por domínio

Dois bancos:

1. Principal: dados críticos de negócio
2. Mensagens: alto volume, recuperável

Serviços do mesmo grupo podem fazer join direto. Entre grupos, via API.

## Riscos

- Schema do grupo ficar bagunçado - mitigação: prefixo de tabela por serviço, review de migration
- Serviço lento afetar outros do grupo - mitigação: connection pool separado, timeout agressivo
