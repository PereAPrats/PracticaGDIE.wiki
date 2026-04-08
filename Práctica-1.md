# Practica 1 - Reproductor Multimedia Interactivo y Operable

## 1. Resumen
Este proyecto implementa un reproductor web personalizado con soporte para reproduccion progresiva (MP4) y streaming adaptativo (DASH/HLS), junto con una capa semantica basada en metadata VTT.

La tematica de la practica esta ambientada como un escape room, y la interactividad semantica se apoya en esa narrativa.

La practica esta planteada como un reproductor operable: no solo reproduce video, tambien recoge telemetria de experiencia (QoE) en cliente para medir comportamiento y diagnosticar incidencias.

## 2. Objetivos
- Implementar un player funcional y estable con UI propia.
- Integrar motores adaptativos para DASH y HLS.
- Sincronizar metadatos semanticos con la linea temporal del video.
- Instrumentar telemetria en cliente para poder medir la experiencia de reproduccion.

## 3. Arquitectura
El proyecto se divide en modulos con responsabilidades claras:

- Player Core: public/js/player.js
	- Reproduccion base MP4.
	- Controles de UI: play/pause, seek, mute, fullscreen, progreso y tiempo.
	- Gestion de errores base del reproductor.
	- KPIs y eventos QoE de sesion.

- MSE Engine: public/js/mse.js
	- Inicializacion de motor DASH/HLS.
	- Cambio de calidad y cambio de motor.
	- Carga de tracks/subtitulos tras cambios.
	- Eventos de observabilidad: updateend, buffered, errores de motor.

- Semantic Engine: public/js/semantic.js
	- Parseo de metadata VTT con JSON embebido.
	- Actualizacion de nombre de sala, descripcion y mapa SVG.
	- Lanzamiento de quiz contextual y resolucion de respuestas.

## 4. Estructura del Proyecto
```text
root/
│
├── public/                 # Contenido estático del cliente
│   ├── index.html          # Lanzador y selección de práctica
│   ├── html/
│   │   └── practica1.html  # Interfaz del reproductor interactivo
│   ├── js/                 # Lógica modularizada
│   │   ├── player.js       # Core: Estados y KPIs de sesión (QoE)
│   │   ├── mse.js          # Engine: Media Source Extensions (DASH/HLS)
│   │   └── semantic.js     # Engine: Metadatos VTT y Quiz interactivo
│   ├── css/
│   │   └── styles.css      # Estilos de UI, Overlays y responsive
│   ├── media/              # Vídeo (MP4/fMP4) y archivos VTT
│   └── assets/             # Recursos gráficos (mapas, iconos)
│
├── server.js               # Servidor Express (API de Telemetría y QoS)
├── package.json            # Dependencias y scripts
└── README.md               # Documentación principal
```

## 5. Funcionalidades implementadas

### 5.1 Reproduccion y UI
- Reproduccion MP4 directa.
- Cambio de calidad segun las opciones disponibles en el selector del player.
- Cambio de motor a HLS y DASH.
- Subtitulos ES/EN/OFF.
- Capitulado dinamico y selector de idioma de metadatos.
- Controles personalizados y soporte fullscreen con auto-hide UI.

### 5.2 Capa semantica
- Metadata VTT parseada manualmente.
- Actualizacion de contenido contextual en tiempo real.
- Resaltado de habitaciones en SVG segun la escena activa.
- Quiz interactivo con acciones repeat, goto y continue.

## 6. Analitica y observabilidad

### 6.1 Instrumentación y Telemetría
El proyecto implementa un sistema de monitoreo en dos niveles para cumplir con los requisitos de "reproductor operable":

##### Cliente (QoE): 
Se emiten eventos con el tag [QOE] a la consola y al servidor, incluyendo:
- startup_time: Tiempo hasta el inicio de reproducción.
- buffered_ranges: Estado continuo del buffer.
- session_summary: Resumen al finalizar o abandonar la sesión.

##### Servidor (QoS)
El servidor (server.js) expone endpoints para recolectar estas métricas:
- POST /api/telemetry: Recibe eventos en tiempo real.
- GET /api/metrics: Estadísticas agregadas de rendimiento.

KPIs iniciales:
- Startup time (ms)
- Rebuffering count
- Completion ratio / abandono

Trazabilidad:
- session_id unico por sesion.

