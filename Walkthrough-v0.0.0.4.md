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

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
