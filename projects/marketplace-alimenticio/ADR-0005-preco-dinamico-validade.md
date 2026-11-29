# ADR-0005: Cálculo de preço dinâmico baseado em validade

- **Status:** Aceita
- **Tags:** negócio, pricing, algoritmo

## Contexto

Produto perto de vencer precisa de desconto agressivo para sair. Vendedor não quer ficar ajustando preço manualmente todo dia.

Abordagem simples (tipo "30% off se falta < 7 dias") trata produtos com 7 dias e com 1 dia igual. Não faz sentido.

## Decisão

Curva de desconto exponencial configurável por categoria.

```text
desconto = base + (max - base) * (1 - dias_restantes/dias_limite)^fator

Exemplo (categoria lacteos):
- dias_limite: 14
- base: 10%
- max: 70%
- fator: 2 (curva mais agressiva no final)

Resultado:
- 14 dias: 10%
- 7 dias: 25%
- 3 dias: 48%
- 1 dia: 65%
- 0 dias (vence hoje): 70%
```

Vendedor pode sobrescrever com preço fixo se quiser. Preço dinâmico é sugestão, não obrigatório.

## Justificativa

### Desconto linear

- Fácil de entender
- Mas incentivo para comprar cedo é fraco
- Produto encalha até o final

### Faixas fixas (< 7 dias = 30%, < 3 dias = 50%)

- Saltos bruscos de preço
- Usuário espera cair para próxima faixa
- Gaming do sistema

### Curva exponencial

- Desconto cresce gradualmente
- Urgência aumenta conforme aproxima
- Sem saltos, sem gaming
- Configurável por categoria (perecíveis vs não-perecíveis)

Trade-off: mais difícil de explicar para o vendedor. Dashboard mostra gráfico da curva para ajudar.

## Consequências

- Vendedor configura uma vez e esquece
- Menos produtos vencem sem vender
- Suporte recebe menos ticket de "meu preço tá errado"
- Job noturno recalcula preços (~3min para 15k produtos)
