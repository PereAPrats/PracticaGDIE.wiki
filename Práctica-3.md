# Práctica 3 - Escape Room Virtual con Streaming Adaptativo y Comunicación Peer-to-Peer

---

## 1. Descripción General de la Aplicación

Esta aplicación es una **plataforma interactiva de escape room virtual** que combina:

- **Reproducción de vídeo avanzada** con múltiples formatos (MP4, DASH/HLS)
- **Comunicación en tiempo real** mediante WebSockets y WebRTC
- **Chat colaborativo** para múltiples usuarios
- **Sistema de preguntas interactivo** con sincronización entre dispositivos
- **Control remoto desde móvil** para PC/laptop mediante WebRTC DataChannels
- **Análisis de calidad de servicio (QoE)** telemetría en tiempo real

La aplicación permite que múltiples usuarios se conecten a una misma **sala (room)** para colaborar en resolver acertijos, responder preguntas y avanzar en la narrativa del escape room.

---

## 2. Relación con la Práctica 1

La Práctica 3 **mantiene la base de reproducción de P1** pero añade capacidades de comunicación y colaboración en tiempo real:

### Práctica 1 (Base - Reproducción)

- ✅ **Media Source Extensions (MSE)** para streaming adaptativo (DASH/HLS)
- ✅ Reproductor de vídeo personalizado con controles propios
- ✅ Subtítulos en VTT (múltiples idiomas)
- ✅ Capítulos y metadatos en VTT
- ✅ Mapa de segmentos de vídeo
- ✅ Telemetría QoE (quality of experience)

### Práctica 3 (Extensión - Comunicación + Colaboración)

**Sin cambios en reproducción, pero SE AÑADE:**

- ➕ **WebSockets (Socket.IO)** para comunicación en tiempo real
- ➕ **WebRTC peer-to-peer** para conexión directa entre navegadores
- ➕ **RTCDataChannels** para control remoto desde dispositivos móviles
- ➕ **Chat persistente** con historial almacenado en servidor (JSON)
- ➕ **Sistema de preguntas interactivas** basado en eventos WebRTC/Socket.IO
- ➕ **Arquitectura multiusuario** en salas concurrentes (rooms)
- ➕ **Control remoto:** interfaz móvil (remote.html) para controlar PC

**SE ELIMINA:**

- ❌ Capítulos (simplificación de UI)
- ❌ Mapa de segmentos (simplificación)

**Impacto arquitectónico:**

- Paso de aplicación monousuario → plataforma colaborativa multiusuario
- Introducción de servidor Node.js/Express con Socket.IO
- Adición de protocolo WebRTC con ICE/STUN para P2P
- Persistencia de datos (chat history)
- Infraestructura de salas (rooms) para usuarios concurrentes

---

## 3. Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    NAVEGADORES CLIENTES                      │
│  (PC/Laptop)              (Móvil/Tablet)                     │
│  practica3.html           remote.html                        │
└─────────────────┬───────────────────────┬────────────────────┘
                  │                       │
          ┌───────▼───────────────────────▼──────────────┐
          │   WEBSOCKET: Socket.IO (Signaling + Chat)    │
          │   (HTTP polling / WebSocket upgrade)         │
          │   via Nginx proxy en gdie2607.ltim.uib.es    │
          └───────────────┬──────────────────────────────┘
                          │
          ┌───────────────▼──────────────────────────────┐
          │      SERVIDOR NODE.JS (server.js)           │
          │  - Express.js + Socket.IO                   │
          │  - Gestión de salas (rooms)                 │
          │  - Relay: ofertas/respuestas/ICE            │
          │  - Chat persistente (JSON)                  │
          │  - Eventos de aplicación                    │
          └───────────────┬──────────────────────────────┘
                          │
          ┌───────────────▼──────────────────────────────┐
          │     ALMACENAMIENTO (Persistencia)           │
          │  - data/chat-history.json                   │
          │  - Memoria runtime (usuarios, offers)       │
          └────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│      CONEXIÓN WEBRTC P2P (Directa entre navegadores)         │
