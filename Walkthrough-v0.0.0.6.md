# Walkthrough v0.0.0.6

La versión **v0.0.0.6** aborda uno de los vectores de ataque más críticos en mensajería de escritorio: el robo forense local. Implementa un sistema de base de datos (`IndexedDB`) **100% cifrado a nivel de registro**, de modo que ningún mensaje, contacto o configuración confidencial toca el disco rígido de forma legible en texto claro.

### Archivos Creados

```
ghostlink/
├── src/
│   └── storage/
│       ├── db-key-manager.js ← Derivación de la clave maestra Argon2id
│       └── encrypted-db.js   ← Capa de abstracción IDB con cifrado en vuelo
└── tests/
    └── test-encrypted-db.js  ← 22 tests usando fake-indexeddb
```

### Motor Criptográfico Implementado

| Categoría | Funciones | Algoritmo / Descripción |
|:---|:---|:---|
| **KDF Storage** | `deriveDbKey()` | Argon2id sobre passphrase del usuario |
| **IndexedDB API** | `EncryptedDB` class | Abstracción cifrada asíncrona sobre `indexedDB` |
| **CRUD Seguro** | `saveIdentity()`, `getMessages()` | XChaCha20-Poly1305 (AEAD) por cada registro |
| **Limpieza** | `close()` | Zeroing en memoria (Uint8Array) de clave maestra |

## Base de Datos Cifrada desde Cero
En lugar de depender de sistemas de archivos cifrados a nivel de sistema operativo (Full Disk Encryption) o bibliotecas inseguras como SQLite con contraseñas, GhostLink cifra explícitamente y de manera individual cada uno de los registros JSON antes de insertarlos en IndexedDB de Chrome/Electron.

## Derivación de Clave Local (Argon2id)
Al no existir contraseñas centralizadas en un servidor, la base de datos se protege bloqueando la clave criptográfica en la mente del usuario a través de su *passphrase*.
Mediante `Argon2id` y un salt local generado en la instalación, se crea una Master DB Key resistente contra ataques de fuerza bruta por GPU.

## Cifrado Opaco (AEAD: XChaCha20-Poly1305)
Cuando GhostLink guarda un mensaje, genera un `nonce` criptográfico aleatorio, y usa la Master DB Key para cifrar el objeto.
En IndexedDB, en lugar de guardarse textos claros como:
`{ text: "Nos vemos a las 5" }`
se almacena un payload opaco y matemáticamente autenticado:
`{ id: "msg-1234", data: "a8f3b2...", iv: "cd84f9..." }`

## Gestión de Memoria y Zeroing
La Master DB Key solo existe en memoria RAM en forma de un array binario `Uint8Array`. Al cerrar la sesión o bloquear la app, este array se sobrescribe con ceros utilizando rutinas propias de libsodium (`sodium_memzero` equivalente) antes de que el colector de basura actúe, asegurando que un volcado de memoria (RAM Dump) o un archivo de paginación del sistema operativo no exponga la contraseña.

## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
