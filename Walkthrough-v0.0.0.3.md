# Walkthrough v0.0.0.3

La versión **v0.0.0.3** se centró en la implementación del estándar **X3DH (Extended Triple Diffie-Hellman)**, utilizado por protocolos líderes como Signal. Esto permite establecer una clave secreta compartida de forma asíncrona, sin necesidad de que ambas partes estén en línea al mismo tiempo.

## Arquitectura del Keystore X3DH

El nuevo `x3dh-keystore.js` gestiona la creación y almacenamiento del "Bundle Público" criptográfico. 

Un bundle completo contiene:
1. **Identity Key (IK):** Un par de claves `Ed25519` a largo plazo que identifica de manera única y permanente al usuario.
2. **Signed PreKey (SPK):** Un par de claves `X25519` de mediano plazo (se rota semanalmente), cuya parte pública es firmada por la Identity Key para asegurar su autenticidad y prevenir ataques MITM.
3. **One-Time PreKeys (OPKs):** Un conjunto de 100 pares de claves `X25519` de un solo uso. Proveen *Forward Secrecy* desde el primer mensaje (el mensaje inicial consume una de estas claves).

## Flujo del Handshake Asíncrono
1. Bob publica su Bundle X3DH en un servidor.
2. Alice descarga el Bundle de Bob y realiza un triple Diffie-Hellman combinando:
   - Su Identity Key privada y la Signed PreKey de Bob.
   - Su Ephemeral Key privada y la Identity Key de Bob.
   - Su Ephemeral Key privada y la Signed PreKey de Bob.
   - (Opcional) Su Ephemeral Key privada y una One-Time PreKey de Bob.
3. Alice deriva el *shared secret* e inicializa el canal seguro. Bob hace la operación inversa cuando recibe el mensaje inicial de Alice.

Con esta versión, la base matemática para la mensajería asíncrona hiper-segura queda establecida en el motor criptográfico de GhostLink.



## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
