# Walkthrough v0.0.0.5

La versión **v0.0.0.5** introduce el famoso **Double Ratchet Algorithm**, un protocolo de gestión de claves diseñado para garantizar dos de las propiedades de seguridad más avanzadas del mundo criptográfico: *Forward Secrecy* y *Break-in Recovery* (también conocido como Post-Compromise Security).

### Archivos Creados

```
ghostlink/
├── src/
│   └── crypto/
│       └── double-ratchet.js ← Motor asíncrono Double Ratchet
└── tests/
    └── test-double-ratchet.js← 24 tests simulando desorden y ataques
```

### Motor Criptográfico Implementado

| Categoría | Funciones | Algoritmo / Descripción |
|:---|:---|:---|
| **Inicialización** | `initAlice()`, `initBob()` | Carga de Shared Secret del X3DH |
| **Ratchets** | `dhRatchet()`, `symmetricRatchet()` | Derivación HKDF para Forward Secrecy |
| **Mensajería** | `encryptMessage()`, `decryptMessage()` | KDF Chains y XChaCha20-Poly1305 |
| **Desorden** | `trySkipMessageKeys()` | Caché segura para mensajes fuera de orden |

## ¿Por qué Double Ratchet?
En la mayoría de sistemas PGP, si un atacante roba la clave privada de un usuario hoy, podrá descifrar todas sus conversaciones pasadas y futuras de forma retroactiva.
El **Double Ratchet** (Doble Trinquete) evita eso utilizando dos mecanismos simultáneos:

1. **Symmetric-key Ratchet (Trinquete Simétrico):** Para cada mensaje que se envía, la clave de cifrado se pasa por una función derivadora unidireccional (HKDF) para crear la clave del *siguiente* mensaje, borrando de memoria la clave anterior inmediatamente. Si un atacante roba la clave actual, no puede ir hacia atrás (Forward Secrecy).
2. **DH Ratchet (Trinquete Diffie-Hellman):** Cada mensaje enviado incluye una nueva clave efímera pública. Al recibir un mensaje del contacto con su propia clave pública nueva, el sistema hace un nuevo intercambio Diffie-Hellman, derivando una "raíz" totalmente nueva. Si el atacante logró hackear la RAM hoy, perderá su acceso en el momento en que ambas partes intercambien el siguiente par de mensajes (Break-in Recovery).

## Tolerancia a Desorden y Omisiones
En una red descentralizada o asíncrona, los mensajes pueden llegar en distinto orden o perderse temporalmente. El Double Ratchet implementado incluye un caché (`skippedMessageKeys`) capaz de tolerar de forma segura saltos en la cadena simétrica de hasta 1000 mensajes, permitiendo descifrar mensajes retrasados que lleguen fuera de orden.

## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
