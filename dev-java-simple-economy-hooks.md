---
title: SimpleEconomy Hooks
description: Cómo obtener el EconomyProvider desde VaultPlugin y hacer instanceOf check contra SimpleEconomy para detectar la API moderna v2.
---

# SimpleEconomy Hooks

Cómo integrar tu plugin con la API nativa de Vault 2.1.0 accediendo directamente al provider via `VaultPlugin.getEconomyProvider()`.

## Obtener el Provider desde VaultPlugin

La forma más directa y rápida:

```java
import net.milkbowl.vault.VaultPlugin;
import net.milkbowl.vault.economy.SimpleEconomy;

public class HookVault {

    private SimpleEconomy economy;

    public boolean hook() {
        VaultPlugin vault = (VaultPlugin) Bukkit.getPluginManager().getPlugin("Vault");
        if (vault == null || !vault.isEnabled()) {
            return false;
        }

        // ✅ Detectar si es Vault 2.x con SimpleEconomy moderno
        Object provider = vault.getEconomyProvider();

        if (provider instanceof SimpleEconomy) {
            this.economy = (SimpleEconomy) provider;
            getLogger().info("[Vault 2.x] Hook SimpleEconomy OK");
            return true;
        }

        // Fallback a legacy API Vault 1.x (Economy.class)
        // (Ver al final de esta página)
        return false;
    }

    public SimpleEconomy economy() { return economy; }
}
```

## Flowchart de Detección

```
1. VaultPlugin.getEconomyProvider()
   ├─ instanceof SimpleEconomy?  → ✅ Moderno API v2.x
   └─ instanceof Economy?        → ⚠ Legacy v1.x (com.milkbowl.vault.economy.Economy)
```

## Ejemplo Plugin Completo

```java
package com.tuplugin;

import net.milkbowl.vault.VaultPlugin;
import net.milkbowl.vault.economy.SimpleEconomy;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public final class MiEconomyAddon extends JavaPlugin {

    private SimpleEconomy vaultEco;
    private boolean hooked = false;

    @Override
    public void onEnable() {
        hooked = tryHookVault();
        if (!hooked) {
            getLogger().severe("No se pudo enganchar a Vault SimpleEconomy");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }

        getCommand("mearmas").setExecutor(new ComandoTienda(vaultEco));
    }

    private boolean tryHookVault() {
        VaultPlugin vault = (VaultPlugin) Bukkit.getPluginManager()
            .getPlugin("Vault");
        if (vault == null) return false;

        Object provider = vault.getEconomyProvider();
        if (provider instanceof SimpleEconomy) {
            vaultEco = (SimpleEconomy) provider;
            return true;
        }
        return false;
    }

    public SimpleEconomy getVaultEconomy() {
        return vaultEco;
    }
}
```

## Ventajas del Hook Directo (SimpleEconomy)

| Característica | ServicesManager (clásico) | `getEconomyProvider()` |
|---|---|---|
| Cache interno | Cada `getRegistration()` lookup | Referencia directa |
| Multi-moneda | No (solo default) | ✅ `getBalance(p, "gems")` |
| Offline mode ✅ | Si | Si |
| World-specific balances | No | ✅ |
| Carga asíncrona | No | ✅ |
| Tx events internos | No | ✅ `TransactionLogService` |

## Extender: Acceder a Servicios Internos

Si tu plugin depende (hard-depend) de Vault 2.1.0 puedes acceder a otros servicios:

```java
import net.milkbowl.vault.services.transaction.TransactionLogService;
import net.milkbowl.vault.services.NoteService;
import net.milkbowl.vault.services.LoanService;

// Dentro del plugin:

NoteService notas = vault.getService(NoteService.class);
TransactionLogService logs = vault.getService(TransactionLogService.class);
LoanService prestamos = vault.getService(LoanService.class);

// Crear billete programáticamente:
ItemStack billete = notas.issue(player, new BigDecimal("1000"), "coins");
player.getInventory().addItem(billete);
```

## Comando Tienda Ejemplo

```java
import net.milkbowl.vault.economy.EconomyResponse;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;

public class ComandoTienda implements CommandExecutor {

    private final SimpleEconomy eco;

    public ComandoTienda(SimpleEconomy eco) {
        this.eco = eco;
    }

    @Override
    public boolean onCommand(CommandSender s, Command c, String l, String[] a) {
        if (!(s instanceof Player)) return true;
        Player p = (Player) s;

        if (a.length == 0) {
            p.sendMessage("Usa: /tienda <comprar>");
            return true;
        }

        if ("comprar".equalsIgnoreCase(a[0])) {
            double precio = 250.00;
            if (!eco.has(p, precio)) {
                p.sendMessage("&cNecesitas " + eco.format(precio));
                return true;
            }

            EconomyResponse r = eco.withdrawPlayer(p, precio);
            if (r.transactionSuccess()) {
                p.getInventory().addItem(Material.DIAMOND_SWORD.asItemStack());
                p.sendMessage("&aCompraste una espada de diamante");
                p.sendMessage("&fSaldo: " + eco.format(r.balance));
            }
        }
        return true;
    }
}
```

## Fallback a Legacy Vault 1.x

Si debes soportar ambos (1.x y 2.x):

```java
private Object hookAnyEconomy() {
    VaultPlugin vault = (VaultPlugin) Bukkit.getPluginManager().getPlugin("Vault");
    if (vault == null) return null;

    Object p = vault.getEconomyProvider();
    if (p instanceof SimpleEconomy) {
        // 2.x
        return new ModernWrapper((SimpleEconomy) p);
    }
    if (p instanceof net.milkbowl.vault.economy.Economy) {
        // 1.x legacy
        return new LegacyWrapper((net.milkbowl.vault.economy.Economy) p);
    }
    return null;
}
```

## Detectar versión Vault en runtime

```java
public static String vaultVersion() {
    Plugin vault = Bukkit.getPluginManager().getPlugin("Vault");
    return vault != null ? vault.getDescription().getVersion() : "0";
}

// Uso:
if (vaultVersion().startsWith("2.")) {
    // SimpleEconomy path
}
```

## Precauciones

- ✅ Haz `getEconomyProvider()` solo una vez en `onEnable` y guarda la referencia en un field.
- ⚠ No llames a `Bukkit.getServicesManager().getRegistration(...)` en cada tick.
- ⚠ En plugins soft-depend siempre valida que el provider sea `instanceof SimpleEconomy` antes de castear.
- ✅ Usa un `PluginLoader` que espere a que Vault se habilite completamente si usas WorldGuard/ProtocolLib.