│  - ICE + STUN (Google STUN servers para NAT traversal)       │
│  - DataChannels: Preguntas interactivas                      │
│  - No hay media streams (vídeo/audio)                        │
└──────────────────────────────────────────────────────────────┘
```

### Flujo de Datos:

1. **Presentación:** HTML (practica3.html, remote.html)
2. **Lógica Cliente:** JavaScript (signaling-init.js, chat.js, player.js)
3. **Transporte Señalización:** WebSockets (Socket.IO)
4. **Transporte Datos P2P:** WebRTC DataChannels (UDP+DTLS)
5. **Aplicación:** Node.js server.js (Express + Socket.IO)
6. **Persistencia:** JSON (chat-history.json)

---

## 4. Servidor de Señalización (Signaling Server)

### 4.1 Propósito

El servidor de señalización es un **intermediario de intercambio de mensajes** que facilita el establecimiento de conexiones WebRTC peer-to-peer. No maneja medios (vídeo/audio) directamente, solo metadatos de control.

### 4.2 Implementación en `server.js`

#### Inicialización

```javascript
const express = require("express");
const http = require("http");
const { Server } = require("socket.io");

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: "*" } });
const PORT = 3000;
```

#### Gestión de Salas (Rooms)

```javascript
const rooms = {}; // { roomId: { users: {userId: [socketIds]}, offers: {}, messages: [] } }
```

Cada sala contiene:

- `users`: Mapa de userId → array de socketIds (un usuario puede tener múltiples conexiones)
- `offers`: Cache de ofertas WebRTC para usuarios que se unen tarde
- `messages`: Historial de chat persistente

#### Eventos Socket.IO Manejados

**1. `join-room`** - Cuando un usuario entra a una sala

```javascript
socket.on("join-room", (roomId, userId) => {
  socket.join(roomId);
  socket.userId = userId;
  socket.roomId = roomId;

  if (!rooms[roomId]) {
    rooms[roomId] = { users: {}, offers: {}, messages: [] };
  }

  // Almacenar múltiples sockets por usuario
  if (!rooms[roomId].users[userId]) {
    rooms[roomId].users[userId] = [];
  }
  rooms[roomId].users[userId].push(socket.id);

  // Emitir lista de usuarios existentes
  socket.emit(
    "users-in-room",
    Object.keys(rooms[roomId].users).filter((u) => u !== userId),
  );

  // Enviar historial de chat
  socket.emit("chat-history", rooms[roomId].messages);
});
```

**2. `send-offer`** - Relayar ofertas WebRTC

```javascript
socket.on("send-offer", (data) => {
  const { to, offer } = data;
  emitToUser(socket.roomId, to, "receive-offer", {
    from: socket.userId,
    offer,
  });
});
```

**3. `send-answer`** - Relayar respuestas WebRTC

```javascript
socket.on("send-answer", (data) => {
  const { to, answer } = data;
  emitToUser(socket.roomId, to, "receive-answer", {
    from: socket.userId,
    answer,
  });
});
```

**4. `send-ice-candidate`** - Relayar candidatos ICE

```javascript
socket.on("send-ice-candidate", (data) => {
  const { to, candidate } = data;
  emitToUser(socket.roomId, to, "receive-ice-candidate", {
    from: socket.userId,
    candidate,
  });
});
```

**5. `send-message`** - Chat persistente

```javascript
socket.on("send-message", async (data) => {
  const { text, userId } = data;
  const roomId = socket.roomId;

  const message = { userId, text, timestamp: new Date().toISOString() };
  rooms[roomId].messages.push(message);

  // Emitir a todos en la sala
  io.to(roomId).emit("receive-message", message);

  // Guardar en fichero
  await saveChatHistory();
});
```

---

## 5. WebSockets: Socket.IO

### 5.1 ¿Qué es Socket.IO?

Socket.IO es una librería que proporciona **comunicación bidireccional en tiempo real** sobre WebSockets, con fallback automático a polling HTTP si WebSockets no está disponible.

### 5.2 Ventajas Utilizadas

| Característica             | Ventaja                                                      |
| -------------------------- | ------------------------------------------------------------ |
| **Namespaces**             | Organizar eventos lógicamente (aunque usamos defaults aquí)  |
| **Rooms**                  | Broadcast a subconjuntos de clientes (salas del escape room) |
| **Acknowledges**           | Confirmación de recepción de mensajes                        |
| **Fallback**               | Funciona incluso con proxies que bloquean WebSockets         |
| **Desconexión automática** | Limpia sockets huérfanos                                     |

### 5.3 Ciclo de Vida Socket.IO en la App

```
Cliente                           Servidor
   │                                │
   ├─ socket.connect() ────────────>│
   │                        io.on('connection', socket => {})
   │                                │
   ├─ socket.emit('join-room') ───> │
   │                        socket.join(roomId)
   │<─── 'users-in-room' ────────── ┤
   │<─── 'chat-history' ─────────── ┤
   │                                │
   ├─ Recibe 'user-joined' <─────── ┤ (broadcast a sala)
   │                                │
   ├─ socket.emit('send-offer') ──> │
   │                        relay a peer
   │<─── 'receive-offer' ────────── ┤ (de peer vía servidor)
