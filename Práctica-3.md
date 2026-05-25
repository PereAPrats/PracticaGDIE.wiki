#Práctica 3
## Escape Room Virtual con Streaming Adaptativo y Comunicación Peer-to-Peer

**Universidad:** Universitat de les Illes Balears (UIB)  
**Asignatura:** Gestió i Distribució de la Informació Empresarial  
**Curso:** 2025-2026  
**Autores:** Pere A. Prats, Blanca Atienzar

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

Esta práctica **extiende significativamente** la Práctica 1 en los siguientes aspectos:

### Práctica 1 (Base)
- Reproducidor de vídeo básico (HTML5 `<video>`)
- Subtítulos y capítulos en VTT
- MIME types configurados manualmente

### Práctica 2/3 (Actual)
- **Media Source Extensions (MSE)** para streaming adaptativo
- **WebRTC peer-to-peer** para comunicación directa entre navegadores
- **WebSockets** para señalización (signaling) en tiempo real
- **DataChannels** para control remoto desde dispositivos móviles
- **Chat persistente** con historial almacenado en servidor
- **Sistema de quiz interactivo** basado en eventos WebRTC/Socket.IO
- **Arquitectura multiusuario** en ligas salas concurrentes

**Impacto arquitectónico:**
- Paso de reproductor monousuario → plataforma colaborativa multiusuario
- Introducción de servidor Node.js/Express con Socket.IO
- Migración de HTTP simple → protocolo WebRTC con ICE/STUN
- Persistencia de datos (chat history, telemetría)

---

## 3. Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    NAVEGADORES CLIENTES                      │
│  (PC/Laptop)              (Móvil)              (Tablet)      │
│  practica3.html        remote.html          remote.html      │
└─────────────────┬───────────────┬───────────────┬────────────┘
                  │               │               │
          ┌──────▼───────────────▼───────────────▼──────────┐
          │         WEBSOCKET + WEBRTC SIGNALING            │
          │   (Socket.IO → localhost:3000 via Nginx)        │
          └──────────────────┬──────────────────────────────┘
                             │
          ┌──────────────────▼──────────────────────────────┐
          │         SERVIDOR NODE.JS (server.js)            │
          │  - Express.js (HTTP + Socket.IO)                │
          │  - Gestión de salas (rooms)                     │
          │  - Relay de ofertas/respuestas/ICE              │
          │  - Chat persistente (JSON)                      │
          │  - Telemetría (QoE events)                      │
          └──────────────────┬──────────────────────────────┘
                             │
          ┌──────────────────▼──────────────────────────────┐
          │          ALMACENAMIENTO (Persistencia)          │
          │  - data/chat-history.json (historial chats)     │
          │  - Memoria en runtime (ofertas, usuarios)       │
          └──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│      CONEXIÓN WEBRTC P2P (Directa entre navegadores)         │
