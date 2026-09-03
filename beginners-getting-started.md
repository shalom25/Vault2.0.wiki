---
title: Guía de inicio rápido
description: Primeros pasos con Vault 2.1. Instalación, comandos básicos /balance /pay /eco y estructura de carpetas.
---

# Guía de inicio rápido

Vault 2.1 es un plugin de economía interno compatible con la API Vault clásica (**no necesitas Vault.jar**). Incluye saldos, pagos, banco con interés, préstamos, billetes físicos, top jugadores, multi-mundo y multi-moneda.

## 1. Instalación

1. **Descarga** `vault-2.1.0-java17.jar` (o `java21.jar` si tu servidor usa Java 21)
2. Ponlo en la carpeta `plugins/` de tu servidor
3. Reinicia el servidor
4. Comprueba la consola — deberías ver:
   ```
   [Vault] Enabling Vault v2.1.0
   [Vault] Internal economy loaded — YAML storage
   ```
   (o `MySQL storage` si activaste `storage.use_mysql: true`)

### Dependencias opcionales (softdepend)

- **PlaceholderAPI** → habilita placeholders como `%vault_balance_formatted%`
- **SkinsRestorer** → cabezas con skin correcto en el menú `/pay`
- **LuckPerms** → mejor gestión de permisos (no obligatorio)

## 2. Carpetas y archivos creados

Al primer arranque se genera `plugins/Vault/`:

| Archivo                  | Función                                                                 |
|--------------------------|-------------------------------------------------------------------------|
| `config.yml`             | Ajustes generales, moneda, banco, préstamos, discord, multi-mundo      |
| `balances.yml`           | Saldos de los jugadores (almacenamiento YAML)                          |
| `bank_balances.yml`      | Saldos bancarios independientes                                        |
| `messages/`              | 11 archivos `messages_xx.yml` de idiomas (en, es, fr, de... hi)        |
| `logs/daily-YYYY-MM-DD.json` | Log JSON diario con todas las transacciones                         |
| `offline_pay_queue.yml`  | Pagos pendientes a jugadores desconectados                              |
| `redeemed_notes.yml`     | IDs de billetes físicos ya canjeados (anti-dupe)                       |
| `.note-secret.dat`       | Clave HMAC de 32 bytes (oculta) — NO LA BORRES (rompe todos los billetes) |
| `loans.yml`              | Préstamos activos/pagados/defaulted                                    |

## 3. Comandos básicos para jugadores

```
/balance        (alias /bal /dinero)   → Ver tu saldo
/pay            → Abrir menú de pagos con cabezas
/pay <jugador> <monto>  → Pagar directamente
/vault withdraw <monto> → Sacar billetes físicos de papel
/vault bank     → Abrir menú del banco (depositar / retirar / interés)
/vault history  → GUI historial de tus transacciones (45 por página)
/vault top / /vaultop [pag] → Ranking de jugadores más ricos
/loan  | /vault loan      → Solicitar préstamo / pagar cuota / ver estado
```

## 4. Comandos de administración

```
/vault reload              → Recarga config + messages (sin reiniciar)
/vault update              → Comprueba updates disponibles
/eco give <j> <cant>       → Dar dinero (ADMIN)
/eco take <j> <cant>       → Quitar dinero (ADMIN)
/eco set <j> <cant>        → Establecer saldo exacto (ADMIN)
/eco reset <j>             → Poner saldo a 0 (ADMIN)
/vault offlinepay list     → Ver pagos offline pendientes
/vault offlinepay refund <id> → Reembolsar un pago offline
/vault import essentials   → Importar saldos desde Essentials (si existe)
```

## 5. Permisos rápidos

| Permiso                | Default | Qué hace                                             |
|------------------------|---------|------------------------------------------------------|
| `vault.balance`        | true    | Usar `/balance`                                      |
| `vault.pay`            | true    | Usar `/pay` completo + menú                          |
| `vault.loan`           | true    | Solicitar y pagar préstamos                          |
| `vault.withdraw`       | true    | Retirar billetes `/vault withdraw`                   |
| `vault.history`        | true    | Ver su propio `/vault history`                       |
| `vault.eco`            | op      | `/eco` completo (give/take/set/reset)                |
| `vault.top` / `vault.eco.top` | true    | Ranking                                         |
| `vault.offlinepay.view`| op      | Listar pagos offline                                 |
| `vault.offlinepay.refund`| op    | Reembolsar pagos offline                             |
| `vault.admin`          | op      | `/vault` completo                                    |

## 6. Configurar la moneda en 1 minuto

Edita `config.yml`:

```yaml
language: es                    # Idioma para mensajes y embeds Discord
currency:
  symbol: "€"
  position: suffix              # "100 €"
  space: true
  locale: "eu"                  # Separadores: 1.000,00 (estilo europeo)
  abbreviate:
    decimals: 1
    suffix: {k: "k", m: "M", b: "B", t: "T"}
```

Guarda y ejecuta **`/vault reload`** — listo.
