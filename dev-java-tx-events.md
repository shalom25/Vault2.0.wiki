---
title: Transaction Logs & Events
description: Registrar transacciones con TransactionLogService y escuchar eventos usando TxRecord.Builder y tipos TxType en Vault 2.1.0.
---

# Transaction Logs & Events

Sistema de auditoría transaccional con `TransactionLogService`, eventos custom y `TxRecord.Builder`.

## TransactionLogService

Servicio singleton para grabar transacciones en JSON diario + MySQL.

```java
import net.milkbowl.vault.services.transaction.TransactionLogService;
import net.milkbowl.vault.services.transaction.TxRecord;
import net.milkbowl.vault.services.transaction.TxType;

@Service
public class MiServicio {

    private final TransactionLogService tx;

    public MiServicio(TransactionLogService tx) {
        this.tx = tx;
    }

    public void grabarTransferencia(UUID from, UUID to, double amount, String currency) {
        TxRecord record = TxRecord.builder()
            .type(TxType.TRANSFER)
            .fromUuid(from)
            .toUuid(to)
            .amount(new BigDecimal(amount))
            .currency(currency)
            .reason("Pago manual")
            .timestamp(System.currentTimeMillis())
            .build();

        tx.record(record); // Persistido de forma asíncrona
    }
}
```

## TxType

Enumerado con todos los tipos de transacción soportados:

| TxType | Descripción |
|---|---|
| `DEPOSIT` | Ingreso por /deposit o admin |
| `WITHDRAW` | Retiro por /withdraw o admin |
| `TRANSFER` | Pago /pay entre jugadores |
| `PAY_PENDING` | Pago offline pendiente |
| `PAY_PENDING_CLAIMED` | Pago reclamado al conectar |
| `CHARGE_REQUEST` | Cobro pendiente (solicitud) |
| `CHARGE_PAID` | Cobro aprobado |
| `BANK_DEPOSIT` | Depósito en banco GUI |
| `BANK_WITHDRAW` | Retiro de banco GUI |
| `INTEREST` | Interés del banco (crédito) |
| `TAX` | Impuesto al movimiento (debito) |
| `NOTE_ISSUED` | Billete físico creado |
| `NOTE_REDEEMED` | Billete canjeado |
| `NOTE_DUPE_DETECTED` | Intento de duplicado HMAC |
| `LOAN_GRANTED` | Préstamo otorgado |
| `LOAN_PAYMENT` | Cuota pagada |
| `LOAN_DEFAULT` | Préstamo en mora |
| `LOAN_EFFECT_APPLIED` | Efecto de mora activado |
| `ECO_GIVE` | `/eco give` |
| `ECO_TAKE` | `/eco take` |
| `ECO_SET` | `/eco set` |
| `ECO_RESET` | `/eco reset` |
| `IMPORT_FROM_ESSENTIALS` | Importación Essentials |
| `WORLD_TRANSFER` | Transferencia inter-mundo |
| `ADMIN_ADJUSTMENT` | Ajuste manual admin |

## TxRecord.Builder

```java
// Ejemplo completo: préstamo con cuota
TxRecord prestamo = TxRecord.builder()
    .type(TxType.LOAN_GRANTED)
    .fromUuid(UUID_ZERO)           // Desde el sistema
    .toUuid(prestatario.getUniqueId())
    .amount(new BigDecimal("5000.00"))
    .currency("coins")
    .reason("Préstamo personal - 12 cuotas")
    .extra(extra -> extra
        .put("loan_id", loan.getId())
        .put("installments", 12)
        .put("interest_rate_pct", 15.5)
    )
    .metadata(meta -> meta
        .world("survival")
        .server("srv01")
        .plugin("MiPluginAutorizador")
        .ipAddress("192.168.1.45")
    )
    .timestamp(System.currentTimeMillis())
    .build();

tx.record(prestamo);
```

Campos `extra` y `metadata` son `Map<String, Object>` y se serializan a JSON libremente.

## Escuchar Eventos

Vault lanza eventos `TransactionEvent` para canal EventBus.

### TransactionEvent

```java
import net.milkbowl.vault.api.events.TransactionEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MiListener implements Listener {

    @EventHandler
    public void onTransaccion(TransactionEvent event) {
        TxRecord tx = event.getTxRecord();

        // Filtro por tipo:
        if (tx.type() == TxType.NOTE_DUPE_DETECTED) {
            Player admin = Bukkit.getPlayer(tx.toUuid());
            if (admin != null) {
                admin.sendMessage("&c⚠ Billete fraudulento detectado!");
            }
            return;
        }

        // Log a Discord por webhook (tus propios hooks):
        if (tx.type() == TxType.TRANSFER && tx.amount().doubleValue() > 100_000) {
            DiscordWebhook.send(tx.toString());
        }

        // Cancelar (soporta Cancellable):
        if (tx.type() == TxType.TRANSFER && esBlacklist(tx.toUuid())) {
            event.setCancelled(true);
            event.setCancelReason("Destino en lista negra");
        }
    }
}
```

### Register en Plugin

```java
@Override
public void onEnable() {
    getServer().getPluginManager().registerEvents(new MiListener(), this);
}
```

## Tipos de Eventos Específicos

| Evento | Fires |
|---|---|
| `BankDepositEvent` | Depósito en GUI banco |
| `BankWithdrawEvent` | Retiro en GUI banco |
| `LoanGrantedEvent` | Préstamo aprobado |
| `LoanPaymentEvent` | Cuota pagada |
| `NoteIssuedEvent` | Billete creado |
| `NoteRedeemedEvent` | Billete canjeado |
| `ChargeRequestedEvent` | Cobro pendiente creado |
| `ChargePaidEvent` | Cobro pagado |
| `OfflinePayQueuedEvent` | Pago offline en cola |
| `OfflinePayClaimedEvent` | Pago offline reclamado |
| `BalanceChangeEvent` | Cualquier cambio de balance |

### Ejemplo: Tax sobre Transferencia

```java
import net.milkbowl.vault.api.events.BalanceChangeEvent;

@EventHandler
public void impuestoTransferencia(BalanceChangeEvent event) {
    if (!event.isWithdraw()) return;

    double monto = event.getAmount();
    double impuesto = monto * 0.02;   // 2%

    // Aplica impuesto
    SimpleEconomy eco = MiPlugin.getEconomy();
    eco.depositPlayer(
        Bukkit.getOfflinePlayer(UUID.fromString("00000000-0000-0000-0000-000000000000")),
        impuesto
    );
}
```

## Consultas Historial (TransactionLogService)

```java
// Últimas 20 transacciones de un jugador
List<TxRecord> ultimas = tx.lastN(player.getUniqueId(), 20);

// Filtrado + paginado (para GUI 45 slots)
Page<TxRecord> pagina = tx.query()
    .where(player = player.getUniqueId())
    .where(type = TxType.TRANSFER)
    .orderByDesc("timestamp")
    .page(1, 45);   // 45 items para GUI paginada

pagina.items().forEach(System.out::println);
pagina.totalPages();
```

## Consistencia

- El evento `TransactionEvent` es **antes** de persistir. Cancelar evita grabar en log.
- `tx.record()` es asíncrono, no bloquea.
- JSON diario se escribe en `plugins/Vault/logs/yyyy-MM-dd.json`.
- MySQL almacena en tabla `vault_transactions` (si `use_mysql: true`).
