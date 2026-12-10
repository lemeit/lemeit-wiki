# SimProX Desktop

**SimProX Desktop** es la versión instalable de SimProX: el mismo editor en español, con el motor DWSIM MCP 10.2.15 incluido, para calcular en la computadora sin conexión a Internet y sin instalar DWSIM por separado. Está en etapa **alpha**: se distribuye para pruebas y uso en clase.

!!! tip "Descargas"
    Los instaladores, sus SHA-256 y la versión vigente están en [sim.lemeit.ar → Descargas](https://sim.lemeit.ar/#descargas). En los comandos de esta página, reemplazá `VERSIÓN` por la que figura ahí (por ejemplo `0.61.0~alpha.5`).

## Windows

=== "Requisitos"

    - Windows 10 de 64 bits (22H2) o Windows 11 de 64 bits, en un equipo Intel o AMD (x64).
    - Se recomiendan 4 GB de RAM y 2 GB libres en disco.
    - Microsoft Edge WebView2: el instalador incluye su versión sin conexión y la instala si hace falta. Python y DWSIM también vienen incluidos.

=== "Instalar"

    Descargá y ejecutá el archivo `.exe`. Seguí los pasos del asistente y abrí **SimProX Desktop** desde el menú Inicio.

=== "Actualizar"

    Guardá tu proyecto y cerrá SimProX. Descargá y ejecutá el instalador de la nueva versión con el mismo usuario de Windows. Conservá la carpeta de instalación actual para actualizar esa copia.

## Debian 12

=== "Requisitos"

    - Debian 12 de 64 bits (amd64), con un entorno gráfico.
    - Se recomiendan 4 GB de RAM y 2 GB libres en disco para descargar, extraer e instalar el kit.
    - Conexión a Internet si APT necesita descargar dependencias. Para instalar sin conexión, usá el kit completo.

=== "Instalar el .deb"

    Abrí el archivo con un instalador gráfico de paquetes, si está disponible, o ejecutá en la carpeta de descargas:

    ```bash
    sudo apt install ./simprox_VERSIÓN_amd64.deb
    ```

    Dependencias directas: python3 (3.11 o superior), libwebkit2gtk-4.1-0, libgtk-3-0, libglib2.0-0, libc6, libgcc-s1, libfontconfig1 y shared-mime-info. Si está instalado el piloto `sim-desktop`, APT lo reemplaza.

=== "Kit sin conexión"

    El kit incluye el `.deb` y las dependencias de Debian; se puede llevar en un pendrive. Desde la carpeta que contiene el archivo y su SHA-256:

    ```bash
    sha256sum -c simprox_VERSIÓN-debian12-amd64-offline.tar.gz.sha256
    tar -xzf simprox_VERSIÓN-debian12-amd64-offline.tar.gz
    sudo apt-get -o Dir::Etc::sourcelist=/dev/null -o Dir::Etc::sourceparts=- install ./dependencias/*.deb ./simprox_VERSIÓN_amd64.deb
    ```

=== "Actualizar"

    Guardá tu proyecto y cerrá SimProX. Instalá el paquete de la nueva versión con APT como en los pasos anteriores; APT actualiza el existente. Para actualizar sin Internet, usá el kit de la nueva versión.

### Modo de compatibilidad gráfica

En algunos equipos aparecen puntos blancos en movimiento al abrir diálogos y menús. El lanzador `simprox` tiene un modo de compatibilidad que viene desactivado:

```bash
# Activarlo siempre, también desde el menú de aplicaciones
mkdir -p ~/.config/simprox && touch ~/.config/simprox/compat-graficos

# Probarlo una sola vez
SIMPROX_COMPAT_GRAFICOS=1 simprox

# Volver al modo normal
rm ~/.config/simprox/compat-graficos
```

## Arranque

Al abrir, la bienvenida muestra el monograma Σ/X, un PFD animado y el estado del servicio local, de DWSIM y del catálogo termodinámico. El editor se abre solo al completar la carga. Si el arranque se detiene, corregí lo indicado y elegí **Reintentar**. Con movimiento reducido, los bocetos quedan estáticos. [Ver la galería de identidad](https://sim.lemeit.ar/identidad.html).

En Desktop, **F1** y **Ayuda → Manual de usuario · F1** abren la guía breve incluida, disponible sin conexión.

## Guardar y abrir proyectos

- El disquete, **Ctrl + S** y **Archivo → Guardar copia de proyecto (.sim)…** abren el selector del sistema. Confirmá nombre y carpeta; el aviso posterior indica la ruta escrita. Si cancelás, seguís trabajando en el proyecto.
- **Archivo → Abrir proyecto…** admite `.sim` y los archivos `.json` de Online.
- **Biblioteca local…** guarda dentro de Desktop en el equipo actual y **Recuperar borrador local** retoma el último borrador. Para llevar el proyecto a otra computadora, guardá una copia `.sim`.

La copia `.sim` conserva el diagrama, la configuración de Gráficas y la última corrida válida, cuando existe.

| Dónde estás trabajando | Acción | Dónde queda |
| --- | --- | --- |
| Online | **Guardar en nube** | En la biblioteca de tu identidad de alumno |
| Online | **Descargar copia JSON** | En las descargas del navegador o en la ubicación elegida |
| Desktop | **Guardar copia de proyecto (.sim)…** | En la carpeta elegida en el selector nativo |
| Desktop | **Biblioteca local…** | En el almacenamiento local de Desktop |

## Más información

[Guía técnica de Desktop](https://github.com/lemeit/lemeit-sim/blob/main/desktop/README.md) · [Distribución y formato .sim](https://github.com/lemeit/lemeit-sim/blob/main/desktop/DISTRIBUTION.md) · [Historial de Desktop](https://github.com/lemeit/lemeit-sim/blob/main/desktop/CHANGELOG.md)
