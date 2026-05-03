# Páginas

→ [[Componentes]] | [[Rotas]] | [[Permissões (Spatie)]]

Figma key: `CwA5oerq1iySYBkDdsWGLk`

## Mapa de páginas

| Página | Rota SPA | Roles | Figma Frame |
|--------|----------|-------|-------------|
| Login | `/login` | todos (público) | Login |
| Dashboard | `/` | todos autenticados | Dashboard |
| MachineDetails | `/machines/:id` | operador+ | MachineDetails |
| Requests | `/orders` | tecnico+ | Requests |
| Schedule | `/schedule` | gerente+ | Schedule |
| Reports | `/reports` | gerente+ | Reports |
| Users | `/users` | admin | Users |

## Notas por página

**Login**
- Form email + password → `POST /api/login` → salva token

**Dashboard**
- Cards de resumo (ordens abertas, alertas ativos, máquinas em manutenção)
- Acesso rápido a [[Telas]] Mobile

**MachineDetails**
- Exibe `map_pos_x`, `map_pos_y` no mapa da planta (`floor_plan`)
- Lista `status_alerts` e últimas `service_orders` da máquina

**Requests**
- Lista ordens filtráveis por `type` (`preventive` / `corrective`) e `status`

**Schedule**
- Calendário de ordens com `scheduled_at`

**Reports**
- Gráficos de manutenções por período, por máquina, por tipo

**Users**
- CRUD de usuários + atribuição de role (admin only)
