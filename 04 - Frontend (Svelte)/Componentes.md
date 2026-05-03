# Componentes

→ [[Páginas]]

## Layout

| Componente | Uso |
|-----------|-----|
| `Sidebar.svelte` | Navegação principal, visível em todas as páginas autenticadas |
| `Topbar.svelte` | Nome do usuário, role badge, logout |
| `ProtectedRoute.svelte` | Redireciona para `/login` se sem token |

## Shared / UI

| Componente | Descrição |
|-----------|-----------|
| `Badge.svelte` | Status pill (cor por `status` / `level`) |
| `Table.svelte` | Tabela genérica com slot para linhas |
| `Modal.svelte` | Dialog controlado por prop `open` |
| `StatusDot.svelte` | Indicador colorido de status de máquina |
| `LoadingSpinner.svelte` | Feedback de loading |

## Específicos por página

| Componente | Página |
|-----------|--------|
| `MachineMap.svelte` | MachineDetails — renderiza `floor_plan` + pin em `map_pos_x/y` |
| `AlertList.svelte` | MachineDetails / Dashboard |
| `OrderCard.svelte` | Requests — card resumo de `service_order` |
| `OrderForm.svelte` | Requests — create/edit modal |
| `LogEntry.svelte` | MachineDetails — item de `maintenance_log` |
| `CalendarView.svelte` | Schedule |
| `UserRow.svelte` | Users — linha com edição inline de role |

## Store (estado global)

| Store | Conteúdo |
|-------|---------|
| `auth.ts` | `{ token, user: { id, name, role } }` |
| `alerts.ts` | Lista de alertas ativos (polling ou websocket futuro) |
