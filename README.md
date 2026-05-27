⚡ Balonmano Pro — Guía Interactiva de Reglas y Tácticas
VersiónLicenciaAccesibilidadPWA

Balonmano Pro es una aplicación Web Progresiva (PWA) interactiva, diseñada para enseñar las reglas y tácticas del balonmano a adolescentes de 13 a 18 años. Utiliza una estética oscura inspirada en los e-sports y principios de psicología cognitiva para maximizar el aprendizaje de forma rápida y atractiva.

Avance del Balonmano Pro(Nota: Reemplazar con una captura de pantalla real de la aplicación)

🎯 Propósito Pedagógico
La aplicación está rigurosamente fundamentada en la Teoría Cognitiva Multimedia de Richard Mayer y los principios del Diseño Universal para el Aprendizaje (DUA) :

Principio de Coherencia: Interfaz minimalista "Flat Design". Cero elementos decorativos distractores; Cada píxel aporta valor táctico o reglamentario.
Principio de Segmentación: La información se divide en módulos de consumo rápido mediante tarjetas autocontenidas y secciones bien delimitadas.
Principio de Personalización (Tono Maduro): Usa un tono de "coach virtual" que habla de "tú", de forma clara, directa y retadora, respetando la madurez del público adolescente.
Principio de Contigüidad Espacial: Los diagramas de la cancha (SVG) integran las medidas y nombres de las líneas directamente sobre el gráfico, eliminando el esfuerzo cognitivo de buscar leyendas numéricas.
✨ Características principales
Estética E-sports / Dark Mode: Paleta de alto contraste con acentos cian neón y efectos de glassmorphism.
Anatomía de la Cancha SVG: Diagrama técnico dibujado en código con contigüidad espacial perfecta.
Reto Táctico (Quiz): Evaluación dinámica con retroalimentación inmediata basada en DUA (corrección constructiva ante errores).
Microinteracciones Avanzadas: Efectos holográficos en tarjetas, fade-in-up al scroll (IntersectionObserver) y transiciones táctiles.
PWA 100% Autocontenida: Un único archivo .html. Service Worker inline (a través de Blob URL) y Manifest embebido (Data URI) para funcionar fuera de línea sin servidor.
Accesibilidad (WCAG AA): Atributos ARIA, áreas táctiles mínimas de 44x44px, y respeto a prefers-reduced-motion.
🎨 Sistema de Diseño
Elemento	Especificaciones
Tipografía	Montserrat(Títulos / Mayúsculas) + Inter(Cuerpo de texto)
Fondo Principal	Azul oscuro#0A192F
Acento Primario	Cianne#64FFDA
Texto Principal	Gris claro #8892B0/ Blanco#CCD6F6
Alertas/Error	Rojo coral#FF6B6B
Efecto Tarjetas	Vitromorfosis de gradiente brillante (inclinación al pasar el ratón + brillo)
🛠️ Stack Tecnológico
Frontend: HTML5 Semántico, CSS3 (Grid + Flexbox + Propiedades personalizadas), JavaScript Vanilla (ES6+).
Gráficos: SVG en línea dibujado programáticamente.
API de PWA: API de Service Worker, API de manifiesto de aplicación web, API de IntersectionObserver.
Restricciones Cumplidas:
✅ Archivo único (Cero dependencias).
✅ Cero librerías JS externas.
✅ Cero uso de localStorage.
🚀 Cómo Ejecutar el Proyecto
Al ser un archivo único y autocontenido, no requiere instalación de dependencias ( npm install).

Descargue el archivo index.html(o el nombre que le hayas dado).
Ábrelo directamente en tu navegador web preferido (Chrome, Edge, Firefox, Safari).
Para probar las funciones PWA (Instalación / Fuera de línea):
Los Service Workers y la API de Instalación PWA requieren un entorno de servidor web para funcionar correctamente (no funcionan abriendo el archivo con file://).

Opción Rápida (VS Code):

Instale la extensión "Live Server" en Visual Studio Code.
Haga clic derecho en el archivo HTML y seleccione "Abrir con Live Server".
Opción Nativa (Python):

# Navega a la carpeta del proyectocd ruta/del/proyecto# Inicia un servidor local (Python 3)python -m http.server 8000# Abre en tu navegador: http://localhost:8000
♿ Accesibilidad
El proyecto cumple con los estándares WCAG 2.1 nivel AA :

Jerarquía de encabezados lógica ( a ).h1h3
Atributos , para retroalimentación del cuestionario y para elementos decorativos.aria-labelaria-live="polite"aria-hidden
Botones y controles interactivos con estados altamente visibles.:focus-visible
Soporte nativo para , desactivando todas las animaciones y transiciones para usuarios con sensibilidad al movimiento.@media (prefers-reduced-motion: reduce)
📄 Créditos
Diseño Instructivo y Desarrollo: Aldhair Carrero

Herramienta interactiva bajo lineamientos desarrollados DUA y estándares de accesibilidad WCAG.

📜 Licencia
Este proyecto se distribuye bajo la Licencia MIT. Siéntete libre de usar, modificarlo y distribuirlo para fines educativos. ```