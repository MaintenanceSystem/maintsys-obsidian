# MQTT e ESP32

> **Fase futura** — não implementado no MVP.

→ [[Stack]] | [[Tabelas]]

## Arquitetura prevista

```mermaid
flowchart TD
    A["ESP32"] -->|"publica tópico MQTT"| B["Broker MQTT\n(Mosquitto / HiveMQ)"]
    B -->|"subscrição"| C["Worker Laravel\n(queue / websocket)"]
    C -->|"persiste leitura"| D[("status_alerts (DB)")]
    D -->|"notificação"| E["Web / Mobile"]
```

## Tópicos planejados

| Tópico | Payload | Descrição |
|--------|---------|-----------|
| `machines/{id}/status` | `{ "value": float }` | Leitura de sensor |
| `machines/{id}/alert` | `{ "level": "warn\|critical" }` | Alerta automático |

## Campos relacionados

- `status_alerts.source` distinguirá alertas manuais de alertas IoT
- `machines.map_pos_x` / `map_pos_y` para exibição no Map View

## Dependências a definir

- [ ] Broker (self-hosted vs cloud)
- [ ] Biblioteca PHP MQTT (ex: `php-mqtt/client`)
- [ ] Protocolo de segurança (TLS + credenciais por dispositivo)
