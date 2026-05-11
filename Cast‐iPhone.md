# Chromecast + iPhone: guía de funcionamiento y limitaciones

Esta página documenta cómo funciona el envío de contenido (casteo) desde un iPhone a un Chromecast, los protocolos que intervienen, las diferencias con AirPlay y las opciones disponibles para distintos casos de uso.

## 🔍 Cómo se comunican iPhone y Chromecast

- **Descubrimiento**: el iPhone usa **mDNS (Bonjour)** para encontrar el Chromecast en la red local. El servicio publicado es `_googlecast._tcp`.
- **Control de reproducción**: la app en el iPhone no transmite video directamente (salvo en mirroring). Envía comandos al Chromecast mediante **WebSocket** con el protocolo Cast v2 (JSON).
- **Reproducción delegada**: el Chromecast obtiene por sí mismo el contenido desde Internet (YouTube, Netflix, etc.). El iPhone actúa solo como mando a distancia.
- **Protocolo DIAL**: permite que la app iOS lance la aplicación correspondiente en el Chromecast (por ejemplo, abrir el *receiver* de YouTube).

> **Diferencias con AirPlay**  
> AirPlay (Apple TV) codifica y envía el stream desde el iPhone. Google Cast descarga el stream directamente en el Chromecast, liberando al teléfono.

---

## Formas de enviar contenido desde iPhone

### 1. Apps con soporte nativo (recomendado)
YouTube, Netflix, Spotify, Prime Video, Disney+, etc. Solo hay que tocar el icono Cast.  
Ventajas:
- Máxima calidad (4K HDR en dispositivos compatibles).
- La batería del iPhone apenas se consume.
- El teléfono se puede bloquear o usar para otras tareas.

### 2. Archivos locales con apps de terceros
Aplicaciones como **VLC**, **Infuse**, **Plex** o **Replica** permiten enviar vídeos, fotos y música almacenados en el iPhone. En este caso el teléfono funciona como servidor de medios en la red local y el Chromecast reproduce desde él.

### 3. Mirroring de pantalla (pantalla completa)
Disponible a través de la app **Google Home** utilizando la extensión de pantalla del centro de control.  
**Limitaciones importantes:**
- Latencia alta (1-2 segundos).
- El audio a menudo no se transmite (se reproduce en el iPhone) o falla con contenido DRM.
- Aplicaciones de streaming con protección no muestran imagen (pantalla negra).
- Consumo elevado de batería y calentamiento del dispositivo.
- No recomendado para juegos ni reproducción de vídeo cotidiana.

---

## Configuración inicial

1. Instalar **Google Home** desde la App Store.
2. Conectar el Chromecast a la misma red Wi-Fi que el iPhone (misma subred, sin aislamiento de cliente).
3. Para mirroring, añadir la extensión "Transmitir pantalla" desde la app Google Home.

> **Consejo:** usa la banda de 5 GHz si el modelo de Chromecast lo admite, especialmente si hay interferencias.

---

## Problemas frecuentes

| Síntoma | Posible solución |
|--------|------------------|
| No aparece el icono Cast | Verificar que ambos dispositivos están en la misma red (misma subred). Reiniciar app o router. |
| Conexión inestable | Cambiar el Chromecast a la banda de 5 GHz. Reducir interferencias. |
| Pantalla negra al hacer mirroring de apps de streaming | El contenido DRM no puede ser capturado. Usar la app nativa del servicio. |
| Audio desincronizado en mirroring | Propio del método; no hay solución completa. Utilizar apps que envíen el archivo directamente. |

---

## Privacidad y seguridad

- La comunicación entre iPhone y Chromecast va cifrada (TLS) y permanece en la red local.
- Durante el mirroring se envía **todo lo que aparece en pantalla** (notificaciones, contraseñas visibles). Detén la transmisión al terminar.
- Las apps de terceros con acceso a la pantalla pueden capturar información sensible; revisa siempre los permisos.

---

## Alternativas cuando el mirroring no es aceptable

- Para contenido personal: **VLC**, **Infuse**, **Plex**.
- Para páginas web con vídeos embebidos: **Web Video Cast**.
- Si necesitas reflejar la pantalla con baja latencia y audio fiable, la opción nativa es un **Apple TV con AirPlay**.

---

##  Conclusión

- **Usa siempre apps con soporte Cast nativo** para plataformas de streaming. Obtendrás la mejor calidad y eficiencia energética.
- **Para archivos propios** recurre a VLC o Plex, que envían el contenido sin pasar por la captura de pantalla.
- **Evita el mirroring de pantalla** como método habitual. Solo recomendable para mostrar fotos estáticas o presentaciones si se asumen sus limitaciones de latencia y DRM.

