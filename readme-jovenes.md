# Balonmano Pro — Guía Interactiva de Reglas y Tácticas 🤾‍♂️⚡

**Balonmano Pro** es una Aplicación Web Progresiva (PWA) interactiva y completamente autocontenida, diseñada específicamente para adolescentes y estudiantes de educación secundaria (nativos digitales). Combina una estética moderna inspirada en los *e-sports* con un enfoque pedagógico riguroso basado en la **Teoría del Aprendizaje Multimedia de Mayer**, los lineamientos del **Diseño Universal para el Aprendizaje (DUA)** y los estándares de accesibilidad **WCAG AA**.

---

## 🚀 Características Principales

* **Todo en Uno (Autocontenido):** Toda la aplicación (HTML5 semántico, estilos CSS3 avanzados y lógica en JavaScript Vanilla) reside en un **único archivo `.html`**, facilitando su descarga, ejecución local o despliegue inmediato.
* **Diseño Visual E-Sports & Dark Mode:** Interfaz inmersiva en alta fidelidad optimizada para capturar la atención de estudiantes de 13 a 18 años, evitando estéticas infantiles.
* **Anatomía de la Cancha Interactiva:** Un diagrama técnico en SVG vectorial dibujado con código que aplica el *Principio de Contigüidad Espacial*. Al interactuar con las líneas tácticas (6m, 7m, 9m), la información aparece directamente integrada en el contexto visual.
* **El Reto Táctico (Quiz Dinámico):** Un simulador interactivo de preguntas y respuestas con *feedback* inmediato y constructivo basado en el DUA para reforzar el aprendizaje de las reglas de juego.
* **PWA Ready:** Incluye un *Service Worker inline* (vía Blob URL) y un *Web App Manifest* embebido en formato Data URI, permitiendo que el navegador sugiera la instalación de la app en la pantalla de inicio para su uso **offline**.
* **Accesibilidad y Rendimiento:** Alto contraste cromático, selectores accesibles por teclado (`tabindex`), compatibilidad con lectores de pantalla (atributos ARIA) y respeto estricto a las preferencias del sistema (`prefers-reduced-motion`).

---

## 🛠️ Estructura del Archivo Unificado

El archivo único de la aplicación está organizado bajo la siguiente arquitectura limpia:

1.  **Mapeo y Metadatos:** Configuración de visualización móvil, colores temáticos y `manifest` embebido.
2.  **Arquitectura de Estilos (`<style>`):** Sistema modular basado en CSS Variables, Flexbox y CSS Grid para un maquetado *mobile-first* robusto y transiciones/microanimaciones fluidas.
3.  **Secciones Semánticas (`<main>`):**
    * `HERO SECTION`: Título de alto impacto y propuesta de valor.
    * `DINÁMICA DE JUEGO`: Bloque editorial sobre el objetivo del deporte y tiempos de juego.
    * `REGLAS FUNDAMENTALES`: Grid adaptativo con "La Regla de los Tres" (pasos, segundos, jugadores, área).
    * `ANATOMÍA DE LA CANCHA`: Gráfico instruccional interactivo en SVG.
    * `EL RETO TÁCTICO`: Módulo del Quiz interactivo guiado por componentes de JavaScript.
4.  **Lógica del Sistema (`<script>`):** Motores de animación por scroll (`IntersectionObserver`), controladores del Quiz, eventos táctiles del mapa y el script de instalación de la PWA.

---

## 📋 Requisitos de Entrega y Personalización

El pie de página (`<footer>`) de la aplicación incluye los créditos oficiales del proyecto estructurados bajo estándares educativos. 

> ⚠️ **IMPORTANTE:** Antes de realizar la entrega final o publicar el repositorio en la web, asegúrate de abrir el archivo `.html` en tu editor de código, buscar la etiqueta `<footer>` y verificar que tu nombre esté correctamente asignado:

```html
<p>Creado por: <strong>Samantha Guerra Vásquez</strong></p>