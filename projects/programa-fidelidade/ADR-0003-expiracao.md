# ADR-0003: Expiração de pontos com janela de graça

- **Status:** Aceita
- **Tags:** expiração, pontos, ux

## Contexto

Pontos precisam expirar (contabilidade, incentivo a uso). Regra comum: pontos expiram 12 meses após acúmulo.

Problemas:

- Cliente com 10k pontos perde tudo de uma vez
- Suporte recebe reclamação "não sabia que ia expirar"
- Cliente some por 13 meses, volta, pontos já foram

## Decisão

Expiração por lote com janela de graça e notificações.

```sql
point_batches (
  id UUID,
  customer_id UUID,
  points BIGINT,
  earned_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ,
  grace_until TIMESTAMPTZ,  -- 30 dias após expires_at
  status TEXT  -- 'active', 'expiring', 'expired', 'used'
)
```

Regras:

- Pontos expiram 12 meses após acúmulo
- Janela de graça: 30 dias após expiração
- Durante graça: pontos não podem ser acumulados mas podem ser resgatados
- Após graça: expiração definitiva

Notificações:

- 30 dias antes: "X pontos vão expirar"
- 7 dias antes: "última chance"
- No dia: "pontos em período de graça"

Consumo usa FIFO (pontos mais antigos primeiro).

## Justificativa

### Expiração única (todos os pontos juntos)

- Simples
- Mas perda grande de uma vez
- UX ruim

### Sem expiração

- Cliente feliz
- Mas passivo contábil cresce indefinidamente
- Sem incentivo a uso

### Expiração por lote com graça

- Perdas pequenas e graduais
- Tempo para reagir
- Ainda incentiva uso

## Consequências

- Cliente recebe avisos antecipados
- Perda máxima = pontos de um mês (não todos)
- Período de graça reduz reclamações
- Relatório de pontos a expirar para marketing (campanha de resgate)
