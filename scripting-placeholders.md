---
title: Scripting Placeholders
description: Referencia rápida de placeholders con ejemplos prácticos para scoreboards, tablists, NPCs y scripts.
---

# Scripting Placeholders

Referencia rápida de placeholders para integrar Vault 2.1.0 en plugins de scoreboard, tab, NPCs y scripts.

## Índice Rápido

| Categoría | Placeholder clave |
|---|---|
| Balance propio | `%vault_balance_formatted%` |
| Balance corto | `%vault_eco_balance_short%` |
| Top 1-10 | `%vault_top_name_1%` ... `%vault_top_name_10%` |
| Jugador externo | `%vault_balance_formatted_Notch%` |
| Moneda | `%vault_currency_symbol%` |

---

## Ejemplo Scoreboard (FeatherBoard / AnimatedScoreboard)

```yaml
# scoreboard.yml
title: "&6&l⛃ SERVER ECONOMY"
lines:
  - "&7&m----------------------"
  - " "
  - "&fBienvenido, &a%player_name%"
  - " "
  - "&6➤ TU DINERO"
  - "  &fBalance: &e%vault_balance_formatted%"
  - "  &fResumido: &6%vault_eco_balance_short%"
  - "  &fMoneda: &7%vault_currency_symbol%"
  - " "
  - "&6➤ TOP ECONOMÍA"
  - "  &8#1 &a%vault_top_name_1%: &f%vault_top_amount_1%"
  - "  &8#2 &a%vault_top_name_2%: &f%vault_top_amount_2%"
  - "  &8#3 &a%vault_top_name_3%: &f%vault_top_amount_3%"
  - " "
  - "&7&m----------------------"
  - "&fmc.tuservidor.com"
```

---

## Ejemplo TabList (TAB Plugin / BungeeTabListPlus)

```yaml
# tablist.yml
header:
  - ""
  - "   &6⛃ &lVAULT ECONOMY v2.1   "
  - "   &7%server_online% jugadores online   "
  - ""

player-list:
  - "%luckperms_prefix%%player_name% &7| &f%vault_eco_balance_short%"

footer:
  - ""
  - "   &fTu dinero: &e%vault_balance_formatted%   "
  - "   &fTop 1: &a%vault_top_name_1% &8(%vault_top_amount_1%)   "
  - ""
```

---

## Ejemplo Citizens / NPC

```yaml
# citizens.yml (con CitizensCMD)
'npc-tienda-1':
  messages:
    - "&f[NPC] &aMercader:"
    - "  &fTu balance actual: &e%vault_balance_formatted%"
    - "  &f¡Compra con /buy!"
```

```java
// Ejemplo Denizen:
npc_command:
  type: assignment
  actions:
    on click:
      - narrate "<&a>Tu saldo: <&e>%vault_balance_formatted%"
```

---

## Ejemplo DeluxeMenus / GUI

```yaml
# deluxemenus/config.yml
menu_principal:
  items:
    balance_item:
      material: GOLD_INGOT
      slot: 13
      name: "&6&lTU BALANCE"
      lore:
        - "&7Tienes actualmente:"
        - " "
        - "  &fBalance: &e%vault_balance_formatted%"
        - "  &fSin formato: &6%vault_balance%"
        - "  &fAbreviado: &6%vault_eco_balance_short%"
        - " "
        - "&7Click para ir al banco"
```

---

## Formatos de Balance Comparados

| Placeholder | Valor para 1234567.89 |
|---|---|
| `%vault_balance%` | `1234567.89` |
| `%vault_balance_formatted%` | `$1,234,567.89` |
| `%vault_eco_balance_fixed%` | `1234567.89` |
| `%vault_eco_balance_commas%` | `1,234,567.89` |
| `%vault_eco_balance_short%` | `$1.2M` |
| `%vault_ecobalance2dp%` | `1234567.89` |
| `%vault_ecobalance0dp%` | `1234568` |

---

## Ejemplo Placeholders por Jugador Externo

```yaml
# HeadDatabase / HDB + TAB:
# Mostrar el balance de Notch en una cabeza:

heads:
  notch:
    id: "MHF_Notch"
    name: "&6Notch &7(Admin)"
    lore:
      - "&fBalance: &e%vault_balance_formatted_Notch%"
      - "&fTop global: &a#%vault_top_Notch%"
```

---

## Ejemplo Scoreboard PVP BedWars

```yaml
# bedwars_scoreboard.yml
title: "&c&l⚔ BEDWARS"
lines:
  - "&7&m------------------------"
  - " "
  - "&fMapa: &eSkyIsland"
  - "&fTu equipo: &cRojo"
  - " "
  - "&6⛃ Economía"
  - "  &fOro: &e%vault_balance_formatted%"
  - " "
  - "&fJugadores vivos: &c%bw_alive%"
  - "&7&m------------------------"
```

---

## PlaceholderAPI en Skript

```skript
# skript con Skript-placeholders addon:
on join:
    set line 1 of player's scoreboard to "&fDinero: &e%vault_balance_formatted%" parsed as placeholder
    set line 2 of player's scoreboard to "&fTop 1: &a%vault_top_name_1%" parsed as placeholder
```

## Validación

Para probar un placeholder sin scoreboard:

```
/papi parse yo %vault_balance_formatted%
/papi parse Notch %vault_balance_formatted_Notch%
/papi parse yo %vault_eco_balance_short%
```

Salida esperada:

```
> %vault_balance_formatted%  →  $15,420.50
> %vault_balance_formatted_Notch%  →  $999,999.00
> %vault_eco_balance_short%  →  $15.4K
```
