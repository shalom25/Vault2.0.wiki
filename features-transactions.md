---
title: Registro de transacciones
description: Sistema de log de transacciones con 24 tipos TxType, DAO dual archivo/MySQL, JSON logs diarios e interfaz /vault history paginada.
---

# Registro de transacciones

`TransactionLogService` registra cada operación económica del plugin. Usa una arquitectura de cola asíncrona con anti-duplicados y soporta dos backends de persistencia: **archivo YAML** (`FileTxDAO`) o **MySQL** (`MySqlTxDAO`).

## `TxType` enum — 24 valores reales

Definidos en `TxType.java`:

| Categoría        | Valores                                                                 |
|------------------|-------------------------------------------------------------------------|
| Pagos jugador    | `PLAYER_PAY`, `CHARGE_PAID`                                            |
| Admin            | `ADMIN_SET`, `ADMIN_ADD`, `ADMIN_REMOVE`, `ADMIN_RESET`                |
| Monedero         | `DEPOSIT`, `WITHDRAW`                                                  |
| Billetes         | `NOTE_WITHDRAW`, `NOTE_REDEEM`                                         |
| Offline Pay      | `OFFLINE_PAY_SENT`, `OFFLINE_PAY_CLAIMED`, `OFFLINE_PAY_REFUNDED`     |
| Banco            | `BANK_DEPOSIT`, `BANK_WITHDRAW`, `INTEREST`, `TAX`                     |
| Préstamos        | `LOAN_DISBURSE`, `LOAN_REPAY`, `LOAN_DEFAULT`, `LOAN_COLLATERAL_SEIZED`|
| Equipos          | `TEAM_DEPOSIT`, `TEAM_WITHDRAW`, `TEAM_DISBAND_REFUND`                 |

Cada `TxRecord` lleva campos: `txId`, `serial`, `instantMs`, `txType`, `currencyId`, `fromUuid`, `toUuid`, `amount`, `worldName`, `metadata` (Map clave/valor).

## Arquitectura de escritura asíncrona

```
record(r) → antiDupeWindow → pending queue (ConcurrentLinkedDeque)
                                    ↓ (flush cada 5s * 20 ticks o al alcanzar batchSize=500)
                           TransactionLogFlusher thread
                                    ↓
                      ┌────────────────────────────────┐
                      │  insertBatch dao (File/MySQL)   │
                      └────────────────────────────────┘
                                    ↓
                           DailyJsonLogWriter
```

- **Anti-dupe window**: `AntiDupeWindow` basado en `serial` + `txId`. Los duplicados disparan `fireDupe()` (los suscriptores incluyen Discord webhook).
- **Batch size**: 500 registros; al llegar a este umbral se fuerza un flush inmediato.
- **Thread dedicado**: `VaultTxFlusher` (SingleThreadExecutor, daemon).
- **Retry**: si falla la escritura a DAO, los registros se re-encolan por el frente para reintentar después.

## Backends de persistencia

### FileTxDAO (archivos YAML)

Persistencia local sin dependencias. Útil para backups, desarrollo o servidores pequeños.

### MySqlTxDAO (MySQL)

Requiere `storage.use_mysql: true`. Tabla creada automáticamente por `Database.ensureSchema()`:

```sql
CREATE TABLE IF NOT EXISTS vault_transactions (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  tx_id VARCHAR(64) UNIQUE,
  serial BIGINT UNIQUE,
  ts TIMESTAMP,
  tx_type VARCHAR(32),
  currency_id VARCHAR(32) DEFAULT 'default',
  from_uuid CHAR(36),
  to_uuid CHAR(36),
  amount DECIMAL(19,4),
  world_name VARCHAR(64),
  metadata_json TEXT
);
```

Índices automáticos: `idx_vt_from`, `idx_vt_to`, `idx_vt_ts`, `idx_vt_currency`.

## JSON logs diarios

`DailyJsonLogWriter` crea un archivo por día en `plugins/Vault/logs/daily-yyyy-MM-dd.json`:
```json
{"txId":"...","serial":42,"txType":"PLAYER_PAY","from":"...","to":"...","amount":100.0,...}
```

Un nuevo fichero se abre automáticamente al cruzar la medianoche. Cada batch del flusher se concatena al día en curso.

## Historial GUI: `/vault history`

Permiso `vault.history` (por defecto `true`). Abre `HistoryMenuService` con inventario de **54 slots** y **45 transacciones por página**:

| Slot  | Función                             |
|-------|-------------------------------------|
| 0-44  | Ítems FILLED_MAP / MAP por transacción |
| 45    | Anterior página                     |
| 49    | Info (página / total)               |
| 50    | Cerrar                              |
| 53    | Siguiente página                    |

Cada ítem muestra:
- Color/título según sentido: entrada (+), salida (-), neutro (admin set)
- Lore con txId (12 chars), from/to, mundo, fecha `dd/MM/yyyy HH:mm`, metadata
- Placeholder `%sign%` `%amount%` `%currency%` `%txid%` `%time%`

## Tabla `vault_charge_requests` (MySQL)

Independiente del log, almacena cobros pendientes para jugadores desconectados:

```sql
CREATE TABLE IF NOT EXISTS vault_charge_requests (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  recipient VARCHAR(16),
  sender VARCHAR(16),
  amount DECIMAL(19,4),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_vcr_recipient (recipient)
);
```