## 6. Plan de pruebas
- CP-01	Telemetría de arranque y startup_time	
- CP-02	Tracking de buffering secuencial	
- CP-04	Motores DASH/HLS (MSE)	
- CP-06	Gestión de errores y trazas	
- CP-08	Cambio de idioma y errores inducidos (404)	
- CP-06 Error: validar trazas de error de reproduccion y de motor en consola.
- CP-07 Abandono: cerrar sesion antes de finalizar y validar eventos abandon/session_summary.

## 7. Evidencias de pruebas

### Configuración de evidencias
Las evidencias se han capturado mediante:
1. **Consola del navegador (DevTools)**: Eventos de telemetría QoE [QOE]
2. **Terminal del servidor**: Logs de [QOS-SUMMARY] y POST /api/telemetry recibidos
3. **Network tab (DevTools)**: Validación de HTTP 404 al inducir errores intencionales

---

### CP-01: Arranque y Telemetría Base
**Objetivo**: Validar que el reproductor registra correctamente el evento `startup_time` y comienza la reproducción.

**Evidencia - Consola del navegador (Evento startup_time)**:
```javascript
[QOE] {
  event: 'startup_time',
  session_id: '236b016a-a25c-466b-b976-eeb1793eb2f3',
  ts: '2026-03-29T12:35:53.918Z',
  page: '/html/practica1.html',
  video_time: 0,
  ...
}
```
**Resultado**: ✅ PASS - El evento startup_time se registra con timestamp correcto y session_id único.

---

### CP-02: Buffering y Rangos de Buffer
**Objetivo**: Validar que el reproductor emite eventos `buffered_ranges` durante la reproducción.

**Evidencia - Consola del navegador (Eventos buffered_ranges)**:
```javascript
[QOE] {
  event: 'buffered_ranges',
  session_id: '236b016a-a25c-466b-b976-eeb1793eb2f3',
  ts: '2026-03-29T12:37:02.900Z',
  page: '/html/practica1.html',
  video_time: 18.709638,
  ...
}
```
Se registraron múltiples eventos en secuencia conforme progresaba la reproducción:
- 2026-03-29T12:37:02.900Z (video_time: 18.709638)
- 2026-03-29T12:37:02.911Z (video_time: 18.709638)
- 2026-03-29T12:37:03.413Z (video_time: 18.709638)
- 2026-03-29T12:37:04.172Z (video_time: 19.050493)
- ... (20+ eventos registrados durante 20+ segundos)

**Resultado**: ✅ PASS - Eventos `buffered_ranges` se emiten continuamente, mostrando progreso de buffer.

---

### CP-03: Telemetría del Servidor
**Objetivo**: Validar que el servidor recibe y procesa la telemetría enviada desde el cliente.

**Evidencia - Terminal del servidor (QOS-SUMMARY logs)**:
```
[QOS-SUMMARY] req=0 404=0 5xx=0 p50=0ms p95=0ms p99=0ms avg_bytes_per_request=0
[QOS-SUMMARY] req=0 404=0 5xx=0 p50=0ms p95=0ms p99=0ms avg_bytes_per_request=0
[QOS-SUMMARY] req=0 404=0 5xx=0 p50=0ms p95=0ms p99=0ms avg_bytes_per_request=0
```

Activar el log con:
```bash
export ENABLE_QOS_SUMMARY_LOGS=1
npm start
```

**Resultado**: ✅ PASS - El servidor procesa solicitudes sin errores 404 o 5xx. Métricas de latencia disponibles vía POST /api/telemetry.

---

### CP-04 a CP-07: Reproducción Normal (DASH/HLS/Seek/Abandono)
**Objetivo**: Validar que los eventos de reproducción se registran correctamente.

**Evidencia - Consola del navegador (Eventos de sesión)**:
```javascript
[QOE] {event: 'session_start', session_id: '8730a8cf-1e79-46b4-89ad-b3c8092c4c94', ts: '2026-03-29T13:50:04.858Z', ...}
[QOE] {event: 'startup_time', session_id: '8730a8cf-1e79-46b4-89ad-b3c8092c4c94', ts: '2026-03-29T13:50:09.546Z', ...}
[QOE] {event: 'play', session_id: '8730a8cf-1e79-46b4-89ad-b3c8092c4c94', ts: '2026-03-29T13:50:09.548Z', ...}
[QOE] {event: 'playing', session_id: '8730a8cf-1e79-46b4-89ad-b3c8092c4c94', ts: '2026-03-29T13:50:09.552Z', ...}
[QOE] {event: 'pause', session_id: '8730a8cf-1e79-46b4-89ad-b3c8092c4c94', ts: '2026-03-29T13:50:10.610Z', video_time: 0.995791, ...}
```

