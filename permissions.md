---
title: Permissions
description: Tabla completa de permisos del plugin.yml de Vault v2.1.0: vault.balance, vault.pay (bypass_min/max), vault.eco.* (give/take/set/reset/top), vault.top, vault.loan, vault.withdraw/redeem/history, vault.offlinepay.* y vault.admin — jerarquía children, defaults, descripción.
---

# 🔐 Permissions Reference (v2.1.0)

Todos los permisos tal cual están declarados en `src/main/resources/plugin.yml:34-94`. Valores `default:` según Bukkit: `true` (todos), `false` (nadie), `op` (solo operadores), `not op`.

---

## Tabla de permisos

| Nodo permiso | Default | Hereda de / Parent | Descripción | Comandos / Features que lo usan |
| :--- | :--- | :--- | :--- | :--- |
| `vault.balance` | `true` | — | Permite usar `/balance` y ver tu propia wallet balance. | `/balance`, PlaceholderAPI `%vault_balance_*%` |
| `vault.pay` | `true` | — | Permite usar `/pay` (pago directo), el menú de pagos y los sub-flujos Pay + Charge. | `/pay`, ChargeRequestService, PayMenuService |
| `vault.pay.bypass_min` | `op` | — | Ignora `pay_limits.min` (default `1`) al enviar o cobrar pagos. | `/pay` en GUI y chat-input flow |
| `vault.pay.bypass_max` | `op` | — | Ignora `pay_limits.max` (default `100000`) al enviar o cobrar pagos. | `/pay` en GUI y chat-input flow |
| `vault.eco` | `op` | **parent**: agrupa todos los `vault.eco.*` | Permiso global del comando `/eco`. Se asigna automáticamente si se concede `vault.eco`. | `/eco` con cualquier sub |
| `vault.eco.give` | `op` | `vault.eco` (child heredado) | Permite usar `/eco give <player> <amount>` y su alias `/eco add`. | `EcoCommand.java` rama give |
| `vault.eco.take` | `op` | `vault.eco` (child heredado) | Permite usar `/eco take <player> <amount>` y su alias `/eco remove`. | `EcoCommand.java` rama take |
| `vault.eco.set` | `op` | `vault.eco` (child heredado) | Permite usar `/eco set <player> <amount>`. | `EcoCommand.java` rama set |
| `vault.eco.reset` | `op` | `vault.eco` (child heredado) | Permite usar `/eco reset <player>` (equivalente a set 0). | `EcoCommand.java` rama reset |
| `vault.eco.top` | `true` | `vault.eco` (child heredado) | Permite usar `/eco top [page]` y `/vault top [page] [currency]`. | TopCacheService + EcoCommand top |
| `vault.top` | `true` | — | Permite usar `/vaultop [page]` — el ranking clásico tipo /baltop. | VaultOpCommand |
| `vault.loan` | `true` | — | Permite usar `/vault loan` y `/loan` (menú de préstamos, request, pay, status). | LoanMenuService, LoanService |
| `vault.withdraw` | `true` | — | Permite el comando `/vault withdraw <amount>` — generar una PhysicalNote a partir de tu balance. | PhysicalNoteService.withdrawNote() |
| `vault.redeem` | `true` | — | Permite canjear una PhysicalNote (hacer clic derecho con ella en la mano). Si no lo tienes el ítem no se consumirá. | `PlayerInteractEvent` handler en VaultPlugin |
| `vault.history` | `true` | — | Permite `/vault history [page]` — abrir GUI o chat de historial de transacciones propio. | HistoryMenuService, TransactionLogService |
| `vault.offlinepay.view` | `op` | — | Permite `/vault offlinepay` o `/vault offlinepay list` — ver la cola de pagos offline pendientes. | OfflinePayQueueService.listAll() |
| `vault.offlinepay.refund` | `op` | — | Permite `/vault offlinepay refund <id>` — devolver el dinero del pago offline al remitente. | OfflinePayQueueService.refund(id) |
| `vault.admin` | `op` | — | Permiso **maestro** del comando `/vault` (menú admin, config editor GUI, reload, update, resetbalances, offlinepay). Necesario para abrir el menú principal de Vault desde el juego. | Todo lo que cuelga de `/vault` en VaultCommand.java |

---

## 🌳 Árbol de herencia (children)

Declarado en `plugin.yml` — otorgar `vault.eco` automáticamente concede sus 5 children:

```
vault.eco (default: op)
├── vault.eco.give   (auto-granted)
├── vault.eco.take   (auto-granted)
├── vault.eco.set    (auto-granted)
├── vault.eco.reset  (auto-granted)
└── vault.eco.top    (auto-granted)
```

---

## 🎯 Preset de grupos (LuckPerms / GroupManager)

Ejemplo típico para LuckPerms:

```yaml
# Grupo default (todos)
default:
  permissions:
    - vault.balance        # true por defecto (redundante, pero explícito)
    - vault.pay            # true por defecto
    - vault.eco.top        # true por defecto — puede ver /eco top y /vault top
    - vault.top            # true por defecto — /vaultop
    - vault.loan           # true por defecto
    - vault.withdraw
    - vault.redeem
    - vault.history

# Grupo vip (sin límites de pago)
vip:
  inherits: [default]
  permissions:
    - vault.pay.bypass_min    # Puede pagar/cobrar 0.01
    - vault.pay.bypass_max    # Puede pagar/cobrar >100.000

# Grupo admin
admin:
  inherits: [vip]
  permissions:
    - vault.eco              # + eco.give / .take / .set / .reset / .top
    - vault.offlinepay.view
    - vault.offlinepay.refund
    - vault.admin

# Grupo owner (incluye OP + todo lo demás)
owner:
  inherits: [admin]
  permissions:
    - '*'
```

---

## ⚠️ Permisos usados implícitamente

Aunque no aparecen en la tabla anterior, el código de `VaultCommand.java:56` aplica el check doble:

```java
if (!p.isOp() && !p.hasPermission("vault.admin")) {
    sender.sendMessage(messages.chat("cmd.vault.no_permission"));
}
```

Es decir, **tanto tener OP como tener `vault.admin`** desbloquean:

- `/vault` (menú principal)
- `/vault reload`
- `/vault update`
- `/vault resetbalances confirm`
- `/vault offlinepay list` y `refund <id>`
- `/vault bank balance <otroJugador>`

Si usas un plugin de permisos, **preferible dar `vault.admin` explícitamente** en lugar de dar `*` u OP global — sigue el principio de menor privilegio.
