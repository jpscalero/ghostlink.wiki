# Walkthrough v0.0.0.6

En la versión **v0.0.0.6**, completamos la capa de persistencia creando una base de datos local **100% cifrada** E2E para almacenar el historial de conversaciones, estado criptográfico e identidades.

## Encrypted IndexedDB
Dado que Electron se apoya en el motor Chromium, IndexedDB fue la elección natural para persistir grandes volúmenes de datos. No obstante, IndexedDB guarda los datos en texto claro de forma nativa. 

### ¿Qué se ha implementado?
Se escribió un *wrapper* sobre IndexedDB (`src/storage/encrypted-db.js`) donde:
1. **Derivación de Clave (Argon2id):** Cuando el usuario ingresa su passphrase maestra, se deriva de forma robusta y resistente a GPUs una clave simétrica de 32 bytes (`db-key-manager.js`).
2. **Cifrado Total en Reposo:** Antes de insertar cualquier registro en disco (un mensaje, un contacto, un estado del Double Ratchet), el payload completo se serializa en JSON y se cifra usando el algoritmo de flujo cifrado autenticado `XChaCha20-Poly1305`.
3. **Preservación de Índices:** Solamente los campos estrictamente necesarios para la indexación y búsqueda por parte del motor SQL subyacente (como la primary key o el ID del remitente para ordenar cronológicamente los chats) se exponen fuera de la cápsula cifrada. Todo el texto original de los mensajes y claves criptográficas está ofuscado de cara al sistema operativo.

### Pruebas de Inyección Directa
Se configuró `fake-indexeddb` para someter al sistema a testeo unitario puro desde el proceso backend, probando de forma implacable que no se produce ninguna filtración (data leakage) en los volcados RAW del disco.
Esta versión unifica todo el stack (Identidad + Ratchet + Persistencia) sentando las bases definitivas para conectar por fin la interfaz de usuario con la red.



## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
