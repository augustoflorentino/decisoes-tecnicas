# TRD-0003: Estratégia de fallback entre adquirentes

- **Status:** Concluída
- **ADR resultante:** [ADR-0002 - Roteamento dinâmico de adquirente](ADR-0002-roteamento-adquirente.md)

## Contexto

Adquirente principal do merchant está fora. O que fazer?

Opções:

1. Falhar a transação
2. Tentar outro adquirente automaticamente
3. Perguntar para o merchant em tempo real

Cada uma tem implicações de UX, custo e risco.

## Opções

### A: Fail fast (retorna erro)

- **Prós:** Simples, merchant decide o que fazer, sem risco de taxa diferente
- **Contras:** Transação perdida, cliente vai embora, merchant perde venda

### B: Fallback automático silencioso

- **Prós:** Transação passa, cliente feliz, merchant não perde venda
- **Contras:** Taxa pode ser maior no adquirente secundário, merchant surpreso na fatura

### C: Fallback com notificação

- **Prós:** Transação passa, merchant sabe que foi fallback, pode contestar se quiser
- **Contras:** Contestação pós-fato é inútil (transação já foi)

### D: Fallback com limite de diferença

- **Prós:** Só faz fallback se taxa do secundário estiver dentro de margem aceitável
- **Contras:** Precisa saber taxa em tempo real (nem sempre disponível)

## Análise

Dados de 3 meses:

- 2.3% das transações falharam no adquirente primário
- Dessas, 89% passariam em outro adquirente
- Diferença média de taxa: 0.15%
- Ticket médio: R$ 180

Conta:

- Transação perdida = R$ 180 de GMV perdido
- Fallback com taxa maior = R$ 0,27 a mais de custo (0.15% de R$ 180)

Merchant prefere pagar R$ 0,27 a perder R$ 180.

## Decisão

### Opção C: Fallback automático com notificação

- Fallback habilitado por padrão
- Merchant pode desabilitar se quiser
- Webhook de `transaction.fallback` notifica quando acontece
- Relatório mensal mostra quantas transações foram salvas por fallback

Limite opcional: merchant pode configurar "só fallback se taxa < X%".

## Riscos

- Merchant reclama de taxa maior - mitigação: opt-out disponível, transparência total
- Adquirente secundário também fora - mitigação: permite até 2 tentativas de fallback
- Fallback para adquirente com taxa muito maior - mitigação: configuração de limite por merchant