│  - ICE: STUN servers para NAT traversal                      │
│  - Data Channels: Envío de preguntas/respuestas              │
│  - Media Streams: (desactivados en v1, infraestructura lista) │
└──────────────────────────────────────────────────────────────┘
```

### Flujo de Datos en Arquitectura

1. **Capa de Presentación:** HTML (practica3.html, remote.html)
2. **Capa de Lógica Cliente:** JavaScript (signaling-init.js, chat.js, player.js)
3. **Transporte:** WebSockets (Socket.IO) + WebRTC P2P
4. **Capa de Aplicación:** Node.js server.js (Express + Socket.IO)
5. **Persistencia:** Sistema de ficheros (chat-history.json)

---

## 4. Servidor de Señalización (Signaling Server)

### 4.1 Propósito

El servidor de señalización es un **intermediario de intercambio de mensajes** que facilita el establecimiento de conexiones WebRTC peer-to-peer. No maneja medios (vídeo/audio) directamente, solo metadatos de control.

### 4.2 Implementación en `server.js`

#### Inicialización
```javascript
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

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
socket.on('join-room', (roomId, userId) => {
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
    socket.emit('users-in-room', Object.keys(rooms[roomId].users).filter(u => u !== userId));
    
    // Enviar historial de chat
    socket.emit('chat-history', rooms[roomId].messages);
});
```

**2. `send-offer`** - Relayar ofertas WebRTC
```javascript
socket.on('send-offer', (data) => {
    const { to, offer } = data;
    emitToUser(socket.roomId, to, 'receive-offer', { from: socket.userId, offer });
});
```

**3. `send-answer`** - Relayar respuestas WebRTC
```javascript
socket.on('send-answer', (data) => {
    const { to, answer } = data;
    emitToUser(socket.roomId, to, 'receive-answer', { from: socket.userId, answer });
});
```

**4. `send-ice-candidate`** - Relayar candidatos ICE
```javascript
socket.on('send-ice-candidate', (data) => {
    const { to, candidate } = data;
    emitToUser(socket.roomId, to, 'receive-ice-candidate', { from: socket.userId, candidate });
});
```

**5. `send-message`** - Chat persistente
```javascript
socket.on('send-message', async (data) => {
    const { text, userId } = data;
    const roomId = socket.roomId;
    
    const message = { userId, text, timestamp: new Date().toISOString() };
    rooms[roomId].messages.push(message);
    
    // Emitir a todos en la sala
    io.to(roomId).emit('receive-message', message);
    
    // Guardar en fichero
    await saveChatHistory();
});
```

### 4.3 Persistencia y Recuperación

#### Chat History
```javascript
const CHAT_HISTORY_FILE = path.join(__dirname, 'data', 'chat-history.json');

// Carga al iniciar
async function loadChatHistory() {
    const parsed = JSON.parse(await fs.readFile(CHAT_HISTORY_FILE, 'utf8'));
    for (const [roomId, messages] of Object.entries(parsed)) {
        rooms[roomId].messages = messages.slice(-MAX_CHAT_HISTORY); // Últimos 100
    }
}

// Guarda periódicamente
async function saveChatHistory() {
    const payload = {};
    for (const [roomId, room] of Object.entries(rooms)) {
        payload[roomId] = room.messages.slice(-MAX_CHAT_HISTORY);
    }
    await fs.writeFile(CHAT_HISTORY_FILE, JSON.stringify(payload, null, 2));
}
```

---

## 5. WebSockets: Socket.IO

### 5.1 ¿Qué es Socket.IO?

Socket.IO es una librería que proporciona **comunicación bidireccional en tiempo real** sobre WebSockets, con fallback automático a polling HTTP si WebSockets no está disponible.

### 5.2 Ventajas Utilizadas

| Característica | Ventaja |
|---|---|
| **Namespaces** | Organizar eventos lógicamente (aunque usamos defaults aquí) |
| **Rooms** | Broadcast a subconjuntos de clientes (salas del escape room) |
| **Acknowledges** | Confirmación de recepción de mensajes |
| **Fallback** | Funciona incluso con proxies que bloquean WebSockets |
| **Desconexión automática** | Limpia sockets huérfanos |

### 5.3 Ciclo de Vida Socket.IO en la App

```
Cliente                           Servidor
   │                                │
   ├─ socket.connect() ────────────>│
   │                        io.on('connection', socket => {})
   │                                │
   ├─ socket.emit('join-room') ───>│
   │                        socket.join(roomId)
   │<─── 'users-in-room' ──────────┤
   │<─── 'chat-history' ───────────┤
   │                                │
   ├─ Recibe 'user-joined' <───────┤ (broadcast a sala)
   │                                │
   ├─ socket.emit('send-offer') ──>│
   │                        relay a peer
   │<─── 'receive-offer' ──────────┤ (de peer vía servidor)
