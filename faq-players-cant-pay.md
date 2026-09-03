---
title: Los jugadores no pueden pagar
description: Diagnóstico paso a paso por qué /pay no funciona: permisos, límites, jugador offline, saldo insuficiente, modo chat cancel.
---

# FAQ: jugadores no pueden pagar (`/pay`)

## 1. `pay.no_permission` al escribir `/pay`

El jugador no tiene el permiso `vault.pay`.

**Comprueba con LuckPerms (ejemplo)**:
```
/lp user Notch info
/lp group default permission set vault.pay true
/lp group default permission set vault.balance true
/lp group default permission set vault.loan true
```

Por defecto en `plugin.yml` vienen:
```yaml
vault.balance: default=true
vault.pay:     default=true
vault.loan:    default=true
```
Si tu plugin de permisos sobreescribe `default: true` → debes reasignarlos manualmente.

## 2. `pay.invalid_amount` al escribir el monto

El monto no se parseó como double positivo. `ChatInputSanitizer.parsePositiveDouble` rechaza:
- Negativos (`/pay Notch -100`)
- Cero
- Caracteres no numéricos (`/pay Notch cien`)
- Dobles separadores decimales (`/pay Notch 1.5.7`)

## 3. `pay.amount_too_small` / `pay.amount_too_large`

Se violaron los límites globales:

```yaml
pay_limits:
  min: 1
  max: 100000
```

`PayCommand.java:110-116` compara sin bypass primero. Para que un rango de usuarios ignore los límites:
- `vault.pay.bypass_min` → ignora el mínimo
- `vault.pay.bypass_max` → ignora el máximo
- El Charge flow también acepta el comodín `vault.pay.bypass_limits`

## 4. `pay.not_enough_money`

El emisor no tiene suficiente saldo en ese mundo/moneda. El chequeo ocurre DESPUÉS de los límites:

```java
double senderBalance = se.getBalance(cid, player, worldName);
if (senderBalance < amount) { player.sendMessage("pay.not_enough_money"); return; }
```

Usa `/balance` para verificar. Si usas multi-mundo, comprueba que estén en el mundo correcto y no en uno separado.

## 5. `pay.player_offline` al pagar a alguien desconectado

Hay 2 escenarios:

### Escenario A — receptor desconocido + `offline-uuid-fallback: false`
Respuesta directa: el jugador jamás se ha visto y la config prohíbe UUIDs offline. Solución: `config.yml → offline-uuid-fallback: true`.

### Escenario B — receptor visto pero desconectado
`PayCommand.java:158` comprueba:
```java
if (!(economy instanceof SimpleEconomy) || offlinePay == null) {
    player.sendMessage("pay.player_offline"); return;
}
```
Si estás usando backend MySQL y la inyección de `OfflinePayQueueService` falló en `VaultPlugin.onEnable()`, este mensaje aparece. Comprueba el log de arranque por errores previos.

## 6. El menú `/pay` no abre o no muestra cabezas

Causas típicas:
- `pay_menu.size` no es múltiplo de 9 → el servicio lo fuerza a 27.
- Tamaño demasiado pequeño y no caben jugadores → en el main loop se corta al alcanzar `size`.
- Jugadores con `hide from player list` (Essentials vanish) siguen apareciendo en `Bukkit.getOnlinePlayers()`; haz `/pay <nombre>` directo si no lo ves.
- SkinsRestorer no instalado → las cabezas caen al fallback `setOwningPlayer` de Bukkit (skin Steve/Alex).

## 7. Modo chat se queda colgado y no acepta cantidades

Un flujo de `ChargeRequestService` o préstamos sigue abierto. Escribe **`cancel`** o **`cancelar`** (palabras configurables en `pay.prompt.cancel_words`) y reintenta.

Otra vía: el jugador salió del servidor sin cerrar la ventana y al volver sigue en `awaitingAmount`. Escribe `/pay cancel` para limpiar.
