# Informe — YouTube embed muestra “Ver en YouTube” (iOS)

Fecha: 2026-05-05  
Proyecto: Star-Wars-Demo-APP  

## Qué ocurre
La app reproduce trailers de YouTube mediante `iframe` (`https://www.youtube.com/embed/<videoId>`). En algunos casos, el reproductor muestra el mensaje/overlay **“Ver en YouTube”**.

## Causa
No es un fallo de `WKWebView`: es una **restricción del propio vídeo**. Un vídeo puede verse en `watch?v=...` pero **no permitir reproducción embebida** (por configuración del propietario, restricciones de edad/país/licencia, etc.). En ese caso, YouTube obliga a abrirlo en su plataforma.

## Cómo confirmarlo
Abrir en Safari exactamente:

`https://www.youtube.com/embed/<videoId>?playsinline=1`

Si ahí también aparece “Ver en YouTube”, la app **no puede forzarlo**.

## Notas sobre logs
Mensajes como `Connection has no local endpoint` o `com.apple.WebKit.Networking` suelen ser ruido interno de WebKit (sobre todo en Simulator) y no explican el overlay.

## Qué se debe hacer
- Intentar seleccionar un vídeo realmente embeddable (no siempre el primer resultado de búsqueda).
- Si no hay vídeo válido, ofrecer un fallback (abrir en YouTube) para no dejar la sección “Video” en un estado roto.