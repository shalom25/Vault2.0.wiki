---
title: Interés del banco no se aplica
description: Checklist cuando los jugadores no reciben INTEREST. enabled, percent, every_minutes, saldo=0, scheduler asíncrono parado.
---

# FAQ: interés del banco desactivado / no llega

Esperabas que al banco se le aplicara interés cada hora y no sucede. Aquí el checklist por orden de probabilidad.

## 1. `bank.interest.enabled: false` — master switch

```yaml
bank:
  interest:
    enabled: true     # ← este es el interruptor general
    every_minutes: 60
    percent_per_period: 0.5
```

Aunque `percent_per_period` sea > 0, **`BankService.start()` no programa la tarea si `enabled` es `false`** (BankService.java:119-125):
```java
boolean interestEnabled = isInterestEnabled();
if (interestEnabled && interestPct > 0 && interestMinutes > 0) {
    // schedule runTaskTimerAsynchronously
}
```
Con `enabled: false` nada de esto ocurre.

## 2. `percent_per_period` es 0 o negativo

Mismo guardia: `interestPct > 0`. Si lo tienes a 0 (para pruebas) la tarea no se programa.

## 3. `every_minutes` es 0

Guardia: `interestMinutes = Math.max(1L, config.getLong(...))`. Internamente se fuerza a 1; pero si lo pusiste muy alto (1440 = 1 día) creerás que no funciona hasta que pase 24h.

## 4. El balance bancario del jugador es 0

Dentro de `applyInterest()`:
```java
for (Map.Entry<UUID, Double> e : bankBalances.entrySet()) {
    double bal = sanitize(e.getValue());
    if (bal <= 0) continue; // ← se salta al siguiente
    ...
}
```
A un jugador con `bank_balance = 0` **nunca** se le aplicará interés aunque el resto esté perfecto. Debe haber depositado algo antes. `/vault bank` → **Deposit**.

## 5. No se guardó el bank balance

`BankService.depositBank(uuid, amount)` escribe en `bank_balances.yml`:
```java
bankBalances.merge(uuid, amount, ...); save();
```

Si el archivo no se escribe por permisos (ver FAQ instalación), al reiniciar vuelve a 0 y el punto 4 se activa. Mira la hora de modificación de `bank_balances.yml`.

## 6. Scheduler asíncrono cancelado o plugin deshabilitado

`interestTask` se guarda en un `volatile BukkitTask`. Si hay un excepción no controlada en algún plugin que mata al hilo async de Bukkit, la tarea no vuelve a ejecutarse.

**Diagnóstico rápido**:
- Pasa 1 minuto y haz `/vault reload` (recrea todos los servicios).
- Si tras el reload sí empieza a funcionar, es que la tarea se paró. Busca warnings en el log de la última hora.

## 7. TAX confundido con INTEREST

Ambos schedulers son independientes:
```yaml
bank:
  interest: { ... }  # ← da dinero al jugador
  tax:      { ... }  # ← QUITA dinero por encima de bank.tax.threshold
```
Si confundes ambos, pensaste que iba a ganar y terminó perdiendo. Revisa `/vault history` buscando `TxType.TAX` o `TxType.INTEREST`. El GUI de banco (slot SLOT_INFO slot 22) muestra el próximo interés/impuesto formateado.

## 8. Interés sí llega pero es ínfimo

Fórmula: `interés = bankBal × percent_per_period / 100`.

Con `percent_per_period: 0.5`:
- Bank = 100 → interés = **0.5**
- Bank = 1.000 → interés = **5**
- Bank = 1.000.000 → interés = **5.000**

Si esperabas 5% y pusiste 0.5 (0,5%) es normal. Súbelo a `percent_per_period: 5`.
