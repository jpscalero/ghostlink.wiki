# Walkthrough v0.0.0.4

La versión **v0.0.0.4** introduce el pilar de la identidad soberana de los usuarios de GhostLink, implementando una arquitectura sin contraseñas tradicional, basada en criptografía de curva elíptica y el estándar BIP39.

### Archivos Creados

```
ghostlink/
├── src/
│   └── crypto/
│       └── identity.js       ← Motor de identidades humanas y BIP39
└── tests/
    └── test-identity.js      ← 41 tests de validación
```

### Motor Criptográfico Implementado

| Categoría | Funciones | Algoritmo / Descripción |
|:---|:---|:---|
| **GhostLink ID** | `generateGhostLinkId()` | Base32 de un Hash truncado de PublicKey |
| **BIP39** | `generateRecoveryPhrase()` | 24 palabras, Diccionario Español (256-bits) |
| **Cifrado**| `wrapIdentityKey()`, `unwrapIdentityKey()`| Cifrado AEAD local usando passphrase |
| **Recuperación** | `recoverIdentityFromPhrase()` | Restauración matemática desde la frase |

## Concepto de Identidad
En GhostLink, los usuarios no tienen "cuentas" alojadas en un servidor de base de datos con correos electrónicos ni números de teléfono. Una identidad de GhostLink es fundamentalmente un par de claves criptográficas `Ed25519` (Identity Key) que se generan matemáticamente de una frase secreta de recuperación de 24 palabras (BIP39).

De esta Identity Key pública se deriva el **GhostLink ID**, un identificador visualmente amigable que los usuarios pueden compartir para añadir contactos (ej. `GL-ABCD-EFGH-IJKL-MNOP`).

## Cifrado en Reposo (Wrapping)
Aunque la frase de 24 palabras es la semilla maestra (y el usuario debe guardarla offline en papel), resulta impráctico teclearla cada vez que se abre la aplicación de escritorio.
Por lo tanto, la aplicación cifra (hace un *wrap*) de la Identity Key privada utilizando una contraseña corta (passphrase) que el usuario elija, usando `XChaCha20-Poly1305` y derivación `Argon2id`.

## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
