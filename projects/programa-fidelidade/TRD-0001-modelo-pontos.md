# TRD-0001: Pontos como moeda vs pontos como score

- **Status:** Concluída
- **ADR resultante:** [ADR-0001 - Ledger de pontos com double-entry](ADR-0001-ledger.md)

## Contexto

O que são "pontos" no sistema?

Duas visões:

1. Moeda virtual (acumula, gasta, tem saldo)
2. Score/XP (só sobe, determina nível)

## Opções

### A: Pontos como score (só acumula)

```text
Cliente ganha 100 pontos
Saldo: 100
Cliente "resgata" prêmio de 50 pontos
Saldo: 100 (não muda, só desbloqueia prêmio)
```

- **Prós:** Simples, gamificação pura, cliente nunca "perde"
- **Contras:** Não funciona como moeda, resgate ilimitado uma vez destravado

### B: Pontos como moeda (acumula e gasta)

```text
Cliente ganha 100 pontos
Saldo: 100
Cliente resgata prêmio de 50 pontos
Saldo: 50
```

- **Prós:** Modelo econômico real, incentiva acúmulo, resgate tem custo
- **Contras:** Cliente "perde" pontos ao resgatar, precisa de contabilidade

### C: Dois tipos (XP + coins)

```text
Compra gera:
- 100 XP (determina nível, não gasta)
- 100 coins (resgatável)
```

- **Prós:** Nível permanente, moeda para resgates
- **Contras:** Complexidade, usuário confuso

## Análise

Objetivo do programa:

- Incentivar compras recorrentes
- Premiar fidelidade
- Custo controlado de prêmios

Pontos como score:

- Usuário resgata tudo de uma vez, some
- Sem incentivo para continuar depois de atingir nível

Pontos como moeda:

- Precisa continuar comprando para manter saldo
- Cada resgate incentiva novo acúmulo
- Custo de prêmios é previsível (X pontos = Y reais)

## Decisão

**Pontos como moeda** com conversão definida.

- 1 ponto = R$ 0,01 (valor contábil)
- Compra de R$ 100 = 100 pontos
- Resgate de prêmio de R$ 50 = 5000 pontos
- Nível baseado em pontos acumulados (não saldo atual)

Nível considera total histórico, saldo considera disponível. Cliente pode subir de nível mas ter saldo zero (resgatou tudo).

## Riscos

- Cliente frustrado ao "perder" pontos - mitigação: comunicação clara, valor tangível dos prêmios
- Contabilidade complexa - mitigação: ledger double-entry, auditoria automática
