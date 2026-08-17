# Walkthrough v0.0.0.3

La versión **v0.0.0.3** se centró en la implementación del estándar **X3DH (Extended Triple Diffie-Hellman)**, utilizado por protocolos líderes como Signal. Esto permite establecer una clave secreta compartida de forma asíncrona, sin necesidad de que ambas partes estén en línea al mismo tiempo.

### Archivos Creados

```
ghostlink/
├── src/
│   └── crypto/
│       └── x3dh-keystore.js  ← Generación y gestión de Bundles
└── tests/
    └── test-x3dh-keystore.js ← 57 tests de validación X3DH
```

### Motor Criptográfico Implementado

| Categoría | Funciones | Algoritmo / Descripción |
|:---|:---|:---|
| **Generación X3DH** | `generateX3DHBundle()` | Identity, Signed PreKey, 100 OPKs |
| **Firmas** | `signPreKey()` | SPK firmada con Identity Key (Ed25519) |
| **Handshake** | `performX3DHHandshake()` | DH4 (Diffie-Hellman cuádruple) |
| **Export/Import** | `exportPublicBundle()`, `importPublicBundle()` | Serialización a Hexadecimal |

## Arquitectura del Keystore X3DH

El nuevo `x3dh-keystore.js` gestiona la creación y almacenamiento del "Bundle Público" criptográfico. 

Un bundle completo contiene:
1. **Identity Key (IK):** Un par de claves `Ed25519` a largo plazo que identifica de manera única y permanente al usuario.
2. **Signed PreKey (SPK):** Un par de claves `X25519` de mediano plazo (se rota semanalmente), cuya parte pública es firmada por la Identity Key para asegurar su autenticidad y prevenir ataques MITM.
3. **One-Time PreKeys (OPKs):** Un conjunto de 100 pares de claves `X25519` de un solo uso. Proveen *Forward Secrecy* desde el primer mensaje.

## Flujo del Handshake Asíncrono
1. Bob publica su Bundle X3DH en un servidor.
2. Alice descarga el Bundle de Bob y realiza un cuádruple Diffie-Hellman combinando sus claves efímeras con las de Bob.
3. Alice deriva el *shared secret* e inicializa el canal seguro. Bob hace la operación inversa cuando recibe el mensaje inicial de Alice.

## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