```

### 5.4 Configuración Nginx

**Ubicación del archivo:** `/etc/nginx/sites-available/default`

Para que Socket.IO funcione a través de HTTPS (proxy), ha sido necesario descomentar el bloque `/socket.io/`:

```nginx
location /socket.io/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

## 6. WebRTC: Comunicación Peer-to-Peer

### 6.1 ¿Por qué WebRTC? El Problema que Resuelve

En el escape room, la aplicación necesita comunicación en **dos planos diferentes**:

**1. Plano de Control (Socket.IO - para TODOS)**

- Chat global: Todos ven el mismo chat
- Eventos compartidos: "Usuario X se ha unido"
- Señalización: Instrucciones del servidor

**2. Plano de Interacción Rápida (WebRTC - P2P directo)**

- El usuario en PC lanza preguntas → Móviles contestan en tiempo real
- Las respuestas NO necesitan ir al servidor: PC ↔ Móvil directamente
- Bajo retraso: ~10-30ms en lugar de ~100ms+ (con servidor)
- Escalable: Si hay 10 usuarios en la sala, WebRTC permite que cada uno comparta datos sin saturar el servidor

### 6.2 Cómo Funciona WebRTC en el Escape Room

#### Escenario Típico: Pregunta Interactiva

```
FASE 1: PC reproduce vídeo del escape room
   └─ Usuario A ve la pantalla principal en laptop

FASE 2: Llega momento de pregunta (ej. "¿Cuál es el código?")
   ├─ PC pausa vídeo
   ├─ Lanza pregunta con 3 opciones mediante WebRTC DataChannel
   └─ Envía también notificación Socket.IO para alertar

FASE 3: Móvil/Tablet recibe pregunta
   ├─ Usuario B ve popup con opciones en su remoto.html
   └─ Selecciona una respuesta

FASE 4: Respuesta se envía DIRECTAMENTE a PC (P2P)
   ├─ NO pasa por servidor (WebRTC DataChannel)
   ├─ Instantáneo (~15ms)
   └─ PC valida y desbloquea siguiente segmento del vídeo

FASE 5: Chat Socket.IO muestra resultado
   └─ "✓ Usuario B respondió correctamente"
```

#### Por qué WebRTC para esto y no Socket.IO?

| Requisito             | Socket.IO             | WebRTC           | Elegido |
| --------------------- | --------------------- | ---------------- | ------- |
| Baja latencia         | ❌ ~100ms             | ✅ ~15ms         | WebRTC  |
| No saturar servidor   | ❌ Todos → servidor   | ✅ P2P directo   | WebRTC  |
| Confirm. instantánea  | ❌ Posible retraso    | ✅ Directa       | WebRTC  |
| Escalable (10+ users) | ❌ O(N²) en servidor  | ✅ O(N) natural  | WebRTC  |
| Fallback si falla     | ✅ Siempre disponible | ⚠️ May fall back | Ambos   |

### 6.3 El Rol de RTCDataChannel en la Aplicación

RTCDataChannel es el **transporte** que permite que la pregunta viaje desde PC a Móvil:

