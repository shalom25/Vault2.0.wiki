---
title: Pagos offline
description: Cola de pagos pendientes para jugadores desconectados con entrega automática al login, comandos de reembolso y logs OFFLINE_PAY_*.
---

# Pagos offline (`OfflinePayQueueService`)

Al enviar un `/pay <jugador> <monto>` a un jugador desconectado y `offline-uuid-fallback: true`, en lugar de rechazar la operación, **se descuenta el dinero del emisor inmediatamente** y el pago queda en cola para entregarse cuando el receptor se conecte.

Permisos de administración:
- `vault.offlinepay.view` — Listar la cola (`/vault offlinepay list`, por defecto `op`)
- `vault.offlinepay.refund` — Reembolsar un pago (`/vault offlinepay refund <id>`, por defecto `op`)

## Funcionamiento interno

`OfflinePayQueueService` mantiene:

| Estructura                | Tipo            | Clave              | Valor            |
|---------------------------|-----------------|--------------------|------------------|
| `queueById`               | ConcurrentHashMap| `id:Long`          | `QueuedPay`      |
| `byToUuid`                | ConcurrentHashMap| `to:UUID`          | `List<QueuedPay>`|
| `idSeq`                   | AtomicLong      | —                  | ID autoincremental |

Persistencia en `plugins/Vault/offline_pay_queue.yml`:
```yaml
pending:
  7:
    currency: default
    from: 9b2b...
    from_name: Notch
    to: 550e...
    to_name: Player123
    amount: 250.0
    created_at_ms: 1700000000000
    note: "Deuda semana pasada"
```

### Flujo de encolado

1. `PayCommand` detecta receptor offline + `offline-uuid-fallback: true`
2. `SimpleEconomy.withdrawPlayer(...)` retira inmediatamente del emisor con `TxType.OFFLINE_PAY_SENT` y metadata `queue_id=<id>`
3. `OfflinePayQueueService.queuePay()` genera `QueuedPay` con ID numérico secuencial
4. Mensaje al emisor: `Pago de $ 250 en cola para Player123 (ID #7). Se entregará cuando entre.`

### Entrega automática al conectarse

Al `PlayerJoinEvent`:
```java
Bukkit.getScheduler().runTask(plugin, () -> deliverFor(p));
```

`deliverFor()` itera todos los pagos pendientes del UUID y por cada uno:
- `economy.depositPlayer(...)` con `TxType.OFFLINE_PAY_CLAIMED` y nota "from <emisor>"
- Elimina el registro de `queueById` y `byToUuid`
- Al finalizar guarda el YAML y envía: `Tienes N pago(s) pendiente(s) entregado(s).`

## Comandos admin

### `/vault offlinepay list`
Devuelve todos los pagos pendientes ordenados por `createdAtMs DESC` (más recientes primero). Cada entrada muestra ID, emisor, receptor, moneda, monto, fecha y nota si la hay.

### `/vault offlinepay refund <id>`
Reembolsa el pago concreto al emisor:
1. `queueById.remove(id)` y limpia de `byToUuid`
2. `economy.depositPlayer()` → `TxType.OFFLINE_PAY_REFUNDED` con motivo `refund queue id=<id>`
3. Persiste el YAML actualizado

## Tipos de transacción asociados

| Evento                        | TxType                  |
|-------------------------------|-------------------------|
| Pago puesto en cola (retiro emisor) | `OFFLINE_PAY_SENT`     |
| Receptor reclama al entrar    | `OFFLINE_PAY_CLAIMED`   |
| Admin reembolsa               | `OFFLINE_PAY_REFUNDED`  |
