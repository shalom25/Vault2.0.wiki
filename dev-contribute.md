---
title: Contribute
description: Setup Maven, perfiles legacy/modern (Java 17/21), reglas i18n 11 idiomas, regla de prefix + espacio, notas HMAC.
---

# Contribuir a Vault 2.1.0

Guía para desarrolladores que quieren contribuir al proyecto.

## Requisitos

- Git
- JDK 17 (perfil legacy) + JDK 21 (perfil modern)
- Maven 3.9+ (via Maven Wrapper incluido)
- Spigot BuildTools (para servidores 1.8.8 a 1.21)

## Clonar Repositorio

```bash
git clone https://github.com/tuorg/Vault.git
cd Vault
```

## Compilar con Maven Wrapper

Vault incluye **perfiles Maven** para builds duales (Java 17 legacy + Java 21 modern).

| Perfil | Java Target | Minecraft | Comando |
|---|---|---|---|
| `legacy` | 17 | 1.8.8 - 1.20.4 | `mvnw -DskipTests package -P legacy` |
| `modern` | 21 | 1.20.5 - 1.21+ | `mvnw -DskipTests package -P modern` |
| `all` | ambos | completo | `mvnw -DskipTests package -P all` |

```bash
# Build legacy (1.8.x - 1.20.x con Java 17)
./mvnw clean package -DskipTests -P legacy
# Salida: target/Vault-2.1.0-legacy.jar

# Build modern (1.20.5+ con Java 21)
./mvnw clean package -DskipTests -P modern
# Salida: target/Vault-2.1.0-modern.jar

# Build completo (los dos jars)
./mvnw clean package -DskipTests -P all
```

## Perfiles Maven (pom.xml)

```xml
<profiles>
    <!-- Java 17 para versiones legacy -->
    <profile>
        <id>legacy</id>
        <properties>
            <maven.compiler.source>17</maven.compiler.source>
            <maven.compiler.target>17</maven.compiler.target>
            <maven.compiler.release>17</maven.compiler.release>
            <classifier>legacy</classifier>
        </properties>
    </profile>

    <!-- Java 21 para versiones modern -->
    <profile>
        <id>modern</id>
        <properties>
            <maven.compiler.source>21</maven.compiler.source>
            <maven.compiler.target>21</maven.compiler.target>
            <maven.compiler.release>21</maven.compiler.release>
            <classifier>modern</classifier>
        </properties>
    </profile>
</profiles>
```

## Ejecutar Tests

```bash
./mvnw test -P legacy

# Cobertura
./mvnw test jacoco:report -P legacy
```

## Reglas i18n (11 idiomas)

Vault soporta 11 idiomas oficiales. Cada nuevo mensaje **debe** agregarse a los 11 archivos `messages_xx.yml`:

| Archivo | Idioma | Código |
|---|---|---|
| `messages_en.yml` | English | en |
| `messages_es.yml` | Español | es |
| `messages_pt.yml` | Português | pt |
| `messages_fr.yml` | Français | fr |
| `messages_de.yml` | Deutsch | de |
| `messages_it.yml` | Italiano | it |
| `messages_ru.yml` | Русский | ru |
| `messages_zh.yml` | 中文 | zh |
| `messages_ja.yml` | 日本語 | ja |
| `messages_ko.yml` | 한국어 | ko |
| `messages_ar.yml` | العربية | ar |

### Ejemplo de mensaje nuevo

```yaml
# messages_en.yml
cmd.pay.success: "&aYou sent %amount% to %player%"
cmd.pay.received: "&a%player% sent you %amount%"

# messages_es.yml (OBLIGATORIO, si faltas falla build)
cmd.pay.success: "&aEnviaste %amount% a %player%"
cmd.pay.received: "&a%player% te envió %amount%"
```

Si tu PR toca mensajes y **faltan** traducciones en los 11 idiomas, el CI falla con `I18nLinter: 4 messages missing`.

