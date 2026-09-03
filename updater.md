---
title: Updater
description: Configurar el comprobador de actualizaciones de Vault 2.1.0 que consulta a Modrinth (ID rj9SgaYL), y comando /vault update manual.
---

# Updater (Modrinth)

Vault 2.1.0 comprueba actualizaciones contra **Modrinth** (no SpigotMC). Nunca descarga el JAR automáticamente sin tu consentimiento.

## Modrinth Project ID

- **Slug:** `vault-economy`
- **Project ID:** `rj9SgaYL`
- **URL:** `https://modrinth.com/plugin/rj9SgaYL`

## Habilitar / Deshabilitar

```yaml
# config.yml
updater:
  update_check: true         # Activar comprobación
  check_interval_minutes: 720   # Cada 12 horas
  notify_ops_on_join: true     # Avisar a OPs al conectar
  notify_console: true         # Avisar en consola al habilitar
  auto_download: false         # ¡NO descarga solo! (default: false)
  download_channel: release    # release / beta / alpha
```

## ¿Por qué Modrinth y no Spigot?

| Característica | Modrinth API | Spigot API |
|---|---|---|
| API pública documentada | ✅ v3 JSON oficial | ⚠ Web scraping no oficial |
| Rate limit | 300 req/minute | ~1 req/minute bloqueos |
| Version SemVer | ✅ `2.1.0-beta+build.123` | Libre (strings) |
| MD5 / SHA512 hashes | ✅ Cada build | ⚠ No siempre |
| Channel (release/beta) | ✅ Nativo | No |
| CORS friendly | ✅ CDN global | No |

## Comportamiento por defecto

Cuando `update_check: true`:

```
1. Vault.onEnable()
2.   └─ async scheduler after 120 ticks (~6s)
3.       └─ GET https://api.modrinth.com/v3/project/rj9SgaYL/version
4.           ├─ filtra versions por download_channel (release)
5.           ├─ compara latest.version() vs Vault.getInstance().getVersion()
6.           └─ si hay update → log + broadcast a ops con notify_ops_on_join
```

## Ejemplo de Log en Consola

```
> [Vault] Checking Modrinth for updates...
> [Vault] ✓ Tienes la última versión (2.1.0)
```

Si hay actualización:

```
> [Vault] ⚠ NUEVA VERSIÓN DISPONIBLE
> [Vault]   Instalada : 2.0.9
> [Vault]   Disponible: 2.1.0
> [Vault]   Descarga  : https://modrinth.com/plugin/rj9SgaYL/version/2.1.0
> [Vault]   Nota: Ejecuta /vault update para actualización manual asistida
```

## Comando /vault update

Permiso: `vault.update` (default: op only)

```
/vault update            # Comprueba ahora y muestra info
/vault update check      # Igual pero sin prompt
/vault update download   # Descarga el nuevo jar en /plugins/Vault/update/
/vault update notes      # Ver changelog de la nueva versión
```

### Ejecución paso a paso

```
> /vault update
[Vault] Comprobando actualizaciones en Modrinth (ID: rj9SgaYL)...
[Vault] ✓ Versión disponible: 2.1.0
[Vault]   Changelog: /vault update notes
[Vault]   ¿Instalar? escribe /vault update download en los próximos 45s.
```

Luego:

```
> /vault update download
[Vault] Descargando Vault-2.1.0.jar (8.4 MB)
[Vault] 10% ███░░░░░░░░░░░░░░░░░
[Vault] ...
[Vault] 100% ███████████████████
[Vault] ✓ Descargado OK → plugins/Vault/update/Vault-2.1.0.jar
[Vault] SHA512 verificado ✓
[Vault] ℹ Reinicia el servidor para aplicar (o /reload confirm)
```

## Instalación automática de Archivo

`auto_download: true` solo descarga, nunca carga en caliente:

```
plugins/Vault/update/
  └─ Vault-2.1.0.jar  (listo para reemplazar en próximo reinicio)
```

## Implementación Interna

```java
@Service
public class ModrinthUpdater {

    private static final String MODRINTH_ID = "rj9SgaYL";
    private static final String API = "https://api.modrinth.com/v3/project/%s/version";

    public CompletableFuture<Optional<Version>> check() {
        return CompletableFuture.supplyAsync(() -> {
            try (var client = HttpClient.newHttpClient()) {
                var req = HttpRequest.newBuilder()
                    .uri(URI.create(API.formatted(MODRINTH_ID)))
                    .header("User-Agent", "VaultEconomy/2.1 (admin@you.com)")
                    .timeout(Duration.ofSeconds(15))
                    .build();

                var res = client.send(req, HttpResponse.BodyHandlers.ofString());
                JsonArray arr = new Gson().fromJson(res.body(), JsonArray.class);

                Version latest = filtraChannel(arr, channel, semverComparator);
                if (latest.isNewerThan(current)) {
                    return Optional.of(latest);
                }
            } catch (Exception e) {
                logger.warn("No se pudo comprobar actualizaciones", e);
            }
            return Optional.empty();
        });
    }
}
```

## Proxies / Offline

Si tu servidor no tiene salida a internet:

```yaml
updater:
  update_check: false

# Consola:
# [Vault] Update checker deshabilitado por config.
```

Para ambientes corporativos con proxy:

```yaml
updater:
  proxy_host: proxy.corp.local
  proxy_port: 3128
  proxy_user: user
  proxy_pass: pass
  update_check: true
```

## Verificación de Hash SHA512

Vault nunca instala un .jar sin validar el hash publicado por Modrinth:

```
GET /v3/project/rj9SgaYL/version/2.1.0
→ files[0].hashes.sha512
   vs
   sha512(file descargado)
   ✓ match OK → mueve a /update/
   ✗ mismatch → borra + log "HASH FRAUDULENTO"
```

## Rate limits de Modrinth

API pública: 300 requests/minuto por IP. Vault consulta solo 2 veces al día así que nunca te golpearás.

Si tienes 1000+ instancias, puedes poner `check_interval_minutes: 1440` (1 vez al día).

## Comparativa `rj9SgaYL` vs `Vault` en Spigot

- **rj9SgaYL** = Proyecto oficial Vault 2.x actual en Modrinth.
- **spigotmc.org/resources/vault.34315/** = Vault 1.x legacy (sin mantenimiento).

Por eso la URL de descarga siempre debe apuntar a Modrinth.