```
PC (practica3.html)                    Móvil (remote.html)
       │                                     │
       │ user.askQuestion({                  │
       │   quiz: "¿Código?",                 │
       │   options: [...]                    │
       │ })                                  │
       │                                     │
       ├──────── WebRTC DataChannel ───────> │
       │  JSON: {type: "question-ask",       │
       │         quiz: {...}}                │
       │                                     │
       │                                     │ Display popup
       │                                     │ User selects option
       │                                     │
       │<──────── WebRTC DataChannel ─────── ┤
       │  JSON: {type: "question-answer",    │
       │         answer: "opción A"}         │
       │                                     │
       │ Valida respuesta                    │
       │ Desbloquea siguiente segmento       │
       │                                     │
       └─ Socket.IO broadcast: ────────────> │
          "✓ User B respondió"          Display in chat
```

### 6.4 Implementación Conceptual en `signaling-init.js`

#### Handshake Inicial: Establecer Conexión P2P

Cuando Usuario B (móvil) se conecta a la misma sala que Usuario A (PC):

1. **Usuario A recibe notificación** ("user-joined") → "Hay un nuevo usuario"
2. **Usuario A decide quién inicia** → Usa regla: `userId.localeCompare(otherUserId)`
   - Evita que ambos creen ofertas simultáneamente
   - Solo el "menor" lexicográficamente inicia
3. **Usuario A crea RTCPeerConnection** → Conexión P2P reutilizable
   - Se configura con STUN servers (para atravesar NAT)
   - Se prepara para enviar candidatos ICE (rutas de red)
4. **Usuario A crea DataChannel "quiz"** → Transporte para preguntas
   - `ordered: true` → Mantiene orden de mensajes (importante para respuestas)
   - `maxRetransmitTime: 3000` → Reintentos automáticos si hay pérdida de paquetes
5. **Usuario A envía Offer (SDP)** → Plan de sesión (códec, banda, etc.)
   - Viaja por Socket.IO al servidor
   - Servidor la relaya a Usuario B
6. **Usuario B recibe Offer** → Crea su propia RTCPeerConnection
   - Recibe el DataChannel que A creó
   - Responde con Answer (SDP) → Viaja de vuelta a A
7. **Candidatos ICE intercambiados** → Prueba múltiples rutas de red
   - A dice: "Puedo comunicarme por IP 192.168.1.100:50001"
   - B dice: "Puedo comunicarme por IP 10.0.0.5:60002"
   - Automáticamente encuentran la mejor ruta

**Resultado:** RTCPeerConnection + DataChannel abierto y listo para mensajes P2P 🎯

#### Ciclo de Preguntas Interactivas

Una vez establecida la conexión:

```
PC callEndQuestions() → Usuario contesta
   ├─ Prepara JSON: { type: 'question-ask', quiz: {...} }
   ├─ Envía por DataChannel abierto
   └─ Es instantáneo (P2P directo, ~15ms)

Móvil recibe en ondatachannel event
   ├─ Parsea JSON
   ├─ Muestra popup con opciones
   └─ Usuario selecciona

Usuario B presiona "Responder"
   ├─ Crea JSON: { type: 'question-answer', answer: 'A' }
   ├─ Envía por DataChannel (misma conexión)
   └─ Llega a PC en ~15ms

PC procesa respuesta
   ├─ Valida si es correcta
   ├─ Si sí → Desbloquea siguiente acertijo
   └─ Broadcast a todo el grupo por Socket.IO: "✓ Usuario B acertó"
```

---

## 7. Flujo Completo: join → offer → answer → ICE

### 7.1 Handshake de Conexión P2P (En Resumen)

Cuando dos usuarios están en la misma sala, WebRTC necesita establecer una conexión directa:

1. **Usuario A ve que Usuario B se ha unido** → Recibe evento "user-joined"
2. **Usuario A inicia el handshake** → Crea una oferta (SDP) con sus parámetros
3. **Oferta viaja por Socket.IO** → Servidor relaya a Usuario B
4. **Usuario B responde** → Crea una respuesta (SDP) con sus parámetros
5. **Respuesta viaja de vuelta** → Servidor relaya a Usuario A
6. **Candidatos ICE intercambiados** → Ambos prueban diferentes rutas de red (IP, puerto, etc.)
7. **Conexión establecida** → RTCPeerConnection + DataChannel listo para usar

**Duración típica:** ~1-3 segundos (tiempo de handshake + prueba de rutas ICE)

### 7.2 ¿Por qué A inicia y no B?

