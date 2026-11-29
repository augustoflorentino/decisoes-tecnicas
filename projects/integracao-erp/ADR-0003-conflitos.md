# ADR-0003: Resolução de conflitos com last-write-wins qualificado

- **Status:** Aceita
- **Tags:** conflito, sync, consistência

## Contexto

Mesmo registro editado nos dois sistemas entre syncs.

Exemplo:

- 10:00 - Produto no ERP: preço = 100
- 10:00 - Produto no nosso: preço = 100
- 10:05 - Usuário no ERP altera para 110
- 10:07 - Usuário no nosso altera para 95
- 10:10 - Sync roda. Qual preço vale?

## Decisão

Last-write-wins qualificado por campo, com log de conflito.

```sql
sync_conflicts (
  id UUID,
  entity_type TEXT,
  entity_id UUID,
  field TEXT,
  our_value JSONB,
  erp_value JSONB,
  our_updated_at TIMESTAMPTZ,
  erp_updated_at TIMESTAMPTZ,
  resolution TEXT,  -- 'ours', 'erp', 'manual'
  resolved_at TIMESTAMPTZ
)
```

Regras por tipo de campo:

- Preço: ERP é fonte de verdade (last-write do ERP ganha)
- Estoque: ERP é fonte de verdade
- Descrição marketing: nosso sistema é fonte de verdade
- Status ativo: mais restritivo ganha (se qualquer um desativou, desativa)

Conflito detectado: registra, aplica regra, notifica se necessário.

## Justificativa

### Last-write-wins simples (timestamp)

- Fácil de implementar
- Mas campo errado pode ganhar
- Clock skew entre sistemas

### Manual sempre (bloqueia até resolver)

- Consistência garantida
- Mas operador vira gargalo
- UX ruim

### Fonte de verdade por campo

- Regra de negócio define quem manda
- Automático na maioria dos casos
- Manual só quando ambíguo

## Consequências

- Conflitos de preço: ERP sempre ganha (fiscalidade)
- Conflitos de descrição: nosso sistema ganha (marketing)
- Log de conflitos para auditoria
- Dashboard mostra conflitos do dia
