---
title: Banco (/vault bank)
description: Saldo bancario independiente con GUI, depósitos/retiros, interés periódico e impuesto progresivo sobre grandes fortunas.
---

# Banco (`/vault bank`)

El banco introduce un **segundo saldo independiente** por jugador (almacenado en `bank_balances.yml`) separado del monedero. Los jugadores pueden depositar fondos para generar interés o retirarlos cuando los necesiten.

## Acceso al banco

Se abre desde:
- **Slot 13 🏦 Banco** del menú principal `/vault` (VaultMenuService.java:79-97, material `GOLD_BLOCK`)
- Comando `/vault bank`

La GUI la gestiona `BankMenuService` con un inventario de **45 slots**.

## Layout de la GUI

| Slot | Material             | Función                                     |
|------|----------------------|---------------------------------------------|
| 10   | Chest                | **Wallet** — Saldo en monedero              |
| 13   | Ender Chest          | **Bank** — Saldo depositado en banco        |
| 16   | Beacon               | **Total** — Suma wallet + bank              |
| 20   | Hopper               | **Deposit** — Flujo de chat para depósito   |
| 22   | Papel                | **Info** — Resumen interés/impuesto         |
| 24   | Dispenser/Dropper    | **Withdraw** — Flujo de chat para retiro    |
| 30-33| Green Stained Glass  | Quick picks **depósito** (10/25/50/75%)     |
| 39-42| Red Stained Glass    | Quick picks **retiro** (10/25/50/100%)      |

### Quick picks con Shift ×10

Los 4 botones de porcentaje se comportan distinto al pulsar **Shift + Click** (BankMenuService.java:270-280):

| Quick pick | Click normal | Shift click |
|------------|-------------|-------------|
| QP1 (10%)  | 10% × monto | 100% (10×)  |
| QP2 (25%)  | 25%         | 250%        |
| QP3 (50%)  | 50%         | 500%        |
| QP4 (75/100) | 75% depósito / 100% retiro | Monedero/banco completo |

Los quick picks usan `niceRound()` para redondear a múltiplos agradables (5 / 10 / 100 / 1.000 / 10.000 / 100.000 / 1.000.000...).

## Transacciones bancarias

Cada operación registra un `TxType` en el log de transacciones (BankService.java:85-106):

- `BANK_DEPOSIT` — Al depositar: retira del wallet → suma al bank_balance
- `BANK_WITHDRAW` — Al retirar: resta del bank_balance → ingresa en wallet

El archivo `bank_balances.yml` guarda un mapa `balances.<UUID>: valor` y opcionalmente `teams.<teamId>` para bancos de equipo. Se persiste con `save()` tras cada operación.

## Configuración interés e impuesto

```yaml
bank:
  interest:
    enabled: true
    every_minutes: 60
    percent_per_period: 0.5
  tax:
    enabled: false
    every_minutes: 180
    threshold: 1000000
    percent_per_period: 0.1
```

### Interés (`applyInterest`)

Scheduler **asíncrono** (`runTaskTimerAsynchronously`) que aplica `percent_per_period%` sobre el **bank_balance completo** cada `every_minutes` minutos. Registra `TxType.INTEREST` por cada jugador con saldo > 0.

Si `enabled: false`, no se programa ninguna tarea independientemente del porcentaje.

### Impuesto progresivo (`applyTax`)

Solo aplica a la **parte del saldo ESTRICTAMENTE POR ENCIMA DEL THRESHOLD**. Ejemplo:
- threshold = 1.000.000 ; balance = 1.500.000
- **Se tributa únicamente 500.000 × 0,1% = 500**

Registra `TxType.TAX` y resta del bank_balance.