```

### 5.4 Configuración Nginx

Para que Socket.IO funcione a través de HTTPS (proxy), es necesario descomenta el bloque `/socket.io/`:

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

**Líneas clave:**
- `Upgrade: websocket` - Negociación WebSocket
- `Connection: Upgrade` - Header de actualización HTTP
- `X-Real-IP` - Preservar IP del cliente real

---

## 6. WebRTC: Comunicación Peer-to-Peer

### 6.1 ¿Qué es WebRTC?

WebRTC (**Real-Time Communication**) es un conjunto de APIs y protocolos que permite navegadores establecer conexiones **directas entre pares** sin servidor intermediario (excepto para signaling).

**Componentes clave:**
- **RTCPeerConnection:** Maneja la conexión P2P
- **RTCDataChannel:** Canal de datos bidireccional (texto/binario)
- **RTCIceCandidate:** Rutas de red disponibles (NAT traversal)
- **RTCSessionDescription:** Ofertas/respuestas de sesión (SDP)

### 6.2 Ciclo WebRTC Completo en la Aplicación

Ver sección 7 para el flujo detallado.

### 6.3 Implementación en `signaling-init.js`

#### Clase WebRTCManager

```javascript
class WebRTCManager {
    constructor(socket, userIdValue, roomIdValue) {
        this.socket = socket;
        this.userId = userIdValue;
        this.roomId = roomIdValue;
        this.peerConnections = new Map();  // userId → RTCPeerConnection
        this.dataChannels = new Map();     // userId → RTCDataChannel
        this.remoteUserIds = new Set();    // Usuarios en la sala
    }
}
```

#### Gestión de Conexiones Peer

```javascript
async createOffer(remoteUserId) {
    const pc = new RTCPeerConnection({ iceServers: [...] });
    this.peerConnections.set(remoteUserId, pc);
    
    // Crear DataChannel para preguntas interactivas
    const dc = pc.createDataChannel('quiz', { ordered: true });
    this.setupDataChannelEvents(dc);
    this.dataChannels.set(remoteUserId, dc);
    
    // Crear oferta
    const offer = await pc.createOffer();
    await pc.setLocalDescription(offer);
    
    // Enviar oferta al remoto vía Socket.IO
    this.socket.emit('send-offer', { to: remoteUserId, offer });
}

async handleOffer(fromUserId, offer) {
    const pc = new RTCPeerConnection({ iceServers: [...] });
    this.peerConnections.set(fromUserId, pc);
    
    await pc.setRemoteDescription(new RTCSessionDescription(offer));
    
    // Escuchar DataChannel del remoto
    pc.ondatachannel = (event) => {
        this.setupDataChannelEvents(event.channel);
        this.dataChannels.set(fromUserId, event.channel);
    };
    
    // Crear respuesta
    const answer = await pc.createAnswer();
    await pc.setLocalDescription(answer);
    
    this.socket.emit('send-answer', { to: fromUserId, answer });
}
```

### 6.4 Candidatos ICE (NAT Traversal)

```javascript
pc.onicecandidate = (event) => {
    if (event.candidate) {
        this.socket.emit('send-ice-candidate', {
            to: remoteUserId,
            candidate: event.candidate
        });
    }
};

this.socket.on('receive-ice-candidate', async (data) => {
    const pc = this.peerConnections.get(data.from);
    if (pc) {
        await pc.addIceCandidate(new RTCIceCandidate(data.candidate));
    }
});
```

---

## 7. Flujo Completo: join → offer → answer → ICE

### 7.1 Diagrama de Secuencia Temporal

```
Usuario A (PC)                     Servidor                    Usuario B (Móvil)
     │                               │                              │
     ├─ scroll URL con room=123 ────>│                              │
     │                               │                              │
     ├─ socket.on('connect') ───────>│                              │
     │                    emit 'join-room'                          │
     │                               │ echo join-room              │
     │<─ 'users-in-room':[] ────────┼─ (Usuario B no estaba)     │
     │<─ 'chat-history' ────────────┤                              │
     │                               │                              │
     │                               │<─ (Usuario B abre navegador)│
     │                               │                              │
     │                               │<─ socket.on('connect') ────┤
     │                               │      emit 'join-room'      │
     │                               │                              │
     │<──── 'user-joined', userId=B ─────────────────────────────┤
     │                               │                              │
     │ (shouldInitiate(B) → true)    │   'users-in-room':['A']    │
     │                               │───────────────────────────>│
     │ createOffer()                 │                              │
     │ RTCPeerConnection.createOffer()                             │
     │               └─ SDP offer                                  │
     │                               │                              │
     ├─ 'send-offer' ───────────────>│                              │
     │    {from:'A', offer:SDP}      ├─ 'receive-offer' ─────────>│
     │                               │    {from:'A', offer:SDP}   │
     │                               │                              │
     │                               │   handleOffer()             │
     │                               │   RTCPeerConnection.setRemoteDescription(SDP)
     │                               │   dataChannel.ondatachannel...
     │                               │   RTCPeerConnection.createAnswer()
     │                               │
     ├─ start ICE gathering ────────┼─ 'send-answer' ───────────>│
     │ (onicecandidate fires)        │    {from:'B', answer:SDP}  │
     │                               │                              │
     │                               │   handleAnswer()            │
     │                               │   RTCPeerConnection.setRemoteDescription(SDP)
     │                               │                              │
     ├─────────────────────────────>│ 'send-ice-candidate' ──────>│
     │ {to:'B', candidate: {...}}    │                              │
     │                               ├─ 'receive-ice-candidate' ──>│
     │                               │                              │
     │<───── 'receive-ice-candidate' ├──────────────────────────────┤
     │ {from:'B', candidate: {...}}  │                              │
     │                               │                              │
     │ pc.addIceCandidate()          │ pc.addIceCandidate()        │
     │                               │                              │
     │<=======  ICE conectivity checks / path sampling  ============>│
     │                               │                              │
     │<=== connectionstatechange: 'connected' ========================>│
     │                               │                              │
     └──────── CONEXIÓN P2P ESTABLECIDA ──────────┋─────────────────┘
          (DataChannel abierto, listo para datos)
