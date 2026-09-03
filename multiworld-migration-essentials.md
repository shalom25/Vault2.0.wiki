---
title: Migración desde Essentials
description: Importa saldos de Essentials desde /plugins/Essentials/userdata/*.yml. Modos merge/replace, marcador interno oculto.
---

# Migración Essentials → Vault

Si tu servidor venía usando **Essentials Economy**, puedes traspasar todos los saldos a Vault con una sola operación. `EssentialsImportService` lee directamente los archivos `Essentials/userdata/<uuid>.yml`.

## Configuración

```yaml
import:
  essentials:
    enabled: false   # Pon true para que se ejecute al arranque
    replace: false   # true = sobreescribe balances existentes; false = solo crea los que faltan
    # target: file   # Opcional: "file" fuerza guardar en balances.yml aunque MySQL esté activo
```

Con `enabled: true`, la importación se dispara en `onEnable()` del plugin. También puedes lanzarla a posteriori con `/vault import essentials` **si Essentials existe** en la carpeta plugins.

## Modos de importación

Internamente `mode 0 = merge` / `mode 1 = replace`:

| Modo     | Ya existe balance en Vault? | Acción                                                                     |
|----------|------------------------------|----------------------------------------------------------------------------|
| merge=0  | Sí, pero es 0               | `canBackfillEmpty`: sí sobreescribe (si essentials tiene valor ≠ 0)        |
| merge=0  | Sí, y es > 0                | **No toca** → stats.skipped++                                               |
| merge=0  | No                           | Crea balance con el valor de Essentials                                    |
| replace=1| Sí/No                        | Siempre sobrescribe con el valor de Essentials                              |

Resolución del saldo en Essentials (`parseMoney`):
1. Si `money` es `Number` → `.doubleValue()` directo
2. Si es texto → limpia espacios y comas y `Double.parseDouble`
3. No finito → null y se incrementa `stats.failed`

## Resolución de jugador por UUID o nombre

`resolvePlayer()` prueba, en orden, para cada fichero `Nombre.yml`:

1. Nombre de fichero como UUID (`UUID.fromString(fileBase)`)
2. Campo `uuid` del YAML
3. Campo `last-account-uuid` (formatos antiguos)
4. Fallback por nombre: `last-account-name` → `player-name` → `name` → nombre de fichero
5. Si todo falla → `PlayerResolver.resolveByNameWithOfflineFallback` genera UUID offline-mode

## Estadísticas de importación

Al terminar escribe una línea en el log:
```
[Vault] Importación de Essentials finalizada.
 Escaneados: 1205, importados: 903, omitidos: 200,
 duplicados: 50, errores: 52 (marcador interno oculto)
```

## Marcador de importación (anti-re-ejecución)

Para que no se repita en cada reinicio, al acabar con `failed == 0` se graba:
- `.internal/essentials_import.done` (carpeta `.internal/` oculta con `dos:hidden` en Windows)
- Fallback visible: `essentials_import.done` legacy

Si `failed > 0` no se marca, para que el próximo arranque **reintente** los fallidos.

## Destino de la persistencia

- `target: file` o MySQL inactivo → `economy.saveToFile()` (balances.yml)
- `target: auto` (por defecto) y MySQL activo → `economy.save()` por HikariCP
