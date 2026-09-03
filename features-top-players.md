---
title: Top jugadores (/vaultop y /eco top)
description: Ranking asíncrono de jugadores más ricos con caché configurable, invalidación por umbral y paginación 10 por página.
---

# Top jugadores

Tres comandos acceden al ranking de saldos, todos respaldados por `TopCacheService`:

| Comando           | Permiso        | Descripción                                  |
|-------------------|----------------|----------------------------------------------|
| `/vaultop [page]` | `vault.top`    | Comando rápido alias (por defecto `true`)    |
| `/vault top [p]`  | `vault.eco.top`| Subcomando admin                             |
| `/eco top [p]`    | `vault.eco.top`| Subcomando dentro de /eco (OP por defecto)   |

## `TopCacheService` — arquitectura asíncrona

Nunca calcula el top en el hilo del evento del jugador. En su lugar:

```
 Bukkit Async Scheduler (cada refresh_seconds)
            ↓
  build() → snapshotBalances() para cada currencyId
            orden DESC por balance
            Bukkit.getOfflinePlayer(uuid) para resolver nombres
            ↓
  CachedTop { List<TopEntry>, rankByUuid: Map<UUID,Integer> }
            ↓
  ConcurrentHashMap caches.put(currencyId, cached)
```

### Configuración

```yaml
top:
  refresh_seconds: 300        # recalcular cada 5 min (300 s)
  change_threshold: 0         # invalidar cache solo si |Δ| > umbral
```

- `refresh_seconds` — periodo del `runTaskTimerAsynchronously`. Valor mínimo `1s` (internamente `Math.max(1L, x)`).
- `change_threshold: 0` — invalidación agresiva en cada admin op (`/eco set/give/take/reset`).

### Invalidación manual

```
TopCacheService.invalidateAll()         → limpia todas las monedas
TopCacheService.invalidate(currencyId)  → limpia una moneda concreta
```

Ambas disparan `refreshAll()` asíncrono en background.

## Estructura `TopEntry`

Cada entrada del ranking:
```java
class TopEntry {
  int     rank;      // 1-based
  UUID    uuid;
  String  name;      // OfflinePlayer.getName() o UUID[:8]
  double  balance;   // valor sin formatear
}
```

## Placeholders vinculados

PlaceholderAPI (si está instalado) lee directamente del TopCacheService:

| Placeholder               | Devuelve                                         |
|---------------------------|--------------------------------------------------|
| `%vault_top%`             | Multilínea con top 10 formateado                 |
| `%vault_top_<n>%`         | Línea completa para la posición n                |
| `%vault_top_name_<n>%`    | Nombre del jugador en la posición n              |
| `%vault_top_amount_<n>%`  | Saldo formateado del jugador en la posición n    |

## Paginación CLI

Los comandos devuelven **10 resultados por página**. El cálculo del límite se hace en el handler de cada comando; si `page ≤ 0` se asume página 1.

El cache `rankByUuid` (Map `UUID → rank`) permite búsquedas O(1) de "¿qué puesto ocupa X jugador?" mediante `getRankNumber(currencyId, uuid)`.
