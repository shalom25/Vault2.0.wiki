---
title: Multi-currency
description: Configura múltiples monedas (default + gems + tokens) en Vault v2.1.0 — herencia de symbol/position/space/locale/abbreviate, orden de la moneda default, y ejemplos reales con comandos /vault withdraw, /eco give y PlaceholderAPI multi-moneda.
---

# 💎 Multi-currency (v2.1+)

A partir de Vault 2.1.0 puedes definir varias monedas simultáneamente dentro de `currencies:`. La moneda `default` (la primera o la que se llame literalmente `default`) es la que consume la API legacy de Vault para plugins de terceros (ShopGUIPlus, Jobs Reborn, etc.). Las demás monedas (gems, tokens, coins_pvp…) son **específicas de Vault** y sólo se manejan a través de sus comandos y placeholders.

---

## 1. Estructura mínima

```yaml
# config.yml
currencies:
  default:
    symbol: "$"
    position: suffix
    space: true
  gems:
    symbol: "💎"
    position: suffix
    space: false
```

Esto genera:

| Id moneda | Símbolo | Resultado ejemplo |
| :--- | :--- | :--- |
| `default` | `$` | `1.234,56 $` |
| `gems` | `💎` | `12💎` |

Si la sección `currencies:` está **totalmente comentada / eliminada**, el plugin vuelve al modo moneda única y usa directamente `currency.*` (el bloque superior).

---

## 2. Reglas de herencia (fallback)

Cada moneda secundaria **no necesita repetir todas las claves**. Lo que no declares en `currencies.<id>.*` cae hacia arriba al bloque genérico `currency.*`.

```yaml
currency:                          # fallback padre
  symbol: "$"
  position: suffix
  space: true
  locale: "eu"
  abbreviate:
    decimals: 1
    suffix: {k: "k", m: "m", b: "b", t: "t"}

currencies:
  default:                          # hereda TODO de currency.*
    symbol: "$"
    position: suffix
    space: true

  gems:
    symbol: "💎"                    # solo override de symbol + locale
    position: suffix                # (el resto cae a currency.* → space:true, abbreviate decimals:1)
    space: false
    locale: "us"
    abbreviate:
      decimals: 0                   # override: 0 decimales en abreviatura
      suffix: {k: "K", m: "M", b: "B", t: "T"}

  vip_tokens:
    symbol: "🪙"                     # TODO lo demás (position, space, locale, abbreviate)
                                     # se hereda de currency.*
```

Tabla de la herencia resultante:

| Moneda | position | space | locale | abbreviate.decimals |
| :--- | :--- | :--- | :--- | :--- |
| `default` | `suffix` (explícito) | `true` (explícito) | `eu` (heredado) | `1` (heredado) |
| `gems` | `suffix` (explícito) | `false` (explícito) | `us` (explícito) | `0` (override) |
| `vip_tokens` | `suffix` (heredado) | `true` (heredado) | `eu` (heredado) | `1` (heredado) |

---

## 3. ¿Qué se guarda dónde? (almacenamiento)

| Moneda | YAML `balances.yml` | MySQL `balances` table |
| :--- | :--- | :--- |
| `default` | ✅ `currencies.default.balances.<uuid>: 1234.56` | ✅ columna `balance_double` por `(uuid, currency_id = 'default')` |
| `gems`, `vip_tokens`, etc. | ✅ `currencies.gems.balances.<uuid>: 77` | ❌ **No se guardan en MySQL en v2.1**. Permanecen sólo en YAML (próxima release). |
| `bank_balance` | `bank.yml` por UUID | ❌ siempre YAML. |

Por tanto en v2.1 **recomendamos guardar tu moneda principal en `default`** (es la única que vive en MySQL) y usar secundarias para recompensas/eventos a pequeña escala que no requieran escala masiva.

---

## 4. Comandos que aceptan `<currencyId>`

Algunos comandos aceptan un argumento final opcional con el id de moneda:

```yaml
# Dar 500 gems (no "default") al jugador
/eco give Alex 500 gems
/eco take  Alex 50 gems

# Quitar todas las gems
/eco set Alex 0 gems
/eco reset Alex gems

# Retirar una PhysicalNote de 50 gems
/vault withdraw 50 gems

# Top de la moneda gems
/vault top 1 gems

# Placeholders específicos (v2 Placeholder Expansion)
%vault2_balance_gems%               → 50  (raw)
%vault2_balance_formatted_gems%     → 50💎
%vault2_top_name_3_gems%            → 3º nombre del ranking gems
%vault2_top_amount_3_gems%          → 12,3K 💎
```

Si omites el `<currencyId>` el comando asume `default`.

---

## 5. Ejemplo completo: servidor con $ + Gems + PvP Tokens

```yaml
currency:
  symbol: "$"
  position: suffix
  space: true
  locale: "eu"
  abbreviate:
    decimals: 1
    suffix: {k: "k", m: "M", b: "B", t: "T"}

currencies:
  default:
    symbol: "$"
    position: suffix
    space: true
  gems:
    symbol: "💎"
    position: suffix
    space: false
    locale: "us"
    abbreviate:
      decimals: 0
      suffix: {k: "K", m: "Mio", b: "B", t: "T"}
  pvptokens:
    symbol: "🗡️"
    position: prefix
    space: true
    locale: "eu"
    abbreviate:
      decimals: 0
      suffix: {k: "K", m: "M", b: "B", t: "T"}
```

Salida renderizada:

| Valor en `default` | Formateado |
| :--- | :--- |
| `1234567.89` | `1.234.567,89 $` |
| `1500.0` | `1,5k $` |

| Valor en `gems` | Formateado |
| :--- | :--- |
| `42` | `42💎` |
| `1500` | `2K💎` |

| Valor en `pvptokens` | Formateado |
| :--- | :--- |
| `7` | `🗡️ 7` |
| `9800` | `🗡️ 10K` |

---

## 6. Placeholders multi-moneda (Vault2PlaceholderExpansion)

Cuando PlaceholderAPI está presente, cada `<cid>` definido en `currencies.<cid>` gana estos placeholders automáticamente:

```
%vault2_balance_<cid>%                  → raw amount
%vault2_balance_formatted_<cid>%        → eco.format(cid, amount)
%vault2_currency_symbol_<cid>%          → currencies.<cid>.symbol
%vault2_top_name_<n>_<cid>%             → jugador en posición n del ranking <cid>
%vault2_top_amount_<n>_<cid>%           → su balance formateado
%vault2_top_full_<n>_<cid>%             → línea completa: "n. Nombre  —  1,2k 💎"
```

Ej. `%vault2_balance_formatted_gems%` → `42💎`.
