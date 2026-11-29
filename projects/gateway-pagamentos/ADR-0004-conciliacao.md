# ADR-0004: Conciliação assíncrona com tolerância a divergência

- **Status:** Aceita
- **Tags:** pagamentos, conciliação, financeiro

## Contexto

Adquirentes enviam arquivo de liquidação diário (quais transações foram pagas, taxas cobradas). Precisamos bater com nossos registros.

Problemas reais:

- Arquivo chega com atraso (as vezes 3 dias)
- Formato diferente por adquirente
- Valores com centavos de diferença (arredondamento)
- Transações no arquivo que não temos (processadas por outro canal)
- Transações nossas que não estão no arquivo (ainda)

## Decisão

Conciliação assíncrona com janela de tolerância e estados intermediários.

Estados de conciliação:

```text
PENDING   -> aguardando arquivo do adquirente
MATCHED   -> bateu valor e status
DIVERGENT -> diferença dentro da tolerância, aceito
DISPUTED  -> diferença fora da tolerância, requer análise
MANUAL    -> resolvido manualmente
```

Regras de tolerância:

- Diferença de até R$ 0,05: aceita automaticamente (DIVERGENT)
- Diferença de até 0,1%: aceita automaticamente
- Acima: marca DISPUTED para análise

Janela de espera: 5 dias úteis. Se transação não aparecer no arquivo após 5 dias, alerta.

## Justificativa

### Conciliação síncrona (bate na hora)

- Arquivo chega em horário variável
- Processamento bloqueia outras operações
- Timeout se arquivo grande

### Match exato ou falha

- Qualquer centavo de diferença vira disputa
- Volume de disputas inviabiliza análise manual
- Maioria das diferenças é arredondamento

### Tolerância + janela temporal

- Aceita diferenças irrelevantes automaticamente
- Tempo para adquirente enviar arquivo
- Disputas reais são poucas e recebem atenção

Trade-off: aceitar divergência pequena sem investigar. Risco de perder dinheiro em escala. Monitoramento de divergências agregadas mitiga.

## Consequências

- 95% das transações conciliam automaticamente
- Analistas focam em disputas reais (< 1%)
- Dashboard de divergências por adquirente (identifica padrão)
- Relatório de "dinheiro perdido em arredondamento" para visibilidade
- SLA de 5 dias para identificar transação perdida
