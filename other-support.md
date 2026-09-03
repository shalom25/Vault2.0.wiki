---
title: Support
description: Cómo obtener ayuda para Vault 2.1.0: Discord oficial, issues en GitHub / Modrinth y antes de reportar.
---

# Support & Contacto

## Antes de reportar un bug

1. Ejecuta `/vault verify` – deben pasar los **9 checks** ✓.
2. Lee la guía **[Troubleshooting](/other/troubleshooting)** – el 80% de casos están ahí.
3. Asegúrate de usar la **última versión** de Modrinth (ID `rj9SgaYL`).
4. Actualiza dependencias: LuckPerms, PlaceholderAPI, SkinsRestorer a su build estable.
5. Haz `/vault debug pastebin` y guarda el link.

```
/vault verify
---
✓ 1/9: Vault 2.1.0 cargado (build.abc123)
✓ 2/9: Storage MySQL activo
✓ 3/9: HMAC secret configurado (no default)
✓ 4/9: 11 idiomas cargados (0 missing keys)
✓ 5/9: SimpleEconomy provider OK
✓ 6/9: PlaceholderAPI hooks OK (25/25)
✓ 7/9: SkinsRestorer (optional) conectado
✓ 8/9: LuckPerms permissions vault.* cargados
✓ 9/9: Updater Modrinth reachable
```

Si 1 o más fallan → arregla lo que dice antes de abrir ticket.

## Canales oficiales

| Canal | URL | Tiempo respuesta |
|---|---|---|
| 🟢 **Discord** (recomendado) | https://discord.gg/tu-invitacion-vault | 24–72h |
| 🟡 **Modrinth Issues** | https://modrinth.com/plugin/rj9SgaYL/issues | 3–7 días |
| 🔴 **GitHub Issues** | https://github.com/tuorg/Vault/issues | Bug reports técnicos |

### ¿Qué canal usar?

- **Preguntas de uso, configuración, skripts, placeholders** → **Discord** `#support`
- **Bugs reproducibles** + **crash logs** → **Modrinth Issues**
- **Pull request / código / arquitectura** → **GitHub Issues**

---

## Reportar un bug (Modrinth / GitHub)

Usa esta plantilla para que te ayudemos rápido:

```markdown
### Versiones
- Vault: `2.1.0` (pon build exacto)
- Build: `legacy` (Java 17) / `modern` (Java 21)
- Server: Paper `1.20.4` (pon tu fork y build)
- Java: `OpenJDK 17.0.11`
- Dependencias relevantes:
  - LuckPerms `5.4.102`
  - PlaceholderAPI `2.11.5`
  - SkinsRestorer `15.0.3`
  - Skript `2.8.0`
  - (otros)

### Configuración afectada
```yaml
# Pega la sección relevante de config.yml
storage:
  use_mysql: true
  ...
hmac:
  ...
```

### Pasos para reproducir
1. `/vault note issue 1000 coins`
2. Cerrar y abrir inventario
3. Click derecho en el billete → **crash**

### Comportamiento esperado
El billete se canjee y sume 1000 al balance.

### Comportamiento actual
```
[ERROR] Could not pass event PlayerInteractEvent to Vault v2.1.0
org.bukkit.event.EventException: null
  at org.bukkit.plugin.java.JavaPluginLoader$1.execute(JavaPluginLoader.java:310) ~[?:?]
Caused by: net.milkbowl.vault.services.HMACValidationException
  at ...
```

### Output de comandos de debug
- `/vault verify` → pastebin o texto
- `/vault admin info` →
- `/vault admin storage` →
- `/vault debug pastebin` → link

### Adjuntos
- `latest.log` completo (no recortado)
- `config.yml` completo (oculta passwords)
- Captura de pantalla si es GUI / visual
```

---

## Report template (Discord)

Pega esto en `#support`:

```
**Plataforma:** Paper 1.20.1
**Vault:** 2.1.0 legacy
**Java:** 17
**Dependencias:** LuckPerms, PlaceholderAPI, Skript

Problema:
> [Vault] HMAC lore mismatch 5 campos vs 3

Ya probé:
- /vault verify → 9/9 OK ✅
- Troubleshooting §1 → hice migrate pero falla

Logs: https://paste.gg/...
```

---

## SLA y tiempos

| Issue | Prioridad | SLA respuesta |
|---|---|---|
| Crash / pérdida de datos | 🔴 P0 | < 8h hábiles |
| Billete inválido / dupe | 🟠 P1 | < 24h |
| Balance inconsistente | 🟠 P1 | < 24h |
| Placeholder no funciona | 🟡 P2 | 3–5 días |
| Traducción faltante | 🟢 P3 | Semanal |
| Feature request | 🔵 Backlog | Sprint a sprint |

---

## Preguntas frecuentes

**¿Vault 2.1 es compatible con Vault 1.x plugins?**
Sí. `VaultPlugin.getEconomyProvider()` devuelve la interfaz `Economy` legacy y la `SimpleEconomy` moderna. Tus plugins no notan el cambio.

**¿Puedo cambiar `hmac.secret` sin romper billetes?**
Sí, usa `previous_secret` y `migration: true` durante 30 días (Changelog / Contribute).

**¿Vault toca los paquetes net.milkbowl.vault viejos?**
Sí, los mantiene por compatibilidad binaria, pero el código nuevo va bajo `net.milkbowl.vault.*`.

---

## Security disclosures (critical)

Si encuentras un fallo crítico (duplicar billetes, bypass HMAC, SQL injection, ejecución remota): **NO** abras issue público.

Envía un correo a:
```
security [at] vault-economy.dev
```
con PGP key fingerprint publicada en el README. Incluye reproducción paso a paso y parche si lo tienes.

Tiempo respuesta **72h** para críticos.
