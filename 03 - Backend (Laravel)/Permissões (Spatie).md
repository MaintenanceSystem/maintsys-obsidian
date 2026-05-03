# Permissões (Spatie)

→ [[Auth e Sanctum]] | [[Rotas]]

## Roles

| Role | Descrição |
|------|-----------|
| `admin` | Acesso total, gerencia usuários |
| `gerente` | Cria/edita ordens e máquinas, vê relatórios |
| `tecnico` | Executa ordens, registra logs |
| `operador` | Visualização e abertura de chamados simples |

## Hierarquia de acesso (simplificada)

```
admin > gerente > tecnico > operador
```

## Abilities por recurso

| Ability | admin | gerente | tecnico | operador |
|---------|:-----:|:-------:|:-------:|:--------:|
| `view machines` | ✓ | ✓ | ✓ | ✓ |
| `manage machines` | ✓ | ✓ | | |
| `view orders` | ✓ | ✓ | ✓ | |
| `create orders` | ✓ | ✓ | | |
| `update orders` | ✓ | ✓ | ✓ | |
| `write logs` | ✓ | ✓ | ✓ | |
| `manage alerts` | ✓ | ✓ | | |
| `manage users` | ✓ | | | |

## Uso no controller

```php
$this->authorize('manage machines');
// ou
Gate::allows('manage machines');
// ou em Policy
```

## Seeder de roles

```php
Role::create(['name' => 'admin']);
Role::create(['name' => 'gerente']);
Role::create(['name' => 'tecnico']);
Role::create(['name' => 'operador']);
```
