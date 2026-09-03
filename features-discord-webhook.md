---
title: Discord Webhook
description: Notificaciones a Discord sin librerías externas usando java.net.http.HttpClient. Alertas de transacciones grandes, anti-dupe y fallos de persistencia.
---

# Discord Webhook Notifier

`DiscordWebhookNotifier` envía alertas embebidas a un canal de Discord cuando se producen eventos relevantes. Todo con la API estándar **`java.net.http.HttpClient` (Java 11+)** — sin JDA, sin OkHttp, sin dependencias externas.

## Configuración

```yaml
discord:
  webhook_url: ""              # ← Déjalo vacío para desactivar
  threshold_amount: 100000     # Notifica si |tx| > umbral
  username: "Vault Bot"
  avatar_url: ""               # URL avatar opcional
```

**Condición de activación**: `enabled = !webhook_url.isEmpty() && HttpClient != null`. Si la JVM no puede instanciar `HttpClient.newBuilder()`, el notifier queda silenciosamente desactivado.

## `HttpClient` (sin librerías externas)

```java
HttpClient.newBuilder()
  .connectTimeout(Duration.ofSeconds(5))
  .followRedirects(HttpClient.Redirect.NORMAL)
  .build();
```

Cada petición usa:
- `HttpRequest.BodyPublishers.ofString(json, UTF_8)` — método POST JSON
- `HttpResponse.BodyHandlers.discarding()` — no parsea respuesta
- Timeout global 8s + `CompletableFuture.orTimeout(10s, TimeUnit.SECONDS)`

Códigos HTTP fuera del rango `2xx` se loguean como warning: `[Discord] Webhook returned HTTP 404`.

## Alertas que dispara un embed

Se registra `DiscordWebhookNotifier` como listener del `TransactionLogService`:

| Evento disparador          | Embed color | Regla / campos clave                                          |
|---------------------------|-------------|---------------------------------------------------------------|
| Transacción > threshold   | Verde/Rojo  | `|amount| >= threshold_amount`. Máximo 5 por batch.           |
| Anti-dupe window detecta  | Naranja/Rojo| `hard=true` rojo 0xff0000, `soft=false` naranja 0xffa500.     |
| Flush lote con error      | Rojo        | `buildErrorEmbed` — `batch_size` + excepción truncada 400 chars |

## Estructura embed: transacción > umbral

```json
{
  "username": "Vault Bot",
  "avatar_url": "...",
  "embeds": [{
    "title": "💸 Transacción grande: PLAYER_PAY",
    "description": "De Notch → Player123",
    "color": 65372,
    "timestamp": "2024-01-01T12:00:00.000Z",
    "fields": [
      { "name": "TxID",    "value": "`a1b2c3d4e5f60789`", "inline": true  },
      { "name": "Moneda",  "value": "default",           "inline": true  },
      { "name": "Importe", "value": "**$ 1.5M**",        "inline": true  },
      { "name": "From",    "value": "`Notch`",           "inline": true  },
      { "name": "To",      "value": "`Player123`",       "inline": true  },
      { "name": "Mundo",   "value": "world",             "inline": true  },
      { "name": "Metadata","value": "• note: pago renta\n• qp: 50%", "inline": false }
    ]
  }]
}
```

El color depende del flujo (verde si el receptor gana, rojo si pierde). Las claves i18n para títulos/campos se buscan en:
- `discord.threshold.title`, `discord.threshold.desc`
- `discord.dupe.title`, `discord.error.title`
- `discord.tx_type.PLAYER_PAY` etc. (más de 24 claves, una por TxType)
- `discord.field.txid`, `discord.field.currency`, `discord.field.amount`...

Todos los embeds usan el **idioma definido en `config.language`** (de los 11 soportados). Si falta la clave, se muestra el nombre crudo del TxType como fallback.

## Anti-spam LRU (500 IDs)

Para evitar spam ante flushes recurrentes, se usa un **`RollingLinkedHashSet extends LinkedHashSet<String>` de 500 entradas máximo**. Cuando alcanza el tamaño máximo, elimina la más antigua por inserción.

Claves registradas:
- Transacciones normales → `txId` crudo
- Duplicados → prefijo `DUPE:` + `txId`

Si la clave ya existe en el set, el embed se descarta silenciosamente.
