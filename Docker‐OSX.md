## Documentación del proceso para ejecutar MacOS en Docker con SSH y VNC.

Documentación del proceso completo para poner en marcha un contenedor Docker-OSX con MacOS (Sequoia) asignándole 8 CPUs y 32 GB de RAM, habilitando acceso por SSH y servidor VNC para poder ver y usar la interfaz gráfica de forma remota.

El procedimiento está basado en el proyecto [sickcodes/Docker-OSX](https://github.com/sickcodes/Docker-OSX) y ha sido probado en un host Linux con soporte KVM.

## Requisitos previos
- Máquina Linux con virtualización habilitada en BIOS (Intel VT-x / AMD-V).

- Docker instalado y en funcionamiento.

- KVM disponible (``/dev/kvm`` debe existir y ser accesible y el comando ``kvm-ok`` debe confirmar que la aceleración esta soportada).

- Suficiente espacio en disco (mínimo 50 GB, recomendado 100 GB para Xcode).

- Cliente VNC (por ejemplo, TigerVNC, Remmina) y SSH para acceder desde el host.

## Paso 1: Crear un contenedor nuevo
Crear y configurar un contenedor nuevo, instalando MacOS y configurando las herramientas de Xcode, acceso remoto y el simulador con la imagen oficial de ``sickcodes/docker-osx:latest``

Con el siguiente comando se puede crear el contenedor:
```bash
docker run -it \
    --device /dev/kvm \
    -p 50922:10022 \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -e "DISPLAY=${DISPLAY:-:0.0}" \
    -e GENERATE_UNIQUE=true \
    -e CPU='Haswell-noTSX' \
    -e CPUID_FLAGS='kvm=on,vendor=GenuineIntel,+invtsc,vmware-cpuid-freq=on' \
    -e MASTER_PLIST_URL='https://raw.githubusercontent.com/sickcodes/osx-serial-generator/master/config-custom-sonoma.plist' \
    -e SHORTNAME=sequoia \
    -e RAM=32 \
    -e SMP=8 \
    -e SOCKETS=1 \
    -e CPU_CORES=8 \
    -e THREADS=1 \
    --cpus=8 \
    --memory=32g \
    --name mi-macos \
    sickcodes/docker-osx:latest
```

Si falla probablemente sea por tema de permisos de x11, con este comando se arregla:
```bash
xhost +local:docker
```

## Paso 2: Crear una imagen personalizada
Con el contenedor creado y con MacOS instalado y configurado, se puede convertir en una imagen Docker para usarla como base:
```bash
docker commit mi-macos mi-macos-headless
```

Esto creará una imagen llamada ``mi-macos-headless`` que contiene todo el entorno

## Paso 3: Crear un contenedor en base a la imagen

El siguiente comando crea un contenedor con **8 CPUs, 32 GB de RAM**, expone los puertos **SSH(50922) y VNC(5905)**, y configura QEMU para arrancar sin ventana grafica local pero con el servidor VNC habilitado y autenticación por contraseña.

```bash
docker run -it \
  --device /dev/kvm \
  -p 50922:10022 \
  -p 5905:5901 \
  -e GENERATE_UNIQUE=true \
  -e CPU='Haswell-noTSX' \
  -e CPUID_FLAGS='kvm=on,vendor=GenuineIntel,+invtsc,vmware-cpuid-freq=on' \
  -e MASTER_PLIST_URL='https://raw.githubusercontent.com/sickcodes/osx-serial-generator/master/config-custom-sonoma.plist' \
  -e SHORTNAME=sequoia \
  -e RAM=32 \
  -e SMP=8 \
  -e SOCKETS=1 \
  -e CPU_CORES=8 \
  -e THREADS=1 \
  -e EXTRA="-display none -vnc 0.0.0.0:1,password=on" \
  -e AUDIO_DRIVER=none \
  --cpus=8 \
  --memory=32g \
  --name mi-macos-vnc \
  mi-macos-headless
```

### Explicación de los parámetros importantes
- ``--device /dev/kvm``: da acceso al acelerador KVM para un rendimiento casi nativo.

- ``-p 50922:10022``: mapea el puerto SSH del contenedor al puerto 50922 del host.

- ``-p 5905:5901``: mapea el puerto VNC del contenedor (5901) al puerto 5905 del host.

- ``-e RAM=32, -e SMP=8, --cpus=8, --memory=32g``: asignan 8 CPUs y 32 GB de RAM (ajusta según tu hardware).

- ``-e EXTRA="-display none -vnc 0.0.0.0:1,password=on"``: inicia QEMU sin ventana gráfica local pero con servidor VNC en el puerto 5901, requiriendo contraseña.

- ``-e AUDIO_DRIVER=none``: desactiva el audio para evitar errores de ALSA.

- ``mi-macos-headless``: nombre de la imagen personalizada (si usas la oficial, pon ``sickcodes/docker-osx:latest``).

## Paso 4: Establecer la contraseña VNC

Una vez que el contenedor esté en ejecución, abre una terminal y conéctate al monitor del QEMU:
```bash
docker attach mi-macos-headless
```

Cuando aparezca el prompt ``(qemu)``, escribe:
```text
chanche vnc password
```
Introduce una contraseña (por ejemplo, ``1234``) y confírmala, luego sal del monitor sin detener la VM usando ``Ctrl+P`` seguido de ``Ctrl+Q``

## Paso 5: Conexión por SSH

Desde el host, puedes acceder a la terminal de MacOS mediante SSH:

```bash
ssh -p 50922 tu-usuario@localhost
```

(Reemplaza ``tu-usuario`` por un nombre de usuario que exista en MacOS), la primera conexión puede tardar unos segundos mientras arranca el servicio, o si el contenedor esta recién arrancado suele tardar unos minutos en aceptar el SSH.

## Paso 6: Conexión por VNC

Ahora ya es posible conectarse al escritorio de MacOS usando cualquier cliente VNC, por ejemplo, con TigerVNC:
```bash
vncviewer -SecurityTypes VncAuth localhost:5905
```

Te pedirá la contraseña que estableciste en el paso 4, Una vez dentro, se vera el entorno grafico de MacOS y podrás ejecutar el Simulador de iOS

## Notas y resolución de problemas
- **Error "No matching security types"**: si el cliente VNC no logra autenticarse, prueba a deshabilitar la autenticación usando ``password=off`` en ``EXTRA`` o fuerza el método ``VncAuth`` con ``-SecurityTypes VncAuth`` en el cliente.

- **Puerto ocupado**: si al arrancar obtienes ``Address already in use``, asegúrate de que ningún otro contenedor o proceso esté usando los puertos ``50922`` o ``5905``. Puedes cambiarlos por otros libres.

- **Topología de CPU**: si usas más de 8 CPUs, ajusta también ``SMP``, ``SOCKETS`` y ``CPU_CORES`` para que el producto ``sockets * cores * threads`` coincida con ``SMP``.