```

### 7.2 Estados y Transiciones

**Connection State:**
```
'new' → 'connecting' → 'connected' → ('disconnected' | 'failed' | 'closed')
```

**ICE Connection State:**
```
'new' → 'checking' → 'connected'/'completed' → ('disconnected' | 'failed')
```

**Data Channel State:**
```
'connecting' → 'open' → ('closing' | 'closed')
```

### 7.3 Regla "shouldInitiate()"

Para evitar crear 2 ofertas simultáneas:

```javascript
shouldInitiate(remoteUserId) {
    // Solo el usuario lexicográficamente "menor" inicia el offer
    return this.userId < remoteUserId;
}
```

- Usuario "A" < Usuario "B" → **A inicia oferta**
- Usuario "B" > Usuario "A" → **B espera y responde**

---

## 8. WebSocket vs WebRTC: Diferencias Técnicas

| Aspecto | WebSocket (Socket.IO) | WebRTC DataChannel |
|---|---|---|
| **Ruta** | Cliente → Servidor → Cliente (triangular) | Cliente ↔ Cliente (directo P2P) |
| **Latencia** | ~50-100ms (+ saltos servidor) | ~10-30ms (directo, menos saltos) |
| **Ancho de banda** | Compartido con servidor | Directo entre peers |
| **Escala** | Servidor es cuello botella (N²) | O(N), crece naturalmente |
| **Protocolo** | WebSocket (TCP) | DTLS+SRTP (UDP) |
| **Confiabilidad** | Garantizado (TCP) | Best-effort (UDP) + retransmisión |
| **Configuración** | Automática | Requiere ICE/STUN |
| **Firewall** | Más compatible | Requiere NAT traversal |
| **Casos de uso** | Chat, eventos de aplicación | Streaming P2P, control remoto |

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
const dc = pc.createDataChannel('quiz', {
    ordered: true,        // Mantiene orden de mensajes
    maxRetransmitTime: 3000  // Reintentos por 3 segundos
});

dc.onopen = () => console.log('[WEBRTC] DataChannel abierto');
dc.onmessage = (event) => {
    const payload = JSON.parse(event.data);
    this.routeQuizMessage(payload, 'webrtc');
};
dc.onclose = () => console.log('[WEBRTC] DataChannel cerrado');
```

#### Receptor (Usuario B - Móvil)

```javascript
pc.ondatachannel = (event) => {
    const dc = event.channel;
    this.dataChannels.set(fromUserId, dc);
    
    dc.onmessage = (event) => {
        const payload = JSON.parse(event.data);
        this.routeQuizMessage(payload, 'webrtc');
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
    expectedUsers: Set,  // Usuarios que han hecho ACK
    votesByUser: Map,    // userId → respuesta elegida
    timerId,             // Timeout de pregunta
    promise,             // Promise para await
    resolve              // Función para resolver
};

// Resolución en 2 casos:
// 1. Se cumplen condiciones: todos respondieron
// 2. Timeout: 15 segundos sin respuestas completas
```

