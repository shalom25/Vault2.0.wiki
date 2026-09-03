---
title: Changelog v2.1.0
description: Lista completa de novedades, fixes y cambios de Vault 2.1.0 comparado con la versión anterior v1.7.1.
---

# Changelog Vault

## Versión 2.1.0

Fecha de lanzamiento: **Q3 2025** | Build dual: Java 17 (legacy) + Java 21 (modern) | Plataforma: Modrinth `rj9SgaYL`

### ✅ Nuevas características

- ✅ **Sistema Bancario GUI**: Menú banco completo con comandos, interés diario configurable e impuesto por movimiento.
- ✅ **Billetes físicos con PDC + HMAC anti-dupe**: Items físicos firmados con HMAC-SHA256 (5 campos) y parse i18n en 11 idiomas.
- ✅ **Historial de transacciones GUI**: `/vault history` paginado con 45 slots por página, almacenamiento JSON diario y tabla MySQL.
- ✅ **Comando /eco admin + caché asíncrono /baltop**: `give / take / set / reset` con caché en memoria + rebuild asíncrono.
- ✅ **Multi-moneda**: `balances.yml` con definición de N monedas (coins, gems, tokens, etc.), símbolo y formato individual.
- ✅ **Multi-mundo MySQL**: Tabla `vault_world_balances` con balances aislados por mundo + herencia configurable.
- ✅ **Pagos offline + cobros pendientes**: `/pay` en cola hasta conexión del destinatario, tabla `vault_charge_requests`.
- ✅ **Préstamos YAML (loans.yml)**: Cuotas, tasa de interés, default effects al no pagar, cobro automático.
- ✅ **Discord Webhooks embeds**: 11 idiomas con imágenes, colores y placeholders personalizados.
- ✅ **11 idiomas**: messages_en/es/pt/fr/de/it/ru/zh/ja/ko/ar.yml con lint i18n estricto.
- ✅ **PlaceholderAPI 25+ placeholders**: balance, formatted, fixed, commas, short, top, top_name, top_amount, ecobalance<0-8>dp.
- ✅ **SkinsRestorer cabezas GUI /pay**: Cabezas con skin real vía reflection legacy 1.8 y live profile premium/no-premium.
- ✅ **Essentials import**: `/vault import essentials` desde EssentialsX / Essentials 2.x.
- ✅ **Offline UUID fallback**: Modo premium/no-premium compatible, UUID crack detectado correctamente.
- ✅ **Update checker Modrinth**: ID `rj9SgaYL`, canal release/beta/alpha, comprobación asíncrona cada 12h.
- ✅ **Dual Java build**:
  - **Legacy**: Java 17, soporta Minecraft 1.8.8 – 1.20.4.
  - **Modern**: Java 21, soporta Minecraft 1.20.5 – 1.21+.

### 🔧 Cambios internos

- Refactor `VaultPlugin.getEconomyProvider()` → interfaz moderna `SimpleEconomy` además de `Economy` legacy.
- Write-behind cache de 6000 ticks + pool HikariCP (MySQL pool_size configurable).
- `TransactionLogService` con builder `TxRecord.builder()` y 25 `TxType`.
- HikariCP connections `vault_balances`, `vault_world_balances`, `vault_charge_requests`, `vault_transactions`.
- FlywayDB migrations para upgrades incremental de schema.
- Services auto-inject (`@Service` annotation) por reflection en `onEnable`.

### 🧪 Mejoras de rendimiento

- Balances cargados en bulk al boot (`SELECT * FROM vault_balances` una sola vez).
- Flush dirty batches en vez de query por cada operación.
- /baltop asíncrono, no bloquea tick principal en modo 10k+ jugadores.
- `Messages.prefixed()` usa cache por locale, sin regenerar strings cada tick.

### 🛡 Seguridad

- HMAC billetes con nonce UUID único (anti-replay).
- Sanitización ChatInput (XSS chat color exploit) usando `ChatInputSanitizer`.
- Webhook Discord HMAC signature opcional (secret compartido).
- Checksum SHA512 en el updater Modrinth antes de mover JAR.

---

## Versión anterior: v1.7.1 (LTS)

### ✅ Fixes incluidos en 1.7.1 (backportados)

| Fix | Descripción |
|---|---|
| **NaN balances** | `Double.NaN` en `format()` por Locale incompatible → usado `BigDecimal.valueOf()` sanitizado. |
| **ChatInputSanitizer** | Permite color codes (§6) pero bloquea §§, §k§k, null bytes y exploits de consola (sendMessage). |
| **Locale Currency Format** | `NumberFormat` con `Locale.getDefault()` correcto, no siempre US; fallback si símbolo falta en Locale. |
| **getOfflinePlayer asíncrono** | Evita timeout de Mojang API en onJoin con cache offline. |

---

## Upgrade path 1.7.1 → 2.1.0

```
1. Haz backup completo de plugins/Vault/ + DB si MySQL
2. Instala Vault-2.1.0-legacy.jar o -modern.jar según tu Java
3. Inicia el servidor
4. Los archivos se migran automáticamente:
     - config.yml      → nuevos keys con comentarios
     - balances.yml    → formato multi-moneda (auto-migración V1→V2)
     - messages_es.yml → keys i18n nuevas
5. Ejecuta: /vault verify  → OK: 9 checks passed
6. Ejecuta: /vault import essentials  (si venías de Essentials)
```

## Migraciones de Base de Datos (2.1.0)

| Archivo Flyway | Aplica a |
|---|---|
| `V1__init.sql` | Tablas vacías |
| `V2__add_world_balances.sql` | Crea `vault_world_balances` |
| `V3__add_charge_requests.sql` | Crea `vault_charge_requests` |
| `V4__add_transactions.sql` | Crea `vault_transactions` 45-slots log |
| `V5__add_loans.sql` | Crea `vault_loans` + `vault_loan_payments` |

## Breaking changes 1.x → 2.x

- ⚠ `Economy#getBalance(Player)` sigue funcionando, pero `SimpleEconomy#getBalance(OfflinePlayer)` es el path nuevo.
- ⚠ Las monedas ya no son solo "Vault.Economy": hay N monedas en balances.yml.
- ⚠ Los billetes de Vault 1.x no tienen firma HMAC y se invalidan al cambiar hmac.secret. Usa `/vault notes migrate`.
- ⚠ `plugin.yml` ahora declara `softdepend: LuckPerms, SkinsRestorer, PlaceholderAPI, Skript`.
