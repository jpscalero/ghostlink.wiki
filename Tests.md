# Estado de los Tests (v0.0.0.6)

GhostLink se toma la seguridad y la fiabilidad criptográfica muy en serio.
Nuestro *suite* de pruebas actual contiene **169 tests automatizados** que cubren el 100% del motor criptográfico del núcleo, la identidad humana y la persistencia local cifrada. Todos los tests se ejecutan sobre Node.js usando `libsodium-wrappers-sumo`.

La ejecución se realiza con `pnpm run test:all`.
**No hay ningún fallo en la rama principal.**

## Desglose de Pruebas: 169 / 169 Pasados

### 1. Pruebas Base de libsodium (25/25) ✅
Valida las primitivas elementales antes de ser orquestadas por protocolos más altos.
* Algoritmos: `Ed25519` (firmas), `X25519` (Diffie-Hellman), `BLAKE2b` (hashing) y `XChaCha20-Poly1305-IETF` (AEAD simétrico).
* Pruebas de manipulaciones (MITM).

### 2. X3DH Keystore (57/57) ✅
Validación del handshake Extended Triple Diffie-Hellman según el estándar de Signal.
* Generación de Identity Keys, Signed PreKeys y 100 One-Time PreKeys.
* Handshake asíncrono con y sin One-Time PreKeys.
* Exportación e importación de bundles públicos (payloads HEX a Uint8Array y viceversa).
* Defensa contra bundles con firmas SPK inválidas.

### 3. Identity & BIP39 (41/41) ✅
El motor de identidades humanas y mnemónicas de 24 palabras.
* Derivación determinista del `GhostLink ID` a partir de `Ed25519` pubkey.
* Recuperación de semilla de 256-bits usando BIP39 y el diccionario de 2048 palabras.
* Validación estricta del diccionario local.
* Comprobación de checksums falsos en la frase.
* Cifrado/Descifrado (wrapping) de la Identity Key usando una *passphrase*.

### 4. Double Ratchet Algorithm (24/24) ✅
El corazón del cifrado E2E, asegurando *Forward Secrecy* y *Break-in Recovery*.
* Cifrado en ping-pong de 10 iteraciones y de 5 mensajes en una sola dirección.
* Mutación comprobada del `KDF Chain` (mensajes idénticos generan ciphertexts y nonces distintos).
* Soporte nativo para mensajes fuera de orden con simulación hasta el límite de `MAX_SKIP`.
* Funciones de exportación e importación del estado completo de la sesión.
* Integración fluida (End-to-End Test) encadenando un handshake `X3DH` inicial seguido de un `Double Ratchet` continuo.

### 5. Encrypted IndexedDB (22/22) ✅
La capa de persistencia 100% cifrada. Se testea utilizando `fake-indexeddb`.
* Derivación de la clave principal `db-key` usando `Argon2id` a partir del salt del usuario.
* Cifrado/Descifrado opaco de *Identidades*, *Contactos*, *Mensajes* y *Configuraciones*.
* Validación RAW a bajo nivel de la base de datos confirmando que el texto claro nunca, jamás toca el disco.
* Perservación estricta de las primary-keys (textos en claro mínimos requeridos para índices).
* Limpieza en memoria profunda (zeroing) al cerrar la conexión a la base de datos.

---

> [!NOTE]
> Estas pruebas garantizan que cualquier cambio futuro o refactorización de GhostLink no introducirá vulnerabilidades críticas subyacentes sin hacer estallar la alarma en el proceso CI.
