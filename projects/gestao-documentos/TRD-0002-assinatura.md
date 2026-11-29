# TRD-0002: Assinatura digital ICP-Brasil vs assinatura simples

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na feature de assinatura)

## Contexto

Sistema precisa permitir assinatura de documentos. Clientes variam:

- Empresa que precisa de validade jurídica plena (ICP-Brasil)
- Startup que quer só rastreabilidade (quem assinou quando)

## Opções

### A: Apenas assinatura simples (click to sign)

- **Prós:** UX simples, sem certificado, gratuito
- **Contras:** Sem validade jurídica garantida, fácil de contestar

### B: Apenas ICP-Brasil

- **Prós:** Validade jurídica plena, aceito em qualquer órgão
- **Contras:** Usuário precisa de certificado (e-CPF), UX complexa, custo

### C: Ambos (usuário escolhe)

- **Prós:** Atende todos os casos
- **Contras:** Complexidade de implementação, dois fluxos

## Análise

Legislação brasileira (MP 2.200-2):

- ICP-Brasil tem presunção de validade (inversão de ônus da prova)
- Assinatura simples é válida se partes concordarem
- Contratos até certo valor não exigem ICP

Casos de uso:

- Contrato de trabalho: ICP-Brasil preferível
- Aceite de termos de uso: simples é suficiente
- Laudo médico: ICP-Brasil exigido por lei

## Decisão

**Ambos os tipos de assinatura**, selecionável por tipo de documento.

Assinatura simples:

- Captura: IP, timestamp, hash do documento, aceite explícito
- Armazena evidência em log imutável
- Envelope de assinatura anexado ao PDF

Assinatura ICP-Brasil:

- Integração com certificado A1 (arquivo) ou A3 (token/cartão)
- Assinatura no padrão PAdES (PDF)
- Validação via cadeia ICP-Brasil

Configuração por template de documento define qual tipo exigir.

## Riscos

- UX de ICP-Brasil afastar usuários - mitigação: guia passo a passo, suporte a A1 (mais simples)
- Certificado expirado no momento de assinar - mitigação: validar antes de iniciar fluxo
