---
title: Currency Abbreviation
description: Abreviatura automática de balances grandes — decimals, suffix (k/m/b/t), cuándo se abrevia, thresholds (k=1000, m=1_000_000, etc.) y PlaceholderAPI %vault_eco_balance_short%.
---

# 🔢 Currency Abbreviation

Cuando un balance alcanza los **miles**, Vault puede abreviarlo automáticamente usando sufijos (`k`, `m`, `b`, `t`) en lugar de mostrar toda la cifra. Se usa sobre todo en leaderboards (Tablist, Scoreboards vía PlaceholderAPI) y en el placeholder `%vault_eco_balance_short%`.

---

## 1. Bloque `currency.abbreviate.*`

```yaml
currency:
  abbreviate:
    decimals: 1                 # decimales tras abreviar
    suffix:
      k: "k"                    # 10^3 = miles
      m: "m"                    # 10^6 = millones
      b: "b"                    # 10^9 = billones
      t: "t"                    # 10^12 = trillones
```

---

## 2. Regla de abreviatura (thresholds)

La función de abreviatura compara el valor absoluto con **1000**, **1 000 000**, **1 000 000 000**, **1 000 000 000 000** y elige el menor sufijo que pueda representar el número. Si es `< 1000` **no abrevia** y devuelve el número normal (con 2 decimales).

```
|value| < 1000            → sin abreviar  (formato normal)
|value| ≥ 1000            → k
|value| ≥ 1 000 000       → m
|value| ≥ 1 000 000 000   → b
|value| ≥ 1 000 000 000 000 → t
```

Fórmula: `valorMostrado = |value| / divisor` (redondeado a `abbreviate.decimals` decimales).

---

## 3. Ejemplos con `decimals: 1` y sufijos defaults

Sea `amount = X`, `suffix.k = "k"`, `suffix.m = "m"`, `suffix.b = "b"`, `suffix.t = "t"`:

| Valor original | Abreviado | Explicación |
| :--- | :--- | :--- |
| `500` | `500,00` | < 1000 → sin abreviar |
| `1 234` | `1,2 k` | 1234 / 1000 = 1,234 → 1,2 |
| `9 999` | `10,0 k` | 9999 / 1000 = 9,999 → 10,0 |
| `15 000` | `15,0 k` | |
| `123 456,78` | `123,5 k` | 123456,78 / 1000 = 123,45678 → 123,5 |
| `1 234 567,89` | `1,2 m` | 1 234 567,89 / 1e6 = 1,23456789 → 1,2 |
| `9 999 999` | `10,0 m` | |
| `987 654 321` | `987,7 m` | (aún < 1e9, por tanto sigue en m) |
| `1 500 000 000` | `1,5 b` | / 1e9 |
| `4 200 000 000 000` | `4,2 t` | / 1e12 |

---

## 4. Variar `abbreviate.decimals`

| Valor | `decimals: 0` | `decimals: 1` | `decimals: 2` |
| :--- | :--- | :--- | :--- |
| `1 234` | `1 k` | `1,2 k` | `1,23 k` |
| `1 234 567` | `1 m` | `1,2 m` | `1,23 m` |
| `987 654` | `988 k` | `987,7 k` | `987,65 k` |

Recomendación:
- **Tablist / Scoreboard** (sitios estrechos): `decimals: 0` o `1`.
- **Chat interactivo / lore de items** (más detalle): `decimals: 1` o `2`.

---

## 5. Sobrescribir sufijos por moneda

En multi-currency, cada `<cid>` puede tener su propia tabla:

```yaml
currencies:
  default:
    symbol: "$"
    position: suffix
    space: true
    abbreviate:
      decimals: 1
      suffix:
        k: "k"
        m: "M"
        b: "B"
        t: "T"

  gems:
    symbol: "💎"
    abbreviate:
      decimals: 0
      suffix:
        k: "K"
        m: "Mio"
        b: "B"
        t: "T"
```

Resultado:
| Moneda | Valor | Abreviado |
| :--- | :--- | :--- |
| `default` | 1 234 567 | `1,2 M $` |
| `gems` | 1 234 567 | `1Mio💎` |

---

## 6. Placeholders que usan abreviatura

- `%vault_eco_balance_short%` — abrevia moneda `default`, 1 decimal (según `abbreviate.decimals`).
- `%vault_top_amount_<n>%` — top entries usan abreviatura por defecto si la config lo tiene.
- `%vault2_balance_formatted_<cid>%` — usa `economy.format(cid, amount)` → abrevia según `currencies.<cid>.abbreviate.*`.

---

## 7. Implementación Java (referencia)

Pseudocódigo de `SimpleEconomy.abbreviate(double amount, CurrencyDef def)`:

```java
public String abbreviate(double amount, CurrencyDef def) {
    double abs = Math.abs(amount);
    String sign = amount < 0 ? "-" : "";
    long[] divs      = {1_000L, 1_000_000L, 1_000_000_000L, 1_000_000_000_000L};
    String[] sufs    = {def.suffixK(), def.suffixM(), def.suffixB(), def.suffixT()};

    int decimals = def.getAbbreviateDecimals();
    String pattern = decimals == 0 ? "0" : ("0." + "0".repeat(decimals));
    DecimalFormat df = new DecimalFormat(pattern, symbolsFromLocale(def));

    for (int i = divs.length - 1; i >= 0; i--) {
        if (abs >= divs[i]) {
            double v = abs / (double) divs[i];
            return sign + df.format(v) + sufs[i];
        }
    }
    // no alcanzó 1000 → devolver con formato normal
    return sign + regularFormat(abs);
}
```

Si tu servidor opera con cifras por encima de **1 billón** (`1e15`) añade manualmente un sufijo extra editando `SimpleEconomy.java` (en v2.1 `t` es el techo).
