# Pendências

→ [[00 - Visão Geral]]

## Backend

- [x] Criar migrations para todas as [[Tabelas]]
- [x] Implementar seeders de roles ([[Permissões (Spatie)]])
- [x] Implementar todos os endpoints de [[Rotas]]
- [ ] Adicionar `api resources` (transformers) para cada model — controllers retornam `Model::all()` diretamente ainda
- [ ] Definir validação completa via Form Requests (atualmente `$request->validate()` inline)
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
- [ ] Integrar leituras MQTT com `machine_readings`

## Design

- [ ] Revisar protótipo Figma (`CwA5oerq1iySYBkDdsWGLk`) e alinhar componentes com [[Componentes]] e [[Telas]]
- [ ] Definir design tokens (cores, tipografia)

## Documentação

- [ ] Expandir [[07 - Manutenções nos Tornos/Índice|Manutenções nos Tornos]] com procedimentos detalhados por modelo de torno
- [ ] Documentar fluxo completo de uma ordem de serviço com exemplos de payload
