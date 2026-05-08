# Sensores e Leituras

→ [[Índice]] | [[MQTT e ESP32]] | [[Tabelas]]

## Tabela `machine_readings`

Cada leitura de sensor é armazenada com uma chave de identificação (`sensor_key`), um valor numérico e a unidade. Isso permite que um único torno tenha múltiplos sensores registrados sem alterar o schema.

```
GET /api/machine-readings    → lista todas as leituras
POST /api/machine-readings   → registra nova leitura
```

**Role necessária:** `tecnico` ou superior.

---

## Sensor keys sugeridas para tornos

| `sensor_key` | Unidade | Descrição | Limite de atenção |
|-------------|---------|-----------|-------------------|
| `temperatura_cabeçote` | `°C` | Temperatura do cabeçote/rolamento | > 70 °C |
| `temperatura_motor` | `°C` | Temperatura do motor elétrico | > 80 °C |
| `vibracao_eixo` | `mm/s` | Vibração do eixo principal (RMS) | > 4,5 mm/s |
| `pressao_refrigerante` | `bar` | Pressão do fluido de corte | < 1,5 bar |
| `rotacao_eixo` | `rpm` | Rotação atual do eixo | depende do processo |
| `nivel_oleo` | `%` | Nível de óleo da caixa de câmbio | < 20% |
| `corrente_motor` | `A` | Corrente elétrica do motor | > 90% da nominal |

> Esses nomes são sugestões de padronização. Qualquer string é aceita em `sensor_key`.

---

## Exemplo de registro manual

```
POST /api/machine-readings
Authorization: Bearer <token>
```
```json
{
  "machine_id": 3,
  "sensor_key": "temperatura_cabeçote",
  "value": 68.5,
  "unit": "°C",
  "read_at": "2026-05-07T10:00:00Z"
}
```

---

## Integração futura com ESP32

Quando a fase IoT for implementada, o ESP32 publicará as leituras via MQTT e um worker Laravel persistirá automaticamente em `machine_readings`, atualizando também `machines.last_reading_at`. Ver [[MQTT e ESP32]] para a arquitetura planejada.

```mermaid
flowchart LR
    A["ESP32\n(sensor físico)"] -->|"MQTT topic:\nmachines/3/readings"| B["Broker MQTT"]
    B -->|"subscrição"| C["Worker Laravel"]
    C -->|"POST interno"| D[("machine_readings")]
    C -->|"atualiza"| E[("machines.last_reading_at")]
```
