# Problema de audio en el Simulador iOS (Mac en Docker)

## Resumen
Cuando se ejecuta el Simulador de iOS dentro de un entorno macOS que a su vez corre en Docker, la reproduccion de video MP4 local puede quedarse en negro. La causa raiz es que CoreAudio no puede inicializarse porque no existe un dispositivo de salida de audio por defecto en el host. AVFoundation/AVPlayer puede fallar al presentar frames cuando no se puede crear el grafo de audio.

## Sintomas
- El video se ve negro en el Simulador iOS.
- En la consola aparecen errores de CoreAudio y HAL como:
  - "Could not find default device for dOut"
  - "couldn't get default output device"
  - "AQMEIO.cpp: error -66680 finding/initializing Default-InputOutput"
  - "Can't make UISound Renderer"

## Entorno
- Host macOS ejecutandose dentro de Docker (entorno virtualizado).
- Simulador iOS (sin dispositivo fisico conectado).

## Causa raiz
El simulador depende de un dispositivo de salida de audio valido en macOS. En la configuracion Docker/VM no hay salida por defecto, CoreAudio falla y AVFoundation no termina de inicializar. Esto puede impedir que AVPlayer renderice video, aunque el MP4 exista y sea valido.

## Solucion
1. Instala un dispositivo de audio virtual en macOS (por ejemplo, BlackHole 2ch).
2. Pon ese dispositivo como salida por defecto en System Settings > Sound.
3. Reinicia CoreAudio y el simulador:
   - `sudo killall coreaudiod`
   - Vuelve a abrir el simulador y la app.

## Notas
- Este problema afecta solo al simulador. En un iPhone fisico, la reproduccion funciona.
- Mensajes como "Failed to send CA Event" o "eligibility.plist" son ruido y no afectan al video.