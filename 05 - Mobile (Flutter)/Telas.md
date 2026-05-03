# Telas

→ [[Páginas]] | [[Rotas]] | [[Permissões (Spatie)]]

Figma key: `CwA5oerq1iySYBkDdsWGLk`

## Mapa de telas

| Tela | Rota Flutter | Roles | Figma Frame |
|------|-------------|-------|-------------|
| Login | `/login` | público | Login |
| Dashboard | `/` | todos | Dashboard |
| MachineDetails | `/machines/:id` | operador+ | MachineDetails |
| Requests | `/orders` | tecnico+ | Requests |
| Schedule | `/schedule` | gerente+ | Schedule |
| Reports | `/reports` | gerente+ | Reports |
| Users | `/users` | admin | Users |

## Padrão de navegação

- `GoRouter` (ou `Navigator 2.0`) com guard por role
- Bottom nav para: Dashboard, Requests, Schedule
- Drawer ou tab superior para Reports e Users (roles elevados)

## Auth no Flutter

```dart
// armazenar token
await storage.write(key: 'token', value: token);

// cabeçalho em toda requisição
'Authorization': 'Bearer $token'
```

## Notas por tela

**Login** — form simples, sem biometria no MVP

**Dashboard** — cards resumo + lista de alertas ativos

**MachineDetails** — exibe `floor_plan` como imagem com overlay de pin (`map_pos_x`, `map_pos_y`)

**Requests** — lista filtrável por `type` e `status`; técnico pode atualizar status e adicionar log

**Schedule** — visualização de calendário com ordens por `scheduled_at`

**Reports** — gráficos básicos (charts package); gerente+

**Users** — listagem e role badge; edição apenas para admin
