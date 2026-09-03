---
title: FAQ básica para principiantes
description: Preguntas frecuentes al instalar Vault 2.1 por primera vez: moneda, MySQL, Vault.jar, permisos.
---

# FAQ: conceptos básicos

## ¿Necesito el plugin Vault clásico (`Vault.jar`)?

**No.** Vault 2.1 **ya contiene internamente** la interfaz `net.milkbowl.vault.economy.Economy`. Cualquier plugin que dependa de Vault (ShopGUIPlus, Jobs, JobsReborn, AuctionHouse...) detectará la API automáticamente. De hecho, si tienes ambos, desactiva el antiguo para evitar conflictos de registro `Economy`.

## ¿Puedo usar MySQL en lugar de YAML?

Sí. Edita `config.yml`:

```yaml
storage:
  use_mysql: true
  mysql:
    host: localhost
    port: 3306
    database: vault
    username: root
    password: "tu_contraseña"
    pool_size: 10
```

Al reiniciar, `Database.ensureSchema()` crea **automáticamente** las tablas `vault_balances`, `vault_world_balances`, `vault_transactions` y `vault_charge_requests`. No necesitas ejecutar SQL a mano.

## ¿Cómo cambio el idioma de los mensajes?

En `config.yml`:
```yaml
language: es     # Idiomas disponibles: en, es, fr, de, nl, pl, pt, ru, zh_CN, zh_TW, hi
```
Guarda y `/vault reload`. Los textos se toman de `messages/messages_es.yml`. Puedes editar ese archivo para personalizar.

## ¿Puedo tener más de una moneda?

Sí. En `config.yml` define la sección `currencies`:
```yaml
currencies:
  default:
    symbol: "$"
    position: suffix
  gems:
    symbol: "💎"
    position: suffix
    space: false
```
La primera (o la marcada con `default: true`) es la que usan plugins externos a través de la API Vault legacy. Los balances de las demás monedas se guardan en `balances.yml` (no en MySQL en esta versión).

## ¿Por qué no veo el saldo de otros mundos?

Asegúrate de activar **saldos separados por mundo**:
```yaml
world_balances:
  separate_worlds:
    - world_nether
    - world_the_end
```
Solo los mundos que aparezcan aquí tendrán su propio saldo. Los demás comparten el global.

## ¿Cómo actualizo sin perder los saldos?

Vault 2.x guarda todo en `balances.yml` + `bank_balances.yml` (o tablas MySQL si usas ese backend). **Simplemente sustituye el JAR y reinicia** — los formatos de archivo son estables y backward-compatible.

Si haces una migración grande, haz backup de `plugins/Vault/` y, si usas MySQL, ejecuta `mysqldump vault` antes.

## ¿/eco y /vault son lo mismo?

No, se complementan:
- **`/eco`** — administración pura (give/take/set/reset/top). Requiere `vault.eco` (OP por defecto).
- **`/vault`** — menú principal, reload, update, bank, loan, withdraw, history, offlinepay, import.
- **`/eco top`** y **`/vault top`** usan exactamente el mismo `TopCacheService`.

## Mi servidor está en offline-mode. ¿Funcionan los pagos a jugadores desconocidos?

Sí, activa:
```yaml
offline-uuid-fallback: true
```
Entonces `/pay PlayerAhoraDesconocido 100` generará el UUID en modo offline y podrá cobrarlo al entrar (gracias a `OfflinePayQueueService`). Si lo dejas en `false`, los pagos a nombres nunca vistos se rechazan con `pay.player_offline`.
