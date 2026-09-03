---
title: Java Getting Started
description: Primeros pasos con la API SimpleEconomy de Vault 2.1.0: getBalance, depositPlayer, withdrawPlayer, format y getDefaultCurrencyId.
---

# Java: Getting Started (SimpleEconomy)

Guía rápida para integrar Vault 2.1.0 en tu plugin usando la interfaz moderna **SimpleEconomy**.

## Añadir Vault al plugin.yml

```yaml
name: MiPlugin
main: com.tuplugin.MiPlugin
version: 1.0.0
depend:
  - Vault
```

## Registrar Economy Provider (onEnable)

```java
package com.tuplugin;

import net.milkbowl.vault.VaultPlugin;
import net.milkbowl.vault.economy.SimpleEconomy;
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.plugin.java.JavaPlugin;

public class MiPlugin extends JavaPlugin {

    private static SimpleEconomy economy;

    @Override
    public void onEnable() {
        if (!setupEconomy()) {
            getLogger().severe("Vault no encontrado!");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        getLogger().info("✓ Vault 2.1.0 cargado");
    }

    private boolean setupEconomy() {
        RegisteredServiceProvider<SimpleEconomy> rsp =
            getServer().getServicesManager().getRegistration(SimpleEconomy.class);
        if (rsp == null) return false;
        economy = rsp.getProvider();
        return economy != null;
    }

    public static SimpleEconomy getEconomy() {
        return economy;
    }
}
```

## Métodos Básicos de SimpleEconomy

| Método | Retorno | Descripción |
|---|---|---|
| `getBalance(OfflinePlayer)` | `double` | Balance del jugador en moneda default |
| `getBalance(OfflinePlayer, String)` | `double` | Balance en moneda específica |
| `depositPlayer(OfflinePlayer, double)` | `EconomyResponse` | Ingresar dinero |
| `withdrawPlayer(OfflinePlayer, double)` | `EconomyResponse` | Retirar dinero |
| `has(OfflinePlayer, double)` | `boolean` | ¿Tiene X dinero? |
| `format(double)` | `String` | Formatea cantidad con símbolo |
| `getDefaultCurrencyId()` | `String` | ID de moneda por defecto |
| `currencyNamePlural()` | `String` | Nombre moneda plural |
| `currencyNameSingular()` | `String` | Nombre moneda singular |

## getBalance

```java
import org.bukkit.entity.Player;

public class EjemploBalance {

    public void mostrarBalance(Player p) {
        SimpleEconomy eco = MiPlugin.getEconomy();

        double balance = eco.getBalance(p);

        // También por moneda
        double balanceGemas = eco.getBalance(p, "gems");

        p.sendMessage("Tu balance: " + eco.format(balance));
    }
}
```

## depositPlayer

```java
import net.milkbowl.vault.economy.EconomyResponse;

public void recompensar(Player p, double cantidad) {
    SimpleEconomy eco = MiPlugin.getEconomy();

    EconomyResponse respuesta = eco.depositPlayer(p, cantidad);

    if (respuesta.transactionSuccess()) {
        p.sendMessage("&a+ " + eco.format(respuesta.amount));
    } else {
        p.sendMessage("&cError: " + respuesta.errorMessage);
    }
}
```

## withdrawPlayer

```java
public void cobrar(Player p, double precio) {
    SimpleEconomy eco = MiPlugin.getEconomy();

    if (!eco.has(p, precio)) {
        p.sendMessage("&cNo tienes suficiente dinero");
        return;
    }

    EconomyResponse respuesta = eco.withdrawPlayer(p, precio);

    if (respuesta.transactionSuccess()) {
        p.sendMessage("&aPagado: " + eco.format(respuesta.amount));
        p.sendMessage("&fBalance restante: " + eco.format(respuesta.balance));
    }
}
```

## format

```java
public String formatearDinero(double valor) {
    SimpleEconomy eco = MiPlugin.getEconomy();

    // Salida ejemplo: $1,500.75
    return eco.format(valor);
}
```

## getDefaultCurrencyId

```yaml
# balances.yml
currencies:
  coins:
    symbol: "$"
    name-plural: "dólares"
    name-singular: "dólar"
    default: true      # ← esta es la que devuelve getDefaultCurrencyId()
  gems:
    symbol: "💎"
    name-plural: "gemas"
```

```java
public void infoMonedaDefault() {
    SimpleEconomy eco = MiPlugin.getEconomy();

    String id = eco.getDefaultCurrencyId();           // "coins"
    String plural = eco.currencyNamePlural();          // "dólares"
    String singular = eco.currencyNameSingular();      // "dólar"

    getLogger().info("Moneda activa: " + id);
}
```

## Transferencia entre Jugadores

```java
public boolean transferir(Player desde, Player hacia, double cantidad) {
    SimpleEconomy eco = MiPlugin.getEconomy();

    if (!eco.has(desde, cantidad)) return false;

    EconomyResponse retiro = eco.withdrawPlayer(desde, cantidad);
    if (!retiro.transactionSuccess()) return false;

    EconomyResponse deposito = eco.depositPlayer(hacia, cantidad);
    if (!deposito.transactionSuccess()) {
        // Rollback manual
        eco.depositPlayer(desde, cantidad);
        return false;
    }

    return true;
}
```

## OfflinePlayer

Todos los métodos aceptan `OfflinePlayer` para jugadores no conectados:

```java
import org.bukkit.OfflinePlayer;

public void cobrarUsuarioOffline(UUID uuid, double monto) {
    SimpleEconomy eco = MiPlugin.getEconomy();
    OfflinePlayer op = Bukkit.getOfflinePlayer(uuid);

    eco.withdrawPlayer(op, monto); // Soporta jugadores offline
}
```

## EconomyResponse

| Campo | Tipo | Descripción |
|---|---|---|
| `amount` | `double` | Cantidad que se movió |
| `balance` | `double` | Balance final del jugador |
| `type` | `ResponseType` | `SUCCESS`, `FAILURE`, `NOT_IMPLEMENTED` |
| `errorMessage` | `String` | Mensaje de error si falló |
| `transactionSuccess()` | `boolean` | ¿La transacción fue OK? |

```java
if (resp.type == EconomyResponse.ResponseType.SUCCESS) {
    // OK
}
```
