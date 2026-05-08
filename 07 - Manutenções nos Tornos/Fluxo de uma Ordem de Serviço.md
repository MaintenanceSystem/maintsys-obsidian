# Fluxo de uma Ordem de Serviço

→ [[Índice]] | [[Tipos de Manutenção]] | [[Rotas]]

## Ciclo completo

```mermaid
flowchart TD
    A["Gerente / Admin\nabre a OS"] -->|"POST /api/service-orders"| B["OS criada\nstatus: open"]
    B -->|"Técnico recebe atribuição"| C["Técnico inicia\nstatus: in_progress\nPUT /api/service-orders/{id}"]
    C -->|"Executa o serviço"| D["Registra log\nPOST /api/maintenance-logs"]
    D --> E{"Mais ações\nnecessárias?"}
    E -- Sim --> D
    E -- Não --> F["Conclui a OS\nstatus: completed\nPUT /api/service-orders/{id}"]
```

## Passo a passo com payloads

### 1. Abrir a Ordem de Serviço

**Role necessária:** `gerente` ou `admin`

```
POST /api/service-orders
Authorization: Bearer <token>
```
```json
{
  "machine_id": 3,
  "technician_id": 7,
  "type": "corrective",
  "status": "open"
}
```

**Resposta:** `201` com o objeto criado, incluindo `created_by` preenchido automaticamente com o usuário do token.

---

### 2. Iniciar a execução

**Role necessária:** `tecnico`, `gerente` ou `admin`

```
PUT /api/service-orders/42
Authorization: Bearer <token>
```
```json
{
  "status": "in_progress",
  "started_at": "2026-05-07T09:15:00Z"
}
```

---

### 3. Registrar o log de manutenção

**Role necessária:** `tecnico`, `gerente` ou `admin`

```
POST /api/maintenance-logs
Authorization: Bearer <token>
```
```json
{
  "machine_id": 3,
  "service_order_id": 42,
  "action": "Substituição de rolamento do eixo principal. Realinhamento após troca.",
  "defect_type": "ruído_rolamento"
}
```

> O campo `user_id` é preenchido automaticamente com o usuário autenticado.
> `service_order_id` é **opcional** — um log avulso pode ser registrado sem OS.

---

### 4. Concluir a Ordem de Serviço

```
PUT /api/service-orders/42
Authorization: Bearer <token>
```
```json
{
  "status": "completed",
  "completed_at": "2026-05-07T11:30:00Z"
}
```

---

## Estados possíveis da OS

```mermaid
stateDiagram-v2
    [*] --> open : criação
    open --> in_progress : técnico inicia
    open --> cancelled : cancelamento
    in_progress --> completed : conclusão
    in_progress --> cancelled : cancelamento
```

| Status | Descrição |
|--------|-----------|
| `open` | Aguardando início |
| `in_progress` | Em execução pelo técnico |
| `completed` | Serviço concluído |
| `cancelled` | Cancelada antes da conclusão |
