# MaintSys — Sistema de Manutenção Industrial

Projeto acadêmico para gestão de ordens de serviço, manutenção preventiva/corretiva e monitoramento de máquinas industriais.

## Componentes

| Camada | Tecnologia |
|--------|-----------|
| Backend | Laravel 11 (API REST) |
| Web | SvelteKit |
| Mobile | Flutter |
| Auth | Laravel Sanctum |
| RBAC | Spatie Laravel Permission |
| Banco | MySQL 8 |
| IoT (futuro) | ESP32 via MQTT |

## Módulos principais

- Cadastro de máquinas com número de série, modelo e localização
- Ordens de serviço preventivas e corretivas com atribuição de técnico
- Logs de manutenção com tipo de defeito
- Leituras de sensores por chave (`sensor_key`) com unidade
- Alertas de transição de status de máquina
- Relatórios e dashboards
- Gestão de usuários por papel (admin, gerente, tecnico, operador)

## Protótipo

Figma key: `CwA5oerq1iySYBkDdsWGLk`

## Links rápidos

- [[Stack]] — tecnologias e versões
- [[Fluxo da API]] — comunicação cliente ↔ backend
- [[Tabelas]] — esquema do banco de dados
- [[ERD]] — diagrama de entidade-relacionamento
- [[Rotas]] — endpoints da API
- [[Permissões (Spatie)]] — roles e abilities
- [[07 - Manutenções nos Tornos/Índice|Manutenções nos Tornos]] — guia de manutenção específico para tornos
- [[06 - Pendências]] — tarefas em aberto
