---
title: Saldos aparecen reseteados a 0
description: Causas por qué los balances desaparecen: reload desordenado, cambio de storage backend, moneda por defecto, UUIDs offline vs online.
---

# FAQ: los saldos aparecen reseteados a 0

Cuando un `/balance` devuelve `0 $` de repente, suele ser una de estas 5 causas (de más a menos frecuente).

## 1. Cambiaste `storage.use_mysql` sin migrar datos

Por defecto `use_mysql: false` → `balances.yml`.
Si lo pones a `true` **sin migrar**, el plugin carga la tabla `vault_balances` que estará vacía.

**Solución**:
1. Vuelve a poner `use_mysql: false` temporalmente.
2. Exporta los saldos actuales (hay plugins o scripts para volcar YAML → CSV).
3. Importa en MySQL con `LOAD DATA LOCAL INFILE` o similar.
4. Vuelve a activar `use_mysql: true`.

También sirve al revés: si pasaste de MySQL a YAML sin dump, `balances.yml` estará vacío.

## 2. Error al recargar: `/reload` de Spigot/Paper rompe los mapas

**`/reload` (PlugMan, etc.) NO está soportado.** Durante `onDisable → onEnable`, SimpleEconomy tiene este bloque crítico en `loadCurrencyDefinitions()`:

```java
Map<String, Map<UUID, Double>> savedBalances = new HashMap<>(currencyData.size() * 2);
// se copian los balances RAM actuales en savedBalances
// luego se limpia currencyDefs.clear(); currencyData.clear();
// y se vuelven a meter leyendo de disco.
```

Si un `/reload` externo aborta medio proceso, la copia no ocurre y los balances RAM quedan vacíos antes de `save()`, **perdiéndose permanentemente**.

**NUNCA USES `/RELOAD`**. Reinicia el servidor entero o, como mucho, **`/vault reload`** que solo recarga `config.yml` + `messages.yml` sin tocar estructuras.

## 3. `offline-uuid-fallback` cambió de `false → true` (o al revés)

La clave es el UUID. Si tu servidor era `online-mode=true` y cambias a `online-mode=false` (o cambias la IP del servidor y se regenera el `server.properties`), todos los UUID cambian.

Ejemplo: **Notch en online-mode** = UUID `069a79f4-44e9-4726-a5be-fca90e38aaf5`. **Notch en offline-mode** = UUID `b27b1b5e-1d16-3f6b-8f0b-16f9a30c14e2`. Para Vault son dos jugadores DISTINTOS.

**Recuperación**: usa la `EssentialsImportService` técnica (mismo concepto: itera `balances.yml`, resuelve nombres a UUIDs modo actual, y escribe en el nuevo destino).

## 4. Borraste accidentalmente `balances.yml` / `bank_balances.yml`

Es la causa más evidente pero pasa por descuido. El plugin regenera los ficheros vacíos si no existen → todo a 0.

**Medidas preventivas**:
- Haz backups automáticos diarios de `plugins/Vault/`
- Activa `storage.use_mysql: true` (menos riesgo de pérdida por borrado de fichero)
- El billete de banco y los billetes físicos tienen HMAC, pero si borras el `.note-secret.dat`, al regenerarse ningún billete antiguo valida (ver FAQ de billetes).

## 5. Cambiaste la sección `currencies.default` por otro nombre

Antes:
```yaml
# Sin sección currencies → todo bajo currency.*
```
Ahora:
```yaml
currencies:
  euros:  # <- NO se llama "default"
    symbol: "€"
```

`SimpleEconomy` coge como `defaultCurrencyId` la primera entrada o la marcada `default: true`. Si los balances estaban guardados bajo la moneda `default` y tú renombras el ID a `euros`, los datos siguen ahí pero bajo una clave distinta.

**Regla**: la primera moneda que definas (y la que quieras que use la API legacy) **debe seguir llamándose `default`**, o marca una con `default: true`.
