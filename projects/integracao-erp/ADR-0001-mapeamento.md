# ADR-0001: Mapeamento de campos com transformação bidirecional

- **Status:** Aceita
- **Tags:** integração, mapeamento, transformação

## Contexto

Nosso sistema e ERP usam estruturas diferentes para o mesmo conceito.

Exemplo - produto:

```text
Nosso sistema:          ERP (SAP):
{                       {
  "sku": "ABC-123",       "MATNR": "000000000ABC123",
  "name": "Camiseta",     "MAKTX": "CAMISETA TAM M",
  "price": 99.90,         "NETPR": 9990,
  "active": true          "LVORM": ""
}                       }
```

Problemas:

- Nomes de campos diferentes
- Formatos diferentes (preço em centavos vs reais)
- Semântica diferente (active vs deletion flag invertido)

## Decisão

Mapeamento declarativo com transformadores bidirecionais.

```typescript
const productMapping = {
  fields: [
    {
      source: 'sku',
      target: 'MATNR',
      transform: {
        toErp: (v) => v.replace('-', '').padStart(18, '0'),
        fromErp: (v) => v.replace(/^0+/, '').replace(/(.{3})/, '$1-')
      }
    },
    {
      source: 'price',
      target: 'NETPR',
      transform: {
        toErp: (v) => Math.round(v * 100),
        fromErp: (v) => v / 100
      }
    },
    {
      source: 'active',
      target: 'LVORM',
      transform: {
        toErp: (v) => v ? '' : 'X',
        fromErp: (v) => v !== 'X'
      }
    }
  ]
}
```

Engine aplica mapeamento nas duas direções.

## Justificativa

### Código de transformação manual por entidade

- Flexível
- Mas duplicação, difícil manter
- Mudança de mapeamento requer deploy

### Mapeamento em banco (configuração)

- Sem deploy para mudanças
- Mas transformações complexas não cabem em config
- Debugging difícil

### Mapeamento declarativo em código

- Transformações tipadas, testáveis
- Mapeamento é documentação
- Reutiliza transformadores comuns

## Consequências

- Novo ERP: cria mapeamento, reutiliza engine
- Mudança de formato: altera transformador, testa
- Debug: log mostra valor antes/depois da transformação
- Validação: schema do ERP valida output
