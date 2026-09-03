---
title: Billete físico "invalid" / no se puede canjear
description: Por qué un billete de papel dice note.redeem.invalid. HMAC, PDC, secret.dat, multi-idioma lore, anti-dupe already_redeemed.
---

# FAQ: billete físico inválido (`note.redeem.invalid`)

Al hacer **right click** con un billete `PAPER` aparece el mensaje `note.redeem.invalid` o `note.redeem.already_redeemed`. Aquí los casos por orden de probabilidad.

## 1. El billete ya fue canjeado (`already_redeemed`)

Cuando un billete se canjea con éxito, `redeemNote()` guarda el `noteId` en `redeemed_notes.yml`:

```yaml
redeemed:
  - a1b2c3d4e5f60789
  - 73af99c1be22f0a1
```

Si vuelven a intentar canjear la **misma ID** (duplicado por /give, inventario creativo, plugin duplicador...):
```java
if (redeemed.containsKey(noteId)) {
    player.sendMessage("note.redeem.already_redeemed");
    return false;
}
```

**Esta comprobación es GLOBAL**, no por jugador — si PlayerA sacó $100, canjeó, luego PlayerB intenta canjear un papel con la misma firma HMAC, se rechaza.

## 2. `note-secret.dat` se regeneró / no coincide

La firma `HMAC-SHA256` usa una clave de 32 bytes alojada en `.note-secret.dat` (oculta). Si borras el archivo, en el próximo arranque `PhysicalNoteService.generateSecret()` crea una clave **nueva y diferente**.

Consecuencia: **todos los billetes antiguos generados con la otra clave** devolverán HMAC erróneo → `invalid`.

**Regla crítica**: nunca borres `.note-secret.dat` sin migrar billetes antes. Haz backup.

## 3. Fallo de capa: PDC no disponible + lore corrupto

`extractNoteData()` sigue el orden:

1. **PDC 1.14+** → intenta leer `note_id`, `note_amount`, ..., `note_sig` via reflection. Si las 6 claves existen y la firma `hmac(noteId|cid|amount|issuerId|issuedAt) == sig` → acepta.
2. **Fallback Lore** → solo si PDC no existe o falló la firma. Parsea las líneas del lore buscando prefijos i18n + la línea `§8SIG: <hash>`. Valida `hmac(noteId|currency|amount) == sig`.

Si en un servidor Paper 1.20+ le pegas lore de texto pero el PDC fue editado manualmente (NBT-editor) la firma falla → vuelve a intentar por lore y si el lore tampoco cuadra, `note.redeem.invalid`.

## 4. Etiquetas del lore no coinciden con los 11 idiomas

`extractFallback()` usa listas dinámicas generadas de `messages_*.yml` pero también **fallback hardcodeados** (Español, Inglés, Portugués, Francés, Alemán, Neerlandés, Polaco, Ruso, Chino simplificado, Chino tradicional, Hindi).

Si un billete se generó con un plugin de traducción externa que cambió el texto a algo NO contemplado (ej: "Valor:" en vez de "Importe:") → el parser no encuentra la línea → devuelve `null` → `invalid`.

Diagnóstico: rompe un billete y pégale `/item info`. Revisa que las líneas sean del estilo:
```
Moneda: $
Importe: 500
Emisor: Notch
Nº serie: a1b2c3d4e5f60789
Right click para canjear
SIG: abcdef123456...
```

## 5. `parseAmountLoose` no reconoce decimales raros

Lore generado en locale francés (`1 000,50 €`) o chino (`1,234.56`) con separadores extraños. El parser admite `.` como miles y `,` como decimal, o al revés, según cual aparezca en última posición como separador.

Si el valor es `1,,50` o `1.2.3.4` la limpieza regex `[^0-9.,]` + heurística falla y devuelve null.

## 6. `looksLikeNote()` pero no es válido

Si el papel lleva palabras como "Billete", "Note", "Billet", "Schein"..., pero NO tiene firma HMAC (fue creado por un jugador con `ItemMeta lore` manual), `PhysicalNoteService.onInteract()` envía `note.redeem.invalid` y cancela el evento para evitar confusión:
```java
if (looksLikeNote(stack)) {
    p.sendMessage(messages.chat("note.redeem.invalid"));
    event.setCancelled(true);
}
```
Es una protección para que no se hagan pasar ítems cualquiera por billetes "de mentira".
