---
title: SkinsRestorer
description: Integración con SkinsRestorer para mostrar cabezas con skin de jugadores en el menú de pago (/pay), soporte premium y no-premium.
---

# SkinsRestorer

Vault 2.1.0 integra nativamente con SkinsRestorer para renderizar cabezas de jugadores con su skin real en el menú GUI de pagos (`/pay`.

## Características

- ✅ Cabezas con skin en GUI /pay
- ✅ Soporte premium (perfil de Mojang)
- ✅ Soporte no-premium (skins via SkinStorage de SkinsRestorer
- ✅ Perfil vivo (live profile) via reflection para máxima compatibilidad
- ✅ Fallback automático a cabeza de Steve/Alex si falla la skin
- ✅ Compatibilidad legacy 1.8.8 mediante reflection

## PayMenuService

El servicio `PayMenuService` gestiona la resolución de skins.

```java
// Ejemplo de uso interno:
@Service
public class PayMenuService {
    private final SkinResolver skinResolver;

    public ItemStack buildPlayerHead(OfflinePlayer target) {
        return skinResolver.resolveHead(target);
    }
}
```

## Modos de Resolución de Skin

| Modo | Descripción |
|---|---|
| **Premium** | Usa `Player#getPlayerProfile()` (1.18+) o GameProfile nativo |
| **No Premium** | Consulta a `SkinsRestorerAPI#getSkinData()` |
| **Offline** | `Bukkit.createInventory.setItemMeta(skullMeta) + setOwningPlayer() |
| **Legacy 1.8** | Reflection sobre NMS `GameProfile` + `PropertyMap` |

## Reflection 1.8 (SkullMeta)

```java
// Compatibilidad legacy 1.8.8 mediante reflection:

public ItemStack resolveLegacy(UUID uuid, String name) {
    try {
        Class<?> gameProfileClass = Class.forName("com.mojang.authlib.GameProfile");
        Object profile = gameProfileClass
            .getConstructor(UUID.class, String.class)
            .newInstance(uuid, name);

        // Inyectar textura desde SkinsRestorer
        Method getSkinData(playerName = skinRestorerAPI.getSkinData(name);

        return injectTexture(profile, skinData.getValue(), skinData.getSignature());

        SkullMeta meta = (SkullMeta) Bukkit.getItemFactory()
            .getItemMeta(Material.SKULL_ITEM);
        Field profileField = meta.getClass().getDeclaredField("profile");
        profileField.setAccessible(true);
        profileField.set(meta, profile);
    } catch (Exception e) {
        // Fallback a Steve
    }
}
```

## Configuración

```yaml
# config.yml
skins:
  use_skinsrestorer: true
  fallback_skin: "MHF_Steve"
  cache_duration_minutes: 60
  live_profile_refresh: true
```

## Dependencia en plugin.yml

```yaml
softdepend:
  - SkinsRestorer
```

## Detección de Plugin

```java
if (Bukkit.getPluginManager().isPluginEnabled("SkinsRestorer")) {
    SkinsRestorerAPI api = SkinsRestorer.getInstance().getAPI();
    skinResolver = new SkinsRestorerSkinResolver(api);
} else {
    skinResolver = new DefaultSkinResolver();
}
```

## Flujo de Resolución en /pay

```
1. Usuario ejecuta /pay <jugador>
2. PayMenuService abre inventario GUI
3. SkinResolver.resolveHead(targetPlayer)
   ├─ Premium → GameProfile con textura Mojang
   ├─ No Premium → SkinsRestorer SkinData
   └─ Fallback → Cabeza default
4. Renderiza cabeza en slot de confirmación
5. Usuario confirma pago
```

## Troubleshooting Skins

| Problema | Solución |
|---|---|
| Cabezas sin skin en 1.8 | Asegurar que el servidor tenga `authlib` correcto |
| Textura no carga en no-premium | Ejecutar `/sr applyskin <player>` |
| Cabezas Steve en GUI | Verificar `skins.use_skinsrestorer: true` |
| Lag al abrir /pay | Aumentar `cache_duration_minutes` |
