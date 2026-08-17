# GhostLink v0.0.0.1 — Walkthrough

## ✅ Completado: Libsodium Init

### Archivos Creados

```
ghostlink/
├── .gitignore
├── README.md
├── package.json              ← pnpm, libsodium-wrappers-sumo v0.8.4
├── src/
│   └── crypto/
│       ├── sodium-init.js    ← Singleton async de inicialización WASM
│       └── helpers.js        ← 25+ funciones crypto de alto nivel
└── tests/
    └── test-sodium.js        ← 55 tests completos
```

### Motor Criptográfico Implementado

| Categoría | Funciones | Algoritmo |
|:---|:---|:---|
| **Keypairs** | `generateSigningKeyPair()`, `generateDHKeyPair()` | Ed25519, X25519 |
| **Conversión** | `edToX25519Public()`, `edToX25519Private()` | Ed25519 → X25519 |
| **Cifrado** | `encrypt()`, `decrypt()`, `decryptToString()` | XChaCha20-Poly1305 (AEAD) |
| **Firma** | `sign()`, `verify()` | Ed25519 |
| **Hash** | `sha256()`, `blake2b()` | SHA-256, BLAKE2b |
| **KDF** | `deriveKeyFromPassphrase()`, `hkdfDerive()` | Argon2id, BLAKE2b-HKDF |
| **DH** | `diffieHellman()` | X25519 scalar mult |
| **Random** | `randomBytes()`, `generateSymmetricKey()` | CSPRNG |
| **Encoding** | `toHex()`, `fromHex()`, `toBase64()`, `fromBase64()` | Hex, Base64url |



### Próxima Versión: v0.0.0.2 — Identidad GhostLink

Se implementará:
- GhostLink ID: `GL-XXXX-XXXX-XXXX-XXXX`
- Recovery Phrase (24 palabras BIP39 en español)
- Cifrado de private keys con passphrase del usuario
- Restaurar identidad desde recovery phrase
- Export/Import de identidad cifrada



## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