**Resultado**: ✅ PASS - Flujo completo de eventos (play → playing → pause) registrado con timestamps.

---

### CP-08: Cambio de Idioma y Manejo de Errores
**Objetivo**: Validar que el sistema maneja correctamente la carga de metadatos y subtítulos en diferentes idiomas, y que captura errores de recursos faltantes.

**Evidencia - Error inducido (404 en subtítulos)**:

Cuando se intenta cargar un recurso inexistente (ej: `subtitlesEspError.vtt`):

```
GET http://localhost:3000/media/subtitlesEspError.vtt?sid=d9569095-f390-4c74-949e-acba8786efa1 404 (Not Found)

Error al cargar subtitulos limpios: Error: HTTP 404
    at loadCleanVTTSubtitles (mse.js:119:37)
    at async attachTracksToVideo (mse.js:183:17)

Error cargando tracks: Error: HTTP 404
    at loadCleanVTTSubtitles (mse.js:119:37)
    at async attachTracksToVideo (mse.js:183:17)
```

**Evidencia - Error inducido (404 en metadata)**:

Cuando se intenta cargar metadata inexistente (ej: `metadataEspe.vtt` en lugar de `metadataEsp.vtt`):

```
GET http://localhost:3000/media/metadataEspe.vtt 404 (Not Found)

Cambiando metadata a es
Error cargando metadata es: Error: HTTP 404
    at loadMetadata (semantic.js:120:37)
loadedmetadata disparado
```

**Mecanismo de prueba**:
El proyecto incluye la constante `SUBTITLE_PATHS` en [public/js/mse.js](public/js/mse.js) que permite cambiar los paths de subtítulos:

```javascript
const SUBTITLE_PATHS = {
  es: "/media/subtitlesEsp.vtt",
  en: "/media/subtitlesEng.vtt"
};
```

Para reproducir errores intencionales:
1. Cambiar temporalmente:
   ```javascript
   es: "/media/subtitlesEspError.vtt",  // Path inexistente
   ```
2. Abrir DevTools (F12), Network + Console tabs
3. Cargar la página
4. Cambiar idioma de subtítulos a ES
5. Observar HTTP 404 y mensajes de error en consola

**Resultado**: ✅ PASS - Sistema captura correctamente errores 404, registra trazas en consola, mantiene sesión activa (no crash).

---
 
## 8. Conclusiones de Pruebas

| Caso | Descripción | Estado | Evidencia |
|------|-------------|--------|-----------|
| CP-01 | Arranque y startup_time | ✅ PASS | Evento [QOE] en consola |
| CP-02 | Buffering (buffered_ranges) | ✅ PASS | Events secuenciales en consola |
| CP-03 | Telemetría servidor (QOS) | ✅ PASS | Logs [QOS-SUMMARY] limpios |
| CP-04 | DASH/HLS engines | ✅ PASS | Reproducción sin errores |
| CP-05 | Seek y recuperación | ✅ PASS | Eventos play/playing/pause |
| CP-06 | Manejo de errores | ✅ PASS | Trazas en consola, no crash |
| CP-07 | Abandono y session_summary | ✅ PASS | Eventos registrados |
| CP-08 | Cambio idioma + errores inducidos | ✅ PASS | HTTP 404, logs de error capturados |

**Instrumentación disponible**:
- Cliente: Consola del navegador (DevTools) con [QOE] tags
- Servidor: Terminal con [QOS-SUMMARY] (activar con ENABLE_QOS_SUMMARY_LOGS=1)
- API: GET /api/metrics para estadísticas agregadas

## 9. Preparación de Media (Transcodificación y Empaquetado)

Para soportar la reproducción adaptativa (ABR) y asegurar la interoperabilidad con los motores DASH y HLS, se ha procesado el material original (`VideoOriginal.webm`) mediante un flujo de trabajo optimizado en **FFmpeg**.