Para evitar que **ambos creen ofertas simultáneamente** (race condition), usamos una regla simple:

- Comparar IDs de usuarios alfabéticamente
- El "menor" siempre inicia
- Ejemplo: `user_A` < `user_B` → `user_A` inicia, `user_B` responde

Esto garantiza que en cada par de usuarios, solo hay una oferta legítima (no colisiones).

---

## 8. WebSocket vs WebRTC: Diferencias Técnicas

| Aspecto            | WebSocket (Socket.IO)                     | WebRTC DataChannel                |
| ------------------ | ----------------------------------------- | --------------------------------- |
| **Ruta**           | Cliente → Servidor → Cliente (triangular) | Cliente ↔ Cliente (directo P2P)   |
| **Latencia**       | ~50-100ms (+ saltos servidor)             | ~10-30ms (directo, menos saltos)  |
| **Ancho de banda** | Compartido con servidor                   | Directo entre peers               |
| **Escala**         | Servidor es cuello botella (N²)           | O(N), crece naturalmente          |
| **Protocolo**      | WebSocket (TCP)                           | DTLS+SRTP (UDP)                   |
| **Confiabilidad**  | Garantizado (TCP)                         | Best-effort (UDP) + retransmisión |
| **Configuración**  | Automática                                | Requiere ICE/STUN                 |
| **Firewall**       | Más compatible                            | Requiere NAT traversal            |
| **Casos de uso**   | Chat, eventos de aplicación               | Streaming P2P, control remoto     |

### 8.1 Uso en la Aplicación

**Socket.IO (WebSocket):**

- ✅ Chat global (broadcast a toda la sala)
- ✅ User presence (contar usuarios)
- ✅ Sincronización de eventos
- ✅ Fallback en redes restrictivas

**RTCDataChannel (WebRTC):**

- ✅ Preguntas interactivas (baja latencia)
- ✅ Respuestas de quiz (P2P directo)
- ✅ Control remoto desde móvil (no pasar por servidor)
- ✅ Escalabilidad (10+ usuarios en sala, solo E2E necesario)

---

## 9. RTCDataChannel: Control Remoto y Preguntas

### 9.1 Propósito

El DataChannel permite enviar datos arbitrarios (JSON, binario) entre peers de forma **directa y sin latencia de servidor**.

### 9.2 Ciclo de Vida del DataChannel

#### Iniciador (Usuario A - PC)

```javascript
const dc = pc.createDataChannel("quiz", {
  ordered: true, // Mantiene orden de mensajes
  maxRetransmitTime: 3000, // Reintentos por 3 segundos
});

dc.onopen = () => console.log("[WEBRTC] DataChannel abierto");
dc.onmessage = (event) => {
  const payload = JSON.parse(event.data);
  this.routeQuizMessage(payload, "webrtc");
};
dc.onclose = () => console.log("[WEBRTC] DataChannel cerrado");
```

#### Receptor (Usuario B - Móvil)

```javascript
pc.ondatachannel = (event) => {
  const dc = event.channel;
  this.dataChannels.set(fromUserId, dc);

  dc.onmessage = (event) => {
    const payload = JSON.parse(event.data);
    this.routeQuizMessage(payload, "webrtc");
  };
};
```

### 9.3 Flujo de Preguntas Interactivas

```javascript
askQuestion(questionPayload) {
    const session = {
        questionId: 'q_123',
        quiz: { title: '¿Cuál es...?', options: [...] },
        expectedUsers: new Set(),
        votesByUser: new Map(),
        timeoutMs: 15000
    };

    // Enviar pregunta a todos los peers P2P
    const channels = this.getOpenDataChannels();
    channels.forEach(({ channel }) => {
        channel.send(JSON.stringify({
            type: 'question-start',
            questionId: 'q_123',
            quiz: { ... }
        }));
    });

    // Esperar respuestas con timeout
    const results = await new Promise((resolve) => {
        setTimeout(resolve, 15000);
    });
}

// En el receptor, al responder:
sendQuizAnswer(payload) {
    const message = {
        type: 'question-answer',
        questionId: 'q_123',
        answer: 'opción B',
        fromUserId: this.userId
    };

    // Prioridad: DataChannel (P2P) > Socket.IO (fallback)
    const channels = this.getOpenDataChannels();
    if (channels.length > 0) {
        channels[0].channel.send(JSON.stringify(message));
    } else {
        this.socket.emit('question-answer', message);
    }
}
```

