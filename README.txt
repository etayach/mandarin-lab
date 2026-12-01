Mandarin Lab 2.6.1 — Ajustes de escritura y reconocimiento

Cambios:
- Centrado explícito del campo de respuesta en Escritura para navegador y PWA.
- Pausa breve después de cerrar una sesión WebKit antes de iniciar la siguiente.
- Tiempo máximo de 15 segundos para sesiones de Safari que se quedan en audiostart sin emitir resultado/error/end.
- Cierre controlado y liberación de emergencia si Safari no emite end.
- Nuevos eventos de diagnóstico para sesiones atascadas.
- Se conserva el catálogo y los filtros de la versión 2.6.0.

Diagnóstico de origen:
El registro de Safari macOS llega hasta audiostart y no contiene soundstart, speechstart, result, error ni end. Esto indica que Safari inicia la sesión de audio pero no completa el reconocimiento en esa prueba; por sí solo no demuestra un problema de permisos.

Importante:
Este parche añade recuperación y diagnóstico para evitar que una sesión bloqueada impida intentos posteriores. La disponibilidad del servicio SpeechRecognition sigue dependiendo de Safari/WebKit y de su servicio de reconocimiento.
Exporta una copia de seguridad desde Ajustes y datos antes de publicar.

Publicación:
1. Descomprime el ZIP.
2. Sube el contenido de la carpeta mandarin-lab-2.6.1 a la raíz de GitHub Pages.
3. Publica juntos index.html, sw.js, manifest.webmanifest e icon.svg.
4. Comprueba que el pie muestre 2.6.1.
5. Prueba tres reconocimientos seguidos de la misma palabra y guarda el diagnóstico si vuelve a fallar.
