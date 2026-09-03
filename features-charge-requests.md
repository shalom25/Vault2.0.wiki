---
title: Cobros clickables (charge requests)
description: Solicitudes de pago clickables enviadas por chat, persistencia en MySQL o memoria, y límite max_on_join al login.
---

# Cobros clickables (Charge requests)

A diferencia del **pago directo** (el emisor envía dinero), el **charge request** (solicitud de cobro) envía al objetivo un mensaje clickable para que **él** haga el pago. Útil para tiendas, eventos o que un novato pida dinero sin tocar el comando `/pay`.

Se inicia desde:
- Submenú jugador → **Charge** (Redstone) → flujo chat para introducir monto
- O vía API interna `ChargeRequestService.startRequest(sender, target)`

## Flujo de cobro online

Si el receptor está conectado, recibe un `TextComponent` spigot con:
- `ClickEvent.Action.RUN_COMMAND` → `/pay <solicitante> <monto>`
- `HoverEvent.Action.SHOW_TEXT` → detalles

El solicitante ve confirmación `pay.request.sent`; si el destinatario pulsa y tiene dinero suficiente, la `TxRecord` se graba como `CHARGE_PAID`.

## Persistencia de cobros offline

Si el receptor está desconectado, la petición NO se pierde. El almacenamiento elegido depende de `storage.use_mysql`:

| Modo            | Almacén                                    | Clase / tabla                     |
|-----------------|-------------------------------------------|-----------------------------------|
| Sin MySQL       | `ConcurrentHashMap<String,List<PendingRequest>>` en RAM (se pierde al reiniciar) | `pendingByRecipient` |
| Con MySQL       | Tabla `vault_charge_requests` en disco    | `Database.addChargeRequest()`     |

```sql
vault_charge_requests
├── id            BIGINT PK AUTO_INCREMENT
├── recipient     VARCHAR(16)
├── sender        VARCHAR(16)
├── amount        DECIMAL(19,4)
└── created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   INDEX idx_vcr_recipient(recipient)
```

Cuando se habilita MySQL y la escritura falla por SQLException, hay **fallback silencioso a memoria** para no perder la petición.

## Entrega al hacer login: `max_on_join`

`PlayerJoinEvent` → `ChargeRequestService.onJoin()` entrega los cobros pendientes pero **nunca más de `pay_pending.max_on_join`** por sesión:

```yaml
pay_pending:
  max_on_join: 5   # 5 cobros por login máximo
```

Si hay más pendientes:
- Modo memoria: los N primeros se eliminan; el resto se re-inserta en `pendingByRecipient`
- Modo MySQL: se borran de la tabla solo los `fetchAndDeletePendingRequests(recipient, limit)` entregados; los demás esperan al próximo login

Para cada cobro entregado el jugador ve:
```
Tienes 12 cobro(s) pendiente(s).
[Mostrando 5/12 - el resto llegará en tu siguiente conexión]
[Cobro] Pulsa AQUÍ para pagar $ 500 a TiendaNPC
```

## Cancelación y chat input

Durante la introducción del monto por chat (antes de enviar la solicitud):
- Escribir `cancel` o `cancelar` aborta (configurable: `pay.prompt.cancel_words`)
- Se aplican los límites `pay_limits.min / max` — bypass con `vault.pay.bypass_*`

El comando `/pay cancel` (y alias cancelar) cancela directamente la sesión activa.
