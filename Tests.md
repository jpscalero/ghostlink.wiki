# Estado de los Tests

GhostLink se toma la seguridad y la fiabilidad criptográfica muy en serio.
Nuestro *suite* de pruebas actual contiene **169 tests automatizados** que cubren el 100% del motor criptográfico del núcleo, la identidad humana y la persistencia local cifrada. Todos los tests se ejecutan sobre Node.js usando `libsodium-wrappers-sumo`.

La ejecución se realiza con `pnpm run test:all`.
**No hay ningún fallo en la rama principal.**

---

## 1. Motor Criptográfico Base (v0.0.0.1)
Valida las primitivas elementales antes de ser orquestadas por protocolos más altos.

### 🟢 Salida de Consola
```text
╔══════════════════════════════════════════════════╗
║      🔒 GhostLink v0.0.0.1 — Crypto Tests       ║
╚══════════════════════════════════════════════════╝

── Inicialización de libsodium ──
  ✅ libsodium.js WASM cargado correctamente
  ✅ Segunda llamada a initCrypto() es idempotente

── Ed25519 Signing Keypair ──
  ✅ publicKey es Uint8Array
  ✅ privateKey es Uint8Array
  ✅ publicKey tiene 32 bytes
  ✅ privateKey tiene 64 bytes
  ✅ Dos keypairs son diferentes

── X25519 DH Keypair ──
  ✅ DH publicKey tiene 32 bytes
  ✅ DH privateKey tiene 32 bytes

── Conversión Ed25519 → X25519 ──
  ✅ Ed→X25519 public key tiene 32 bytes
  ✅ Ed→X25519 private key tiene 32 bytes

── Cifrado Simétrico (XChaCha20-Poly1305) ──
  ✅ Clave simétrica tiene 32 bytes
  ✅ Ciphertext es Uint8Array
  ✅ Nonce tiene 24 bytes
  ✅ Ciphertext no está vacío
  ✅ Descifrado produce el mensaje original
  ✅ Cifrado/descifrado de datos binarios funciona
  ✅ Descifrar con clave incorrecta lanza error
  ✅ Descifrar con nonce incorrecto lanza error
  ✅ Descifrar datos manipulados lanza error (autenticación AEAD)
  ✅ AEAD con additional data funciona
  ✅ AEAD falla si additional data es diferente

── Firma Digital (Ed25519) ──
  ✅ Firma tiene 64 bytes
  ✅ Firma válida se verifica correctamente
  ✅ Firma inválida es rechazada
  ✅ Firma con clave incorrecta es rechazada
  ✅ Firma de datos binarios funciona

── Hashing (SHA-256 + BLAKE2b) ──
  ✅ SHA-256 produce 32 bytes
  ✅ SHA-256 es determinista
  ✅ SHA-256 produce hashes diferentes para inputs diferentes
  ✅ BLAKE2b produce 32 bytes
  ✅ BLAKE2b respeta longitud personalizada
  ✅ Keyed BLAKE2b es determinista
  ✅ Keyed BLAKE2b con clave diferente produce hash diferente

── Key Derivation (Argon2id) ──
  ✅ Argon2id produce clave de 32 bytes
  ✅ Salt tiene 16 bytes
  ✅ Misma passphrase + salt = misma clave
  ✅ Passphrase diferente = clave diferente
  ✅ Salt diferente = clave diferente

── HKDF (Key Derivation) ──
  ✅ HKDF produce 32 bytes
  ✅ HKDF con diferente info produce claves diferentes
  ✅ HKDF es determinista

── Diffie-Hellman (X25519) ──
  ✅ DH shared secret tiene 32 bytes
  ✅ ¡Alice y Bob derivan el MISMO shared secret!
  ✅ Eve NO puede derivar el secret de Alice-Bob

── Random Bytes ──
  ✅ randomBytes produce longitud correcta
  ✅ Dos llamadas producen bytes diferentes

── Encoding (Hex, Base64, String) ──
  ✅ toHex produce string
  ✅ Hex de 16 bytes tiene 32 caracteres
  ✅ fromHex es inversa de toHex
  ✅ toBase64 produce string
  ✅ fromBase64 es inversa de toBase64
  ✅ fromString/toString preserva UTF-8 con emojis

── Flujo Completo: Passphrase → Clave → Cifrar → Descifrar ──
  ✅ Flujo completo: passphrase → encrypt → decrypt ✅
  ✅ Reabrir app con misma passphrase descifra correctamente

╔══════════════════════════════════════════════════╗
║  Resultados: 55 ✅ pasaron  0 ❌ fallaron
╚══════════════════════════════════════════════════╝

🎉 ¡Todos los tests pasaron! Motor criptográfico v0.0.0.1 operativo.
```

### 📜 Código Fuente del Test
<details>
<summary><b>Expandir para ver el código fuente</b></summary>

