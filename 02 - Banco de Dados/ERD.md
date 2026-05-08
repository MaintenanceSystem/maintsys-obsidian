# ERD

→ [[Tabelas]] | [[Rotas]]

## Diagrama

```mermaid
erDiagram
    users ||--o{ service_orders : "technician_id"
    users ||--o{ service_orders : "created_by"
    users ||--o{ maintenance_logs : "user_id"
    machines ||--o{ service_orders : "tem"
    machines ||--o{ status_alerts : "tem"
    machines ||--o{ maintenance_logs : "tem"
    machines ||--o{ machine_readings : "tem"
    service_orders ||--o{ maintenance_logs : "tem"
```

## Relacionamentos

| Tabela | Relação | Tabela |
|--------|---------|--------|
| `machines` | 1:N | `service_orders` |
| `machines` | 1:N | `status_alerts` |
| `machines` | 1:N | `maintenance_logs` |
| `machines` | 1:N | `machine_readings` |
| `service_orders` | 1:N | `maintenance_logs` |
| `users` | 1:N | `service_orders` (technician_id) |
| `users` | 1:N | `service_orders` (created_by) |
| `users` | 1:N | `maintenance_logs` (user_id) |
| `users` | N:N (Spatie) | roles / permissions |

## Notas

- `maintenance_logs.service_order_id` é **nullable** — um log pode ser registrado avulso, sem ordem de serviço associada.
- `machine_readings` é a tabela de telemetria dos sensores. Alimentada manualmente via API ou, futuramente, via MQTT → [[MQTT e ESP32]].
- `status_alerts` registra **transições de status** da máquina (ex: `active` → `maintenance`), não severidades.
