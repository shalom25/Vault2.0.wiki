---
title: Commands
description: Tabla completa de comandos Vault v2.1.0: /balance, /pay, /vault, /vault bank (balance/deposit/withdraw/top/menu), /vault top, /vaultop, /vault history, /vault withdraw, /vault offlinepay, /vault reload, /vault update, /vault resetbalances, /vault loan, /eco, /loan — con Usage, Permiso, Alias y Descripción.
---

# 📜 Commands Reference (v2.1.0)

Todos los comandos registrados en `plugin.yml` y sus sub-acciones implementadas en `VaultCommand.java`, `EcoCommand.java`, `BalanceCommand.java`, `PayCommand.java` y `VaultOpCommand.java`.

---

## Tabla de comandos

| Comando | Usage | Permiso requerido | Aliases | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **`/balance`** | `/balance` | `vault.balance` (default: `true`) | `bal`, `dinero` | Muestra tu balance actual (wallet) formateado con `economy.format()`. |
| **`/pay`** | `/pay <player> <amount>` <br> `/pay` (menú) <br> `/pay <player>` (submenú) | `vault.pay` (default: `true`) | `pagar` | Envía dinero a un jugador online. Abre menú de jugadores / submenú Pay+Charge+View. |
| **`/vault`** | `/vault` <br> `/vault reload` <br> `/vault update` <br> `/vault resetbalances confirm` <br> `/vault cancel` | `vault.admin` (default: `op`) | `v`, `cofre`, `vault2` | Comando raíz admin. Sin args abre el menú principal (GUI Config Editor). |
| **`/vault bank balance`** | `/vault bank balance [player]` | `vault.admin` (para ver a otros) <br> cualquiera para sí mismo | `bal` | Muestra Wallet + Bank + Total, interés siguiente e impuesto estimado. |
| **`/vault bank deposit`** | `/vault bank deposit <amount>` | `vault.admin` o cualquiera (auto) | `dep` | Transfiere `<amount>` desde wallet → `bank_balance`. |
| **`/vault bank withdraw`** | `/vault bank withdraw <amount>` | cualquiera | `with`, `wd` | Transfiere `<amount>` desde `bank_balance` → wallet. |
| **`/vault bank top`** | `/vault bank top [page]` | cualquiera | — | Ranking de jugadores ordenado por `bank_balance` (10 por página). |
| **`/vault bank menu`** | `/vault bank menu` | cualquiera (in-game) | `gui`, `open` | Abre el menú GUI del banco (BankMenuService) con botones depositar/retirar/top. |
| **`/vault top`** | `/vault top [page] [currencyId]` | `vault.eco.top` (default: `true`) | — | Top de balance de moneda (default = `default`). Usa la caché `top.refresh_seconds`. |
| **`/vaultop`** | `/vaultop [page]` | `vault.top` (default: `true`) | — | Muestra top jugadores por dinero (equivalente al viejo `/baltop`). |
| **`/vault history`** | `/vault history [page]` | `vault.history` (default: `true`) | `historial` | Abre GUI de historial de transacciones o formato chat paginado si no hay `HistoryMenuService`. |
| **`/vault withdraw`** | `/vault withdraw <amount> [currencyId]` | `vault.withdraw` (default: `true`) | `retirar` | Genera un ítem **PhysicalNote** canjeable por `<amount>`. Click derecho para canjear (permiso `vault.redeem`). |
| **`/vault offlinepay list`** | `/vault offlinepay` | `vault.offlinepay.view` (default: `op`) | — | Lista la cola de pagos pendientes offline (nombre, id, cantidad, antigüedad). |
| **`/vault offlinepay refund`** | `/vault offlinepay refund <id>` | `vault.offlinepay.refund` (default: `op`) | — | Reembolsa un pago offline concreto (devuelve el dinero al remitente original). |
| **`/vault reload`** | `/vault reload` | OP o `vault.admin` | — | Recarga `config.yml`, `messages_*.yml`, invalida la caché de top y reinicia servicios sin `/reload confirm` global. |
| **`/vault update`** | `/vault update` | OP o `vault.admin` | — | Lanza manualmente el check de actualizaciones y anuncia al emisor si hay release nuevo. |
| **`/vault resetbalances`** | `/vault resetbalances confirm` <br> (alias `clearbalances`) | OP o `vault.admin` | `clearbalances` | ⚠️ Borra TODOS los balances (YAML + MySQL). Requiere la palabra `confirm` tras el sub. Desactiva además `import.essentials.enabled`. |
| **`/vault loan`** | `/vault loan` <br> `/vault loan request` <br> `/vault loan pay` <br> `/vault loan status` | `vault.loan` (default: `true`) | — | Abre menú GUI de préstamos o dispara el flujo de chat request/pay/status. |
| **`/eco give`** <br> **`/eco add`** | `/eco give <player> <amount>` <br> `/eco add <player> <amount>` | `vault.eco.give` (default: `op`) | — | Añade `<amount>` al balance del jugador (online u offline). Log TxType `ADMIN_GIVE`. |
| **`/eco take`** <br> **`/eco remove`** | `/eco take <player> <amount>` <br> `/eco remove <player> <amount>` | `vault.eco.take` (default: `op`) | — | Resta `<amount>` del balance del jugador (puede quedar negativo). Log TxType `ADMIN_TAKE`. |
| **`/eco set`** | `/eco set <player> <amount>` | `vault.eco.set` (default: `op`) | — | Fija el balance de `<player>` a `<amount>` exactamente. Log TxType `ADMIN_SET`. |
| **`/eco reset`** | `/eco reset <player>` | `vault.eco.reset` (default: `op`) | — | Resetea el balance de `<player>` a 0. Equivale a `/eco set <player> 0`. |
| **`/eco top`** | `/eco top [page]` | `vault.eco.top` (default: `true`) | — | Ranking de balances (igual que `/vault top`). Pageable, 10 por página. |
| **`/loan`** | `/loan` | `vault.loan` (default: `true`) | `prestamo` | Alias directo al menú `/vault loan` (abre GUI LoanMenuService). |

