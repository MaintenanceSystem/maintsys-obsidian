# MaintSys — Sistema de Manutenção Industrial

Projeto acadêmico para gestão de ordens de serviço, manutenção preventiva/corretiva e monitoramento de máquinas industriais.

## Componentes

| Camada | Tecnologia |
|--------|-----------|
| Backend | Laravel 11 (API REST) |
| Web | Svelte |
| Mobile | Flutter |
| Auth | Laravel Sanctum |
| RBAC | Spatie Laravel Permission |
| Banco | MySQL |
| IoT (futuro) | ESP32 via MQTT |

## Módulos principais

- Cadastro e localização de máquinas (`map_pos_x`, `map_pos_y`)
- Ordens de serviço preventivas e corretivas
- Histórico de manutenção e alertas
- Relatórios e dashboards
- Gestão de usuários por papel

## Protótipo

Figma key: `CwA5oerq1iySYBkDdsWGLk`

## Links rápidos

- [[Stack]] — tecnologias e versões
- [[Fluxo da API]] — comunicação cliente ↔ backend
- [[Tabelas]] — esquema do banco
- [[Rotas]] — endpoints da API
- [[Permissões (Spatie)]] — roles e abilities
- [[06 - Pendências]] — tarefas em aberto