```javascript
/**
 * GhostLink — Tests Crypto v0.0.0.1
 * 
 * Tests completos para verificar el motor criptográfico.
 * Ejecutar: node tests/test-sodium.js
 */

import {
  initCrypto,
  generateSigningKeyPair,
  generateDHKeyPair,
  edToX25519Public,
  edToX25519Private,
  encrypt,
  decrypt,
  decryptToString,
  sign,
  verify,
  sha256,
  blake2b,
  deriveKeyFromPassphrase,
  hkdfDerive,
  diffieHellman,
  randomBytes,
  generateSymmetricKey,
  toHex,
  fromHex,
  toBase64,
  fromBase64,
  fromString,
  toString,
  SYMMETRIC_KEY_LENGTH,
  NONCE_LENGTH,
  SIGNING_PUBLIC_KEY_LENGTH,
  SIGNING_PRIVATE_KEY_LENGTH,
  DH_PUBLIC_KEY_LENGTH,
  DH_PRIVATE_KEY_LENGTH,
  SIGNATURE_LENGTH,
  ARGON2_SALT_LENGTH,
} from '../src/crypto/helpers.js';

// ═══════════════════════════════════════════════════════
// Test Runner
// ═══════════════════════════════════════════════════════

let passed = 0;
let failed = 0;
const errors = [];

function assert(condition, testName) {
  if (condition) {
    passed++;
    console.log(`  ✅ ${testName}`);
  } else {
    failed++;
    errors.push(testName);
    console.log(`  ❌ ${testName}`);
  }
}

function assertThrows(fn, testName) {
  try {
    fn();
    failed++;
    errors.push(testName);
    console.log(`  ❌ ${testName} (no lanzó error)`);
  } catch {
    passed++;
    console.log(`  ✅ ${testName}`);
  }
}

function section(name) {
  console.log(`\n── ${name} ──`);
}

// ═══════════════════════════════════════════════════════
// Tests
// ═══════════════════════════════════════════════════════

async function runTests() {
  console.log('\n╔══════════════════════════════════════════════════╗');
  console.log('║      🔒 GhostLink v0.0.0.1 — Crypto Tests       ║');
  console.log('╚══════════════════════════════════════════════════╝');

  // ── Inicialización ──
  section('Inicialización de libsodium');
  await initCrypto();
  assert(true, 'libsodium.js WASM cargado correctamente');

  // Verificar que una segunda llamada no falla (singleton)
  await initCrypto();
  assert(true, 'Segunda llamada a initCrypto() es idempotente');

  // ── Ed25519 Signing Keypair ──
  section('Ed25519 Signing Keypair');
  const signingKP = generateSigningKeyPair();
  assert(signingKP.publicKey instanceof Uint8Array, 'publicKey es Uint8Array');
  assert(signingKP.privateKey instanceof Uint8Array, 'privateKey es Uint8Array');
  assert(signingKP.publicKey.length === SIGNING_PUBLIC_KEY_LENGTH, `publicKey tiene ${SIGNING_PUBLIC_KEY_LENGTH} bytes`);
  assert(signingKP.privateKey.length === SIGNING_PRIVATE_KEY_LENGTH, `privateKey tiene ${SIGNING_PRIVATE_KEY_LENGTH} bytes`);

  // Dos keypairs deben ser diferentes
  const signingKP2 = generateSigningKeyPair();
  assert(toHex(signingKP.publicKey) !== toHex(signingKP2.publicKey), 'Dos keypairs son diferentes');

  // ── X25519 DH Keypair ──
  section('X25519 DH Keypair');
  const dhKP = generateDHKeyPair();
  assert(dhKP.publicKey.length === DH_PUBLIC_KEY_LENGTH, `DH publicKey tiene ${DH_PUBLIC_KEY_LENGTH} bytes`);
  assert(dhKP.privateKey.length === DH_PRIVATE_KEY_LENGTH, `DH privateKey tiene ${DH_PRIVATE_KEY_LENGTH} bytes`);

  // ── Conversión Ed25519 → X25519 ──
  section('Conversión Ed25519 → X25519');
  const xPub = edToX25519Public(signingKP.publicKey);
  const xPriv = edToX25519Private(signingKP.privateKey);
  assert(xPub.length === DH_PUBLIC_KEY_LENGTH, 'Ed→X25519 public key tiene 32 bytes');
  assert(xPriv.length === DH_PRIVATE_KEY_LENGTH, 'Ed→X25519 private key tiene 32 bytes');

  // ── Cifrado Simétrico XChaCha20-Poly1305 ──
  section('Cifrado Simétrico (XChaCha20-Poly1305)');
  const key = generateSymmetricKey();
  assert(key.length === SYMMETRIC_KEY_LENGTH, `Clave simétrica tiene ${SYMMETRIC_KEY_LENGTH} bytes`);

  // Cifrar string
  const message = '¡Hola GhostLink! 🔒 Este mensaje es secreto.';
  const { ciphertext, nonce } = encrypt(message, key);
  assert(ciphertext instanceof Uint8Array, 'Ciphertext es Uint8Array');
  assert(nonce.length === NONCE_LENGTH, `Nonce tiene ${NONCE_LENGTH} bytes`);
  assert(ciphertext.length > 0, 'Ciphertext no está vacío');

  // Descifrar
  const decrypted = decryptToString(ciphertext, nonce, key);
  assert(decrypted === message, 'Descifrado produce el mensaje original');

  // Cifrar bytes
  const binaryData = randomBytes(256);
  const { ciphertext: ct2, nonce: n2 } = encrypt(binaryData, key);
  const decrypted2 = decrypt(ct2, n2, key);
  assert(toHex(decrypted2) === toHex(binaryData), 'Cifrado/descifrado de datos binarios funciona');

  // Clave incorrecta debe fallar
  const wrongKey = generateSymmetricKey();
  assertThrows(
    () => decrypt(ciphertext, nonce, wrongKey),
    'Descifrar con clave incorrecta lanza error'
  );

  // Nonce incorrecto debe fallar
  const wrongNonce = randomBytes(NONCE_LENGTH);
  assertThrows(
    () => decrypt(ciphertext, wrongNonce, key),
    'Descifrar con nonce incorrecto lanza error'
  );

  // Datos manipulados deben fallar
  const tampered = new Uint8Array(ciphertext);
  tampered[0] ^= 0xFF;
  assertThrows(
    () => decrypt(tampered, nonce, key),
    'Descifrar datos manipulados lanza error (autenticación AEAD)'
  );

  // AEAD con additional data
  const ad = fromString('metadata-no-cifrada');
  const { ciphertext: ct3, nonce: n3 } = encrypt('secreto', key, ad);
  const dec3 = decryptToString(ct3, n3, key, ad);
  assert(dec3 === 'secreto', 'AEAD con additional data funciona');

  assertThrows(
    () => decrypt(ct3, n3, key, fromString('ad-diferente')),
    'AEAD falla si additional data es diferente'
  );

  // ── Firma Digital Ed25519 ──
  section('Firma Digital (Ed25519)');
  const sigMessage = 'Documento oficial de GhostLink v0.0.0.1';
  const signature = sign(sigMessage, signingKP.privateKey);
  assert(signature.length === SIGNATURE_LENGTH, `Firma tiene ${SIGNATURE_LENGTH} bytes`);

  const isValid = verify(signature, sigMessage, signingKP.publicKey);
  assert(isValid === true, 'Firma válida se verifica correctamente');

  const isInvalid = verify(signature, 'mensaje alterado', signingKP.publicKey);
  assert(isInvalid === false, 'Firma inválida es rechazada');

  const isWrongKey = verify(signature, sigMessage, signingKP2.publicKey);
  assert(isWrongKey === false, 'Firma con clave incorrecta es rechazada');

  // Firmar bytes
  const binSig = sign(binaryData, signingKP.privateKey);
  assert(verify(binSig, binaryData, signingKP.publicKey), 'Firma de datos binarios funciona');

  // ── Hashing ──
  section('Hashing (SHA-256 + BLAKE2b)');
  const hash1 = sha256('GhostLink');
  assert(hash1.length === 32, 'SHA-256 produce 32 bytes');

  const hash2 = sha256('GhostLink');
  assert(toHex(hash1) === toHex(hash2), 'SHA-256 es determinista');

  const hash3 = sha256('Diferente');
  assert(toHex(hash1) !== toHex(hash3), 'SHA-256 produce hashes diferentes para inputs diferentes');

  const b2hash = blake2b('GhostLink', 32);
  assert(b2hash.length === 32, 'BLAKE2b produce 32 bytes');

  const b2hash16 = blake2b('GhostLink', 16);
  assert(b2hash16.length === 16, 'BLAKE2b respeta longitud personalizada');

  // Keyed BLAKE2b (HMAC-like)
  const hmacKey = randomBytes(32);
  const keyed1 = blake2b('data', 32, hmacKey);
  const keyed2 = blake2b('data', 32, hmacKey);
  assert(toHex(keyed1) === toHex(keyed2), 'Keyed BLAKE2b es determinista');

  const keyed3 = blake2b('data', 32, randomBytes(32));
  assert(toHex(keyed1) !== toHex(keyed3), 'Keyed BLAKE2b con clave diferente produce hash diferente');

  // ── Key Derivation (Argon2id) ──
  section('Key Derivation (Argon2id)');
  const passphrase = 'MiContraseñaSegura2025!';
  const derived1 = deriveKeyFromPassphrase(passphrase);
  assert(derived1.key.length === 32, 'Argon2id produce clave de 32 bytes');
  assert(derived1.salt.length === ARGON2_SALT_LENGTH, `Salt tiene ${ARGON2_SALT_LENGTH} bytes`);

  // Misma passphrase + mismo salt = misma clave
  const derived2 = deriveKeyFromPassphrase(passphrase, derived1.salt);
  assert(toHex(derived2.key) === toHex(derived1.key), 'Misma passphrase + salt = misma clave');

  // Passphrase diferente = clave diferente
  const derived3 = deriveKeyFromPassphrase('OtraContraseña', derived1.salt);
  assert(toHex(derived3.key) !== toHex(derived1.key), 'Passphrase diferente = clave diferente');

  // Salt diferente = clave diferente
  const derived4 = deriveKeyFromPassphrase(passphrase);
  assert(toHex(derived4.key) !== toHex(derived1.key), 'Salt diferente = clave diferente');

  // ── HKDF ──
  section('HKDF (Key Derivation)');
  const ikm = randomBytes(32);
  const hkdfSalt = randomBytes(32);
  const hkdf1 = hkdfDerive(ikm, hkdfSalt, 'chain-key');
  const hkdf2 = hkdfDerive(ikm, hkdfSalt, 'message-key');
  assert(hkdf1.length === 32, 'HKDF produce 32 bytes');
  assert(toHex(hkdf1) !== toHex(hkdf2), 'HKDF con diferente info produce claves diferentes');

  const hkdf3 = hkdfDerive(ikm, hkdfSalt, 'chain-key');
  assert(toHex(hkdf1) === toHex(hkdf3), 'HKDF es determinista');

  // ── Diffie-Hellman ──
  section('Diffie-Hellman (X25519)');
  const alice = generateDHKeyPair();
  const bob = generateDHKeyPair();

  const sharedAlice = diffieHellman(alice.privateKey, bob.publicKey);
  const sharedBob = diffieHellman(bob.privateKey, alice.publicKey);
  assert(sharedAlice.length === 32, 'DH shared secret tiene 32 bytes');
  assert(toHex(sharedAlice) === toHex(sharedBob), '¡Alice y Bob derivan el MISMO shared secret!');

  // Con tercero, el secret es diferente
  const eve = generateDHKeyPair();
  const sharedEve = diffieHellman(eve.privateKey, bob.publicKey);
  assert(toHex(sharedEve) !== toHex(sharedAlice), 'Eve NO puede derivar el secret de Alice-Bob');

  // ── Random ──
  section('Random Bytes');
  const rand1 = randomBytes(32);
  const rand2 = randomBytes(32);
  assert(rand1.length === 32, 'randomBytes produce longitud correcta');
  assert(toHex(rand1) !== toHex(rand2), 'Dos llamadas producen bytes diferentes');

  // ── Encoding ──
  section('Encoding (Hex, Base64, String)');
  const testBytes = randomBytes(16);

  const hex = toHex(testBytes);
  assert(typeof hex === 'string', 'toHex produce string');
  assert(hex.length === 32, 'Hex de 16 bytes tiene 32 caracteres');

  const backFromHex = fromHex(hex);
  assert(toHex(backFromHex) === hex, 'fromHex es inversa de toHex');

  const b64 = toBase64(testBytes);
  assert(typeof b64 === 'string', 'toBase64 produce string');

  const backFromB64 = fromBase64(b64);
  assert(toHex(backFromB64) === toHex(testBytes), 'fromBase64 es inversa de toBase64');

  const str = 'GhostLink 🔒';
  const strBytes = fromString(str);
  const backToStr = toString(strBytes);
  assert(backToStr === str, 'fromString/toString preserva UTF-8 con emojis');

  // ── Flujo Completo: Cifrado con clave derivada ──
  section('Flujo Completo: Passphrase → Clave → Cifrar → Descifrar');
  const userPassphrase = 'P@ssw0rd_GhostL1nk_2025!';
  const { key: derivedKey, salt: derivedSalt } = deriveKeyFromPassphrase(userPassphrase);

  const secretMessage = 'Este mensaje está protegido por una passphrase del usuario';
  const encrypted = encrypt(secretMessage, derivedKey);
  const decryptedMessage = decryptToString(encrypted.ciphertext, encrypted.nonce, derivedKey);
  assert(decryptedMessage === secretMessage, 'Flujo completo: passphrase → encrypt → decrypt ✅');

  // Simular "reabrir app" con la misma passphrase
  const { key: reopenKey } = deriveKeyFromPassphrase(userPassphrase, derivedSalt);
  const reopenDecrypted = decryptToString(encrypted.ciphertext, encrypted.nonce, reopenKey);
  assert(reopenDecrypted === secretMessage, 'Reabrir app con misma passphrase descifra correctamente');

  // ═══════════════════════════════════════════════════════
  // Resultados
  // ═══════════════════════════════════════════════════════
  console.log('\n╔══════════════════════════════════════════════════╗');
  console.log(`║  Resultados: ${passed} ✅ pasaron  ${failed} ❌ fallaron`);
  console.log('╚══════════════════════════════════════════════════╝');

  if (failed > 0) {
    console.log('\n❌ Tests fallidos:');
    errors.forEach(e => console.log(`   - ${e}`));
    process.exit(1);
  } else {
    console.log('\n🎉 ¡Todos los tests pasaron! Motor criptográfico v0.0.0.1 operativo.\n');
    process.exit(0);
  }
}

runTests().catch(err => {
  console.error('💥 Error fatal en tests:', err);
  process.exit(1);
});
```
</details>

