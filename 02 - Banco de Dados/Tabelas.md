# Tabelas

→ [[ERD]] | [[Rotas]]

## `users`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `name` | varchar | |
| `email` | varchar unique | |
| `password` | varchar | hashed |
| `timestamps` | | |

Roles via Spatie → [[Permissões (Spatie)]]

---

## `machines`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `name` | varchar | |
| `location` | varchar | descrição textual |
| `map_pos_x` | decimal | coordenada Map View |
| `map_pos_y` | decimal | coordenada Map View |
| `floor_plan` | varchar | path/URL da planta |
| `status` | enum | `active`, `inactive`, `maintenance` |
| `timestamps` | | |

---

## `service_orders`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `machine_id` | FK → machines | |
| `assigned_to` | FK → users | técnico responsável |
| `type` | enum | `preventive`, `corrective` |
| `status` | enum | `open`, `in_progress`, `done`, `cancelled` |
| `priority` | enum | `low`, `medium`, `high` |
| `description` | text | |
| `scheduled_at` | datetime | |
| `timestamps` | | |

---

## `maintenance_logs`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `service_order_id` | FK → service_orders | |
| `performed_by` | FK → users | |
| `description` | text | |
| `performed_at` | datetime | |
| `timestamps` | | |

---

## `status_alerts`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `machine_id` | FK → machines | |
| `level` | enum | `info`, `warn`, `critical` |
| `message` | varchar | |
| `source` | enum | `manual`, `iot` |
| `resolved_at` | datetime null | null = ativo |
| `timestamps` | | |
