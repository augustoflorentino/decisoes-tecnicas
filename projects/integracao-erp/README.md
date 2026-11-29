# Integração ERP

Plataforma de integração com ERPs (SAP, TOTVS, Sankhya). Sincronização de produtos, pedidos, estoque e financeiro.

## Stack

- NestJS
- PostgreSQL
- Redis (cache + filas)
- Bull (sync jobs)

## ADRs

- [ADR-0001 - Mapeamento de campos com transformação bidirecional](ADR-0001-mapeamento.md)
- [ADR-0002 - Fila de sincronização com retry e dead letter](ADR-0002-fila-sync.md)
- [ADR-0003 - Resolução de conflitos com last-write-wins qualificado](ADR-0003-conflitos.md)

## Trade-offs

- [TRD-0001 - Integração direta vs iPaaS](TRD-0001-arquitetura.md)
- [TRD-0002 - Sync real-time vs batch periódico](TRD-0002-frequencia-sync.md)