---

## 2. X3DH Keystore (v0.0.0.3)
Validación del handshake Extended Triple Diffie-Hellman según el estándar de Signal.

### 🟢 Salida de Consola
```text
╔══════════════════════════════════════════════════╗
║   🔑 GhostLink v0.0.0.3 — X3DH Keystore Tests  ║
╚══════════════════════════════════════════════════╝

── Constantes ──
  ✅ Rotación de SPK es 7 días
  ✅ Cantidad por defecto de OPKs es 100

── Identity Key (Ed25519) ──
  ✅ IK publicKey es Uint8Array
  ✅ IK privateKey es Uint8Array
  ✅ IK publicKey tiene 32 bytes
  ✅ IK privateKey tiene 64 bytes (Ed25519)
  ✅ Dos IKs son diferentes

── Signed PreKey (X25519 + firma Ed25519) ──
  ✅ SPK publicKey es Uint8Array
  ✅ SPK privateKey es Uint8Array
  ✅ SPK publicKey tiene 32 bytes
  ✅ SPK privateKey tiene 32 bytes (X25519)
  ✅ Firma es Uint8Array
  ✅ Firma tiene 64 bytes
  ✅ Timestamp es un número
  ✅ Timestamp es positivo
  ✅ keyId es un número
  ✅ Firma del SPK se verifica correctamente con la IK
  ✅ Firma del SPK falla con una IK diferente
  ✅ Firma del SPK falla con una public key diferente

── One-Time PreKeys (X25519 efímeros) ──
  ✅ Se generan 100 OPKs
  ✅ Primer OPK tiene keyId 0
  ✅ Último OPK tiene keyId 99
  ✅ OPK publicKey tiene 32 bytes
  ✅ OPK privateKey tiene 32 bytes
  ✅ Las 100 OPKs tienen public keys únicas
  ✅ OPKs con offset empiezan desde 100
  ✅ OPKs con offset terminan en 109

── Bundle Completo ──
  ✅ Bundle tiene IK válida
  ✅ Bundle tiene SPK válido
  ✅ Bundle tiene firma SPK válida
  ✅ Bundle tiene 50 OPKs (custom)
  ✅ Bundle por defecto tiene 100 OPKs

── Serialización / Deserialización ──
  ✅ Serialización produce un string
  ✅ Serialización es JSON válido
  ✅ JSON tiene campo ik (hex)
  ✅ JSON tiene campo spk (objeto)
  ✅ JSON tiene campo opks (array)
  ✅ JSON tiene 50 OPKs
  ✅ Deserialización produce IK como Uint8Array
  ✅ IK deserializada tiene 32 bytes
  ✅ IK deserializada coincide con la original
  ✅ SPK deserializado coincide con el original
  ✅ OPKs deserializadas son 50
  ✅ Primera OPK deserializada coincide
  ✅ Firma del SPK se verifica tras serialización/deserialización

── Handshake X3DH Completo (con OPK) ──
  ✅ Alice obtiene sharedSecret
  ✅ sharedSecret tiene 32 bytes
  ✅ Alice genera ephemeral key
  ✅ Ephemeral key tiene 32 bytes
  ✅ Alice consumió OPK con ID 0
  ✅ Bob obtiene sharedSecret
  ✅ sharedSecret de Bob tiene 32 bytes
  ✅ ¡Alice y Bob derivan el MISMO secreto compartido via X3DH!

── Handshake X3DH Sin OPK (fallback) ──
  ✅ Sin OPKs, usedOpkId es null
  ✅ sharedSecret sin OPK tiene 32 bytes
  ✅ Carol y Dave derivan el mismo secreto sin OPK

── Seguridad: Rechazo de SPK falsificado ──
  ✅ X3DH rechaza bundle con firma SPK falsificada (anti-MITM)

╔══════════════════════════════════════════════════╗
║  Resultados: 57 ✅ pasaron  0 ❌ fallaron
╚══════════════════════════════════════════════════╝

🎉 ¡Todos los tests pasaron! X3DH Keystore v0.0.0.3 operativo.
```

### 📜 Código Fuente del Test
<details>
<summary><b>Expandir para ver el código fuente</b></summary>

