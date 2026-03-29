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

## 4. Funcionalidades implementadas

### 4.1 Reproduccion y UI
- Reproduccion MP4 directa.
- Cambio de calidad segun las opciones disponibles en el selector del player.
- Cambio de motor a HLS y DASH.
- Subtitulos ES/EN/OFF.
- Capitulado dinamico y selector de idioma de metadatos.
- Controles personalizados y soporte fullscreen con auto-hide UI.

### 4.2 Capa semantica
- Metadata VTT parseada manualmente.
- Actualizacion de contenido contextual en tiempo real.
- Resaltado de habitaciones en SVG segun la escena activa.
- Quiz interactivo con acciones repeat, goto y continue.

## 5. Analitica y observabilidad

### 5.1 Telemetria cliente (QoE)
Eventos instrumentados principales:
- session_start
- startup_time
- play / pause / playing
- seeking / seeked
- rebuffering / stalled
- quality_change
- mse_updateend / buffered_ranges / mse_error
- ended / abandon / session_summary

KPIs iniciales:
- Startup time (ms)
- Rebuffering count
- Completion ratio / abandono

Trazabilidad:
- session_id unico por sesion.

## 6. Plan de pruebas (resumen)
- CP-01 Arranque: validar startup_time y primer play.
- CP-02 Seek: validar eventos seeking/seeked y recuperacion.
- CP-03 DASH: validar cambio de motor y eventos updateend/buffered.
- CP-04 HLS: validar cambio de motor y eventos updateend/buffered.
- CP-05 Rebuffer: forzar salto a zona no bufferizada y comprobar recuperacion.
- CP-06 Error: validar trazas de error de reproduccion y de motor en consola.
- CP-07 Abandono: cerrar sesion antes de finalizar y validar eventos abandon/session_summary.

## 7. Uso de IA en la practica
El uso de IA en esta practica ha sido de apoyo puntual y no ha sustituido el trabajo tecnico principal del equipo.

- Video base: se partio de un tour por una casa publicado en YouTube, y el equipo realizo el recorte en trozos para adaptarlo a la practica.
- Extraccion y organizacion del contenido del video: Gemini analizo el video ya recortado para extraer informacion y ayudar a estructurar narrativa y materiales.
- Audio en castellano: la mejor opcion encontrada para evitar voz robotica fue NotebookLM en formato conversacion tipo podcast. Se le paso la tematica y el ajuste de tiempos se realizo manualmente por el equipo.
- Preguntas del quiz: se generaron con Gemini a partir del tema, el audio y anotaciones propias del equipo.
- Codigo: se utilizo apoyo de Notebook y GPT como asistencia durante el desarrollo.
- Subtitulos VTT: se obtuvieron con una herramienta web que, a partir del audio, genera el archivo en formato VTT.

En conclusion, la IA se utilizo para acelerar tareas de apoyo (contenido, audio, preguntas y subtitulado), mientras que la integracion tecnica, la validacion y los ajustes finales se realizaron manualmente.


