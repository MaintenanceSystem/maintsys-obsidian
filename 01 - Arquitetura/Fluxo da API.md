# Fluxo da API

→ [[Stack]] | [[Auth e Sanctum]] | [[Rotas]]

## Autenticação

```mermaid
flowchart LR
    A["POST /api/login"] -->|"retorna"| B["{token}"]
    B --> C["salvo no client"]
    C -->|"Authorization: Bearer token"| D["GET /api/..."]
```

## Ciclo de uma requisição

```mermaid
flowchart TD
    A["Client"] -->|"1. Bearer token no header"| B["Sanctum Middleware\n(autenticação)"]
    B -->|"2. resolve usuário"| C["Gate / Spatie\n(autorização por role/permission)"]
    C -->|"3. verifica ability"| D["Controller → Resource → JSON"]
```

## Formato de resposta padrão

```json
{
  "data": { ... },
  "message": "OK",
  "status": 200
}
```

Erros:
```json
{ "message": "Unauthenticated.", "status": 401 }
{ "message": "This action is unauthorized.", "status": 403 }
{ "errors": { "field": ["msg"] }, "status": 422 }
```

## Headers obrigatórios

| Header | Valor |
|--------|-------|
| `Accept` | `application/json` |
| `Authorization` | `Bearer <token>` |
| `Content-Type` | `application/json` (mutations) |
