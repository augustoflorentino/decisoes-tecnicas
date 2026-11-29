# TRD-0002: Sync real-time vs batch periódico

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na configuração de sync)

## Contexto

Com que frequência sincronizar dados entre sistemas?

Entidades:

- Produtos: mudam pouco (~10 alterações/dia)
- Estoque: muda muito (a cada venda)
- Pedidos: criados constantemente
- Financeiro: precisa bater no fechamento

## Opções

### A: Real-time (webhook/evento)

- **Prós:** Dados sempre atualizados, latência mínima
- **Contras:** Carga constante, ERP pode não suportar webhook, complexidade

### B: Batch periódico (a cada X minutos)

- **Prós:** Previsível, menos carga, funciona com qualquer ERP
- **Contras:** Dados defasados entre syncs, pode perder alteração se falhar

### C: Híbrido (real-time para crítico, batch para resto)

- **Prós:** Otimiza por caso de uso
- **Contras:** Dois mecanismos para manter

### D: Change Data Capture (CDC)

- **Prós:** Captura tudo, sem polling, baixa latência
- **Contras:** Precisa de acesso ao banco do ERP, invasivo, nem todo ERP permite

## Análise

Requisitos reais:

- Estoque: desatualização de 5min causa overselling
- Produto: desatualização de 1 hora é aceitável
- Pedido: deve ir para o ERP em < 1 minuto
- Financeiro: batch diário é suficiente (fechamento)

ERPs:

- SAP: suporta webhook (IDocs)
- TOTVS: API REST com polling
- Sankhya: arquivo batch

Não dá para ter estratégia única.

## Decisão

### Configuração por entidade e por ERP

```json
{
  "sap": {
    "products": {"mode": "batch", "interval": "1h"},
    "inventory": {"mode": "realtime", "webhook": true},
    "orders": {"mode": "realtime", "webhook": true},
    "financial": {"mode": "batch", "interval": "1d"}
  },
  "totvs": {
    "products": {"mode": "batch", "interval": "1h"},
    "inventory": {"mode": "batch", "interval": "5m"},
    "orders": {"mode": "batch", "interval": "1m"},
    "financial": {"mode": "batch", "interval": "1d"}
  }
}
```

Real-time quando ERP suporta e entidade é crítica. Batch para o resto.

## Riscos

- Configuração errada causa dessincronização - mitigação: defaults sensíveis, validação de config
- Polling frequente sobrecarrega ERP - mitigação: respeitar rate limits, delta sync
