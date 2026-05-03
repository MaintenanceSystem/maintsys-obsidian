# ERD

→ [[Tabelas]] | [[Rotas]]

## Diagrama

```mermaid
erDiagram
    users ||--o{ machines : "criado_por"
    users ||--o{ service_orders : "assigned_to"
    users ||--o{ maintenance_logs : "performed_by"
    machines ||--o{ service_orders : "tem"
    machines ||--o{ status_alerts : "tem"
    service_orders ||--o{ maintenance_logs : "tem"
```

## Relacionamentos

| Tabela | Relação | Tabela |
|--------|---------|--------|
| `machines` | 1:N | `service_orders` |
| `machines` | 1:N | `status_alerts` |
| `service_orders` | 1:N | `maintenance_logs` |
| `users` | 1:N | `service_orders` (assigned_to) |
| `users` | 1:N | `maintenance_logs` (performed_by) |
| `users` | N:N (Spatie) | roles / permissions |
