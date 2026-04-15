# Informe de Rendimiento: Mac Emulado en Docker

## 1. Especificaciones del Hardware

**Hardware Local (Host):**
- Procesador: AMD Ryzen 5 5800X (8 núcleos / 16 hilos)
- Memoria RAM: 48 GB
- Almacenamiento: 500 GB SSD

**Contenedor Docker (Mac):**
- Memoria RAM asignada: 32 GB
- CPU cores asignados: 8 cores
- Overhead del host: ~16 GB RAM

---

## 2. Requisitos de Espacio en Disco

**Mínimo requerido: 150 GB libres**

El contenedor Docker requiere un mínimo de 150 GB de espacio libre en el SSD host para funcionar correctamente. Esto incluye espacio para:
- Contenedor base y sistema interno (~60 GB)
- Xcode y SDKs (~40 GB)
- Simuladores iOS (~30 GB)
- Android SDK y emulador (~25 GB)

---

## 3. Modos de Trabajo Permitidos

### Desarrollo: PARALELO ✅

**Es posible ejecutar múltiples sub-agentes en paralelo** durante la fase de desarrollo (coding, cambios, refactoring). Dos agentes pueden trabajar simultáneamente, uno en Android y otro en iOS, cada uno en su respectivo directorio.

**Límite**: No más de 2 agentes simultáneos para evitar saturación de RAM (cada agente requiere 2-4 GB para compilación).

**Ventaja**: Reducción significativa del tiempo de ciclo de desarrollo.

---

### Testing: SECUENCIAL ❌ (No Paralelo)

**NO es posible ejecutar el emulador de Android y el simulador de iOS simultáneamente.**

**Razón técnica**: Ambos emuladores requieren acceso directo a recursos de virtualización (KVM). El Android Emulator necesita virtualización nativa, y el simulador iOS dentro del contenedor Docker requiere virtualización anidada. Cuando ambos corren juntos, compiten por los mismos recursos, causando crashes, freezes o que el contenedor Mac falle al iniciar.
