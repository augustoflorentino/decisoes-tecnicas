# ADR-0001: Separação de bancos por criticidade de dados

- **Status:** Aceita
- **Tags:** banco, infraestrutura, backup
- **Trade-off:** [TRD-0001 - Microsserviços com banco compartilhado](TRD-0001-banco-compartilhado.md)

## Contexto

Sistema vai armazenar dois tipos de dados com características bem diferentes:

1. **Dados core:** usuários, configurações, campanhas, instâncias WhatsApp - críticos, não recuperáveis
2. **Dados de mensagens:** histórico de conversas, logs - volume alto, mas recuperáveis via sync com Evolution API

Tratar os dois igual significa backup caro e desnecessário para dados que podem ser resincronizados.

## Decisão

Dois bancos PostgreSQL separados fisicamente.

### Banco principal

- Usuários, permissões, configurações, campanhas, contatos
- Backup diário completo + WAL archiving
- RTO: 1 hora

### Banco de mensagens

- Histórico de conversas, contexto de chatbot, logs
- Sem backup (dados recuperáveis via Evolution API)
- Se perder, resync automático

## Justificativa

### Banco único com backup seletivo

- Postgres não suporta backup parcial de forma simples
- Teria que fazer dump de tabelas específicas
- Complexidade de restore aumenta

### Banco único sem backup de mensagens via exclusão

- Risco de excluir tabela errada
- Schema fica confuso (algumas tabelas "especiais")
- Não resolve o problema de performance

### Dois bancos separados

- Política de backup clara por instância
- Queries de mensagens não competem com core
- Restore do principal não precisa trazer terabytes de mensagens

## Consequências

- Custo de infra levemente maior (duas instâncias)
- Prisma precisa de dois clients separados
- Joins entre bancos não são possíveis (design intencional)
- Connection string diferente por serviço