---

## 10. Funcionalidades de IA Implementadas

### 10.1 Sistema de Preguntas Interactivas

**Tecnología:** Lógica de quiz distribuida con WebRTC DataChannels

**Objetivo:** Ofrecer experiencia interactiva donde el controlador (PC) puede:
1. Reproducir el vídeo de escape room
2. En momentos clave, pausar y lanzar una pregunta
3. Recopilar respuestas de todos los dispositivos (móviles)
4. Validar respuestas y permitir/bloquear progreso

**Implementación:**

```javascript
// En PC (practica3.html)
window.webrtcManager.askQuestion({
    quiz: {
        title: "¿Cuál es el código?",
        options: ["1234", "5678", "9012"]
    },
    timeoutMs: 15000
}).then(results => {
    // Verificar si usuario A y B respondieron correctamente
    if (results.votesByUser.get('user_A') === correctAnswer) {
        // Desbloquear siguiente segmento
        video.play();
    }
});
```

### 10.2 Análisis de Calidad de Servicio (QoE Telemetría)

**Tecnología:** Recopilación de métricas en tiempo real (en `player.js`)

**Métricas recopiladas:**
```json
{
    "event": "rebuffer",
    "session_id": "uuid-xxx",
    "ts": "2026-05-25T15:40:00Z",
    "page": "/remote.html",
    "video_time": 45.3,
    "quality": "720p",
    "subtitles": "es",
    "rebuffer_duration_ms": 2500,
    "rebuffer_count": 1
}
```

**Eventos:**
- `startup`: Tiempo hasta reproducción (startup latency)
- `rebuffer`: Paradas por buffer insuficiente
- `play`: Usuario presiona play
- `pause`: Usuario presiona pausa
- `quality_change`: Cambio de bitrate
- `seek`: Salto a posición distinta
- `fullscreen`: Entrada/salida fullscreen

**Objetivo de IA:**
- Detectar patrones de congestión de red
- Predecir rebuffering futuro
- Adaptar bitrate dinámicamente
- Generar reportes de experiencia del usuario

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
<link rel="stylesheet" href="assets/css/styles.css">

<!-- Después: -->
<link rel="stylesheet" href="assets/css/style.css">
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

### 11.4 **PROBLEMA: Socket.IO Connection Pool Leaks**

#### Síntomas
- Después de 50+ conexiones, socket.emit() ralentiza
- Memoria del servidor aumenta indefinidamente

#### Root Cause
Usuarios que se desconectan no se limpiaban de `rooms[roomId].users`.

#### Solución Implementada
```javascript
socket.on('disconnect', () => {
    const roomId = socket.roomId;
    const userId = socket.userId;
    
    if (rooms[roomId] && rooms[roomId].users[userId]) {
        const sockets = rooms[roomId].users[userId];
        sockets = sockets.filter(id => id !== socket.id);
        
        if (sockets.length === 0) {
            delete rooms[roomId].users[userId];
        }
        
        io.to(roomId).emit('users-in-room', 
            Object.keys(rooms[roomId].users)
        );
    }
});
```

---

### 11.5 **PROBLEMA: Multiple Peers per User**

#### Síntomas
Usuario A abre en 2 pestañas → Se crea 2 sockets, ambos con mismo `userId`

#### Solución Implementada
Almacenar array de socketIds por userId:
```javascript
rooms[roomId].users[userId] = [socket1.id, socket2.id, ...]
```

Cuando relayar, emitir a TODOS los sockets del usuario:
```javascript
function emitToUser(roomId, userId, eventName, payload) {
    const socketIds = rooms[roomId].users[userId];
    io.to(socketIds).emit(eventName, payload);
}
```

---

### 11.6 **PROBLEMA: ICE Candidates Llegando Antes que Offer/Answer**

#### Síntomas
- `receive-ice-candidate` antes de `receive-offer`
- Error: "RTCPeerConnection not yet created"

