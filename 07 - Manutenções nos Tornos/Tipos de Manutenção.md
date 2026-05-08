# Tipos de Manutenção

→ [[Índice]] | [[Fluxo de uma Ordem de Serviço]]

## Preventiva (`type: "preventive"`)

Realizada em intervalos regulares, independentemente de falha. O objetivo é evitar paradas não planejadas e prolongar a vida útil do torno.

### Periodicidade sugerida para tornos

| Frequência | Atividade |
|------------|-----------|
| Diária | Verificar nível de óleo do cabeçote e caixa de câmbio |
| Semanal | Limpar guias e verificar aperto de contraponto |
| Mensal | Lubrificar fuso e barramento; verificar desgaste de castanhas |
| Trimestral | Inspeção de rolamentos; verificar folgas do carro transversal |
| Semestral | Troca de óleo da caixa de câmbio; calibração de velocidades |
| Anual | Revisão geral elétrica e mecânica; alinhamento de eixo principal |

### Como abrir uma ordem preventiva

```json
POST /api/service-orders
{
  "machine_id": 1,
  "technician_id": 4,
  "type": "preventive",
  "status": "open",
  "started_at": "2026-05-07T08:00:00Z"
}
```

---

## Corretiva (`type: "corrective"`)

Realizada após identificação de falha ou anomalia. Pode ser acionada por:

- Alerta de mudança de status (`active → maintenance`) registrado em `status_alerts`
- Leitura de sensor fora do limite normal em `machine_readings`
- Solicitação direta do operador

### Defeitos comuns em tornos (campo `defect_type`)

| Valor | Descrição |
|-------|-----------|
| `vazamento_oleo` | Vazamento no cabeçote ou caixa de câmbio |
| `folga_excessiva` | Folga no carro longitudinal ou transversal |
| `trinca_castanha` | Placa de 3 ou 4 castanhas com trinca |
| `desgaste_guia` | Desgaste nas guias do barramento |
| `falha_eletrica` | Problema no painel elétrico ou inversor |
| `vibração_anormal` | Desequilíbrio ou desalinhamento de eixo |
| `ruído_rolamento` | Rolamento de eixo principal desgastado |
| `quebra_ferramenta` | Ferramenta de corte quebrada em operação |

> Esses valores são sugestões de padronização. O campo `defect_type` em `maintenance_logs`
> é um `varchar` livre — recomenda-se manter um vocabulário controlado para facilitar relatórios.

---

## Diagrama de decisão

```mermaid
flowchart TD
    A["Máquina em operação"] --> B{"Falha detectada?"}
    B -- Não --> C{"Intervalo de\npreventiva atingido?"}
    C -- Não --> A
    C -- Sim --> D["Abrir OS Preventiva\ntype: preventive"]
    B -- Sim --> E["Registrar alerta\nstatus_alerts"]
    E --> F["Abrir OS Corretiva\ntype: corrective"]
    D --> G["Técnico executa\ne registra log"]
    F --> G
    G --> H["OS concluída\nstatus: completed"]
```