### 9.4 Estados de Pregunta

```javascript
activeQuestionSession = {
  questionId,
  quiz,
  expectedUsers: Set, // Usuarios que han hecho ACK
  votesByUser: Map, // userId → respuesta elegida
  timerId, // Timeout de pregunta
  promise, // Promise para await
  resolve, // Función para resolver
};

// Resolución en 2 casos:
// 1. Se cumplen condiciones: todos respondieron
// 2. Timeout: 15 segundos sin respuestas completas
```

---

## 10. Funcionalidades de IA Implementadas

La funcionalidad de IA implementada en esta práctica es un sistema de **moderación automática de mensajes de chat** en tiempo real.

### 10.1 Objetivo

Evitar que mensajes tóxicos lleguen al chat compartido de la sala, manteniendo la experiencia colaborativa del escape room.

### 10.2 Dónde está implementado

- **Backend:** `server.js`
- **Evento interceptado:** `send-chat-message`
- **Proveedor IA:** Hugging Face Inference API
- **Modelo por defecto:** `unitary/multilingual-toxic-xlm-roberta`

### 10.3 Configuración por variables de entorno

La moderación se configura con variables leídas desde `.env` (mediante `dotenv`):

- `HUGGINGFACE_API_TOKEN`: token de autenticación
- `HUGGINGFACE_MODEL`: modelo de clasificación
- `HUGGINGFACE_API_BASE`: endpoint base de inferencia

Esto permite cambiar token/modelo sin modificar código ni recompilar.

### 10.4 Flujo de moderación

1. El cliente envía un mensaje con `send-chat-message`.
2. El servidor llama a `moderateMessage(text)` antes de emitirlo.
3. `moderateMessage` delega en `moderateWithHuggingFace` si hay token configurado.
4. Se hace una petición HTTP POST al endpoint del modelo con `inputs: text`.
5. La respuesta se normaliza con `extractHFClassification(...)` para soportar distintos formatos de salida (`label/score`, `labels/scores`, etc.).
6. Si la etiqueta es tóxica y supera el umbral (actualmente `score >= 0.55`), el mensaje se bloquea.
7. Si se bloquea:
   - al emisor se le envía `moderation-blocked`
   - en el historial se guarda como `"[Mensaje ocultado por moderación]"`
   - al resto de usuarios se les entrega el placeholder en lugar del texto original.

### 10.5 Criterio de decisión

- Etiquetas consideradas seguras directamente: `not_toxic`, `neutral`
- Etiquetas consideradas potencialmente tóxicas: coincidencia con tokens como `toxic`, `insult`, `threat`, `abuse`, `offensive`, etc.
- Umbral de bloqueo configurado: `0.55`

Este enfoque reduce falsos positivos de frases neutras y mejora la detección de insultos cortos.

### 10.6 Comportamiento ante fallos

Para evitar caídas del chat por dependencias externas:

- Si Hugging Face devuelve error o timeout, el servidor **no rompe el flujo** y permite pasar el mensaje (`hf-error`).
- Si no hay token configurado, la moderación queda desactivada temporalmente (`no-hf-token`).

---

## 11. Problemas Encontrados y Soluciones Aplicadas

### 11.1 **PROBLEMA CRÍTICO: Socket.IO No Accesible en Producción**

#### Síntomas

- Chat sin sincronizar entre usuarios
- Contador de usuarios siempre "1"
- Funciona en desarollo local
- Logs muestran conexiones en servidor

#### Root Cause

Nginx no estaba configurado para proxear `/socket.io/` a Node.js puerto 3000.

#### Prueba Diagnóstica

```bash
# Funciona (local):
curl -i http://127.0.0.1:3000/socket.io/?EIO=4
# HTTP/1.1 200 OK ✓

# NO funciona (public HTTPS):
curl -i https://gdie2607.ltim.uib.es/socket.io/?EIO=4
# HTTP/2 404 ✗ (Nginx default error page)
```

#### Solución Implementada

**Modificar `/etc/nginx/sites-available/default`:**