#### Solución Implementada
Cola temporal de ICE candidates pendientes:
```javascript
this.pendingIceCandidates = new Map(); // userId → [candidates]

// Al recibir ICE antes de offer/answer
if (!this.peerConnections.has(fromUserId)) {
    if (!this.pendingIceCandidates.has(fromUserId)) {
        this.pendingIceCandidates.set(fromUserId, []);
    }
    this.pendingIceCandidates.get(fromUserId).push(candidate);
} else {
    pc.addIceCandidate(candidate);
}

// Al recibir offer/answer, procesar cola
async function handleOffer(fromUserId, offer) {
    // ... crear connection ...
    
    // Procesar ICE pendientes:
    const pending = this.pendingIceCandidates.get(fromUserId) || [];
    for (const candidate of pending) {
        pc.addIceCandidate(candidate);
    }
}
```

---

### 11.7 **PROBLEMA: Chat History Corruption**

#### Síntomas
- JSON inválido en `data/chat-history.json` tras crash de servidor
- App no arranca: "JSON.parse error"

#### Solución Implementada
```javascript
async function loadChatHistory() {
    try {
        const raw = await fs.readFile(CHAT_HISTORY_FILE, 'utf8');
        const parsed = JSON.parse(raw);
        
        // Validar estructura
        if (!parsed || typeof parsed !== 'object') {
            console.warn('[CHAT] Historia corrupta, descartando');
            return; // Usa rooms vacío por defecto
        }
        
        // ... cargar en rooms ...
    } catch (error) {
        if (error.code !== 'ENOENT') {
            console.warn('[CHAT] Error cargando historia:', error);
        }
        // Continuar sin historia
    }
}
```

---

## 12. Extensiones Realizadas

### 12.1 **Extensión: Interfaz de Control Remoto (remote.html)**

#### Tecnología Utilizada
- **Frontend:** HTML5, CSS3 Flexbox, Vanilla JavaScript
- **Protocolo:** WebRTC DataChannels
- **Sincronización:** Socket.IO para events globales

#### Objetivo
Permitir que un dispositivo móvil (controlador) pueda:
1. Ver el estado del PC (vídeo actual, capítulo)
2. Enviar preguntas interactivas
3. Recibir respuestas de usuarios en tiempo real
4. Controlar flujo narrativo del escape room

#### Arquitectura
```
remote.html (Móvil)
    ↓
    ├─ Socket.IO: Recibir 'users-in-room', 'chat'
    ├─ WebRTC DataChannel: Enviar preguntas/recibir respuestas
    └─ UI: Forms para quiz, botones de control
         ↓
  signaling-init.js (WebRTCManager)
         ↓
  practica3.html (PC)
```

#### Ejemplo de Flujo
```javascript
// En móvil (remote.html):
document.getElementById('askQuestionBtn').onclick = async () => {
    const quiz = {
        title: "¿Cuál es el código?",
        options: ["1234", "5678"]
    };
    
    const results = await window.webrtcManager.askQuestion({ quiz });
    console.log('Respuestas:', results.votesByUser);
};

// En PC (practica3.html):
window.addEventListener('question-start', (e) => {
    const { quiz } = e.detail;
    // Mostrar overlay con preguntas
    displayQuizOverlay(quiz);
});
```

---

### 12.2 **Extensión: Persistencia de Chat**

#### Tecnología Utilizada
- **Almacenamiento:** JSON en `data/chat-history.json`
- **Persistencia:** Guardar async después de cada nuevo mensaje
- **Recuperación:** Load al iniciar servidor

#### Objetivo
Mantener historial de conversaciones para que nuevos usuarios vean contexto.

#### Implementación
```javascript
// Guardar
async function saveChatHistory() {
    const payload = {};
    for (const [roomId, room] of Object.entries(rooms)) {
        payload[roomId] = room.messages.slice(-MAX_CHAT_HISTORY); // Últimos 100
    }
    await fs.writeFile(CHAT_HISTORY_FILE, JSON.stringify(payload, null, 2));
}

// Cargar y enviar al nuevo usuario
socket.on('join-room', async (roomId, userId) => {
    // ...
    socket.emit('chat-history', rooms[roomId].messages);
});
```