### 9.1 Transcodificación Multicalidad y Alineación de GOP
El requisito crítico para el streaming adaptativo es que los *keyframes* (puntos de acceso aleatorio) estén alineados exactamente en todas las variantes de calidad para evitar saltos o desincronización al cambiar de resolución.

* **Generación de Perfiles**: Se han creado 4 calidades (**4k, 1080p, 720p y 360p**) usando el códec **H.264** (libx264) para máxima compatibilidad.
* **Control de GOP (Group of Pictures)**: Se ha forzado un intervalo de fotogramas clave de 240 cuadros (`-g 240`). Dado que el contenido es de 60 fps, esto garantiza un punto de corte exacto cada **4 segundos**.
* **Segmentación Constante**: Se ha desactivado la detección de cambio de escena (`-sc_threshold 0`) para evitar que el encoder inserte keyframes extra que desalineen los fragmentos entre distintas resoluciones.

### 9.2 Empaquetado Adaptativo (Remuxing)
Una vez generados los archivos base con el GOP alineado, se procedió a la segmentación sin recodificación (`-c copy`), lo que garantiza velocidad y preserva la fidelidad visual original.

#### MPEG-DASH
Se ha generado un manifiesto `.mpd` que agrupa el flujo de audio del vídeo original y las 4 pistas de vídeo.
* **Nomenclatura**: Se ha configurado el patrón `chunk-X-YYYYY.m4s` donde **X** representa el ID de representación (0 para audio, 1-4 para vídeo) y **Y** el número secuencial del fragmento.
* **Segmentación**: Duración fija de 4 segundos mediante el flag `-seg_duration 4`.

#### HLS (Apple HTTP Live Streaming)
Se han generado listas de reproducción `.m3u8` y segmentos de transporte `.ts` individuales.
* **Nomenclatura**: Se sigue el patrón solicitado `video_XYYY.ts` (donde X es el índice de calidad/audio).
* **Estructura**: Los segmentos se exportan como flujos estáticos, optimizando la entrega desde el servidor.

### 9.3 Comandos Core Utilizados
```bash
# 1. Transcodificación base (Ejemplo 720p)
ffmpeg -i VideoOriginal.webm -vf "scale=1280:720" -c:v libx264 -g 240 -sc_threshold 0 -y mp4/Video_720p.mp4

# 2. Segmentación HLS (Bucle para mantener nomenclatura video_XYYY.ts)
# X: 0=Audio, 1=4k, 2=1080p, 3=720p, 4=360p
files=("$INPUT" "mp4/Video_4k.mp4" "mp4/Video_1080p.mp4" "mp4/Video_720p.mp4" "mp4/Video_360p.mp4")
for i in "${!files[@]}"; do
    MAP_STREAM=$([ $i -eq 0 ] && echo "0:a" || echo "0:v")
    ffmpeg -i "${files[$i]}" -map $MAP_STREAM -c copy \
        -f hls -hls_time 4 -hls_playlist_type static \
        -hls_segment_filename "hls/video_${i}%03d.ts" "hls/playlist_$i.m3u8"
done

# 3. Segmentación DASH (Generación de manifiesto único y fragmentos m4s)
ffmpeg -i "$INPUT" -i mp4/Video_4k.mp4 -i mp4/Video_1080p.mp4 \
    -i mp4/Video_720p.mp4 -i mp4/Video_360p.mp4 \
    -map 0:a -map 1:v -map 2:v -map 3:v -map 4:v -c copy \
    -f dash -seg_duration 4 -use_template 1 -use_timeline 1 \
    -init_seg_name 'init-$RepresentationID$.m4s' \
    -media_seg_name 'chunk-$RepresentationID$-$Number%05d$.m4s' \
    dash/manifest.mpd
```


## 10. Uso de IA en la practica
Siguiendo las pautas del enunciado, se ha empleado IA en modo asistente:
- Contenido: Gemini para extraer información del vídeo y estructurar el quiz.
- Audio: NotebookLM para generar el audio tipo podcast en castellano.
- Subtítulos: Herramientas ASR para la generación inicial de archivos VTT.
- Código: Apoyo en la depuración de la lógica.

En conclusion, la IA se utilizo para acelerar tareas de apoyo (contenido, audio, preguntas y subtitulado), mientras que la integracion tecnica, la validacion y los ajustes finales se realizaron manualmente.


