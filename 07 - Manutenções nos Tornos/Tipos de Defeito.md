# Tipos de Defeito

→ [[Índice]] | [[Fluxo de uma Ordem de Serviço]]

O campo `defect_type` em `maintenance_logs` é um `varchar` livre. Esta página serve como vocabulário de referência para manter consistência nos registros e facilitar filtros e relatórios futuros.

## Vocabulário sugerido para tornos

### Mecânicos

| Valor | Descrição | Ação comum |
|-------|-----------|------------|
| `folga_excessiva` | Folga no carro longitudinal ou transversal | Ajuste de régua / troca de castilha |
| `desgaste_guia` | Desgaste no barramento ou guias prismáticas | Rasqueteamento ou substituição |
| `trinca_castanha` | Castanha da placa com trinca ou quebrada | Substituição do jogo de castanhas |
| `quebra_ferramenta` | Ferramenta de corte quebrada em operação | Troca e verificação de parâmetros de corte |
| `desgaste_rolamento` | Desgaste em rolamento do eixo ou carro | Substituição de rolamento |
| `ruído_rolamento` | Ruído anormal indicando início de desgaste | Inspeção e substituição preventiva |
| `desequilibrio_peca` | Peça mal-fixada gerando desequilíbrio | Reaperto e verificação de fixação |
| `quebra_parafuso` | Parafuso de fixação quebrado | Extração e substituição |

### Elétricos

| Valor | Descrição | Ação comum |
|-------|-----------|------------|
| `falha_eletrica` | Problema genérico no painel ou fiação | Diagnóstico elétrico completo |
| `falha_inversor` | Inversor de frequência com erro ou queimado | Reset ou troca do inversor |
| `sensor_defeituoso` | Sensor de posição/proximidade com falha | Substituição do sensor |
| `sobrecarga_motor` | Motor operando acima da corrente nominal | Verificar parâmetros e carga |

### Hidráulicos / Lubrificação

| Valor | Descrição | Ação comum |
|-------|-----------|------------|
| `vazamento_oleo` | Vazamento no cabeçote, caixa ou vedações | Troca de retentores ou vedações |
| `oleo_contaminado` | Óleo com presença de água ou sujeira | Drenagem e troca completa |
| `entupimento_lubrificacao` | Linha de lubrificação entupida | Limpeza do circuito |
| `pressao_baixa_refrigerante` | Pressão abaixo do mínimo no fluido de corte | Verificar bomba e reservatório |

### Estruturais

| Valor | Descrição | Ação comum |
|-------|-----------|------------|
| `vibracao_anormal` | Vibração excessiva fora do normal | Balanceamento e alinhamento |
| `desalinhamento_eixo` | Eixo principal fora de alinhamento | Alinhamento com comparador |
| `fixacao_bancada` | Torno solto ou mal-fixado na bancada | Aperto dos parafusos de fundação |

---

## Exemplo de log com defeito

```json
POST /api/maintenance-logs
{
  "machine_id": 3,
  "service_order_id": 42,
  "action": "Identificado vazamento no retentor do eixo principal. Realizada troca do retentor 40x60x8. Testado sem vazamento após 30 min de operação.",
  "defect_type": "vazamento_oleo"
}
```
