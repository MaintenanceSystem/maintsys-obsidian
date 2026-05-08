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
| `serial_number` | varchar unique | número de série obrigatório |
| `name` | varchar | nome da máquina |
| `model` | varchar null | modelo do equipamento |
| `location` | varchar null | descrição textual do local |
| `status` | enum | `active`, `inactive`, `maintenance` |
| `installed_at` | timestamp null | data de instalação |
| `last_reading_at` | timestamp null | última leitura de sensor registrada |
| `timestamps` | | |

> **Nota:** `map_pos_x`, `map_pos_y` e `floor_plan` foram removidos do schema real.
> O posicionamento no mapa pode ser retomado em fase futura.

---

## `service_orders`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `machine_id` | FK → machines | cascadeOnDelete |
| `technician_id` | FK → users null | técnico responsável (nullOnDelete) |
| `created_by` | FK → users | quem abriu a ordem |
| `type` | enum | `preventive`, `corrective` |
| `status` | enum | `open`, `in_progress`, `completed`, `cancelled` |
| `started_at` | timestamp null | início da execução |
| `completed_at` | timestamp null | conclusão da execução |
| `timestamps` | | |

> **Nota:** Os campos `priority`, `description` e `scheduled_at` não existem no schema atual.
> `assigned_to` foi renomeado para `technician_id`. Status `done` foi substituído por `completed`.

---

## `maintenance_logs`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `machine_id` | FK → machines | cascadeOnDelete |
| `service_order_id` | FK → service_orders null | nullOnDelete |
| `user_id` | FK → users | técnico que registrou |
| `action` | text | descrição da ação realizada |
| `defect_type` | varchar null | tipo de defeito identificado |
| `timestamps` | | |

> **Nota:** Campo `performed_at` removido (usa `created_at`). `performed_by` renomeado para `user_id`.
> Agora tem FK direta para `machine_id` além da ordem de serviço.

---

## `machine_readings`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `machine_id` | FK → machines | cascadeOnDelete |
| `sensor_key` | varchar | ex: `temperatura`, `pressao`, `vibracao` |
| `value` | decimal(10,2) | valor numérico lido |
| `unit` | varchar null | unidade: `°C`, `bar`, `rpm`, etc. |
| `read_at` | timestamp | momento da leitura |
| `timestamps` | | |

> Tabela nova — base para integração com ESP32 via MQTT (fase IoT). Disponível via
> `GET/POST /api/machine-readings`. Ver [[MQTT e ESP32]].

---

## `status_alerts`

| Coluna | Tipo | Obs |
|--------|------|-----|
| `id` | bigint PK | |
| `machine_id` | FK → machines | cascadeOnDelete |
| `previous_status` | varchar | status anterior da máquina |
| `new_status` | varchar | novo status registrado |
| `message` | text null | descrição opcional da mudança |
| `is_read` | boolean | `false` = alerta ainda não lido |
| `triggered_at` | timestamp | momento do evento |
| `timestamps` | | |

> **Nota:** Schema completamente redesenhado. Agora registra **transições de status**
> da máquina (ex: `active → maintenance`), não níveis de severidade.
> Campos `level`, `source` e `resolved_at` foram removidos.
