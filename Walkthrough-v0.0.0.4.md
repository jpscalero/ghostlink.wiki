# Walkthrough v0.0.0.4

La versión **v0.0.0.4** dotó a la aplicación de una capa de **Identidad Humana** y recuperación de cuenta (BIP39).

## Características Implementadas

### GhostLink ID
En lugar de depender de números de teléfono, correos electrónicos o nombres de usuario centralizados, cada usuario es identificado por un **GhostLink ID**. Este ID se deriva de forma determinista aplicando hash (BLAKE2b) a la clave pública Ed25519 de la Identity Key. 
* Formato: `GL-XXXX-XXXX-XXXX-XXXX`

### Frase de Recuperación (BIP39)
GhostLink integra el estándar BIP39 con un diccionario local en español de 2048 palabras.
Al crear una cuenta, se genera una frase semilla de 24 palabras (256 bits de entropía). Esta semilla es la fuente criptográfica de toda la identidad. Si el usuario pierde el dispositivo, puede reconstruir toda su Identity Key y Signed PreKeys ingresando las 24 palabras en cualquier otro cliente.

### Protección en Disco (Key Wrapping)
Se añadió una capa para obligar al usuario a establecer una **passphrase** maestra. Esta passphrase deriva una clave simétrica que cifra la Identity Key (semilla original) en el disco duro. 
Incluso si el dispositivo es extraído físicamente, la identidad criptográfica permanece inútil sin la passphrase.

## Hitos Técnicos
- Módulo `src/crypto/identity.js` completado.
- Extracción de lista BIP39 estática para evitar latencia de red.
- Cobertura total de pruebas (41/41) en la derivación de identidades y wrapping criptográfico.


## 🧪 Pruebas Automatizadas

### Salida de Consola (Verificación en tiempo real)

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

### Código Fuente del Test

<details>
<summary><b>Ver Código Fuente del Test</b></summary>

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