```nginx
location /socket.io/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

**Reiniciar Nginx:**

```bash
sudo nginx -s reload
```

#### Verificación Post-Fix

```bash
curl -i https://gdie2607.ltim.uib.es/socket.io/?EIO=4
# HTTP/2 200 ✓
# Content: 0{"sid":"uviK8uBSoPYw07HDAAAB",...}
```

---

### 11.2 **PROBLEMA: CSS Path Error (styles.css vs style.css)**

#### Síntomas

- Página descargada pero sin estilos
- Análisis de inspector: 404 en `/assets/css/styles.css`

#### Root Cause

`index.html` se refería a `styles.css` pero el fichero real era `style.css`.

#### Solución

```html
<!-- Antes: -->
<link rel="stylesheet" href="assets/css/styles.css" />

<!-- Después: -->
<link rel="stylesheet" href="assets/css/style.css" />
```

---

### 11.3 **PROBLEMA: npm Dependencies No Instaladas en Deploy**

#### Síntomas

- Git push funciona, pero servidor falla silenciosamente
- Dependencies presentes en desarrollo, ausentes en prod

#### Root Cause

Hook de `post-receive` en `~/webPlayer.git/hooks/post-receive` solo hacía:

```bash
git checkout -f
pm2 restart telemetria
```

Sin ejecutar `npm install`.

#### Solución Propuesta

Modificar post-receive hook:

```bash
#!/bin/bash
cd /home/gdie2607/webPlayer
git checkout -f
npm install --omit=dev  # ← NUEVO
pm2 restart telemetria
```

---

### 11.4 **PROBLEMA: Modelo de Moderación con Falsos Positivos/Negativos**

#### Síntomas

- Frases neutras del juego (por ejemplo sobre pistas) podían marcarse incorrectamente.
- Algunos insultos cortos no se detectaban con modelos iniciales.

#### Root Cause

No todos los modelos de clasificación tienen el mismo comportamiento en español y mensajes cortos. Además, la salida de Hugging Face puede variar en formato según modelo/proveedor.

#### Solución Aplicada

- Cambio a un modelo multilingüe más adecuado (`unitary/multilingual-toxic-xlm-roberta`).
- Umbral de bloqueo ajustado (`score >= 0.55`).
- Parser robusto (`extractHFClassification`) para soportar múltiples formatos de respuesta.

---

## 13. Apéndices

### A. Estructura de Ficheros

```
project/
├── server.js                 # Servidor signaling (Express + Socket.IO)
├── package.json              # Dependencies (express, socket.io)
├── docker-compose.yml        # Orquestación Docker
├── Dockerfile                # Imagen Node.js
├── nginx.conf                # Config Nginx local (dev)
├── public/
│   ├── index.html            # Landing page
│   ├── practica1.html        # Reproductor vídeo básico
│   ├── practica3.html        # Control PC + vídeo + chat
│   ├── remote.html           # Control móvil
│   ├── js/
│   │   ├── signaling-init.js # WebRTC manager + Socket.IO setup
│   │   ├── player.js         # Video player + telemetría
│   │   ├── chat.js           # Chat UI + Socket.IO
│   │   ├── mse.js            # Media Source Extensions
│   │   ├── qr-modal.js       # Modal QR
│   │   ├── sala-selector.js  # Room selector UI
│   │   └── semantic.js       # Helpers narrativa
│   ├── css/
│   │   ├── style.css         # Estilos principales
│   │   └── specific.css      # Estilos específicos
│   ├── html/
│   │   ├── practica3.html
│   │   ├── sala-selector.html
│   │   └── partials/
│   │       ├── header.html
│   │       ├── footer.html
│   │       └── webrtc-panel.html
│   ├── media/
│   │   ├── chaptersEng.vtt
│   │   ├── subtitlesEng.vtt
│   │   └── metadataEng.vtt
│   └── assets/
│       ├── img/
│       ├── videos/
│       │   ├── dash/        # Chunks DASH (m4s)
│       │   ├── hls/         # Segmentos HLS (ts)
│       │   ├── mp4/         # Mux MP4
│       │   └── webm/        # Mux WebM
│       └── css/
└── data/
    └── chat-history.json    # Persistencia chat (JSON)
```
