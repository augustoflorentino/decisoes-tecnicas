# TRD-0001: OCR local vs serviço externo

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada no processamento)

## Contexto

Documentos escaneados precisam de OCR pra virar texto pesquisável. Volume: ~1000 páginas/dia.

## Opções

### A: Tesseract (local, open source)

- **Pros:** Gratuito, sem limite, dados ficam internos
- **Contras:** Qualidade inferior em documentos complexos, precisa de GPU pra performance

### B: Google Vision API

- **Pros:** Qualidade excelente, handwriting, tabelas
- **Contras:** Custo por página ($1.50/1000 páginas), dados vão pra Google

### C: AWS Textract

- **Pros:** Qualidade boa, integração AWS, extrai estrutura (tabelas, forms)
- **Contras:** Custo maior que Vision, vendor lock-in

### D: Azure Form Recognizer

- **Pros:** Bom pra formulários estruturados
- **Contras:** Custo, menos flexível pra documentos livres

## Análise

Tipos de documento:
- 70%: notas fiscais, contratos (texto impresso limpo)
- 20%: documentos escaneados (qualidade variável)
- 10%: formulários preenchidos a mão

Tesseract resolve 70% bem. Os 30% restantes precisam de qualidade melhor.

Custo Google Vision: 1000 páginas/dia = 30k/mês = $45/mês.
Custo Tesseract: infra de GPU = ~$100/mês.

Híbrido possível: Tesseract primeiro, se confiança baixa manda pra Vision.

## Decisão

**Tesseract local como padrão**, Google Vision como fallback.

Fluxo:
1. OCR com Tesseract
2. Se confiança média < 70%, envia pra Google Vision
3. Resultado com maior confiança é usado

Documentos sensíveis: flag pra nunca mandar pra externo (usa só Tesseract).

## Riscos

- Qualidade insuficiente em casos edge - mitigação: fallback pra Vision, review manual
- Custo de GPU - mitigação: batch processing fora de horário de pico
