# Rotas

→ [[Auth e Sanctum]] | [[Permissões (Spatie)]] | [[Tabelas]]

## Públicas

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/api/register` | Registro de novo usuário |
| POST | `/api/login` | Autenticação — retorna token Sanctum |

## Autenticado (qualquer role)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/api/logout` | Revoga o token atual |
| GET | `/api/me` | Retorna dados do usuário logado |

## Machines — `admin` e `gerente`

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/machines` | Lista todas as máquinas |
| GET | `/api/machines/{id}` | Detalhes de uma máquina |
| POST | `/api/machines` | Cadastra nova máquina |
| PUT | `/api/machines/{id}` | Atualiza máquina |
| DELETE | `/api/machines/{id}` | Remove máquina |

## Service Orders — `admin`, `gerente` e `tecnico`

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/service-orders` | Lista ordens de serviço |
| GET | `/api/service-orders/{id}` | Detalhes de uma ordem |
| POST | `/api/service-orders` | Abre nova ordem |
| PUT | `/api/service-orders/{id}` | Atualiza ordem |
| DELETE | `/api/service-orders/{id}` | Remove ordem |

## Maintenance Logs — `admin`, `gerente` e `tecnico`

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/maintenance-logs` | Lista todos os logs |
| GET | `/api/maintenance-logs/{id}` | Detalhes de um log |
| POST | `/api/maintenance-logs` | Registra log de manutenção |
| PUT | `/api/maintenance-logs/{id}` | Atualiza log |
| DELETE | `/api/maintenance-logs/{id}` | Remove log |

## Machine Readings — `admin`, `gerente` e `tecnico`

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/machine-readings` | Lista leituras de sensores |
| GET | `/api/machine-readings/{id}` | Detalhe de uma leitura |
| POST | `/api/machine-readings` | Registra nova leitura |
| PUT | `/api/machine-readings/{id}` | Atualiza leitura |
| DELETE | `/api/machine-readings/{id}` | Remove leitura |

## Status Alerts — `admin` e `gerente`

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/status-alerts` | Lista alertas de status |
| GET | `/api/status-alerts/{id}` | Detalhe de um alerta |
| POST | `/api/status-alerts` | Cria alerta manual |
| PUT | `/api/status-alerts/{id}` | Atualiza alerta |
| DELETE | `/api/status-alerts/{id}` | Remove alerta |

## Users — `admin` apenas

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/users` | Lista usuários |
| GET | `/api/users/{id}` | Detalhe de usuário |
| POST | `/api/users` | Cria usuário |
| PUT | `/api/users/{id}` | Atualiza usuário |
| DELETE | `/api/users/{id}` | Remove usuário |

---

> **Nota:** As permissões são controladas via middleware `role:` do Spatie, não por lógica
> dentro dos controllers. Ver [[Permissões (Spatie)]].
>
> A rota `PATCH /api/alerts/{id}/resolve` do planejamento anterior **não foi implementada** —
> resolução acontece via `PUT /api/status-alerts/{id}` com `is_read: true`.
