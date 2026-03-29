# Practica 1 - Reproductor Multimedia Interactivo y Operable (GDIE)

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
├── EVIDENCIAS_PRUEBAS.md   # Registro detallado de incidencias y tests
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

## 7. Uso de IA en la practica
Siguiendo las pautas del enunciado, se ha empleado IA en modo asistente:
- Contenido: Gemini para extraer información del vídeo y estructurar el quiz.
- Audio: NotebookLM para generar el audio tipo podcast en castellano.
- Subtítulos: Herramientas ASR para la generación inicial de archivos VTT.
- Código: Apoyo en la depuración de la lógica.

En conclusion, la IA se utilizo para acelerar tareas de apoyo (contenido, audio, preguntas y subtitulado), mientras que la integracion tecnica, la validacion y los ajustes finales se realizaron manualmente.