---

## 🔑 Jerarquía del comando `/vault`

```
/vault
├─ (sin args)            → VaultMenuService.openMainMenu()
├─ cancel                → Cancela flujos admin-edit / loan-wizard / loan-conversation
├─ reload                → plugin.reloadPluginState()
├─ update                → runUpdateCheckAndAnnounce()
├─ resetbalances confirm → ⚠️ borra balances.yml + MySQL.balances
├─ top [page] [currency] → ranking baltop con caché
├─ withdraw <amt> [cur]  → PhysicalNoteService.withdrawNote()
├─ history [page]        → HistoryMenuService.openHistory()
├─ offlinepay
│   ├─ (list)            → OfflinePayQueueService.listAll()
│   └─ refund <id>       → OfflinePayQueueService.refund(id)
├─ bank
│   ├─ balance [player]  → muestra wallet+bank+total
│   ├─ deposit <amt>     → wallet → bank
│   ├─ withdraw <amt>    → bank → wallet
│   ├─ top [page]        → ranking bank_balance
│   └─ menu              → BankMenu GUI
└─ loan
    ├─ (sin args)        → LoanMenuService.openLoanMenu()
    ├─ request           → LoanService.openRequestFlow()
    ├─ pay               → LoanService.openPayFlow()
    └─ status            → LoanService.sendStatus()
```

---

## 💡 Ejemplos de uso diario

```yaml
# Jugador normal
/balance
/pay Alex 250
/vault bank balance
/vault bank deposit 1000
/vault withdraw 500
/vault history
/loan request 10000

# Admin
/eco give Alex 100000
/eco take Alex 5000
/eco set Alex 0
/eco reset Alex
/vault top gems
/vault resetbalances confirm
/vault offlinepay refund 42
/vault reload
```
