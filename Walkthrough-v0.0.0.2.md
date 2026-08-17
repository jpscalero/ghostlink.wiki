# Walkthrough v0.0.0.2

La versión **v0.0.0.2** sentó las bases de la interfaz gráfica y la conectividad en red, utilizando Electron para el cliente de escritorio y un servidor Relay basado en WebSockets para la retransmisión de mensajes.

### Archivos Creados

```
ghostlink/
├── src/
│   ├── main/
│   │   └── main.js           ← Proceso principal de Electron
│   ├── renderer/
│   │   ├── index.html        ← UI Chat
│   │   ├── renderer.js       ← Lógica de frontend
│   │   └── style.css         ← Estilos
│   └── crypto/
│       └── [heredado de v0.0.0.1]
└── server/
    └── relay-server.js       ← Servidor WebSocket Node.js
```

### Funcionalidad Implementada

| Componente | Funciones | Descripción |
|:---|:---|:---|
| **Cliente UI** | Electron `BrowserWindow` | UI básica para mensajería en escritorio |
| **Relay** | WebSocket Server (`ws`) | Intercambio de mensajes en vivo |
| **IPC** | `contextBridge` | Comunicación segura Main-Renderer |

## Desarrollo del Frontend (Electron)
Se creó la estructura de una aplicación nativa segura mediante el patrón de aislamiento (`contextIsolation: true`, `nodeIntegration: false`).

## Servidor Relay (WebSocket)
Se implementó un servidor ligero cuya única responsabilidad es enrutar los mensajes entre clientes conectados, sin persistir datos en disco ni realizar procesamiento lógico sobre el contenido (el cual será opaco gracias al cifrado implementado en versiones posteriores).

## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
