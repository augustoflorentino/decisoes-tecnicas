# TRD-0001: Integração direta vs iPaaS

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão de arquitetura inicial)

## Contexto

Precisamos integrar com 3 ERPs: SAP, TOTVS, Sankhya. Cada um tem API diferente (REST, SOAP, arquivo).

## Opções

### A: Integração direta (código para cada ERP)

- **Prós:** Controle total, sem custo de licença, customização livre
- **Contras:** Manutenção de N conectores, expertise em cada ERP

### B: iPaaS (MuleSoft, Dell Boomi, etc)

- **Prós:** Conectores prontos, interface visual, menos código
- **Contras:** Custo alto ($$$/mês), vendor lock-in, limitações do low-code

### C: Plataforma open-source (Apache Camel, n8n)

- **Prós:** Sem custo de licença, padronizado, comunidade
- **Contras:** Curva de aprendizado, menos conectores prontos que comercial

### D: Híbrido (core próprio + conectores padronizados)

- **Prós:** Controle do core, conectores seguem padrão, extensível
- **Contras:** Esforço inicial de definir padrão

## Análise

iPaaS comercial:

- MuleSoft: ~$50k/ano mínimo
- Boomi: ~$30k/ano
- Conectores SAP prontos, mas customização limitada

Custo de desenvolver internamente:

- ~3 meses para base + primeiro conector
- ~1 mês por conector adicional

Em 2 anos, custo interno é menor que iPaaS. Além disso:

- Lógica de negócio específica não cabe em low-code
- Debugging de iPaaS é caixa preta
- Dependência de vendor para evoluções

## Decisão

**Plataforma própria** com arquitetura de conectores padronizada.

Arquitetura:

```text
Core Engine
  -> Connector Interface (padrão)
    -> SAP Connector
    -> TOTVS Connector
    -> Sankhya Connector
```

Cada conector implementa interface padrão. Core cuida de fila, retry, transformação, log.

Novo ERP = novo conector seguindo interface.

## Riscos

- Reinventar roda - mitigação: escopo focado no que iPaaS não resolve bem
- Manter conectores atualizado quando ERP muda API - mitigação: testes de contrato, alerta de breaking change
