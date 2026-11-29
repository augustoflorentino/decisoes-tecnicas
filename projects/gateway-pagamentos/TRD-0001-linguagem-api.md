# TRD-0001: Go vs Node para API de pagamentos

- **Status:** Concluída
- **ADR resultante:** Nenhum (decisão incorporada na stack inicial)

## Contexto

API de pagamentos precisa de:

- Latência baixa (cada ms conta na experiência de checkout)
- Alta concorrência (picos de Black Friday)
- Confiabilidade extrema (dinheiro envolvido)
- Integração com múltiplos adquirentes (HTTP clients)

## Opções

### A: Node.js (NestJS)

- **Prós:** Ecossistema rico, async nativo, mesmo stack do backoffice, contratação fácil
- **Contras:** Single-threaded (CPU-bound trava), GC pode causar picos de latência, tipagem runtime

### B: Go

- **Prós:** Compilado, goroutines para concorrência, latência previsível, binário estático
- **Contras:** Ecossistema menor, menos bibliotecas prontas, contratação mais difícil

### C: Java (Spring)

- **Prós:** Ecossistema enterprise, bibliotecas de pagamento maduras, JVM otimizada
- **Contras:** Memória alta, cold start lento, verboso

### D: Rust

- **Prós:** Performance máxima, memory safety, zero-cost abstractions
- **Contras:** Curva de aprendizado íngreme, tempo de desenvolvimento maior

## Análise

Benchmark com carga simulada (10k req/s):

| Métrica | Node | Go | Java | Rust |
| --------- | ------ | ----- | ------ | ------ |
| p50 | 12ms | 3ms | 8ms | 2ms |
| p99 | 85ms | 15ms | 45ms | 12ms |
| Memória | 512MB | 64MB | 1.2GB | 32MB |
| Cold start | 2s | 50ms | 8s | 30ms |

Node tem picos de p99 por causa do GC. Inaceitável para pagamentos.

Rust tem melhor performance mas tempo de desenvolvimento estimado 2x maior.

Go equilibra performance e produtividade.

## Decisão

**Go para API de pagamentos**, NestJS para backoffice.

Backoffice é interno, latência menos crítica, pode usar mesma stack de outros projetos.

API de pagamentos é crítica, justifica linguagem otimizada.

## Riscos

- Duas stacks para manter - mitigação: backoffice é CRUD simples, Go só na API crítica
- Pool de devs Go menor - mitigação: API bem definida, pouca mudança após estabilizar
