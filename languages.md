---
title: Languages / i18n
description: 11 idiomas oficiales soportados en Vault v2.1.0 (en, es, pt, de, fr, nl, pl, ru, hi, zh_CN, zh_TW). Cómo cambiar `config.language`, estructura de messages_xx.yml y traducción custom.
---

# 🌍 Languages / i18n (v2.1.0)

Vault v2.1.0 viene con 11 archivos de traducción oficiales dentro de `plugins/Vault/messages/`. El lenguaje activo se controla con una sola clave en `config.yml`.

---

## 1. Los 11 idiomas soportados

| Código (poner en `language:`) | Idioma | Archivo físico | Mantenedor / Notas |
| :--- | :--- | :--- | :--- |
| `en` | 🇬🇧 English (US/UK) | `messages_en.yml` | Idioma base / referencia. Si falta una key en cualquier otro yaml, fallback al `en`. |
| `es` | 🇪🇸 Español (ES/LA) | `messages_es.yml` | Incluye comandos alias `dinero`, `pagar`, `cofre`, `retirar`, `historial`, `prestamo`. |
| `pt` | 🇵🇹 Português (PT/BR) | `messages_pt.yml` | BR compat. Preset locale recomendado: `"pt-BR"`. |
| `de` | 🇩🇪 Deutsch | `messages_de.yml` | Preset locale recomendado: `"eu"` (1.000,00). |
| `fr` | 🇫🇷 Français | `messages_fr.yml` | Preset locale recomendado: `"fr"` (1 000,00). |
| `nl` | 🇳🇱 Nederlands | `messages_nl.yml` | Locale preset `"eu"` (punt miles, coma decimal). |
| `pl` | 🇵🇱 Polski | `messages_pl.yml` | Locale preset `"eu"`. |
| `ru` | 🇷🇺 Русский | `messages_ru.yml` | Cyrillic OK; símbolo ₽ por defecto si lo cambias en `currency.symbol`. |
| `hi` | 🇮🇳 हिन्दी | `messages_hi.yml` | Locale preset `"in"` (1,00,000.00 / lakh grouping). |
| `zh_CN` | 🇨🇳 简体中文 | `messages_zh_CN.yml` | Simplified Chinese. Locale `us`-style (1,000.00). |
| `zh_TW` | 🇹🇼 繁體中文 | `messages_zh_TW.yml` | Traditional Chinese (Taiwan / HK). |

---

## 2. Cambiar el idioma activo

Edita `plugins/Vault/config.yml`:

```yaml
# --------------
# config.yml
# --------------
plugin_version: v2.1.0
language: es           # ← PON AQUÍ EL CÓDIGO
```

Guarda y ejecuta **cualquiera** de los 3 métodos para recargar:

| Método | Comando | ¿Recarga messages_xx.yml? | ¿Relee config.yml? |
| :--- | :--- | :---: | :---: |
| ✅ Recarga específica de Vault | `/vault reload` | Sí | Sí |
| ⚠️ Reload global de Spigot | `/reload confirm` | Sí | Sí (no recomendado, rompe timers de préstamos) |
| 🔄 Full restart | Parar y volver a arrancar | Sí | Sí (más seguro) |

Verás en consola algo como:
```
[Vault] Locale: es  → messages_es.yml cargado   (74 keys)
[Vault] Fallback:    messages_en.yml cargado    (74 keys, para missing keys)
```

> **Nota sobre fallback**: si una clave está mal transcrita o no existe en tu `messages_es.yml`, el plugin usa la que haya en `messages_en.yml` para no mostrar **Missing translation: cmd.common.xxx**.

---

## 3. Estructura típica de `messages_xx.yml`

Archivo base `messages_en.yml` (resumen de las secciones):

```yaml
prefix: "&6&l[Vault] &r"

cmd:
  common:
    only_players: "&cThis command can only be used in-game."
    invalid_amount: "&cInvalid amount."
    positive_only: "&cAmount must be positive (> 0)."
    insufficient_funds: "&cInsufficient funds."
  balance:
    self: "&7Your balance: &a{amount}"
    other: "&7{player}'s balance: &a{amount}"
  pay:
    usage: "&7Usage: &e/pay <player> <amount>"
    sent: "&aYou sent {amount} &ato &e{player}&a."
    received: "&e{from} &asent you {amount}&a."
  vault:
    no_permission: "&cNo permission. Required: vault.admin"

bank:
  balance:
    self_header: "&6=== Your Accounts ==="
    self_wallet:  "&7Wallet: &f{wallet}"
    self_bank:    "&7Bank:   &f{bank}"
    self_total:   "&7Total:  &a{total}"
    self_interest: "&2Next interest: +{interest_next} &8({interest_pct}% / {interest_min}m)"
    self_tax:     "&4Next tax: -{tax_next} &8(>{tax_threshold} at {tax_pct}% / {tax_min}m)"

note:
  withdraw:
    usage: "&7/vault withdraw <amount> [currency]"
    success: "&aWithdrew {amount} &a({currency}) as a physical note."

loan:
  menu_title: "&8Loans"
  request_title: "&8Request Loan"
  defaulted: "&cYour loan #%id% is DEFAULTED. Repay to clear the effects."

history:
  chat:
    header_top:    "&6================"
    header_title:  "&eTransaction History  &7({page}/{pages})"
    header_bottom: "&6================"
    line_format:   "&8{time} &f{type} {dir}{amount}"
    footer:        "&6================"
```

