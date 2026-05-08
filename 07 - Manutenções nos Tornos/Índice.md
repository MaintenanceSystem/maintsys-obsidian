# Manutenções nos Tornos — Índice

→ [[00 - Visão Geral]] | [[Tabelas]] | [[Rotas]]

Esta pasta documenta as manutenções realizadas e planejadas nos **tornos industriais** cadastrados no sistema MaintSys. O objetivo é servir de referência tanto para a equipe técnica quanto para quem está conhecendo o projeto pela primeira vez.

## O que é um torno no contexto do sistema?

Um torno é cadastrado como uma `Machine` com as seguintes características típicas:

| Campo | Exemplo |
|-------|---------|
| `serial_number` | `TRN-CNC-001` |
| `name` | `Torno CNC Linha A` |
| `model` | `Romi Centur 30D` |
| `location` | `Galpão A — Setor Usinagem` |
| `status` | `active` / `maintenance` / `inactive` |

## Conteúdo desta pasta

- [[Tipos de Manutenção]] — preventiva vs corretiva, critérios de decisão
- [[Fluxo de uma Ordem de Serviço]] — passo a passo desde a abertura até o log final
- [[Sensores e Leituras]] — quais `sensor_key` são usados nos tornos e seus limites
- [[Tipos de Defeito]] — valores comuns para `defect_type` nos logs de manutenção

## Como consultar manutenções de um torno

```
GET /api/machines/{id}          → dados do torno
GET /api/service-orders         → filtre por machine_id
GET /api/maintenance-logs       → filtre por machine_id
GET /api/machine-readings       → filtre por machine_id
GET /api/status-alerts          → histórico de transições de status
```

> Requer `Bearer token` com role `tecnico` ou superior em todas as rotas acima.
