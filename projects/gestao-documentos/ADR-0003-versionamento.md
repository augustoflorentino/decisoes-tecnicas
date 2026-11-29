# ADR-0003: Versionamento de documentos com imutabilidade

- **Status:** Aceita
- **Tags:** versionamento, imutabilidade, auditoria

## Contexto

Contrato precisa de revisão. Usuário faz upload de versão atualizada. Sistema precisa:

- Manter versão anterior acessível
- Saber quem alterou quando
- Garantir que versão antiga não foi modificada

Requisito legal: documento assinado não pode ser alterado.

## Decisão

Documentos são imutáveis. Nova versão cria novo registro linkado ao anterior.

```sql
documents (
  id UUID,
  parent_id UUID,     -- versão anterior (null se primeira)
  version INT,        -- 1, 2, 3...
  storage_key TEXT,
  checksum TEXT,
  is_latest BOOLEAN,
  ...
)
```

Regras:

- Upload de nova versão: cria novo documento com parent_id = documento atual, is_latest = true no novo, false no antigo
- Documento assinado: flag locked = true, nova versão bloqueada
- Acesso a versão específica: por document_id
- Acesso a "última versão": WHERE parent chain, is_latest = true

Checksum calculado no upload. Verificado em cada download.

## Justificativa

### Overwrite (substitui arquivo)

- Simples
- Mas perde histórico
- Não cumpre requisito legal

### Versionamento no storage (S3 versioning)

- Storage cuida
- Mas metadata no banco desconectado
- Difícil saber quem fez qual versão

### Registro por versão (imutável)

- Histórico completo no banco
- Auditoria trivial
- Integridade verificável (checksum)

## Consequências

- Timeline de versões visível na UI
- Qualquer versão pode ser baixada
- Impossível alterar documento já assinado
- Comparação entre versões possível (diff de texto extraído)
- Storage cresce com versões (aceitável, documentos são permanentes)