---

## 4. Placeholders de traducción (`{key}`)

Dentro de cada `messages_xx.yml` puedes usar llaves `{ }` que el plugin reemplaza **en runtime**. Son **sintaxis propia de Vault**, no PlaceholderAPI.

| Ejemplo de uso | Se reemplaza por |
| :--- | :--- |
| `{amount}` | Salida de `economy.format(valor)` (incluye símbolo, locale, espacio). |
| `{player}` | Nombre del jugador objetivo. |
| `{from}` / `{to}` | Remitente / destinatario en un pay. |
| `{page}` / `{pages}` | Paginación (vaultop, history, top). |
| `{wallet}` / `{bank}` / `{total}` | En los mensajes de bank balance. |
| `{currency}` | Id de la moneda (default, gems, ...) en withdraw note. |
| `{id}` | Id de préstamo o id de offline-pay. |

---

## 5. Crear tu propia traducción (custom language)

Paso a paso para añadir `messages_it.yml` (italiano, no incluido):

1. Copia el idioma base:
   ```
   copies plugins/Vault/messages/messages_en.yml a plugins/Vault/messages/messages_it.yml
   ```
   (PowerShell: `Copy-Item ...`)

2. Edita `messages_it.yml` y traduce los valores a la derecha de `:`. **No cambies las keys de la izquierda**. ✅:
   ```yaml
   # OK: traducir VALUE
   cmd.common.only_players: "&cQuesto comando si usa solo nel gioco."
   # ❌ MAL: NO cambies la KEY (la parte izquierda de los :)
   # cmd.common.solo_giocatori: ...
   ```

3. Ahora dile a `config.yml` que quieres ese idioma:
   ```yaml
   language: it
   ```

4. Ejecuta `/vault reload`. Si todo va bien verás:
   ```
   [Vault] Locale: it  → messages_it.yml loaded  (74/74 keys)
   ```
   Si sale `(68/74 keys, 6 falling back to en)` significa que 6 keys faltan y están cogiendo el texto inglés — revisa typos.

5. (Opcional) Ajusta también `currency.locale` para que los separadores concuerden:
   ```yaml
   currency:
     symbol: "€"
     position: suffix
     locale: "it-IT"   # → 1.234,56 €
   ```

---

## 6. Colores (`&0` … `&f`, `&l`, `&n`, `&k`)

Vault usa el antiguo **color code de Bukkit** con `&`. También admite **hex codes de Paper** (`&#RRGGBB` si tu servidor es Paper 1.16.5+).

Lista rápida (pon `&` + carácter):

| Código | Color | Código | Estilo |
| :--- | :--- | :--- | :--- |
| `&0` | Negro | `&k` | Obfuscado (caótico) |
| `&1` | Azul oscuro | `&l` | **Negrita** |
| `&2` | Verde oscuro | `&m` | ~~Tachado~~ |
| `&3` | Cian oscuro | `&n` | Subrayado |
| `&4` | Rojo oscuro | `&o` | Cursiva |
| `&5` | Morado | `&r` | Reset (quita color/estilo) |
| `&6` | Dorado | | |
| `&7` | Gris claro | | |
| `&8` | Gris oscuro | | |
| `&9` | Azul | | |
| `&a` | Verde | | |
| `&b` | Cian | | |
| `&c` | Rojo | | |
| `&d` | Rosa | | |
| `&e` | Amarillo | | |
| `&f` | Blanco | | |

Ejemplo:
```yaml
plugin:
  reloaded: "&a✔ Vault reloaded &7(language: &e{lang}&7)"
```

---

## 7. Checklist: cambiar idioma de EN → ES (rápido)

```yaml
# config.yml
language: es

currency:
  symbol: "€"
  position: suffix
  space: true
  locale: "eu"     # 1.234,56 €
```

```
/vault reload
/eco give TuNombre 1234.56
/balance
```

Deberías ver: `Tu balance: 1.234,56 €` — enhorabuena, i18n funcionando.