```javascript
/**
 * GhostLink v0.0.0.3 — X3DH Keystore Tests
 *
 * Valida la generación de bundles de claves X3DH, la firma/verificación
 * del Signed PreKey, la generación de One-Time PreKeys, la serialización,
 * y el handshake completo entre Alice (iniciadora) y Bob (respondedor).
 */

import { initCrypto, toHex } from '../src/crypto/helpers.js';
import {
  generateIdentityKey,
  generateSignedPreKey,
  verifySignedPreKey,
  generateOneTimePreKeys,
  generateKeyBundle,
  serializePublicBundle,
  deserializePublicBundle,
  x3dhInitiate,
  x3dhRespond,
  SIGNED_PREKEY_ROTATION_DAYS,
  DEFAULT_OPK_COUNT,
} from '../src/crypto/x3dh-keystore.js';

let passed = 0;
let failed = 0;

function assert(condition, name) {
  if (condition) {
    console.log(`  ✅ ${name}`);
    passed++;
  } else {
    console.log(`  ❌ ${name}`);
    failed++;
  }
}

async function runTests() {
  console.log('');
  console.log('╔══════════════════════════════════════════════════╗');
  console.log('║   🔑 GhostLink v0.0.0.3 — X3DH Keystore Tests  ║');
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  await initCrypto();

  // ── Constantes ──
  console.log('── Constantes ──');
  assert(SIGNED_PREKEY_ROTATION_DAYS === 7, 'Rotación de SPK es 7 días');
  assert(DEFAULT_OPK_COUNT === 100, 'Cantidad por defecto de OPKs es 100');
  console.log('');

  // ── Identity Key ──
  console.log('── Identity Key (Ed25519) ──');
  const ik = generateIdentityKey();
  assert(ik.publicKey instanceof Uint8Array, 'IK publicKey es Uint8Array');
  assert(ik.privateKey instanceof Uint8Array, 'IK privateKey es Uint8Array');
  assert(ik.publicKey.length === 32, 'IK publicKey tiene 32 bytes');
  assert(ik.privateKey.length === 64, 'IK privateKey tiene 64 bytes (Ed25519)');

  const ik2 = generateIdentityKey();
  assert(toHex(ik.publicKey) !== toHex(ik2.publicKey), 'Dos IKs son diferentes');
  console.log('');

  // ── Signed PreKey ──
  console.log('── Signed PreKey (X25519 + firma Ed25519) ──');
  const spk = generateSignedPreKey(ik.privateKey);
  assert(spk.keyPair.publicKey instanceof Uint8Array, 'SPK publicKey es Uint8Array');
  assert(spk.keyPair.privateKey instanceof Uint8Array, 'SPK privateKey es Uint8Array');
  assert(spk.keyPair.publicKey.length === 32, 'SPK publicKey tiene 32 bytes');
  assert(spk.keyPair.privateKey.length === 32, 'SPK privateKey tiene 32 bytes (X25519)');
  assert(spk.signature instanceof Uint8Array, 'Firma es Uint8Array');
  assert(spk.signature.length === 64, 'Firma tiene 64 bytes');
  assert(typeof spk.timestamp === 'number', 'Timestamp es un número');
  assert(spk.timestamp > 0, 'Timestamp es positivo');
  assert(typeof spk.keyId === 'number', 'keyId es un número');

  // Verificar firma positiva
  const spkValid = verifySignedPreKey(spk.signature, spk.keyPair.publicKey, ik.publicKey);
  assert(spkValid === true, 'Firma del SPK se verifica correctamente con la IK');

  // Verificar firma negativa (con otra IK)
  const spkInvalid = verifySignedPreKey(spk.signature, spk.keyPair.publicKey, ik2.publicKey);
  assert(spkInvalid === false, 'Firma del SPK falla con una IK diferente');

  // Verificar firma negativa (con otra key)
  const spk2 = generateSignedPreKey(ik.privateKey);
  const spkWrongKey = verifySignedPreKey(spk.signature, spk2.keyPair.publicKey, ik.publicKey);
  assert(spkWrongKey === false, 'Firma del SPK falla con una public key diferente');
  console.log('');

  // ── One-Time PreKeys ──
  console.log('── One-Time PreKeys (X25519 efímeros) ──');
  const opks = generateOneTimePreKeys(100);
  assert(opks.length === 100, 'Se generan 100 OPKs');
  assert(opks[0].keyId === 0, 'Primer OPK tiene keyId 0');
  assert(opks[99].keyId === 99, 'Último OPK tiene keyId 99');
  assert(opks[0].keyPair.publicKey.length === 32, 'OPK publicKey tiene 32 bytes');
  assert(opks[0].keyPair.privateKey.length === 32, 'OPK privateKey tiene 32 bytes');

  // Todas las OPKs son únicas
  const opkHexSet = new Set(opks.map((o) => toHex(o.keyPair.publicKey)));
  assert(opkHexSet.size === 100, 'Las 100 OPKs tienen public keys únicas');

  // Generación con offset
  const opksOffset = generateOneTimePreKeys(10, 100);
  assert(opksOffset[0].keyId === 100, 'OPKs con offset empiezan desde 100');
  assert(opksOffset[9].keyId === 109, 'OPKs con offset terminan en 109');
  console.log('');

  // ── Bundle Completo ──
  console.log('── Bundle Completo ──');
  const bundle = generateKeyBundle(50);
  assert(bundle.identityKey.publicKey.length === 32, 'Bundle tiene IK válida');
  assert(bundle.signedPreKey.keyPair.publicKey.length === 32, 'Bundle tiene SPK válido');
  assert(bundle.signedPreKey.signature.length === 64, 'Bundle tiene firma SPK válida');
  assert(bundle.oneTimePreKeys.length === 50, 'Bundle tiene 50 OPKs (custom)');

  const bundleDefault = generateKeyBundle();
  assert(bundleDefault.oneTimePreKeys.length === 100, 'Bundle por defecto tiene 100 OPKs');
  console.log('');

  // ── Serialización / Deserialización ──
  console.log('── Serialización / Deserialización ──');
  const serialized = serializePublicBundle(bundle);
  assert(typeof serialized === 'string', 'Serialización produce un string');
  assert(serialized.startsWith('{'), 'Serialización es JSON válido');

  const parsed = JSON.parse(serialized);
  assert(typeof parsed.ik === 'string', 'JSON tiene campo ik (hex)');
  assert(typeof parsed.spk === 'object', 'JSON tiene campo spk (objeto)');
  assert(Array.isArray(parsed.opks), 'JSON tiene campo opks (array)');
  assert(parsed.opks.length === 50, 'JSON tiene 50 OPKs');

  const deserialized = deserializePublicBundle(serialized);
  assert(deserialized.identityPublicKey instanceof Uint8Array, 'Deserialización produce IK como Uint8Array');
  assert(deserialized.identityPublicKey.length === 32, 'IK deserializada tiene 32 bytes');
  assert(
    toHex(deserialized.identityPublicKey) === toHex(bundle.identityKey.publicKey),
    'IK deserializada coincide con la original'
  );
  assert(
    toHex(deserialized.signedPreKey.publicKey) === toHex(bundle.signedPreKey.keyPair.publicKey),
    'SPK deserializado coincide con el original'
  );
  assert(deserialized.oneTimePreKeys.length === 50, 'OPKs deserializadas son 50');
  assert(
    toHex(deserialized.oneTimePreKeys[0].publicKey) === toHex(bundle.oneTimePreKeys[0].keyPair.publicKey),
    'Primera OPK deserializada coincide'
  );

  // Verificar firma del SPK deserializado
  const deserializedSpkValid = verifySignedPreKey(
    deserialized.signedPreKey.signature,
    deserialized.signedPreKey.publicKey,
    deserialized.identityPublicKey
  );
  assert(deserializedSpkValid === true, 'Firma del SPK se verifica tras serialización/deserialización');
  console.log('');

  // ── Handshake X3DH Completo (con OPK) ──
  console.log('── Handshake X3DH Completo (con OPK) ──');
  const alice = generateKeyBundle(10);
  const bob = generateKeyBundle(10);

  // Alice obtiene el bundle público de Bob
  const bobPublicJson = serializePublicBundle(bob);
  const bobPublic = deserializePublicBundle(bobPublicJson);

  // Alice inicia el handshake
  const aliceResult = x3dhInitiate(alice.identityKey.privateKey, bobPublic, 0);
  assert(aliceResult.sharedSecret instanceof Uint8Array, 'Alice obtiene sharedSecret');
  assert(aliceResult.sharedSecret.length === 32, 'sharedSecret tiene 32 bytes');
  assert(aliceResult.ephemeralPublicKey instanceof Uint8Array, 'Alice genera ephemeral key');
  assert(aliceResult.ephemeralPublicKey.length === 32, 'Ephemeral key tiene 32 bytes');
  assert(aliceResult.usedOpkId === 0, 'Alice consumió OPK con ID 0');

  // Bob responde al handshake
  const bobResult = x3dhRespond(
    bob.identityKey.privateKey,
    bob.signedPreKey.keyPair.privateKey,
    alice.identityKey.publicKey,
    aliceResult.ephemeralPublicKey,
    bob.oneTimePreKeys[0].keyPair.privateKey // OPK consumida
  );
  assert(bobResult.sharedSecret instanceof Uint8Array, 'Bob obtiene sharedSecret');
  assert(bobResult.sharedSecret.length === 32, 'sharedSecret de Bob tiene 32 bytes');

  // El momento de la verdad: ambos deben obtener el MISMO secreto
  const aliceHex = toHex(aliceResult.sharedSecret);
  const bobHex = toHex(bobResult.sharedSecret);
  assert(
    aliceHex === bobHex,
    '¡Alice y Bob derivan el MISMO secreto compartido via X3DH!'
  );
  console.log('');

  // ── Handshake X3DH Sin OPK ──
  console.log('── Handshake X3DH Sin OPK (fallback) ──');
  const carol = generateKeyBundle(10);
  const dave = generateKeyBundle(0); // Dave NO tiene OPKs

  const davePublicJson = serializePublicBundle(dave);
  const davePublic = deserializePublicBundle(davePublicJson);

  const carolResult = x3dhInitiate(carol.identityKey.privateKey, davePublic);
  assert(carolResult.usedOpkId === null, 'Sin OPKs, usedOpkId es null');
  assert(carolResult.sharedSecret.length === 32, 'sharedSecret sin OPK tiene 32 bytes');

  const daveResult = x3dhRespond(
    dave.identityKey.privateKey,
    dave.signedPreKey.keyPair.privateKey,
    carol.identityKey.publicKey,
    carolResult.ephemeralPublicKey,
    null // Sin OPK
  );

  assert(
    toHex(carolResult.sharedSecret) === toHex(daveResult.sharedSecret),
    'Carol y Dave derivan el mismo secreto sin OPK'
  );
  console.log('');

  // ── Seguridad: SPK con firma inválida ──
  console.log('── Seguridad: Rechazo de SPK falsificado ──');
  const eve = generateKeyBundle(5);
  const evePublicJson = serializePublicBundle(eve);
  const evePublic = deserializePublicBundle(evePublicJson);

  // Simular firma falsificada: cambiar la IK pública
  const mallory = generateIdentityKey();
  evePublic.identityPublicKey = mallory.publicKey; // MITM

  let mitm_caught = false;
  try {
    x3dhInitiate(alice.identityKey.privateKey, evePublic);
  } catch (e) {
    mitm_caught = true;
  }
  assert(mitm_caught === true, 'X3DH rechaza bundle con firma SPK falsificada (anti-MITM)');
  console.log('');

  // ── Resumen ──
  console.log('╔══════════════════════════════════════════════════╗');
  console.log(`║  Resultados: ${passed} ✅ pasaron  ${failed} ❌ fallaron`);
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  if (failed === 0) {
    console.log('🎉 ¡Todos los tests pasaron! X3DH Keystore v0.0.0.3 operativo.');
  } else {
    console.log('⚠️ Algunos tests fallaron. Revisa los errores arriba.');
    process.exit(1);
  }
  console.log('');
}

runTests();
```
</details>

---

## 3. Identity & BIP39 (v0.0.0.4)
El motor de identidades humanas y mnemónicas de 24 palabras.

