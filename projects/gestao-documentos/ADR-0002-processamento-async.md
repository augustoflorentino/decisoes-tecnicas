# ADR-0002: Processamento assíncrono com status tracking

- **Status:** Aceita
- **Tags:** processamento, async, filas

## Contexto

Upload de documento dispara processamentos:

- Extração de texto (OCR)
- Geração de thumbnail
- Validação de assinatura (se PDF assinado)
- Indexação para busca

Alguns demoram segundos, outros minutos. Usuário não pode esperar.

## Decisão

Upload retorna imediatamente. Processamento via fila com status tracking.

```sql
document_jobs (
  id UUID,
  document_id UUID,
  job_type TEXT,  -- 'ocr', 'thumbnail', 'index'
  status TEXT,    -- 'pending', 'processing', 'completed', 'failed'
  result JSONB,
  error TEXT,
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ
)
```

Fluxo:

1. Upload completo -> cria documento com status=uploaded
2. Enfileira jobs de processamento
3. Workers processam async
4. Frontend consulta status via polling ou WebSocket
5. Documento fica status=ready quando todos jobs terminam

UI mostra progresso:

```text
[✓] Upload
[✓] Gerando preview
[◌] Extraindo texto
[ ] Indexando
```

## Justificativa

### Processamento síncrono

- Simples
- Mas timeout em arquivos grandes
- Experiência ruim (usuário espera minutos)

### Fire-and-forget (sem tracking)

- Rápido para usuário
- Mas sem visibilidade do progresso
- Erro silencioso

### Async com status tracking

- Usuário recebe feedback imediato
- Progresso visível
- Retry de jobs falhos
- Dashboard de jobs para ops

## Consequências

- Upload de 50MB retorna em 2 segundos
- OCR de documento longo roda em background
- Retry automático de jobs falhos (3x)
- Dashboard mostra fila de processamento
