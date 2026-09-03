---
title: Troubleshooting
description: Guía paso a paso de resolución de problemas comunes en Vault 2.1.0: billetes inválidos, balances perdidos, pagos offline sin cobrar, colores no renderizados y textos pegados al prefix.
---

# Troubleshooting Vault 2.1.0

Sigue estos pasos en orden para diagnosticar y resolver los errores más frecuentes.

---

## 1. ❌ Billete inválido al canjear / crear

**Síntoma:** El billete físico no se valida y sale `BILLETE INVÁLIDO` o `HMAC mismatch`.

### Paso (a): Otro idioma sin labels del fallback

Los billetes parsean el lore usando las `labels` del idioma activo. Si el servidor cambió a otro idioma pero los billetes fueron emitidos en inglés, falla el parse.

```yaml
# messages_es.yml   →  labels para billetes en español
note:
  label_amount: "&fValor:"
  label_currency: "&fMoneda:"
  label_owner: "&fEmitido por:"
  label_date: "&fFecha:"
  label_id: "&fID:"

# messages_en.yml (fallback)
note:
  label_amount: "&fAmount:"
  label_currency: "&fCurrency:"
  label_owner: "&fIssued by:"
  label_date: "&fDate:"
  label_id: "&fID:"
```

✅ **Solución:**
- Mantén consistentes los labels de `note.label_*` en los 11 idiomas.
- O usa `/vault notes migrate` para re-etiquetar todos los billetes de inventarios conocidos al idioma activo.

### Paso (b): HMAC lore mismatch (firma 5 campos vs 3 campos)

Vault 2.1.0 firma con **5 campos**:
```
uuid | amount | currency | owner | issuedAt
```

Si un billete fue firmado con 3 campos (Vault 1.x) o 6 campos (versiones RC), `verifyHmac()` falla.

```
[Vault] ⚠ HMAC lore mismatch
  → Esperados: 5 campos (uuid|amount|currency|owner|issuedAt)
  → Recibidos: 3 campos (uuid|amount|currency)
```

✅ **Solución:**
- No cambies el orden ni número de campos del payload HMAC.
- Si migraste desde v1.x, habilita modo migración:

```yaml
hmac:
  version: 2
  migration: true            # acepta v1 (3 campos) y v2 (5 campos)
  previous_secret: ""        # si rotaste la clave, pon la anterior aquí
  migration_duration_days: 30
```

Luego, fuerza el re-firmado:
```
/vault notes re-sign-all --dry-run    # Simula
/vault notes re-sign-all              # Re-emite billetes con firma 2.1.0
```

---

## 2. ❌ Balance perdido al reiniciar

**Síntoma:** Después de `/reload` o restart algunos jugadores tienen balance a 0.

### Paso (a): Tarea `runTask` diferida limpiaba `CurrencyData`

En versiones pre-2.1.0 había un bug donde una tarea `runTask` programada sin `runTaskAsynchronously` tocaba `CurrencyData#write` fuera del ciclo flush, resultando en snapshot parcial.

```
[Vault] ⚠ Flush incompleto detectado en shutdown anterior
        → 15,420 dirty entries no se persistieron.
```

✅ **Arreglado en 2.1.0** con:
- `onDisable()` espera al pool asíncrono 5 segundos.
- `CurrencyData` usa `CopyOnWriteHashMap` inmutable durante snapshot.

Si te pasa aún:
```yaml
storage:
  write_behind: false     # Desactiva cache write-behind
  flush_interval_ticks: 1200   # Flush cada 60s más agresivo
  shutdown_wait_seconds: 15    # Espera más al apagar
```

### Paso (b): Reload sin snapshot RAM

`/reload confirm` de Bukkit no llama `onDisable()` limpiamente y pierdes la RAM si el flush no se ejecutó.

✅ **Buenas prácticas:**
- Nunca uses `/reload`. Usa `/plugman reload Vault` o restart completo.
- Antes de apagar: `/vault flush now` → fuerza persistencia inmediata.
- Activa double-write:

```yaml
storage:
  double_write_yaml: true   # Escribe YAML + MySQL en paralelo
```

Recuperación rápida si perdiste datos:
```
/vault restore snapshot 2025-09-02T18:00
```
(restaura el último JSON snapshot de `plugins/Vault/backups/`)

---

## 3. ❌ Pagos offline sin cobrar (pay pending)

**Síntoma:** El jugador envía `/pay Notch 500` y Notch no recibe los 500 al conectar.

### Paso (a): `pay_pending.max_on_join` demasiado bajo

```yaml
pay_pending:
  max_per_player: 20     # Max cobros pendientes por jugador
  max_on_join: 5         # ⚠ Solo procesa 5 por join; el resto espera
  batch_delay_ticks: 40  # Espera 2s antes de procesar
```