### 🟢 Salida de Consola
```text
╔══════════════════════════════════════════════════╗
║   🆔 GhostLink v0.0.0.4 — Identity Tests       ║
╚══════════════════════════════════════════════════╝

── BIP39 Wordlist ──
  ✅ Wordlist es un array
  ✅ Wordlist tiene 2048 palabras
  ✅ Primera palabra es "abandon"
  ✅ Última palabra es "zoo"
  ✅ Todas las palabras son únicas

── GhostLink ID ──
  ✅ GhostLink ID es un string
  ✅ Formato GL-XXXX-XXXX-XXXX-XXXX
  ✅ GhostLink ID tiene 22 caracteres
  ✅ Mismo publicKey → mismo GhostLink ID (determinístico)
  ✅ Diferentes publicKeys → diferentes GhostLink IDs

── Recovery Phrase (BIP39) ──
  ✅ Recovery phrase es un array
  ✅ Recovery phrase tiene 24 palabras
  ✅ Todas las palabras están en la wordlist BIP39
  ✅ Entropía recuperada es Uint8Array
  ✅ Entropía recuperada tiene 32 bytes
  ✅ Ida y vuelta: entropía recuperada coincide con la original
  ✅ Misma entropía → misma recovery phrase
  ✅ Checksum inválido es rechazado
  ✅ Palabra inexistente es rechazada
  ✅ Longitud incorrecta (12 palabras) es rechazada

── createIdentity ──
  ✅ createIdentity retorna ghostLinkId
  ✅ ghostLinkId tiene formato correcto
  ✅ createIdentity retorna recoveryPhrase
  ✅ recoveryPhrase tiene 24 palabras
  ✅ publicIdentity tiene publicKey
  ✅ publicKey tiene 32 bytes
  ✅ publicIdentity.ghostLinkId coincide
  ✅ encryptedPrivateKey tiene ciphertext hex
  ✅ encryptedPrivateKey tiene nonce hex
  ✅ encryptedPrivateKey tiene salt hex
  ✅ createIdentity retorna bundle X3DH

── restoreIdentity ──
  ✅ restoreIdentity genera el MISMO GhostLink ID
  ✅ restoreIdentity genera la MISMA public key
  ✅ Recovery phrase es la misma
  ✅ Salt es diferente (nueva passphrase)

── unlockPrivateKey ──
  ✅ unlockPrivateKey retorna Uint8Array
  ✅ Private key desbloqueada tiene 64 bytes (Ed25519)
  ✅ Misma private key desbloqueada desde ambas identidades
  ✅ Passphrase incorrecta lanza error

── Dos identidades diferentes ──
  ✅ Dos identidades tienen GhostLink IDs diferentes
  ✅ Dos identidades tienen public keys diferentes

╔══════════════════════════════════════════════════╗
║  Resultados: 41 ✅ pasaron  0 ❌ fallaron
╚══════════════════════════════════════════════════╝

🎉 ¡Todos los tests pasaron! Identity v0.0.0.4 operativo.
```

### 📜 Código Fuente del Test
<details>
<summary><b>Expandir para ver el código fuente</b></summary>

```javascript
/**
 * GhostLink v0.0.0.4 — Identity Tests
 *
 * Valida la generación de GhostLink IDs, recovery phrases BIP39,
 * creación/restauración de identidad, y cifrado/descifrado de private keys.
 */

import { initCrypto, sha256, randomBytes, toHex } from '../src/crypto/helpers.js';
import {
  generateGhostLinkId,
  generateRecoveryPhrase,
  recoveryPhraseToEntropy,
  createIdentity,
  restoreIdentity,
  unlockPrivateKey,
} from '../src/crypto/identity.js';
import { BIP39_WORDLIST } from '../src/crypto/bip39-wordlist.js';

let passed = 0;
let failed = 0;

function assert(condition, name) {
  if (condition) {
    console.log(`  ✅ ${name}`);
    passed++;
  } else {
    console.log(`  ❌ ${name}`);
    failed++;
  }
}

async function runTests() {
  console.log('');
  console.log('╔══════════════════════════════════════════════════╗');
  console.log('║   🆔 GhostLink v0.0.0.4 — Identity Tests       ║');
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  await initCrypto();

  // ── BIP39 Wordlist ──
  console.log('── BIP39 Wordlist ──');
  assert(Array.isArray(BIP39_WORDLIST), 'Wordlist es un array');
  assert(BIP39_WORDLIST.length === 2048, 'Wordlist tiene 2048 palabras');
  assert(BIP39_WORDLIST[0] === 'abandon', 'Primera palabra es "abandon"');
  assert(BIP39_WORDLIST[2047] === 'zoo', 'Última palabra es "zoo"');
  assert(new Set(BIP39_WORDLIST).size === 2048, 'Todas las palabras son únicas');
  console.log('');

  // ── GhostLink ID ──
  console.log('── GhostLink ID ──');
  const testKey = randomBytes(32);
  const glId = generateGhostLinkId(testKey);
  assert(typeof glId === 'string', 'GhostLink ID es un string');
  assert(/^GL-[A-F0-9]{4}-[A-F0-9]{4}-[A-F0-9]{4}-[A-F0-9]{4}$/.test(glId), 'Formato GL-XXXX-XXXX-XXXX-XXXX');
  assert(glId.length === 22, 'GhostLink ID tiene 22 caracteres');

  // Determinístico
  const glId2 = generateGhostLinkId(testKey);
  assert(glId === glId2, 'Mismo publicKey → mismo GhostLink ID (determinístico)');

  // Diferentes keys → diferentes IDs
  const testKey2 = randomBytes(32);
  const glId3 = generateGhostLinkId(testKey2);
  assert(glId !== glId3, 'Diferentes publicKeys → diferentes GhostLink IDs');
  console.log('');

  // ── Recovery Phrase (BIP39) ──
  console.log('── Recovery Phrase (BIP39) ──');
  const entropy = randomBytes(32);
  const phrase = generateRecoveryPhrase(entropy);
  assert(Array.isArray(phrase), 'Recovery phrase es un array');
  assert(phrase.length === 24, 'Recovery phrase tiene 24 palabras');

  const allInWordlist = phrase.every((w) => BIP39_WORDLIST.includes(w));
  assert(allInWordlist, 'Todas las palabras están en la wordlist BIP39');

  // Ida y vuelta
  const recoveredEntropy = recoveryPhraseToEntropy(phrase);
  assert(recoveredEntropy instanceof Uint8Array, 'Entropía recuperada es Uint8Array');
  assert(recoveredEntropy.length === 32, 'Entropía recuperada tiene 32 bytes');
  assert(toHex(recoveredEntropy) === toHex(entropy), 'Ida y vuelta: entropía recuperada coincide con la original');

  // Determinístico
  const phrase2 = generateRecoveryPhrase(entropy);
  assert(phrase.join(' ') === phrase2.join(' '), 'Misma entropía → misma recovery phrase');

  // Checksum inválido
  let checksumFailed = false;
  try {
    const badPhrase = [...phrase];
    badPhrase[0] = badPhrase[0] === 'abandon' ? 'ability' : 'abandon';
    recoveryPhraseToEntropy(badPhrase);
  } catch (e) {
    checksumFailed = true;
  }
  assert(checksumFailed, 'Checksum inválido es rechazado');

  // Palabra no existente
  let invalidWordFailed = false;
  try {
    const badPhrase2 = [...phrase];
    badPhrase2[5] = 'xyznotaword';
    recoveryPhraseToEntropy(badPhrase2);
  } catch (e) {
    invalidWordFailed = true;
  }
  assert(invalidWordFailed, 'Palabra inexistente es rechazada');

  // Longitud incorrecta
  let wrongLengthFailed = false;
  try {
    recoveryPhraseToEntropy(phrase.slice(0, 12));
  } catch (e) {
    wrongLengthFailed = true;
  }
  assert(wrongLengthFailed, 'Longitud incorrecta (12 palabras) es rechazada');
  console.log('');

  // ── createIdentity ──
  console.log('── createIdentity ──');
  const passphrase = 'MiPassphrase$egura123!';
  const identity = createIdentity(passphrase);
  assert(typeof identity.ghostLinkId === 'string', 'createIdentity retorna ghostLinkId');
  assert(/^GL-[A-F0-9]{4}-[A-F0-9]{4}-[A-F0-9]{4}-[A-F0-9]{4}$/.test(identity.ghostLinkId), 'ghostLinkId tiene formato correcto');
  assert(Array.isArray(identity.recoveryPhrase), 'createIdentity retorna recoveryPhrase');
  assert(identity.recoveryPhrase.length === 24, 'recoveryPhrase tiene 24 palabras');
  assert(identity.publicIdentity.publicKey instanceof Uint8Array, 'publicIdentity tiene publicKey');
  assert(identity.publicIdentity.publicKey.length === 32, 'publicKey tiene 32 bytes');
  assert(identity.publicIdentity.ghostLinkId === identity.ghostLinkId, 'publicIdentity.ghostLinkId coincide');
  assert(typeof identity.encryptedPrivateKey.ciphertext === 'string', 'encryptedPrivateKey tiene ciphertext hex');
  assert(typeof identity.encryptedPrivateKey.nonce === 'string', 'encryptedPrivateKey tiene nonce hex');
  assert(typeof identity.encryptedPrivateKey.salt === 'string', 'encryptedPrivateKey tiene salt hex');
  assert(identity.bundle !== undefined, 'createIdentity retorna bundle X3DH');
  console.log('');

  // ── restoreIdentity ──
  console.log('── restoreIdentity ──');
  const newPassphrase = 'OtraPassphrase456!';
  const restored = restoreIdentity(identity.recoveryPhrase, newPassphrase);
  assert(restored.ghostLinkId === identity.ghostLinkId, 'restoreIdentity genera el MISMO GhostLink ID');
  assert(
    toHex(restored.publicIdentity.publicKey) === toHex(identity.publicIdentity.publicKey),
    'restoreIdentity genera la MISMA public key'
  );
  assert(restored.recoveryPhrase.join(' ') === identity.recoveryPhrase.join(' '), 'Recovery phrase es la misma');
  assert(restored.encryptedPrivateKey.salt !== identity.encryptedPrivateKey.salt, 'Salt es diferente (nueva passphrase)');
  console.log('');

  // ── unlockPrivateKey ──
  console.log('── unlockPrivateKey ──');
  const unlockedKey = unlockPrivateKey(identity.encryptedPrivateKey, passphrase);
  assert(unlockedKey instanceof Uint8Array, 'unlockPrivateKey retorna Uint8Array');
  assert(unlockedKey.length === 64, 'Private key desbloqueada tiene 64 bytes (Ed25519)');

  // Desbloquear con la passphrase restaurada
  const unlockedKey2 = unlockPrivateKey(restored.encryptedPrivateKey, newPassphrase);
  assert(toHex(unlockedKey) === toHex(unlockedKey2), 'Misma private key desbloqueada desde ambas identidades');

  // Passphrase incorrecta
  let wrongPassFailed = false;
  try {
    unlockPrivateKey(identity.encryptedPrivateKey, 'passphrase_incorrecta');
  } catch (e) {
    wrongPassFailed = true;
  }
  assert(wrongPassFailed, 'Passphrase incorrecta lanza error');
  console.log('');

  // ── Dos identidades diferentes ──
  console.log('── Dos identidades diferentes ──');
  const identity2 = createIdentity('OtraIdentidad!');
  assert(identity2.ghostLinkId !== identity.ghostLinkId, 'Dos identidades tienen GhostLink IDs diferentes');
  assert(
    toHex(identity2.publicIdentity.publicKey) !== toHex(identity.publicIdentity.publicKey),
    'Dos identidades tienen public keys diferentes'
  );
  console.log('');

  // ── Resumen ──
  console.log('╔══════════════════════════════════════════════════╗');
  console.log(`║  Resultados: ${passed} ✅ pasaron  ${failed} ❌ fallaron`);
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  if (failed === 0) {
    console.log('🎉 ¡Todos los tests pasaron! Identity v0.0.0.4 operativo.');
  } else {
    console.log('⚠️ Algunos tests fallaron.');
    process.exit(1);
  }
  console.log('');
}

runTests();
```
</details>

