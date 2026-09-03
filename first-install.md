---
title: First Install
description: Requisitos (Java 17/21, Spigot 1.8.8+), instalación paso a paso, colocación del JAR, primer arranque, comprobación PlaceholderAPI y MySQL.
---

# 🚀 First Install

Sigue estos pasos para montar **Vault v2.1.0** desde cero en tu servidor Spigot / Paper / Purpur.

---

## ✅ Requisitos mínimos

| Capa | Requisito | Rango soportado | Nota |
| :--- | :--- | :--- | :--- |
| ☕ Java | JDK / JRE | **17 LTS** o **21 LTS** | El JAR se distribuye en dos sabores: `vault-2.1.0-java17.jar` y `vault-2.1.0-java21.jar`. No mezcles versiones. |
| 📦 Server | Spigot / Paper / Purpur / Folia | **1.8.8 – 1.21.x** | `api-version: 1.13` en plugin.yml, pero el plugin shimpea handlers para 1.8.8. |
| 🔌 SoftDepends | LuckPerms, PlaceholderAPI, SkinsRestorer | (cualquier stable) | No son obligatorios; si están presentes Vault se integra auto. |
| 🗄️ Base de datos | YAML (default) / MySQL 8.0+ / MariaDB 10.6+ | opcional | MySQL requiere `storage.use_mysql: true` y un esquema + usuario con privilegios `CREATE / INSERT / SELECT / UPDATE / DELETE`. |
| 💾 RAM heap | Recomendado mínimo | **1 GB** para MySQL activo | HikariCP pool por defecto = 10 conexiones. |

---

## 📥 Instalación (paso a paso)

1. **Elige el JAR correcto**
   - Para servidores Java 17 → `vault-2.1.0-java17.jar`
   - Para servidores Java 21 → `vault-2.1.0-java21.jar`

2. **Apaga el servidor** y coloca el JAR en tu carpeta `plugins/`:
   ```
   my_server/
   ├── spigot-1.21.1.jar
   ├── plugins/
   │   ├── PlaceholderAPI/
   │   ├── LuckPerms/
   │   └── Vault/           ← se crea en el primer arranque
   │   └── vault-2.1.0-java21.jar   ← PEGA AQUÍ
   └── ...
   ```

3. **(Opcional) Instala plugins vecinos** para activar integraciones:
   - `PlaceholderAPI.jar` → habilita `%vault_balance_formatted%`, etc.
   - `SkinsRestorer.jar`  → las cabezas en `/pay` funcionan aunque el servidor esté en modo offline.
   - `LuckPerms.jar`      → para gestionar los permisos `vault.*` cómodamente.

4. **Arranca el servidor**. Verás por consola:
   ```
   [Vault] ========================================
   [Vault]   Vault v2.1.0 (Java 21 build)
   [Vault]   Internal economy + Vault API bridge
   [Vault] ========================================
   [Vault] Locale: en  → messages_en.yml cargado
   [Vault] Storage: YAML  (balances.yml)
   [Vault] PlaceholderAPI detected → registered 40+ placeholders
   [Vault] SkinsRestorer detected → enabled head resolution
   [Vault] Update check: latest = v2.1.0  (you are up to date)
   ```

5. **Apaga y edita `plugins/Vault/config.yml`** con tus valores (ver [Config Reference →](/wiki/config-reference)).

6. **Vuelve a arrancar** y ejecuta desde el juego o consola:
   ```
   /eco give TuNombre 10000
   /balance
   ```

---

## 🔧 Primer arranque: archivos generados

El primer `/reload confirm` o primer boot crea dentro de `plugins/Vault/`:

```yaml
# Estructura por defecto (v2.1.0)
config.yml                  # Ajustes generales, moneda, storage, loans, bank, discord
balances.yml                # Almacenamiento YAML de balances (cuando use_mysql: false)
bank.yml                    # Balances del sistema bancario (bank_balance por UUID)
loans.yml                   # Préstamos activos / cerrados (YamlLoanStorage)
transactions/               # Carpeta con logs JSON diarios (DailyJsonLogWriter)
    ├── 2026-09-02.json
    └── ...
messages/
    ├── messages_en.yml
    ├── messages_es.yml
    ├── messages_pt.yml
    ├── messages_de.yml
    ├── messages_fr.yml
    ├── messages_nl.yml
    ├── messages_pl.yml
    ├── messages_ru.yml
    ├── messages_hi.yml
    ├── messages_zh_CN.yml
    └── messages_zh_TW.yml
```

---

## ✅ Comprobación post-instalación

Ejecuta esta checklist en el juego (con OP o `vault.admin`):

| Paso | Comando | Resultado esperado |
| :--- | :--- | :--- |
| 1 | `/balance` | Muestra `Your balance: 0.00 $` |
| 2 | `/eco give Steve 5000` | `Steve +5000.00 $ (admin give)` |
| 3 | `/pay Steve 1000` | Si Steve está online, le llegan 1000 al instante |
| 4 | `/vault top` | `#1 Steve 5000.00 $` |
| 5 | `/vault bank deposit 3000` | `Deposited: 3000.00 $` |
| 6 | `/vault bank balance` | `Wallet: 3000.00 $ · Bank: 3000.00 $ · Total: 6000.00 $` |
| 7 | `/vault withdraw 500` | Recibes un papel (PhysicalNote) en el inventario |
| 8 | `/vault reload` | `Vault reloaded (language: en)` |

Si todo funciona → pasa a configurar [Config Reference →](/wiki/config-reference) y elige tu idioma en [Languages →](/wiki/languages).

---

## ⚙️ Activar MySQL (opcional)

Edita `config.yml`:

```yaml
storage:
  use_mysql: true
  mysql:
    host: db.miserver.com
    port: 3306
    database: vault_prod
    username: vault_user
    password: "TuContraseñaSegura123!"
    pool_size: 10
```

Reinicia y busca en log: `Vault: MySQL connection pool OK (10 idle)`. Si ves **SQLException** revisa credenciales, firewall y que el esquema exista (el plugin **no crea** la base de datos; sí crea las tablas `balances` y `tx_log`).
