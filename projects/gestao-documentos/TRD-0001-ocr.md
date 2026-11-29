# TRD-0001: OCR local vs serviço externo

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada no processamento)

## Contexto

Documentos escaneados precisam de OCR para virar texto pesquisável. Volume: ~1000 páginas/dia.

## Opções

### A: Tesseract (local, open source)

- **Prós:** Gratuito, sem limite, dados ficam internos
- **Contras:** Qualidade inferior em documentos complexos, precisa de GPU para performance

### B: Google Vision API

- **Prós:** Qualidade excelente, handwriting, tabelas
- **Contras:** Custo por página ($1.50/1000 páginas), dados vão para Google

### C: AWS Textract

- **Prós:** Qualidade boa, integração AWS, extrai estrutura (tabelas, forms)
- **Contras:** Custo maior que Vision, vendor lock-in

### D: Azure Form Recognizer

- **Prós:** Bom para formulários estruturados
- **Contras:** Custo, menos flexível para documentos livres

## Análise

Tipos de documento:

- 70%: notas fiscais, contratos (texto impresso limpo)
- 20%: documentos escaneados (qualidade variável)
- 10%: formulários preenchidos a mão

Tesseract resolve 70% bem. Os 30% restantes precisam de qualidade melhor.

Custo Google Vision: 1000 páginas/dia = 30k/mês = $45/mês.
Custo Tesseract: infra de GPU = ~$100/mês.

Híbrido possível: Tesseract primeiro, se confiança baixa manda para Vision.

## Decisão

**Tesseract local como padrão**, Google Vision como fallback.

Fluxo:

1. OCR com Tesseract
2. Se confiança média < 70%, envia para Google Vision
3. Resultado com maior confiança é usado

Documentos sensíveis: flag para nunca mandar para externo (usa só Tesseract).

## Riscos

- Qualidade insuficiente em casos edge - mitigação: fallback para Vision, review manual
- Custo de GPU - mitigação: batch processing fora de horário de pico