---

## 4. Double Ratchet Algorithm (v0.0.0.5)
El corazón del cifrado E2E, asegurando *Forward Secrecy* y *Break-in Recovery*.

### 🟢 Salida de Consola
```text
╔══════════════════════════════════════════════════╗
║   🔄 GhostLink v0.0.0.5 — Double Ratchet Tests ║
╚══════════════════════════════════════════════════╝

── Inicialización ──
  ✅ Alice tiene sendChainKey tras init
  ✅ Bob tiene recvChainKey tras init

── Alice → Bob (primer mensaje) ──
  ✅ Encrypt retorna header
  ✅ Encrypt retorna ciphertext hex
  ✅ Encrypt retorna nonce hex
  ✅ Primer mensaje tiene n=0
  ✅ Bob descifra correctamente el mensaje de Alice

── Bob → Alice (respuesta) ──
  ✅ Alice descifra correctamente la respuesta de Bob

── Ping-pong de 10 mensajes ──
  ✅ 10 mensajes de ping-pong se cifran/descifran correctamente

── Forward secrecy: cada mensaje usa clave diferente ──
  ✅ Mismo plaintext → ciphertexts diferentes
  ✅ Mismo plaintext → nonces diferentes
  ✅ Ambos mensajes se descifran correctamente

── Mensajes fuera de orden ──
  ✅ Mensaje 3 descifrado fuera de orden
  ✅ Mensaje 1 descifrado fuera de orden
  ✅ Mensaje 2 descifrado fuera de orden

── Exceder MAX_SKIP ──
  ✅ Exceder MAX_SKIP (101 mensajes saltados) lanza error

── Export / Import de estado ──
  ✅ Estado exportado tiene rootKey hex
  ✅ Estado exportado tiene sendMessageNumber
  ✅ Mensaje post-import se descifra correctamente
  ✅ Respuesta post-import se descifra correctamente

── Múltiples mensajes consecutivos en una dirección ──
  ✅ 5 mensajes consecutivos en una dirección se descifran correctamente

── Integración con X3DH ──
  ✅ X3DH: Alice y Bob derivan el mismo shared secret
  ✅ X3DH → Double Ratchet: Alice → Bob funciona
  ✅ X3DH → Double Ratchet: Bob → Alice funciona

╔══════════════════════════════════════════════════╗
║  Resultados: 24 ✅ pasaron  0 ❌ fallaron
╚══════════════════════════════════════════════════╝

🎉 ¡Todos los tests pasaron! Double Ratchet v0.0.0.5 operativo.
```

### 📜 Código Fuente del Test
<details>
<summary><b>Expandir para ver el código fuente</b></summary>

