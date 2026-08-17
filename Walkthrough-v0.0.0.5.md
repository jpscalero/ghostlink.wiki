# Walkthrough v0.0.0.5

La versión **v0.0.0.5** representó el cierre del diseño criptográfico puro de extremo a extremo mediante la implementación del **Double Ratchet Algorithm** completo.

## Double Ratchet Algorithm
Diseñado originalmente para Signal, el Double Ratchet (Doble Trinquete) es el mecanismo de cifrado de estado más robusto de la mensajería moderna.

### 1. Trinquete Simétrico (KDF Chain)
Cada mensaje cifrado se genera usando una clave única (Message Key) derivada por una función de derivación de claves en cadena (HKDF sobre BLAKE2b). Una vez que se deriva una clave, la clave anterior se destruye matemáticamente, asegurando **Forward Secrecy**. Si una clave se compromete, los mensajes pasados siguen siendo ilegibles.

### 2. Trinquete Asimétrico (DH Ratchet)
Con cada "ping-pong" de la conversación, los clientes generan silenciosamente nuevas claves públicas X25519 y las envían en la cabecera de los mensajes. Cuando ambos clientes se sincronizan con las nuevas claves públicas, derivan un nuevo material asimétrico que "resetea" la cadena KDF simétrica.
Esto proporciona **Break-in Recovery (Post-Compromise Security)**: incluso si el atacante roba el estado actual del dispositivo, en el momento en que se produzca una nueva respuesta por parte de la víctima, el atacante perderá el acceso a la sesión.

### 3. Manejo de Desorden (Out-of-Order Messages)
Debido a la naturaleza de la red, los mensajes pueden perderse o llegar en un orden diferente. La implementación del Double Ratchet de GhostLink soporta una tolerancia `MAX_SKIP` (configurada a 100), lo que permite "saltar" claves si un mensaje llega tarde, guardando las claves huérfanas de forma segura para poder descifrar el mensaje rezagado cuando llegue.

## Validación y Pruebas
Esta fue la actualización criptográfica más compleja (en `src/crypto/double-ratchet.js`). Se escribió una suite de pruebas exhaustiva (24 test pases) que simula escenarios de red inestables (pérdida de paquetes) para asegurar que las claves no se desincronizan bajo estrés.



## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
