---
title: Saldos separados por mundo
description: Balances independientes por mundo usando separate_worlds y tabla MySQL vault_world_balances. Compatibilidad con Vault API legacy.
---

# Saldos separados por mundo

Por defecto Vault 2.x usa un **saldo global** por jugador para todos los mundos. Si necesitas economías aisladas (ej: un servidor de SkyBlock con mundo de recursos y mundo de islas separadas), activa la separación por mundo.

```yaml
world_balances:
  separate_worlds:
    - world_nether
    - minas
```

Los mundos que aparecen en esta lista reciben su **propia fila de balances**; el resto comparte el saldo global.

## Clave compuesta `MultiBalanceKey`

Internamente `SimpleEconomy` identifica cada cantidad con la tupla:
```
(uuid, worldName, currencyId)
```
- Si `worldName == null` → saldo global (comportamiento por defecto)
- Si `worldName` es un mundo listado en `separate_worlds` → saldo aislado
- Si `worldName` no está listado → se redirige al global **aunque el handler haya recibido nombre de mundo** (para mantener compatibilidad con plugins que siempre pasan el mundo)

## Tabla MySQL `vault_world_balances`

Si `storage.use_mysql: true`, `Database.ensureSchema()` crea automáticamente:

```sql
CREATE TABLE IF NOT EXISTS vault_world_balances (
  world_name VARCHAR(64)  NOT NULL,
  uuid       CHAR(36)     NOT NULL,
  balance    DECIMAL(19,4) NOT NULL DEFAULT 0,
  PRIMARY KEY (world_name, uuid)
);
```

Operaciones batch:
- `loadAllWorldBalances()` → devuelve `Map<worldName, Map<UUID, Double>>`
- `saveWorldBalances(...)` → `INSERT ... ON DUPLICATE KEY UPDATE balance=VALUES(balance)`
- `clearAllBalances()` → borra a la vez `vault_balances` y `vault_world_balances`

## Flujo en comandos `/pay` y `/balance`

Cada handler lee `player.getWorld().getName()` y se lo pasa a SimpleEconomy:

```java
String worldName = player.getWorld() != null ? player.getWorld().getName() : null;
if (economy instanceof SimpleEconomy) {
    economy.createPlayerAccount(player, worldName);
    double bal = economy.getBalance(player, worldName);
}
```

El `PlayerResolver` de pagos offline también acepta mundo; al entregarse el pago con `deliverFor()` se deposita en el saldo global (pues el jugador aún no tiene mundo asignado hasta que se mueve).

## Compatibilidad Vault API legacy

La API clásica `net.milkbowl.vault.economy.Economy` define dos familias de métodos:

| Firma legacy                     | Vault 2.x devuelve                              |
|----------------------------------|-------------------------------------------------|
| `getBalance(OfflinePlayer)`      | Saldo **global** siempre (null world)           |
| `getBalance(OfflinePlayer, String worldName)` | Resuelve separate_worlds → global o aislado |
| `withdrawPlayer(OfflinePlayer, amt)` | Global                                       |
| `withdrawPlayer(p, world, amt)`  | Resuelve separate_worlds                        |

Esto es intencionado: plugins antiguos que no conocen multi-mundo (como ShopGUIPlus, Jobs) siguen funcionando con el balance de la moneda por defecto y el mundo global.
