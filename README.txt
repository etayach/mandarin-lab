Mandarin Lab 2.6.2 — Estabilidad de audio y práctica oral sin servicios externos

Cambios:
- Mejor gestión de SpeechSynthesis en Safari/iOS: actualiza la lista de voces, prioriza voces zh-CN disponibles y registra estados de inicio/finalización.
- Evita cancelar innecesariamente la cola de voz cuando no existe una reproducción activa.
- Mensajes de error de audio más claros y orientados al usuario.
- Reconocimiento nativo conserva SpeechRecognition/webkitSpeechRecognition.
- Tiempo de espera reducido a 10 segundos para evitar que el usuario quede esperando demasiado.
- Si el navegador no devuelve transcripción o no ofrece reconocimiento, aparece una alternativa de autoevaluación manual.
- La autoevaluación registra la valoración del estudiante, pero no se presenta como reconocimiento automático ni como medición fonética.
- Se conservan filtros, catálogo, progreso y corrección de alineación de Escritura de 2.6.1.

Limitaciones conocidas:
- No se añade ningún servicio externo ni procesamiento remoto.
- SpeechRecognition depende de Safari/WebKit y del servicio nativo disponible en el dispositivo. La aplicación no puede garantizar transcripción automática si el navegador inicia la captura pero no entrega resultados.
- La voz china depende de las voces instaladas/activadas en iOS/macOS. Si no hay una voz compatible, el sistema puede no reproducir audio.
- El diagnóstico técnico continúa disponible en escritorio si está habilitado; en iPhone la experiencia se comunica mediante estados visibles y autoevaluación.

Publicación:
1. Descomprime el ZIP.
2. Sube el contenido de la carpeta mandarin-lab-2.6.2 a la raíz de GitHub Pages.
3. Publica juntos index.html, sw.js, manifest.webmanifest e icon.svg.
4. Comprueba que la versión visible sea 2.6.2.
5. En iPhone, prueba primero Escuchar modelo y después Repetir y reconocer. Si no hay transcripción tras 10 segundos, verifica que aparece la autoevaluación manual.