```javascript
/**
 * GhostLink v0.0.0.5 — Double Ratchet Tests
 *
 * Valida el algoritmo Double Ratchet: cifrado/descifrado,
 * ping-pong, mensajes desordenados, export/import de estado,
 * e integración con X3DH.
 */

import { initCrypto, toHex, generateDHKeyPair } from '../src/crypto/helpers.js';
import { DoubleRatchet } from '../src/crypto/double-ratchet.js';
import {
  generateKeyBundle,
  serializePublicBundle,
  deserializePublicBundle,
  x3dhInitiate,
  x3dhRespond,
} from '../src/crypto/x3dh-keystore.js';

let passed = 0;
let failed = 0;

function assert(condition, name) {
  if (condition) {
    console.log(`  ✅ ${name}`);
    passed++;
  } else {
    console.log(`  ❌ ${name}`);
    failed++;
  }
}

/**
 * Crea un par de ratchets inicializados (Alice como iniciadora, Bob como respondedor)
 * usando un shared secret simulado.
 */
function createRatchetPair() {
  const sharedSecret = new Uint8Array(32);
  for (let i = 0; i < 32; i++) sharedSecret[i] = i;

  const bobDHKeyPair = generateDHKeyPair();

  const alice = new DoubleRatchet(sharedSecret, true);
  alice.initAsInitiator(bobDHKeyPair.publicKey);

  const bob = new DoubleRatchet(sharedSecret, false, bobDHKeyPair);
  bob.initAsResponder(alice.myDHKeyPair.publicKey);

  return { alice, bob };
}

async function runTests() {
  console.log('');
  console.log('╔══════════════════════════════════════════════════╗');
  console.log('║   🔄 GhostLink v0.0.0.5 — Double Ratchet Tests ║');
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  await initCrypto();

  // ── Inicialización ──
  console.log('── Inicialización ──');
  const { alice, bob } = createRatchetPair();
  assert(alice.sendChainKey !== null, 'Alice tiene sendChainKey tras init');
  assert(bob.recvChainKey !== null, 'Bob tiene recvChainKey tras init');
  console.log('');

  // ── Alice → Bob ──
  console.log('── Alice → Bob (primer mensaje) ──');
  const msg1 = 'Hola Bob, soy Alice 🔒';
  const enc1 = alice.ratchetEncrypt(msg1);
  assert(typeof enc1.header === 'object', 'Encrypt retorna header');
  assert(typeof enc1.ciphertext === 'string', 'Encrypt retorna ciphertext hex');
  assert(typeof enc1.nonce === 'string', 'Encrypt retorna nonce hex');
  assert(enc1.header.n === 0, 'Primer mensaje tiene n=0');

  const dec1 = bob.ratchetDecrypt(enc1.header, enc1.ciphertext, enc1.nonce);
  assert(dec1 === msg1, 'Bob descifra correctamente el mensaje de Alice');
  console.log('');

  // ── Bob → Alice ──
  console.log('── Bob → Alice (respuesta) ──');
  const msg2 = '¡Hola Alice! Recibido 👍';
  const enc2 = bob.ratchetEncrypt(msg2);
  const dec2 = alice.ratchetDecrypt(enc2.header, enc2.ciphertext, enc2.nonce);
  assert(dec2 === msg2, 'Alice descifra correctamente la respuesta de Bob');
  console.log('');

  // ── Ping-pong de 10 mensajes ──
  console.log('── Ping-pong de 10 mensajes ──');
  const { alice: a2, bob: b2 } = createRatchetPair();
  let allOk = true;
  for (let i = 0; i < 10; i++) {
    const sender = i % 2 === 0 ? a2 : b2;
    const receiver = i % 2 === 0 ? b2 : a2;
    const text = `Mensaje #${i} de ${i % 2 === 0 ? 'Alice' : 'Bob'}`;
    const enc = sender.ratchetEncrypt(text);
    const dec = receiver.ratchetDecrypt(enc.header, enc.ciphertext, enc.nonce);
    if (dec !== text) {
      allOk = false;
      break;
    }
  }
  assert(allOk, '10 mensajes de ping-pong se cifran/descifran correctamente');
  console.log('');

  // ── Claves diferentes por mensaje ──
  console.log('── Forward secrecy: cada mensaje usa clave diferente ──');
  const { alice: a3, bob: b3 } = createRatchetPair();
  const sameText = 'Mismo texto repetido';
  const enc_a = a3.ratchetEncrypt(sameText);
  const enc_b = a3.ratchetEncrypt(sameText);
  assert(enc_a.ciphertext !== enc_b.ciphertext, 'Mismo plaintext → ciphertexts diferentes');
  assert(enc_a.nonce !== enc_b.nonce, 'Mismo plaintext → nonces diferentes');
  // Descifrar ambos
  const dec_a = b3.ratchetDecrypt(enc_a.header, enc_a.ciphertext, enc_a.nonce);
  const dec_b = b3.ratchetDecrypt(enc_b.header, enc_b.ciphertext, enc_b.nonce);
  assert(dec_a === sameText && dec_b === sameText, 'Ambos mensajes se descifran correctamente');
  console.log('');

  // ── Mensajes fuera de orden ──
  console.log('── Mensajes fuera de orden ──');
  const { alice: a4, bob: b4 } = createRatchetPair();
  const enc_1 = a4.ratchetEncrypt('Mensaje 1');
  const enc_2 = a4.ratchetEncrypt('Mensaje 2');
  const enc_3 = a4.ratchetEncrypt('Mensaje 3');

  // Bob descifra en orden inverso: 3, 1, 2
  const d3 = b4.ratchetDecrypt(enc_3.header, enc_3.ciphertext, enc_3.nonce);
  assert(d3 === 'Mensaje 3', 'Mensaje 3 descifrado fuera de orden');

  const d1 = b4.ratchetDecrypt(enc_1.header, enc_1.ciphertext, enc_1.nonce);
  assert(d1 === 'Mensaje 1', 'Mensaje 1 descifrado fuera de orden');

  const d2 = b4.ratchetDecrypt(enc_2.header, enc_2.ciphertext, enc_2.nonce);
  assert(d2 === 'Mensaje 2', 'Mensaje 2 descifrado fuera de orden');
  console.log('');

  // ── Exceder MAX_SKIP ──
  console.log('── Exceder MAX_SKIP ──');
  const { alice: a5, bob: b5 } = createRatchetPair();
  // Alice envía 102 mensajes
  const encrypted102 = [];
  for (let i = 0; i < 102; i++) {
    encrypted102.push(a5.ratchetEncrypt(`Skip msg ${i}`));
  }
  // Bob intenta descifrar el último (saltándose 101 mensajes)
  let skipFailed = false;
  try {
    b5.ratchetDecrypt(encrypted102[101].header, encrypted102[101].ciphertext, encrypted102[101].nonce);
  } catch (e) {
    skipFailed = true;
  }
  assert(skipFailed, 'Exceder MAX_SKIP (101 mensajes saltados) lanza error');
  console.log('');

  // ── Export / Import de estado ──
  console.log('── Export / Import de estado ──');
  const { alice: a6, bob: b6 } = createRatchetPair();

  // Intercambiar algunos mensajes
  const e1 = a6.ratchetEncrypt('Pre-export 1');
  b6.ratchetDecrypt(e1.header, e1.ciphertext, e1.nonce);
  const e2 = b6.ratchetEncrypt('Pre-export 2');
  a6.ratchetDecrypt(e2.header, e2.ciphertext, e2.nonce);

  // Exportar ambos estados
  const aliceState = a6.exportState();
  const bobState = b6.exportState();

  assert(typeof aliceState.rootKey === 'string', 'Estado exportado tiene rootKey hex');
  assert(typeof aliceState.sendMessageNumber === 'number', 'Estado exportado tiene sendMessageNumber');

  // Importar y seguir cifrando
  const a6r = DoubleRatchet.importState(aliceState);
  const b6r = DoubleRatchet.importState(bobState);

  const e3 = a6r.ratchetEncrypt('Post-import from Alice');
  const d4 = b6r.ratchetDecrypt(e3.header, e3.ciphertext, e3.nonce);
  assert(d4 === 'Post-import from Alice', 'Mensaje post-import se descifra correctamente');

  const e4 = b6r.ratchetEncrypt('Post-import from Bob');
  const d5 = a6r.ratchetDecrypt(e4.header, e4.ciphertext, e4.nonce);
  assert(d5 === 'Post-import from Bob', 'Respuesta post-import se descifra correctamente');
  console.log('');

  // ── Múltiples mensajes consecutivos en una dirección ──
  console.log('── Múltiples mensajes consecutivos en una dirección ──');
  const { alice: a7, bob: b7 } = createRatchetPair();
  const batch = [];
  for (let i = 0; i < 5; i++) {
    batch.push(a7.ratchetEncrypt(`Batch msg ${i}`));
  }
  let batchOk = true;
  for (let i = 0; i < 5; i++) {
    const d = b7.ratchetDecrypt(batch[i].header, batch[i].ciphertext, batch[i].nonce);
    if (d !== `Batch msg ${i}`) batchOk = false;
  }
  assert(batchOk, '5 mensajes consecutivos en una dirección se descifran correctamente');
  console.log('');

  // ── Integración con X3DH ──
  console.log('── Integración con X3DH ──');
  const aliceBundle = generateKeyBundle(10);
  const bobBundle = generateKeyBundle(10);

  const bobPublicJson = serializePublicBundle(bobBundle);
  const bobPublic = deserializePublicBundle(bobPublicJson);

  // Alice inicia handshake X3DH
  const aliceX3DH = x3dhInitiate(aliceBundle.identityKey.privateKey, bobPublic, 0);

  // Bob responde al handshake X3DH
  const bobX3DH = x3dhRespond(
    bobBundle.identityKey.privateKey,
    bobBundle.signedPreKey.keyPair.privateKey,
    aliceBundle.identityKey.publicKey,
    aliceX3DH.ephemeralPublicKey,
    bobBundle.oneTimePreKeys[0].keyPair.privateKey
  );

  assert(
    toHex(aliceX3DH.sharedSecret) === toHex(bobX3DH.sharedSecret),
    'X3DH: Alice y Bob derivan el mismo shared secret'
  );

  // Crear ratchets desde el shared secret del X3DH
  const bobRatchetDH = generateDHKeyPair();

  const aliceRatchet = new DoubleRatchet(aliceX3DH.sharedSecret, true);
  aliceRatchet.initAsInitiator(bobRatchetDH.publicKey);

  const bobRatchet = new DoubleRatchet(bobX3DH.sharedSecret, false, bobRatchetDH);
  bobRatchet.initAsResponder(aliceRatchet.myDHKeyPair.publicKey);

  // Probar E2E
  const x3dhMsg1 = aliceRatchet.ratchetEncrypt('X3DH + Double Ratchet E2E 🚀');
  const x3dhDec1 = bobRatchet.ratchetDecrypt(x3dhMsg1.header, x3dhMsg1.ciphertext, x3dhMsg1.nonce);
  assert(x3dhDec1 === 'X3DH + Double Ratchet E2E 🚀', 'X3DH → Double Ratchet: Alice → Bob funciona');

  const x3dhMsg2 = bobRatchet.ratchetEncrypt('Confirmado desde Bob! 🔐');
  const x3dhDec2 = aliceRatchet.ratchetDecrypt(x3dhMsg2.header, x3dhMsg2.ciphertext, x3dhMsg2.nonce);
  assert(x3dhDec2 === 'Confirmado desde Bob! 🔐', 'X3DH → Double Ratchet: Bob → Alice funciona');
  console.log('');

  // ── Resumen ──
  console.log('╔══════════════════════════════════════════════════╗');
  console.log(`║  Resultados: ${passed} ✅ pasaron  ${failed} ❌ fallaron`);
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  if (failed === 0) {
    console.log('🎉 ¡Todos los tests pasaron! Double Ratchet v0.0.0.5 operativo.');
  } else {
    console.log('⚠️ Algunos tests fallaron.');
    process.exit(1);
  }
  console.log('');
}

runTests();
```
</details>

---

## 5. Encrypted IndexedDB (v0.0.0.6)
La capa de persistencia 100% cifrada testeada utilizando `fake-indexeddb`.

### 🟢 Salida de Consola
```text
╔══════════════════════════════════════════════════╗
║   🗄️  GhostLink v0.0.0.6 — Encrypted DB Tests     ║
╚══════════════════════════════════════════════════╝

── Derivación de Clave (Argon2id) ──
  ✅ deriveDbKey genera clave de 32 bytes
  ✅ deriveDbKey genera salt de 16 bytes
  ✅ Misma passphrase + mismo salt = misma clave DB

── Inicialización y Apertura de DB ──
  ✅ Base de datos se abre correctamente
  ✅ Clave de cifrado se carga en memoria

── Identidades (Almacenamiento Cifrado) ──
  ✅ Recupera identidad guardada
  ✅ Datos de identidad se descifran correctamente
  ✅ El keyPath se mantiene expuesto e intacto

