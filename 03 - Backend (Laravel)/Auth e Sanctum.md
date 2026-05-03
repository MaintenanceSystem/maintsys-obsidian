# Auth e Sanctum

→ [[Fluxo da API]] | [[Permissões (Spatie)]] | [[Rotas]]

## Configuração

- `laravel/sanctum` instalado via composer
- `HasApiTokens` no model `User`
- Middleware `auth:sanctum` em todas as rotas protegidas

## Login

```
POST /api/login
Body: { "email": "...", "password": "..." }

200: { "token": "<plaintext>", "user": { id, name, role } }
401: { "message": "Invalid credentials." }
```

## Logout

```
POST /api/logout  (requer Bearer token)
→ revoga o token atual via $request->user()->currentAccessToken()->delete()
```

## Proteção de rotas

```php
// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    // rotas protegidas
});
```

## Token storage no client

| Client | Onde guardar |
|--------|-------------|
| Svelte | `localStorage` (ou cookie httpOnly se SSR) |
| Flutter | `flutter_secure_storage` |

## Tokens por habilidade (opcional futuro)

Sanctum suporta `abilities` no token — útil para tokens de leitura apenas (ex: ESP32).
