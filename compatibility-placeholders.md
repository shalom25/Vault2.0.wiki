---
title: PlaceholderAPI
description: Lista completa de placeholders de PlaceholderAPI soportados por Vault 2.1.0, incluyendo balance, baltop, moneda y placeholders dinámicos.
---

# PlaceholderAPI

Vault 2.1.0 integra dos expansiones de PlaceholderAPI: **Vault2PlaceholderExpansion** y **VaultPlaceholderExpansion**, con más de 25 placeholders para balance, top de jugadores y símbolos de moneda.

## Placeholders Registrados

| Placeholder | Descripción | Retorno |
|---|---|---|
| `%vault_balance%` | Balance del jugador en la moneda por defecto | `double` |
| `%vault_balance_formatted%` | Balance formateado con símbolo | `String` |
| `%vault_eco_balance%` | Alias de `%vault_balance%` | `double` |
| `%vault_eco_balance_formatted%` | Alias de `%vault_balance_formatted%` | `String` |
| `%vault_eco_balance_fixed%` | Balance con 2 decimales fijos | `String` |
| `%vault_eco_balance_commas%` | Balance con separadores de miles | `String` |
| `%vault_eco_balance_short%` | Balance en formato abreviado (1.2K, 3.4M) | `String` |
| `%vault_currency_symbol%` | Símbolo de la moneda por defecto | `String` |
| `%vault_balance_<player>%` | Balance de un jugador específico | `double` |
| `%vault_balance_formatted_<player>%` | Balance formateado de un jugador | `String` |
| `%vault_ecobalance<0-8>dp%` | Balance con N decimales (0 a 8) | `String` |
| `%vault_top%` | Lista completa del /baltop (Top 10) | `String` |
| `%vault_top_<n>%` | Entrada Nª del top: `Nombre - Cantidad` | `String` |
| `%vault_top_name_<n>%` | Nombre del jugador en la posición N | `String` |
| `%vault_top_amount_<n>%` | Cantidad en la posición N del top | `String` |

## Ejemplos de Uso

### Scoreboard

```yaml
# Ejemplo en config.yml de un plugin de scoreboard
lines:
  - "&6&lECONOMÍA"
  - "&fBalance: &e%vault_balance_formatted%"
  - "&fTop 1: &a%vault_top_name_1%"
  - "&f  %vault_top_amount_1%"
  - " "
  - "&fTop 2: &a%vault_top_name_2%"
  - "&f  %vault_top_amount_2%"
```

### Tab (TAB Plugin)

```yaml
# header:
  left:
    - "&fDinero: &6%vault_balance_formatted%"
```

### Placeholders Dinámicos por Jugador

```yaml
# Placeholders para tablas y listas:
- "%vault_balance_Notch%"       # Balance del jugador Notch
- "%vault_balance_formatted_Notch%"  # Balance formateado de Notch
```

### Decimales Configurables (0-8 dp)

```yaml
# %vault_ecobalance0dp%  → 1500
# %vault_ecobalance2dp%  → 1500.50
# %vault_ecobalance4dp%  → 1500.5000
```

## Expansiones Internas

### Vault2PlaceholderExpansion
- **Identificador:** `vault2`
- Gestiona placeholders modernos (`%vault_eco_balance_fixed%`, `%vault_eco_balance_short%`, `%vault_ecobalance<N>dp%`)

### VaultPlaceholderExpansion
- **Identificador:** `vault`
- Placeholders legacy y compatibilidad (`%vault_balance%`, `%vault_top%`, `%vault_balance_<player>%`)

## Dependencia

Asegúrate de tener PlaceholderAPI instalado:

```yaml
# En plugin.yml del servidor:
softdepend:
  - PlaceholderAPI
```

Registra los placeholders con:
```
/papi ecloud download Vault
```