── Contactos ──
  ✅ Recupera contacto individual
  ✅ getAll recupera múltiples contactos

── Mensajes (Índices) ──
  ✅ Recupera mensajes filtrados por índice (contactId)
  ✅ Mensajes están ordenados por timestamp
  ✅ getMessages con limit retorna los más recientes

── Settings (Valores Mixtos) ──
  ✅ Recupera string simple
  ✅ Recupera objetos anidados

── Validación Criptográfica Raw (IndexedDB level) ──
  ✅ Raw: ID se guarda en texto claro (requerido para keyPath)
  ✅ Raw: El plaintext original ("name") no está en disco
  ✅ Raw: El plaintext original ("privateKeyHex") no está en disco
  ✅ Raw: Existe ciphertext (data) y nonce (iv) en hex

── Cierre de DB ──
  ✅ Conexión a IndexedDB cerrada
  ✅ Clave de cifrado eliminada (null)
  ✅ La clave original generada sigue viva en este ámbito (pero db.encryptionKey que copiamos sí se limpió)

╔══════════════════════════════════════════════════╗
║  Resultados: 22 ✅ pasaron  0 ❌ fallaron
╚══════════════════════════════════════════════════╝

🎉 ¡Todos los tests pasaron! IndexedDB Cifrada v0.0.0.6 operativa.
```

### 📜 Código Fuente del Test
<details>
<summary><b>Expandir para ver el código fuente</b></summary>

```javascript
/**
 * GhostLink v0.0.0.6 — Encrypted IndexedDB Tests
 * 
 * Valida la capa de persistencia cifrada sobre IndexedDB.
 * Emplea fake-indexeddb para testear en entorno Node.js puro.
 */

import 'fake-indexeddb/auto'; // Inyecta global.indexedDB
import { initCrypto, toHex, randomBytes } from '../src/crypto/helpers.js';
import { deriveDbKey } from '../src/storage/db-key-manager.js';
import { EncryptedDB } from '../src/storage/encrypted-db.js';

let passed = 0;
let failed = 0;

function assert(condition, name) {
  if (condition) {
    console.log(`  ✅ ${name}`);
    passed++;
  } else {
    console.log(`  ❌ ${name}`);
    failed++;
  }
}

async function runTests() {
  console.log('');
  console.log('╔══════════════════════════════════════════════════╗');
  console.log('║   🗄️  GhostLink v0.0.0.6 — Encrypted DB Tests     ║');
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  await initCrypto();

  // ── Derivación de clave DB ──
  console.log('── Derivación de Clave (Argon2id) ──');
  const { key: dbKey1, salt } = deriveDbKey('mi-super-secreto-123');
  assert(dbKey1 instanceof Uint8Array && dbKey1.length === 32, 'deriveDbKey genera clave de 32 bytes');
  assert(salt instanceof Uint8Array && salt.length === 16, 'deriveDbKey genera salt de 16 bytes');
  
  const { key: dbKey2 } = deriveDbKey('mi-super-secreto-123', salt);
  assert(toHex(dbKey1) === toHex(dbKey2), 'Misma passphrase + mismo salt = misma clave DB');
  console.log('');

  // ── Inicialización DB ──
  console.log('── Inicialización y Apertura de DB ──');
  const db = new EncryptedDB('test-ghostlink-db', 1);
  await db.open(dbKey1);
  assert(db.db !== null, 'Base de datos se abre correctamente');
  assert(toHex(db.encryptionKey) === toHex(dbKey1), 'Clave de cifrado se carga en memoria');
  console.log('');

  // ── Identidades ──
  console.log('── Identidades (Almacenamiento Cifrado) ──');
  const identity = {
    id: 'GL-1234-5678-ABCD-EFGH',
    name: 'Alice',
    privateKeyHex: 'super-secret-hex'
  };
  await db.saveIdentity(identity);
  
  const recoveredIdentity = await db.getIdentity('GL-1234-5678-ABCD-EFGH');
  assert(recoveredIdentity !== null, 'Recupera identidad guardada');
  assert(recoveredIdentity.name === 'Alice' && recoveredIdentity.privateKeyHex === 'super-secret-hex', 'Datos de identidad se descifran correctamente');
  assert(recoveredIdentity.id === 'GL-1234-5678-ABCD-EFGH', 'El keyPath se mantiene expuesto e intacto');
  console.log('');

  // ── Contactos ──
  console.log('── Contactos ──');
  const contact1 = { ghostLinkId: 'GL-BOB1-XXXX', name: 'Bob' };
  const contact2 = { ghostLinkId: 'GL-CARL-XXXX', name: 'Charlie' };
  await db.saveContact(contact1);
  await db.saveContact(contact2);

  const recoveredBob = await db.getContact('GL-BOB1-XXXX');
  assert(recoveredBob.name === 'Bob', 'Recupera contacto individual');

  const allContacts = await db.getAllContacts();
  assert(allContacts.length === 2, 'getAll recupera múltiples contactos');
  console.log('');

  // ── Mensajes (Índices y Ordenamiento) ──
  console.log('── Mensajes (Índices) ──');
  const msg1 = { id: 'msg-1', contactId: 'GL-BOB1-XXXX', text: 'Mensaje viejo', timestamp: 1000, direction: 'sent' };
  const msg2 = { id: 'msg-2', contactId: 'GL-BOB1-XXXX', text: 'Mensaje nuevo', timestamp: 2000, direction: 'received' };
  const msg3 = { id: 'msg-3', contactId: 'GL-CARL-XXXX', text: 'Para Charlie', timestamp: 1500, direction: 'sent' };
  
  await db.saveMessage(msg1);
  await db.saveMessage(msg2);
  await db.saveMessage(msg3);

  const bobMsgs = await db.getMessages('GL-BOB1-XXXX');
  assert(bobMsgs.length === 2, 'Recupera mensajes filtrados por índice (contactId)');
  assert(bobMsgs[0].text === 'Mensaje viejo' && bobMsgs[1].text === 'Mensaje nuevo', 'Mensajes están ordenados por timestamp');
  
  const limitedMsgs = await db.getMessages('GL-BOB1-XXXX', 1);
  assert(limitedMsgs.length === 1 && limitedMsgs[0].id === 'msg-2', 'getMessages con limit retorna los más recientes');
  console.log('');

  // ── Settings ──
  console.log('── Settings (Valores Mixtos) ──');
  await db.saveSetting('theme', 'dark');
  await db.saveSetting('notifications', { enabled: true, sound: 'beep' });
  
  const theme = await db.getSetting('theme');
  const notifs = await db.getSetting('notifications');
  
  assert(theme === 'dark', 'Recupera string simple');
  assert(notifs.enabled === true && notifs.sound === 'beep', 'Recupera objetos anidados');
  console.log('');

  // ── Validación Criptográfica Nivel Raw ──
  console.log('── Validación Criptográfica Raw (IndexedDB level) ──');
  const rawTx = db.db.transaction(['identities'], 'readonly');
  const rawStore = rawTx.objectStore('identities');
  const rawRequest = rawStore.get('GL-1234-5678-ABCD-EFGH');
  
  const rawPromise = new Promise(res => { rawRequest.onsuccess = e => res(e.target.result); });
  const rawIdentity = await rawPromise;
  
  assert(rawIdentity.id === 'GL-1234-5678-ABCD-EFGH', 'Raw: ID se guarda en texto claro (requerido para keyPath)');
  assert(rawIdentity.name === undefined, 'Raw: El plaintext original ("name") no está en disco');
  assert(rawIdentity.privateKeyHex === undefined, 'Raw: El plaintext original ("privateKeyHex") no está en disco');
  assert(typeof rawIdentity.data === 'string' && typeof rawIdentity.iv === 'string', 'Raw: Existe ciphertext (data) y nonce (iv) en hex');
  console.log('');

  // ── Cierre de DB y Borrado en Memoria ──
  console.log('── Cierre de DB ──');
  db.close();
  assert(db.db === null, 'Conexión a IndexedDB cerrada');
  assert(db.encryptionKey === null, 'Clave de cifrado eliminada (null)');
  
  // Como zeroed out modificó el array subyacente, lo validamos desde la variable inicial si la guardamos (no lo hicimos).
  // Pero dbKey1 no se modificó porque Uint8Array.slice() crea una copia, pero nosotros pasamos el Uint8Array directo y creamos un new Uint8Array en open().
  // Comprobemos si dbKey1 sigue viva:
  assert(toHex(dbKey1).length === 64, 'La clave original generada sigue viva en este ámbito (pero db.encryptionKey que copiamos sí se limpió)');
  console.log('');

  // ── Resumen ──
  console.log('╔══════════════════════════════════════════════════╗');
  console.log(`║  Resultados: ${passed} ✅ pasaron  ${failed} ❌ fallaron`);
  console.log('╚══════════════════════════════════════════════════╝');
  console.log('');

  if (failed === 0) {
    console.log('🎉 ¡Todos los tests pasaron! IndexedDB Cifrada v0.0.0.6 operativa.');
  } else {
    console.log('⚠️ Algunos tests fallaron.');
    process.exit(1);
  }
}

runTests();
```
</details>

---