---

### 12.3 **Extensión: QoE Telemetría**

#### Tecnología Utilizada
- **Recopilación:** Performance Observer API + Custom events
- **Transmisión:** POST/WebSocket a servidor telemetría
- **Análisis:** JSON logs con timestamps y contexto

#### Objetivo
Monitorizar calidad de experiencia:
- Startup latency
- Rebuffering events
- Bitrate changes
- User interactions (play, pause, seek)

#### Eventos Capturados
```javascript
const emitTelemetry = (eventName, payload) => {
    const body = {
        event: eventName,
        session_id: sessionId,
        ts: new Date().toISOString(),
        page: window.location.pathname,
        video_time: video.currentTime,
        quality: currentQuality,
        subtitles: currentSubtitleLang,
        ...payload
    };
    
    // navigator.sendBeacon() para no bloquear
    navigator.sendBeacon('/telemetry', JSON.stringify(body));
};

// Eventos:
emitTelemetry('startup', { startup_time_ms: fullTime });
emitTelemetry('rebuffer', { rebuffer_duration_ms: duration });
emitTelemetry('quality_change', { from: '480p', to: '720p' });
```

---

## 13. Conclusiones y Lecciones Aprendidas

### 13.1 Arquitectura Decidida

La combinación **WebSockets (Socket.IO) + WebRTC DataChannels** fue optimal porque:

1. **Socket.IO:** Señalización confiable, broadcast fácil, fallback automático
2. **WebRTC:** Escalabilidad P2P, baja latencia, directitud
3. **Separación de responsabilidades:** Servidor = roting, peers = datos

### 13.2 Desafíos Principales

| Desafío | Impacto | Resolución |
|---|---|---|
| Nginx proxy config | 🔴 CRÍTICO | Descomenta bloque `/socket.io/` |
| npm install en deploy | 🔴 CRÍTICO | Modificar post-receive hook |
| Token ICE timing | 🟡 ALTO | Implementa cola temporal |
| Socket cleanup | 🟡 ALTO | Listener en disconnect |
| Chat corruption | 🟡 ALTO | Try-catch + fallback |

### 13.3 Recomendaciones para Mejoras Futuras

1. **STUN/TURN Servers Explícitos**
   ```javascript
   iceServers: [
       { urls: 'stun:stun.l.google.com:19302' },
       { urls: 'stun:stun2.l.google.com:19302' },
       // TURN para redes restrictivas:
       { urls: 'turn:turn.example.com', username: '...', credential: '...' }
   ]
   ```

2. **Estadísticas RTCPeerConnection**
   ```javascript
   // Monitorizar connection stats
   setInterval(async () => {
       const stats = await pc.getStats();
       stats.forEach(report => {
           if (report.type === 'inbound-rtp') {
               console.log('Bytes recibidos:', report.bytesReceived);
           }
       });
   }, 1000);
   ```

3. **Implementar Server-Side Recording**
   - Usar ffmpeg para capturar streams WebRTC
   - Almacenar sesiones para análisis post-mortem

4. **Dashboard de Monitorización**
   - Visualizar usuarios en salas en tiempo real
   - Gráficos de latency/bitrate
   - Alertas de desconexiones

5. **Autoscaling**
   - Cuando sala supere 20 usuarios, crear réplica de servidor
   - Load balancer distribuyendo conexiones

---

## 14. Apéndices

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

### B. Configuración Docker

```yaml
version: '3.8'
services:
  telemetria_server:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - ./data:/home/gdie2607/webPlayer/data
    environment:
      NODE_ENV: production
      PORT: 3000
```

### C. Comando de Prueba WebRTC

```bash
# Verificar si signaling accesible
curl -i https://gdie2607.ltim.uib.es/socket.io/?EIO=4&transport=polling

# Esperado:
# HTTP/2 200
# Content-Type: text/plain; charset=UTF-8
# 0{"sid":"...","upgrades":["websocket"],"pingInterval":25000,...}
```

---

**Documento completado:** Mayo 2026  
**Versión:** 1.0  
**Estado:** PRODUCCIÓN
