---
title: MySQL
description: Configuración de almacenamiento MySQL en Vault 2.1.0: tablas vault_balances, vault_world_balances, vault_charge_requests, pool de conexiones y operaciones asíncronas.
---

# MySQL (Storage)

Vault 2.1.0 soporta almacenamiento en MySQL con pool de conexiones HikariCP y operaciones 100% asíncronas.

## Habilitar MySQL

```yaml
# config.yml
storage:
  use_mysql: true

  mysql:
    host: "localhost
    port: 3306
    database: "minecraft"
    username: "root"
    password: "passw0rd"
    table_prefix: "vault_"
    pool_size: 10
    use_ssl: false
    connection_timeout: 30000
    idle_timeout: 600000
    max_lifetime: 1800000
```

## Tablas Creadas Automáticamente

### Tabla `vault_balances` (Global por moneda

| Columna | Tipo | Descripción |
|---|---|---|
| `uuid` | `VARCHAR(36) | UUID del jugador (PK, junto a currency) |
| `currency` | `VARCHAR(32)` | Identificador de moneda |
| `balance` | `DECIMAL(28,8)` | Balance actual |

```sql
CREATE TABLE IF NOT EXISTS vault_balances (
    uuid VARCHAR(36) NOT NULL,
    currency VARCHAR(32) NOT NULL DEFAULT 'coins',
    balance DECIMAL(28,8) NOT NULL DEFAULT 0.00000000,
    PRIMARY KEY (uuid, currency),
    INDEX idx_uuid (uuid),
    INDEX idx_currency (currency)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Tabla `vault_world_balances` (Multi-mundo)

| Columna | Tipo | Descripción |
|---|---|---|
| `world` | `VARCHAR(64)` | Nombre del mundo |
| `uuid` | `VARCHAR(36)` | UUID del jugador |
| `currency` | `VARCHAR(32)` | Identificador de moneda |
| `balance` | `DECIMAL(28,8)` | Balance por mundo |

```sql
CREATE TABLE IF NOT EXISTS vault_world_balances (
    world VARCHAR(64) NOT NULL,
    uuid VARCHAR(36) NOT NULL,
    currency VARCHAR(32) NOT NULL DEFAULT 'coins',
    balance DECIMAL(28,8) NOT NULL DEFAULT 0.00000000,
    PRIMARY KEY (world, uuid, currency)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Tabla `vault_charge_requests` (Cobros pendientes)

| Columna | Tipo |
|---|---|
| `id` | `BIGINT AUTO_INCREMENT PK` |
| `from_uuid` | `VARCHAR(36)` |
| `to_uuid` | `VARCHAR(36)` |
| `amount` | `DECIMAL(28,8)` |
| `reason` | `VARCHAR(255)` |
| `currency` | `VARCHAR(32)` |
| `created_at` | `BIGINT` (epoch ms) |
| `expires_at` | `BIGINT` |
| `status` | `VARCHAR(16)` (PENDING/PAID/EXPIRED) |

```sql
CREATE TABLE IF NOT EXISTS vault_charge_requests (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    from_uuid VARCHAR(36) NOT NULL,
    to_uuid VARCHAR(36) NOT NULL,
    amount DECIMAL(28,8) NOT NULL,
    reason VARCHAR(255),
    currency VARCHAR(32) NOT NULL DEFAULT 'coins',
    created_at BIGINT NOT NULL,
    expires_at BIGINT NOT NULL,
    status VARCHAR(16) NOT NULL DEFAULT 'PENDING',
    INDEX idx_to_status (to_uuid, status),
    INDEX idx_expires (expires_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

## Pool de Conexiones (HikariCP)

Tamaño recomendado `pool_size` según núcleos:

| Núcleos CPU | pool_size recomendado |
|---|---|
| 2 | 6 |
| 4 | 10 |
| 8 | 16 |
| 16+ | 24 |

## Ciclo de Vida (onEnable / onDisable)

```java
// onEnable → Asíncrono, no bloquea tick

@Override
public void onEnable() {
    // 1. HikariDataSource en scheduler asíncrono
    this.asyncExecutor.execute(() -> {
        hikariDataSource = setupHikari(config);
        runFlywayMigrations(hikariDataSource);
        bulkLoadAllBalances();  // SELECT * FROM vault_balances
    });
}

// onDisable → Snapshot RAM → Bulk UPDATE

@Override
public void onDisable() {
    // Cerrar todo asíncronamente con timeout seguro:
    snapshotAllCurrencyDataToMySQL();
    hikariDataSource.close();
    asyncExecutor.shutdown();
    asyncExecutor.awaitTermination(5, TimeUnit.SECONDS);
}
```

## Bulk Loads al Inicio

```java
// Carga bulk evita N+1 queries por jugador:
private CompletableFuture<Void> bulkLoadAllBalances() {
    return CompletableFuture.runAsync(() -> {
        try (Connection conn = hikariDataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(
                 "SELECT uuid, currency, balance FROM vault_balances");
             ResultSet rs = ps.executeQuery()) {

            while (rs.next()) {
                UUID uuid = UUID.fromString(rs.getString("uuid"));
                String currency = rs.getString("currency");
                BigDecimal balance = rs.getBigDecimal("balance");
                currencyDataCache.put(uuid, currency, balance);
            }
        }
    }, asyncExecutor);
}
```

## Write-Behind Cache

```yaml
storage:
  write_behind: true
  flush_interval_ticks: 6000   # cada 5 min
  dirty_queue_size: 1000            # o al acumular 1000 cambios
```

```java
// Cada deposito/retiro marca dirty → flush periódico:
public void markDirty(UUID uuid, String currency) {
    dirtySet.add(new Pair<>(uuid, currency));
    if (dirtySet.size() >= dirty_queue_size) {
        flushDirtyBatch();
    }
}
```

## Transacciones ACID

```java
public void transfer(UUID from, UUID to, BigDecimal amount, String currency) {
    try (Connection conn = hikariDataSource.getConnection()) {
        conn.setAutoCommit(false);
        try {
            updateBalance(conn, from, currency, amount.negate());
            updateBalance(conn, to,   currency, amount);
            conn.commit();
        } catch (SQLException e) {
            conn.rollback();
            throw e;
        }
    }
}
```

## Failover a YAML

Si MySQL falla en tiempo de ejecución, Vault entra en **modo YAML temporal**:

```
[Vault] ⚠ MySQL desconectado. Activando fallback YAML (solo lectura)
[Vault] Reconectando en 30s...
```

## Verificación

```
/vault admin storage
---
Storage: MySQL (HikariCP)
  ✓ Activo: 10/10 conexiones
  ✓ Tablas: 3/3 OK
  ✓ Ultimo flush: 2s ago (dirty: 45)
  ✓ Write-behind: 6000 ticks
```
