# Plan de Implementación: v0.0.0.2 (Keypairs y PreKeys)

## Objetivo
Implementar la infraestructura base de claves (KeyStore) requerida para el protocolo **X3DH** (Extended Triple Diffie-Hellman). 
Según el roadmap, esta versión se encarga de generar y administrar las Identity Keys, la Signed PreKey y las 100 One-Time PreKeys (OPKs).

*(Nota: En la interacción anterior, me salté esta fase y propuse la v0.0.0.3 por error. Este plan corrige esa desviación y se enfoca estrictamente en la v0.0.0.2).*

## Tareas Propuestas

### 1. Gestor de Claves (`src/crypto/keystore.js`)
Se creará un nuevo módulo encargado de generar el "PreKey Bundle" que los usuarios publicarán en el servidor para recibir mensajes asíncronos.

#### Funcionalidades a implementar:
- **`generateIdentity()`**: Genera el par de claves a largo plazo (`Ed25519` para firma y su equivalente `X25519` para DH).
- **`generateSignedPreKey(identityPrivateKey, keyId)`**:
  - Genera un nuevo par de claves `X25519` (Signed PreKey).
  - Firma la clave pública con la clave privada de Identidad (`Ed25519`).
  - Retorna la clave, la firma y su ID.
- **`generateOneTimePreKeys(count = 100, startId = 1)`**:
  - Genera `count` pares de claves `X25519`.
  - Retorna un array con `{ id, publicKey, privateKey }`.
- **`generatePreKeyBundle()`**:
  - Orquesta las funciones anteriores para generar un paquete completo listo para ser exportado.
  - El "Bundle Público" contendrá: Identity Public Key, Signed PreKey Public + Signature, y las 100 OPKs Públicas.

### 2. Tests de KeyStore (`tests/test-keystore.js`)
- Validar que se generan exactamente 100 OPKs.
- Verificar criptográficamente que la firma de la Signed PreKey es válida usando la Identity Public Key.
- Asegurar que la estructura del "PreKey Bundle" tiene el formato correcto para futuras transmisiones (serialización).

---

> [!IMPORTANT]
> **Revisión del Usuario:**
> Esta es la base matemática real que hace que Signal o GhostLink sean seguros de forma asíncrona (el protocolo X3DH). ¿Aprobamos este plan corregido para empezar a codificar la **v0.0.0.2**?