## Regla: Prefix + Espacio

Todo mensaje enviado por chat **NUNCA** concatena el prefijo manualmente. Usa `messages.prefixed(key)`:

```java
// ❌ MAL
player.sendMessage("[Vault] " + message);      // No - causa "Textos pegados al prefix"

// ✅ BIEN - Messages API gestiona el espacio automáticamente
player.sendMessage(messages.prefixed("cmd.pay.success", amount, target));
```

```java
// Implementación en Messages.java:
public String prefixed(String key, Object... args) {
    String prefix = get("prefix");              // "[Vault]"
    String body = format(key, args);            // "Enviaste $50 a Notch"
    return prefix + " " + body;                 // ✅ espacio correcto siempre
}
```

## Regla: No `StringBuilder` sin `colorize()` + `format()`

```java
// ❌ MAL - colores sin renderizar en billetes
ItemMeta meta = ...;
meta.setLore(List.of(economy.format(monto)));

// ✅ BIEN
String linea = colorize(economy.format(monto));
meta.setLore(List.of(linea));
```

## HMAC Anti-Dupe (Notas)

**Importante** al tocar billetes físicos (PDC Paper / ItemMeta legacy).

El billete **no** es solo lore. Tiene firma HMAC-SHA256 de 5 campos:

```
1) uuid     (UUID.random único)
2) amount   (BigDecimal)
3) currency (String)
4) owner    (UUID que lo creó)
5) issuedAt (epoch ms)
```

Se firma con `Vault.hmacSecret` desde `config.yml`:

```java
// Ejemplo firma HMAC:
String payload = uuid + "|" + amount + "|" + currency + "|" + owner + "|" + issuedAt;
Mac hmac = Mac.getInstance("HmacSHA256");
hmac.init(new SecretKeySpec(secret.getBytes(), "HmacSHA256"));
String signature = Base64.encode(hmac.doFinal(payload.getBytes()));
```

Al canjear:

```java
if (!verifyHmac(reconstructedPayload, signatureFromLoreOrPDC)) {
    throw new NoteTamperedException("BILLETE FALSIFICADO");
}
```

### ⚠ No cambies el orden de los 5 campos

Si añades un campo y el firmante sigue firmando 5 campos pero el validador espera 6, `HMAC lore mismatch (5 campos vs 6)` y todos los billetes existentes se invalidan. Para añadir campos, usa la versión HMAC:

```yaml
hmac:
  version: 2       # v1 = 5 campos, v2 = 6 (nuevo campo)
  migration: true  # acepta ambos durante 1 mes
```

## Pull Request Checklist

- [ ] `mvnw -DskipTests package -P legacy` compila OK
- [ ] `mvnw -DskipTests package -P modern` compila OK
- [ ] `mvnw test` pasa
- [ ] Mensajes agregados en los 11 `messages_xx.yml`
- [ ] No concatenar prefijos manualmente; usar `messages.prefixed()`
- [ ] Billetes nuevos pasan por HMAC correcto (5 campos)
- [ ] Usar `colorize(economy.format(...))` en lore de items
- [ ] DB schema si cambias: migración Flyway nueva en `src/main/resources/db/migration/`
- [ ] Registro de logs en changelog propio del PR

## HMAC Secret Rotation

```yaml
# config.yml
hmac:
  secret: "CAMBIA_ESTE_STRING_POR_UNO_SEGURO_DE_32_BYTES"
  rotate_in_progress: false
  previous_secret: ""   # Cuando rotes, pon el viejo aquí durante 30 días
```

```bash
# Generar clave segura:
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

## IDE Setup

Importa el proyecto como **Maven project** en IntelliJ / Eclipse / VSCode.

```
File → Open... → pom.xml
Maven → Profiles → activa 'legacy' por defecto
Run → Edit Config → 'Bukkit' with 1.20.4 server for test
```
