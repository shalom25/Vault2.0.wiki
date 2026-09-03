---
title: Pago entre jugadores (/pay)
description: Sistema de pagos directos entre jugadores con menú GUI interactivo, límites configurables, pagos offline y cobros (charge requests).
---

# Pago entre jugadores (`/pay`)

El comando `/pay` (alias: `/pagar`) permite transferir dinero entre jugadores de forma directa o mediante un menú GUI interactivo. Integra skins de **SkinsRestorer** para mostrar cabezas personalizadas en el menú.

## Formas de uso

### 1. Pago directo por comando

```
/pay <jugador> <monto> [nota]
```

Transfiere dinero instantáneamente al jugador objetivo si está conectado. Si el jugador está desconectado y `offline-uuid-fallback: true`, el pago se encola como **pago offline** (ver sección correspondiente).

**Permisos aplicables**:
- `vault.pay` — Habilita el uso general de `/pay` (por defecto: `true`)
- `vault.pay.bypass_min` — Ignora el límite mínimo (por defecto: `op`)
- `vault.pay.bypass_max` — Ignora el límite máximo (por defecto: `op`)

### 2. Menú principal (`/pay` sin argumentos)

Ejecuta `/pay` solo para abrir el menú que lista a todos los jugadores conectados como **cabezas de jugador** (`PLAYER_HEAD`). El tamaño del inventario se configura en `pay_menu.size` (múltiplo de 9, por defecto 27).

La resolución de skins de cabezas se realiza en este orden (PayMenuService.java:92):
1. `GameProfile` en vivo del jugador (reflection)
2. `PlayerProfile` API moderna
3. **SkinsRestorer API** — Si el plugin está instalado, extrae textura/firma del skin del jugador
4. Fallback `setOwningPlayer` / `setOwner` legacy

Con `pay_menu.show_self: false` (por defecto) tu propia cabeza se excluye de la lista.

### 3. Submenú por jugador (`/pay <jugador>`)

Al hacer clic en una cabeza o ejecutar `/pay Notch`, se abre un submenú de 9 slots con 4 acciones (PayMenuService.java:424-477):

| Slot | Ítem         | Acción                                      |
|------|--------------|---------------------------------------------|
| 1    | Esmeralda    | **Pay** — Abre menú de Quick Pay            |
| 3    | Papel        | **View balance** — Ver saldo del objetivo   |
| 5    | Redstone     | **Charge** — Solicitar cobro (clickable)    |
| 7    | Lingote oro  | **Loan** — Acceso directo al menú préstamos |

### 4. Quick Pay y cobro por chat

Después de seleccionar **Pay** o **Charge**, el plugin entra en modo de entrada por chat. Escribe el monto y pulsa Enter. Para cancelar escribe `cancel` o `cancelar` (configurable en `pay.prompt.cancel_words`).

Los límites `pay_limits.min` (1) y `pay_limits.max` (100000) se aplican en la entrada del chat y en el comando directo. Los permisos `bypass_min` / `bypass_max` (o el comodín `vault.pay.bypass_limits`) los ignoran.

## Límites de pago

En `config.yml`:

```yaml
pay_limits:
  min: 1
  max: 100000
```

Si el valor es `≤ 0`, el límite queda deshabilitado. Los errores `pay.amount_too_small` / `pay.amount_too_large` usan placeholders `%min%` / `%max%` formateados con el símbolo de moneda.

## Cobros (Charge requests)

Al elegir **Charge** en el submenú, el plugin envía al receptor un **mensaje clickable con `RUN_COMMAND`**:
```
/pay <solicitante> <monto>
```

Si el receptor está desconectado, la petición se almacena:
- **En memoria** (`pendingByRecipient`) si no hay MySQL
- **En tabla MySQL `vault_charge_requests`** si `storage.use_mysql: true`

Al hacer login se entregan `pay_pending.max_on_join: 5` peticiones como máximo; el resto permanece en cola para la siguiente conexión.
