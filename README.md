# Geometría de la Letra Romana Clásica — B Mayúscula 📐✒️

Este proyecto es una aplicación web interactiva y educativa diseñada para ilustrar paso a paso la construcción geométrica de la letra "B" mayúscula basada en la *Capitalis Monumentalis* (Romana Clásica). 

La herramienta permite visualizar con precisión matemática (mediante coordenadas exactas extraídas de láminas de construcción originales) cómo se estructuran las proporciones, los lóbulos, los contrapunzones y las serifas de este canon tipográfico histórico, fijado por maestros como Luca Pacioli (1509) y Alberto Durero (1525).

## ✨ Características Principales

* **Construcción Paso a Paso:** Avanza o retrocede a través de las 12 etapas de dibujo geométrico de la letra, desde el módulo cuadrado base hasta el trazado final de los lóbulos y serifas.
* **Sistema de Coordenadas Reales:** Todos los trazados SVG utilizan radios y puntos de anclaje fidedignos, mostrando la relación matemática real (ej. módulo de 470×470 unidades, radios de 47, 87, 105 y 131 unidades).
* **Herramienta de Lupa Interactiva:** Inspecciona los detalles más finos (como las uniones de las serifas o el encuentro de los lóbulos) haciendo zoom directo sobre el lienzo.
* **Modo de Reproducción Automática (Auto-play):** Visualiza la construcción animada de forma fluida.
* **Vista de Anatomía:** Resalta y explica las partes morfológicas que componen la letra "B".
* **Atajos de Teclado:** Navegación optimizada mediante teclas para mejorar la experiencia del usuario (flechas de dirección, `P`, `L`, `A`, `R`).
* **Soporte PWA (Progressive Web App):** Permite la instalación de la herramienta como una aplicación nativa en dispositivos compatibles.

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica del contenido.
* **CSS3:** Variables, Grid/Flexbox, animaciones (`@keyframes`), diseño responsivo y efectos visuales avanzados (como `backdrop-filter` y degradados).
* **SVG (Scalable Vector Graphics):** Dibujo vectorial en tiempo real altamente escalable para mantener la precisión geométrica sin pérdida de calidad.
* **JavaScript (Vanilla):** Lógica de control de estados, interactividad de botones, manejo de atajos de teclado, control de la lupa y manipulación del DOM.

## 🚀 Cómo usar este interactivo

Puedes interactuar con la aplicación utilizando los controles en pantalla o mediante los siguientes atajos de teclado:

| Tecla | Acción |
| :--- | :--- |
| `→` | Avanzar al siguiente paso de la construcción |
| `←` | Retroceder al paso anterior |
| `P` | Alternar Auto-play / Pausa |
| `L` | Activar/Desactivar la Lupa (con botones para ± zoom) |
| `A` | Mostrar/Ocultar la anatomía de la letra |
| `R` | Reiniciar todo el proceso (volver a la etapa 0) |

## 📖 Contexto Histórico y Tipográfico

La letra "B" romana clásica se inscribe en un módulo cuadrado. Su arquitectura vertical sostiene dos "panzas" o lóbulos que generan contrapunzones cerrados. Un aspecto vital de esta geometría, y que este interactivo destaca, es que el lóbulo inferior resulta visiblemente mayor que el superior, cayendo la unión de ambos aproximadamente al 55% de la altura de la letra, lo cual le otorga estabilidad visual y un equilibrio óptico perfecto.

## 💻 Instalación y Ejecución

No se requiere instalación de dependencias, Node.js ni compiladores.

1. Clona este repositorio o descarga los archivos.
2. Abre el archivo `index.html` directamente en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).
3. ¡Comienza a explorar la geometría tipográfica!

---
*Proyecto desarrollado para la enseñanza y análisis de la Tipografía.*