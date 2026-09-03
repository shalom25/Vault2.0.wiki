---
title: Currency Format
description: Controla cómo se muestra el dinero — symbol, position (suffix/prefix), space, locale (us, eu, in, ch, fr) y ejemplos renderizados. Uso de currency.format() en Java y PlaceholderAPI %vault_balance_formatted%.
---

# 💱 Currency Format

Vault v2.1.0 usa 4 claves para construir la cadena formateada que ve el jugador: `currency.symbol`, `currency.position`, `currency.space` y `currency.locale`. Tanto la API legacy `economy.format(double)` como los Placeholders `%vault_balance_formatted%` respetan estas 4 claves.

---

## 1. Las 4 claves del formato

```yaml
currency:
  symbol: "$"          # String (soporta colores & y emojis)
  position: suffix     # suffix | prefix
  space: true          # true → 10 $ · false → 10$
  locale: "auto"       # us | eu | uk | in | ch | fr | BCP-47 (es-ES, de-DE, pt-BR...)
```

---

## 2. `symbol` + `position` + `space` (combinaciones)

Sea `amount = 1234567.89`. Combinaciones típicas:

| symbol | position | space | Resultado visual (antes de locale) |
| :--- | :--- | :--- | :--- |
| `$` | `prefix` | `true` | `$ 1234567.89` |
| `$` | `prefix` | `false` | `$1234567.89` |
| `$` | `suffix` | `true` | `1234567.89 $` |
| `$` | `suffix` | `false` | `1234567.89$` |
| `€` | `suffix` | `true` | `1234567.89 €` |
| `&6💰` | `suffix` | `true` | `1234567.89 &6💰` (se colorea luego via ChatColor.translateAlternateColorCodes) |
| `coins` | `suffix` | `true` | `1234567.89 coins` |

---

## 3. `currency.locale` — presets de separadores

El locale **sólo afecta a la parte numérica** (agrupación de miles y carácter decimal). No toca ni el símbolo ni la posición.

| Preset locale | Ejemplo con 1234567.89 | Notas |
| :--- | :--- | :--- |
| `us` o `uk` | `1,234,567.89` | English style (comma thousands, dot decimal). |
| `eu` | `1.234.567,89` | Europeo continental (ES, DE, IT, PT). |
| `in` | `12,34,567.89` | Indian grouping (lakhs: `1,00,000` = 1 lakh; `1,00,00,000` = 1 crore). |
| `ch` | `1'234'567.89` | Suizo (apóstrofo miles). |
| `fr` | `1 234 567,89` | Francés (espacio fino / thin-space como thousands separator). |
| `auto` o `""` | (el de la JVM host) | Usa `Locale.getDefault()`. Cuidado si tu host está en `en_US` pero tu comunidad es hispanohablante. |

Además de presets puedes pasar **BCP-47** directo y `DecimalFormatSymbols.getInstance(locale)` lo resolverá:

```yaml
locale: "es-ES"     # → equivalente a preset eu: 1.234.567,89
locale: "de-DE"     # → preset eu
locale: "it-IT"     # → preset eu
locale: "pt-BR"     # → 1.234.567,89 (punto miles, coma decimal)
locale: "fr-FR"     # → 1 234 567,89 (preset fr)
locale: "ja-JP"     # → 1,234,567.89 (preset us)
```

---

## 4. Combinación completa: `locale` + `symbol` + `position`

Ejemplo para un servidor español:

```yaml
currency:
  symbol: "€"
  position: suffix
  space: true
  locale: "eu"
```

Resultado:

| Valor sin formatear | Valor formateado |
| :--- | :--- |
| `0.0` | `0,00 €` |
| `12.5` | `12,50 €` |
| `1234.56` | `1.234,56 €` |
| `999999.99` | `999.999,99 €` |
| `1234567.89` | `1.234.567,89 €` |

---

## 5. Uso programático en Java

Tu plugin puede (y debería) usar la API `Economy.format()` en lugar de formatear manualmente, así respeta automáticamente los cambios en `config.yml` sin reinicio:

```java
import net.milkbowl.vault.economy.Economy;
import org.bukkit.Bukkit;
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.entity.Player;

public class ShopCommand {

    private Economy eco;

    public boolean hookVault() {
        RegisteredServiceProvider<Economy> rsp =
                Bukkit.getServicesManager().getRegistration(Economy.class);
        if (rsp == null) return false;
        eco = rsp.getProvider();
        return eco != null;
    }

    public void showPrice(Player p, double price) {
        // eco.format() ya aplica symbol + position + space + locale y abrevia si procede
        p.sendMessage("Cuesta: " + eco.format(price));
        // → "Cuesta: 1.234,56 €"
    }
}
```

---

## 6. Placeholders que respetan currency format

PlaceholderAPI es soft-depend (`softdepend: [PlaceholderAPI, ...]`) y cuando está presente se registran automáticamente:

```
%vault_balance%                → 1234567.89  (raw, sin símbolo, sin separadores)
%vault_balance_formatted%      → 1.234.567,89 €  (formato completo = eco.format())
%vault_currency_symbol%        → €
%vault_eco_balance_fixed%      → 1234567.89  (siempre 2 decimales)
%vault_eco_balance_commas%     → 1,234,567.89  (hardcodeado Locale.US, ignora config)
%vault_eco_balance_short%      → 1,2m  (abreviatura, ver currency/abbreviation.md)
```

Siguiente: [Multi-currency →](/wiki/currency/multi-currency) y [Abbreviation →](/wiki/currency/abbreviation).