Si `max_on_join: 5` y el jugador tiene 12 pagos pendientes, los últimos 7 quedan en cola hasta el siguiente login.

✅ **Solución:**
```yaml
pay_pending:
  max_on_join: 50
  batch_delay_ticks: 20
  expire_after_days: 30
  max_total_queue: 1000
```

Ver cola:
```
/vault pending list Notch
---
Pagos pendientes de Notch: 12
  #1  +500 coins  PlayerA  2h
  #2  +120 coins  PlayerB  5h
  ...
```

Forzar entrega:
```
/vault pending deliver Notch  (entrega todos los pendientes)
```

### Paso (b): Permisos `charge.*` bloqueados

Si el pagador no tiene `vault.charge.request` o el receptor no tiene `vault.charge.accept`, el cobro se marca `DENIED`.

```
/vault pending inspect 12345
---
ChargeRequest id=12345
  from: PlayerA
  to: Notch
  amount: 500 coins
  status: DENIED  (receptor lacks vault.charge.accept)
```

✅ **Solución:**
```
/lp group default permission set vault.charge.accept true
/lp group default permission set vault.charge.request true
```

---

## 4. ❌ Colores no renderizan en billetes (§6 no se ve)

**Síntoma:** El billete físico muestra `§6$1,500` literal en vez de color dorado.

**Causa típica:** Se usa `economy.format()` solo, sin `colorize()` previo al render.

```java
// ❌ MAL - sin colorize
meta.setLore(List.of(economy.format(amount)));

// ✅ BIEN - colorize recorre § y ChatColor.translateAlternate
String loreLine = colorize(economy.format(amount));
meta.setLore(List.of(loreLine));
```

Si tocas plugins terceros (Skript, DeluxeMenus):

```skript
# Skript - usa %colored_{expr}%
set lore of item to "&6%colored_formatted balance of player%"
```

```yaml
# DeluxeMenus - color por default OK pero si hay RAW:
lore:
  - "color: '&6%vault_balance_formatted%'"
```

Check rápido:
```
/vault debug note test-sample
→ Devuelve el lore exacto con § visibles.
```

---

## 5. ❌ Textos pegados al prefix [Vault]

**Síntoma:** En el chat sale `[Vault]Tu mensaje` en vez de `[Vault] Tu mensaje` (falta un espacio).

**Causa:** Concatenación manual de prefix.

```java
// ❌ MAL - concat sin espacio
player.sendMessage("[Vault] " + mensaje);  // parece ok
// PERO si alguien cambia messages.prefix = "[Vault]" sin trailing → choca

// Más MAL:
String prefix = plugin.getConfig().getString("prefix");
player.sendMessage(prefix + mensaje);      // Pega el texto.
```

✅ **Usa siempre `Messages.prefixed()`:**

```java
@Inject Messages messages;

// ✅ BIEN - garantiza "prefix + ' ' + body"
player.sendMessage(messages.prefixed("cmd.pay.success", amount, target));
```

`messages.prefixed()` internamente:
```java
return prefix + " " + format(key, args);
```

Si desarrollas addons, usa:
```java
VaultPlugin.getInstance().getMessages().prefixed("mi.key");
```

---

## Diagrama de flujo para soporte

```
Usuario reporta bug
  │
  ├─ /vault admin info  → confirmar versión 2.1.0, provider, storage
  │
  ├─ /vault debug pastebin  → sube logs/config/locale
  │
  ├─ Síntoma = billete inválido    → §1
  ├─ Síntoma = balance perdido     → §2
  ├─ Síntoma = pago offline        → §3
  ├─ Síntoma = colores §           → §4
  └─ Síntoma = prefix pegado       → §5
```

## Comandos de diagnóstico

```
/vault admin info         → Resumen estado
/vault admin storage      → MySQL/YAML status + dirty
/vault verify             → 9 checks automáticos
/vault debug pastebin     → Sube logs a dpaste
/vault flush now          → Forzar escritura
/vault restore list       → Snapshots disponibles
/vault notes migrate      → Migración billetes
/vault pending list       → Pagos pendientes
```

## Checklist rápido cierre ticket

- [ ] Versión del plugin (2.1.0 legacy o modern)
- [ ] Java 17 / 21 (según perfil)
- [ ] `/vault verify` 9/9 passed
- [ ] Log con nivel DEBUG en `config.yml → logger: DEBUG`
- [ ] Config `storage:` y `hmac:`
- [ ] Output de `/vault admin storage`
- [ ] Idioma activo y contenido de `messages_xx.yml` labels billetes
