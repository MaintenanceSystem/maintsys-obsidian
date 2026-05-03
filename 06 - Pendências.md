# Pendências

→ [[00 - Visão Geral]]

## Backend

- [ ] Criar migrations para todas as [[Tabelas]]
- [ ] Implementar seeders de roles ([[Permissões (Spatie)]])
- [ ] Implementar todos os endpoints de [[Rotas]]
- [ ] Adicionar `api resources` (transformers) para cada model
- [ ] Definir validação de requests (Form Requests)
- [ ] Filtros e paginação nas listagens
- [ ] Testes de feature nos endpoints principais

## Frontend (Svelte)

- [ ] Configurar roteador SPA com guard de autenticação
- [ ] Implementar store de auth com token
- [ ] Criar [[Componentes]] base (Modal, Table, Badge)
- [ ] Implementar `MachineMap.svelte` com planta baixa
- [ ] Conectar todas as [[Páginas]] aos endpoints

## Mobile (Flutter)

- [ ] Configurar `GoRouter` com guard por role
- [ ] Configurar `flutter_secure_storage`
- [ ] Implementar todas as [[Telas]]
- [ ] Overlay de pin no `floor_plan` (MachineDetails)

## Banco de Dados

- [ ] Revisar [[ERD]] com orientador
- [ ] Definir índices para queries frequentes
- [ ] Definir soft deletes (machines, service_orders)

## IoT

- [ ] Decidir broker MQTT ([[MQTT e ESP32]])
- [ ] Protótipo ESP32 publicando tópico de teste

## Design

- [ ] Revisar protótipo Figma (`CwA5oerq1iySYBkDdsWGLk`) e alinhar componentes com [[Componentes]] e [[Telas]]
- [ ] Definir design tokens (cores, tipografia)
