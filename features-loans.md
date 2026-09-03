---
title: Préstamos (/loan y /vault loan)
description: Sistema de préstamos a jugadores con cuotas, interés automático, pagos fallidos y efectos por impago (defaulted).
---

# Préstamos (`/loan` y `/vault loan`)

Permite solicitar dinero prestado al servidor y devolverlo en cuotas. El cobro de cuotas se ejecuta de forma automática por el scheduler; el incumplimiento continuado marca el préstamo como `DEFAULTED` y aplica efectos de penalización.

## Comandos

- `/loan` (alias `/prestamo`) — Abre el menú GUI de préstamos (`LoanMenuService`)
- `/vault loan` — Acceso equivalente desde el comando principal
- `/vault cancel` — Cancela un flujo de chat en curso

Permiso: `vault.loan` (por defecto `true`). Config global `loans.enabled: false` deshabilita todo el módulo sin necesidad de permisos.

## Configuración `loans.yml` / config.yml

```yaml
loans:
  enabled: true
  max_active_per_player: 1      # préstamos simultáneos por jugador
  min_amount: 1
  max_amount: 100000
  min_installment: 1
  min_installment_by_amount:    # cuota mínima creciente según monto
    1000: 50
    5000: 250
  max_installments: 60
  default_interval_hours: 24    # horas entre cuotas (valor por defecto)
  charge_check_seconds: 60      # frecuencia scheduler de cobro
  max_missed_payments: 3        # pagos fallidos → DEFAULTED
  defaulted_effects:
    enabled: true
    refresh_seconds: 5          # reaplica efectos cada X segundos
    duration_seconds: 8
    effects:
      - "SLOW:1"                # lentitud (EFFECT_NAME:LEVEL 1-based)
      - "SLOW_DIGGING:1"        # fatiga minera
```

También se aceptan formatos legacy: `loans.installment_minimum_tiers` (map list) y `loans.minimum_installment_by_amount` (sección anidada). El `minimumInstallmentFor()` evalúa **todas las fuentes** y elige el máximo.

## Asistente de creación (chat flow)

`LoanService.openRequestFlow()` inicia una conversación por chat con estados `ConversationState` (LoanService.java:786-796):

```
ASK_AMOUNT → ASK_TYPE ── [total] → ASK_TOTAL_DELAY_HOURS → createLoan
                 │
                 └─ [cuotas/installments] → ASK_INSTALLMENTS_MODE ── [count/cantidad] → ASK_INSTALLMENTS
                                                                        └─ [amount/monto] → ASK_INSTALLMENT_AMOUNT
                                                                             ↓
                                                                      ASK_INTERVAL_HOURS → ASK_FIRST_DELAY_HOURS → createLoan
```

- **Modo total** — Un solo pago futuro (1 cuota). El jugador solo introduce el delay en horas.
- **Modo cuotas por N°** — Especifica cuántas cuotas; la cuota = monto / N.
- **Modo cuotas por $** — Especifica importe de cada cuota; N = ceil(monto / cuota).

Si `interval_hours ≤ 0` o `first_delay_hours ≤ 0` se usa el valor por defecto de config.

## Scheduler de cobro automático

Cada `charge_check_seconds` un `runTaskTimerAsynchronously` escanea préstamos activos y sincroniza al hilo principal para cargar saldos (LoanService.java:305-371):

1. Si `nextChargeAtMs ≤ now` intenta cobrar `installmentAmount` (o lo que quede)
2. Si hay saldo: cobra → `installmentsLeft--` → avanza `nextChargeAtMs += intervalMs`
3. Si NO hay saldo: `missedPayments++`
4. Al llegar a `max_missed_payments`: `status = DEFAULTED`

## Estados y tipos de transacción

`LoanStatus`: `ACTIVE` → `PAID` o `DEFAULTED`

| Evento                  | TxType                    |
|-------------------------|---------------------------|
| Desembolso inicial      | `LOAN_DISBURSE`           |
| Pago manual / cuota    | `LOAN_REPAY` (nótese que el cobro usa economy.withdraw normal) |
| Préstamo en mora       | `LOAN_DEFAULT`            |
| Embargo garantía       | `LOAN_COLLATERAL_SEIZED`  |

Al pagar manualmente (`/vault loan` → **Pay**) el jugador puede escribir el importe o `all` / `todo` para saldar la deuda completa.

## Efectos por DEFAULTED

Si `defaulted_effects.enabled: true` y el préstamo está en `DEFAULTED`, cada `refresh_seconds` se RE-aplican efectos al jugador online. El mapping de nombres legacy:

| Alias legacy   | Nombre moderno Minecraft    |
|----------------|-----------------------------|
| `SLOWNESS`     | `slowness`                  |
| `FATIGUE`      | `mining_fatigue`            |
| `FAST_DIGGING` | `haste`                     |
| `INCREASE_DAMAGE` | `strength`              |
| `HEAL`/`HARM`  | `instant_health` / `instant_damage` |
| etc.           | Resueltos por `legacyEffectKey()` |

Nivel de efectos en config es **1-based**; internamente resta 1 para convertirlo a `amplifier` 0-based de Bukkit.
