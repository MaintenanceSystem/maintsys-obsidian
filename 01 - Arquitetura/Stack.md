# Stack

→ [[00 - Visão Geral]] | [[Fluxo da API]]

## Backend

| Item | Detalhe |
|------|---------|
| Framework | Laravel 11 |
| API | REST, JSON |
| Auth | Sanctum (token-based) |
| RBAC | Spatie Laravel Permission |
| Banco | MySQL 8 |
| PHP | 8.3+ |

## Frontend Web

| Item | Detalhe |
|------|---------|
| Framework | Svelte (SPA) |
| HTTP client | fetch / axios |
| Auth state | token no `localStorage` |

## Mobile

| Item | Detalhe |
|------|---------|
| Framework | Flutter |
| HTTP client | `http` ou `dio` |
| Auth state | token em `flutter_secure_storage` |

## IoT (fase futura)

- ESP32 publica via MQTT → broker → [[MQTT e ESP32]]

## Comunicação

```mermaid
flowchart TD
    A["Svelte / Flutter"] -->|"HTTP + Bearer token"| B["Laravel API (Sanctum)"]
    B -->|"Eloquent"| C["MySQL"]
```
