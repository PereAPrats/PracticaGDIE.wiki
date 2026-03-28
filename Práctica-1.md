# 📍 Práctica 1: Reproductor Multimedia Interactivo

En esta entrega se ha desarrollado un reproductor de vídeo personalizado e interactivo que integra diferentes tecnologías de streaming y un motor de sincronización de datos.

## ⚙️ Arquitectura del Proyecto

El sistema está dividido en módulos claros para separar la lógica de reproducción de la lógica de negocio (interactividad):

1.  **Player Core (`player.js`):** Gestiona el elemento `<video>`, el cambio de fuentes (MP4, HLS, DASH) y la interfaz de usuario. Controla estados como el volumen, el tiempo actual y la pantalla completa.
2.  **Semantic Engine (`semantic.js`):** Se encarga de la interactividad. Escucha el tiempo del vídeo para sincronizar información externa, como el nombre de las salas, sus descripciones y el estado del mapa interactivo.
3.  **Componentes Globales (`main.js`):** Gestiona la carga dinámica de elementos comunes de la web como el *header* y el *footer* mediante `fetch`.

---

## 🚀 Funcionalidades Implementadas

### 1. Reproducción Multiformato y Calidad
El reproductor soporta tres métodos de entrega de contenido:
* **MP4 Progresivo:** Permite elegir entre calidades fijas (360p, 480p, 720p, 1080p, 4k).
* **Streaming Adaptativo (DASH/HLS):** Integración con `dash.js` y `hls.js` para adaptar el flujo de datos a la red del usuario.

### 2. Sincronización con Mapa SVG
Mediante el análisis de metadatos (VTT), el sistema detecta en qué habitación se encuentra el vídeo. Al cambiar de escena:
* Se actualiza dinámicamente el contenido de `roomName` y `roomDescription`.
* Se modifica el estilo del **Mapa SVG** (`houseMap`), iluminando la habitación correspondiente mediante la búsqueda del atributo `inkscape:label`.

### 3. Sistema de Capítulos y Subtítulos
* **Capítulos:** Panel lateral que permite saltar a momentos específicos del vídeo.
* **Subtítulos:** Soporte multiidioma (Español/Inglés) con un sistema de "limpieza" de tracks para asegurar que se visualicen correctamente sin IDs de línea residuales.

---

## 🛠️ Retos Técnicos y Soluciones Aplicadas

En base al desarrollo realizado, estas son las soluciones a los problemas encontrados:

* **Persistencia de Tiempo en DASH:** Al inicializar el reproductor DASH, el vídeo tendía a reiniciarse. Se solucionó usando el evento `STREAM_INITIALIZED` para forzar un `seek()` al tiempo exacto donde se encontraba el usuario.
* **Gestión de Errores de Red:** Se ha implementado un sistema de detección de errores (códigos 1 al 4 de HTML5) que informa en pantalla si el vídeo no se puede cargar, si el formato no es compatible o si la red es inestable.
* **Sincronización de Idiomas:** El sistema sincroniza el idioma de los subtítulos con el de los metadatos (descripciones y capítulos) para que la experiencia sea coherente en el idioma seleccionado.

---

## 📋 Verificación del Enunciado
* **MSE:** Implementado mediante las librerías DASH y HLS para el manejo de buffers y segmentos.
* **VTT:** Uso de pistas de metadatos para disparar eventos semánticos (nombre de sala y mapa).
* **UI propia:** Controles diseñados desde cero, ocultando los nativos del navegador.