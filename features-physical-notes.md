---
title: Billetes físicos
description: Retira dinero como ítems PAPER con firma criptográfica HMAC-SHA256 anti-duplicado. Soporte PersistentDataContainer 1.14+ y lore legacy.
---

# Billetes físicos (`/vault withdraw`)

Convierte saldo digital en **ítems físicos de papel** canjeables. Cada billete lleva una **firma HMAC-SHA256** que hace inviable la duplicación por NBT / plugins externos.

## Retirar billetes

```
/vault withdraw <monto>
```

Permiso requerido: `vault.withdraw` (por defecto `true`).

El flujo:
1. Valida monto positivo y retira del wallet con `TxType.NOTE_WITHDRAW`
2. Genera `noteId` aleatorio de 16 caracteres hex (UUID truncado)
3. Construye un `ItemStack` de `Material.PAPER` con display name + lore i18n
4. Almacena metadatos firmados y entrega el ítem al jugador

## Almacenamiento seguro — doble capa

### Capa 1: PersistentDataContainer (1.14+)

Si la API de `NamespacedKey` + `PersistentDataContainer` está disponible en runtime, se guardan 6 claves via reflection (PhysicalNoteService.java:89-132):

| Clave NamespacedKey    | Tipo    | Contenido                              |
|------------------------|---------|----------------------------------------|
| `vault:note_id`        | STRING  | ID único del billete                   |
| `vault:note_amount`    | DOUBLE  | Importe                                |
| `vault:note_currency`  | STRING  | ID moneda (ej. `default`)              |
| `vault:note_issuer`    | STRING  | UUID emisor                            |
| `vault:note_issued_at` | LONG    | Timestamp emisión (ms epoch)           |
| `vault:note_sig`       | STRING  | HMAC(payload) en Base64 URL-safe       |

Payload firmado: `noteId|cid|amount|issuerId|issuedAt`

### Capa 2: Lore HMAC legacy (1.8 – 1.13)

Si PDC no existe, se valida la firma **escrita como última línea del lore**:
```
§8SIG: <HMAC(noteId|currency|amount)>
```

Se extraen las etiquetas del lore mediante parsers dinámicos.

## Extracción i18n dinámica de etiquetas

Para compatibilidad con los **11 idiomas** y billetes antiguos generados pre-v2.1, `extractFallback()` detecta prefijos como "Nº serie", "Importe", "Moneda" usando `labelStarts()` + listas de fallback hardcodeadas (PhysicalNoteService.java:408-482):

**Nº serie** — Detecta: `Nº serie` / `Serial` / `S/N` / `Número de série` / `Seriennummer` / `Numer seryjny` / `Серийный номер` / `序列号` / `序號` / `क्रम संख्या`

**Importe** — Detecta: `Importe` / `Amount` / `Valor` / `Montant` / `Betrag` / `Bedrag` / `Kwota` / `Сумма` / `金额` / `金額` / `राशि`

**Moneda** — Detecta: `Moneda` / `Currency` / `Moeda` / `Devise` / `Währung` / `Valuta` / `Waluta` / `Валюта` / `货币` / `貨幣` / `मुद्रा`

Adicionalmente `parseAmountLoose()` interpreta separadores decimales/millares `.` y `,` según posición (última aparición = decimal).

## Canjear billetes

**Click derecho** con el billete en mano (aire o bloque) dispara `PlayerInteractEvent`. El flujo:

1. `extractNoteData()` valida PDC primero, luego fallback lore
2. Comprueba la tabla `redeemed_notes.yml` de IDs ya canjeados
3. Si es nuevo: deposita el monto → `TxType.NOTE_REDEEM` → marca como canjeado
4. Elimina 1 unidad del stack (o `setItemInHand(null)` si cantidad = 1)

### Anti-dupe window + redeemed_notes

- **redeemed_notes.yml** almacena la lista global de IDs canjeados (persistente en disco)
- `ConcurrentHashMap` en memoria como caché rápida
- Si HMAC no coincide o el ID ya fue usado, devuelve `note.redeem.invalid` o `note.redeem.already_redeemed`

### Secreto HMAC

Se genera con `SecureRandom` → 32 bytes y se guarda en `.note-secret.dat` (oculto con `attrib +H` en Windows). **Sin este archivo no se puede validar ningún billete existente.**
