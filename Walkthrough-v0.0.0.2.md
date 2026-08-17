# Walkthrough v0.0.0.2

En la versión **v0.0.0.2**, GhostLink dio el salto de un concepto abstracto a una aplicación funcional de escritorio con capacidades de red.

## Novedades Principales

1. **Migración a Electron:**
   * La aplicación ahora es una app de escritorio nativa usando `Electron`.
   * Interfaz de usuario (UI) en modo oscuro, con un diseño minimalista.
2. **Relay Server WebSocket:**
   * Se implementó un servidor ligero (`src/relay.js`) en Node.js que enruta mensajes entre pares usando WebSockets.
   * La aplicación por defecto se conecta a un relay de desarrollo en la nube, pero se puede ejecutar localmente para máxima privacidad (`pnpm run relay`).
3. **Criptografía Inicial:**
   * Chat End-to-End Encrypted (E2EE) primitivo.
   * Generación de claves `X25519` por sesión.
   * Derivación de secreto compartido mediante Diffie-Hellman.
   * Cifrado de los payloads de mensajes usando `XChaCha20-Poly1305`.
4. **Modo Notas Personales:**
   * Se añadió un espacio privado donde el usuario puede enviar mensajes que se cifran simétricamente para sí mismo, actuando como una bóveda segura de notas.

## Uso Básico
Para chatear en esta versión, ambos clientes deben generar su clave efímera e intercambiarla pegándola en la barra superior. A partir de ese momento, el secreto compartido se establece y los mensajes viajan cifrados a través del Relay Server.



## 🧪 Pruebas Automatizadas

Todos los logs en tiempo real y el código fuente de los tests de esta versión han sido centralizados. Puedes consultarlos en el [Estado de todos los Tests Unitarios](Tests).
