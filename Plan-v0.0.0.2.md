# Plan de Implementación: v0.0.0.2 (Identidad GhostLink)

Esta versión establecerá cómo los usuarios se identifican en GhostLink y cómo protegen sus claves de forma local.

## Objetivo
Implementar la capa de identidad que incluye: la generación de un ID único (GL-ID), la creación de una Frase de Recuperación (24 palabras) y la protección cifrada de estas claves usando una contraseña del usuario (passphrase).

## Tareas Propuestas

### 1. Dependencias
- Instalación de la librería `bip39` para la generación de mnemotécnicos (Recovery Phrase) estandarizados. Utilizaremos el diccionario en español.

### 2. Módulo de Identidad (`src/crypto/identity.js`)
Se creará este nuevo archivo que orquestará la identidad del usuario, usando el motor criptográfico creado en la v0.0.0.1.

#### Funciones a implementar:
- **`generateRecoveryPhrase()`**: Genera 24 palabras aleatorias (BIP39).
- **`generateIdentityFromPhrase(phrase)`**:
  - Deriva una semilla (`seed`) usando la frase.
  - Genera el `Ed25519 Signing Keypair` maestro a partir de la semilla.
  - Genera el `X25519 DH Keypair` maestro.
  - Genera el **GhostLink ID** derivado de la clave pública (ej: `GL-A1B2-C3D4-E5F6-G7H8`).
- **`encryptIdentity(identity, passphrase)`**:
  - Deriva una clave fuerte usando `Argon2id` (desde `helpers.js`).
  - Cifra todo el objeto de identidad (claves privadas incluidas) con `XChaCha20-Poly1305`.
- **`decryptIdentity(encryptedIdentity, passphrase)`**:
  - Proceso inverso para desbloquear la identidad al abrir la app.

### 3. Tests (`tests/test-identity.js`)
- Validar que las 24 palabras siempre generen exactamente la misma identidad (mismas claves, mismo GL-ID).
- Validar que el cifrado y descifrado de la identidad con la contraseña funcione correctamente.
- Verificar que una contraseña incorrecta arroje un error claro.

---

> [!IMPORTANT]
> **Revisión del Usuario:**
> Esta arquitectura garantiza que GhostLink no dependa de servidores ni correos para la identidad. Todo vive en la Frase de Recuperación. ¿Aprobamos este plan técnico para empezar a codificar la **v0.0.0.2**?
