# Rotas

→ [[Auth e Sanctum]] | [[Permissões (Spatie)]] | [[Tabelas]]

## Públicas

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/api/login` | Autenticação, retorna token |
| POST | `/api/logout` | Revoga token (auth) |

## Machines

| Método | Endpoint | Role mínimo |
|--------|----------|-------------|
| GET | `/api/machines` | operador |
| GET | `/api/machines/{id}` | operador |
| POST | `/api/machines` | gerente |
| PUT | `/api/machines/{id}` | gerente |
| DELETE | `/api/machines/{id}` | admin |

## Service Orders

| Método | Endpoint | Role mínimo |
|--------|----------|-------------|
| GET | `/api/service-orders` | tecnico |
| GET | `/api/service-orders/{id}` | tecnico |
| POST | `/api/service-orders` | gerente |
| PUT | `/api/service-orders/{id}` | tecnico |
| DELETE | `/api/service-orders/{id}` | admin |

## Maintenance Logs

| Método | Endpoint | Role mínimo |
|--------|----------|-------------|
| GET | `/api/service-orders/{id}/logs` | tecnico |
| POST | `/api/service-orders/{id}/logs` | tecnico |

## Status Alerts

| Método | Endpoint | Role mínimo |
|--------|----------|-------------|
| GET | `/api/alerts` | operador |
| POST | `/api/alerts` | gerente |
| PATCH | `/api/alerts/{id}/resolve` | gerente |

## Users (admin only)

| Método | Endpoint |
|--------|----------|
| GET | `/api/users` |
| POST | `/api/users` |
| PUT | `/api/users/{id}` |
| DELETE | `/api/users/{id}` |
