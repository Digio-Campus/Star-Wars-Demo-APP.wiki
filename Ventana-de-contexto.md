# Resumen: Ventana de contexto 
## ¿Qué es la ventana de contexto?
- Es la cantidad de información (tokens/texto) que el modelo puede “ver” y usar para generar una respuesta en una sola interacción.
- Incluye tanto el prompt (entrada), historial de la conversación y cualquier archivo o código incluido, como la respuesta que el modelo está generando.
## ¿Por qué importa?
- Determina cuánto historial o cuánta porción de código el modelo puede razonar simultáneamente.
- Si la entrada supera la ventana, el modelo pierde accesibilidad a partes antiguas del contenido, lo que puede causar respuestas incompletas o incoherentes.
## Efectos y limitaciones prácticas
- Truncamiento: el sistema descarta información fuera de la ventana → pérdida de contexto.
- Rendimiento: ventanas mayores permiten razonar sobre repositorios o archivos grandes, pero suelen aumentar latencia y coste.
- Coherencia: mantener el contexto relevante dentro de la ventana mejora precisión en refactorizaciones, generación de código y revisiones.
## Buenas prácticas para trabajar con la ventana de contexto
- Priorizar: incluir solo el contexto esencial (resumen + fragmentos relevantes).
- Resumir: usar resúmenes o embeddings/retrieval para representar grandes cuerpos de texto.
- Chunking: dividir documentos grandes en fragmentos y procesarlos por lotes con re-sincronización de estado (resúmenes intermedios).
- Donovan de historial: mantener un historial corto y limpio; evitar enviar todo el repo en cada llamada.
- Incluir metadatos: añadir encabezados claros, descripciones y límites para que el modelo entienda prioridades.
- Usar herramientas externas: combinar búsqueda vectorial/embeddings para recuperar solo los fragmentos relevantes dentro de la ventana.
## Ejemplos de uso práctico
- Refactorizar una función: enviar solo la función completa + tests relevantes + instrucción clara.
- Revisar PR grande: enviar un resumen del PR + diffs críticos en fragmentos.
- Generación de código desde specs: enviar la especificación esencial y ejemplos de entrada/salida.