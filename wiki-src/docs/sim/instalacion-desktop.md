# Guía de instalación de SimProX Desktop

Esta guía te lleva paso a paso por la **instalación** de SimProX Desktop en Windows y en Debian. Para aprender a *usar* el programa, andá al [manual de uso](manual-de-uso.md) o a [Primeros pasos](primeros-pasos.md); acá solo vemos cómo dejarlo instalado y funcionando.

!!! tip "Antes de empezar"
    Descargá el instalador y su archivo de verificación (`.sha256`) desde [sim.lemeit.ar → Descargas](https://sim.lemeit.ar/#descargas). Los nombres de archivo llevan la versión vigente (por ejemplo `0.61.0-alpha.6`).

## Windows

Requisitos: Windows 10 (64 bits, 22H2) o Windows 11, 4 GB de RAM y unos 2 GB libres. DWSIM, Python y WebView2 vienen incluidos: el instalador **funciona sin Internet**.

### 1. Verificá la descarga (opcional)

En PowerShell, en la carpeta de descargas, los dos valores tienen que ser iguales:

```powershell
(Get-FileHash ".\SimProX Desktop_VERSIÓN_x64-setup.exe" -Algorithm SHA256).Hash
Get-Content ".\SimProX Desktop_VERSIÓN_x64-setup.exe.sha256"
```

### 2. El aviso «Windows protegió su PC»

![Aviso de Windows SmartScreen](../assets/instalacion/windows-00-smartscreen.png){ width="380" }

!!! info "No es una amenaza"
    SmartScreen avisa de **cualquier** programa que no conoce. SimProX Desktop es una versión de pruebas (alfa) de un autor independiente, sin firma digital comercial, y por eso figura «Editor desconocido». Si el SHA-256 coincide con el publicado, el archivo es el original.

Si solo ves **No ejecutar**, pulsá **Más información** y después **Ejecutar de todas formas**.

### 3. El asistente

![Bienvenida](../assets/instalacion/windows-01-bienvenida.png){ width="420" }

Pulsá **Siguiente** y elegí la carpeta de destino. La predeterminada, `AppData\Local\SimProX Desktop` dentro de tu usuario, no pide permisos de administrador.

![Carpeta de destino](../assets/instalacion/windows-02-destino.png){ width="420" }

La copia tarda unos minutos porque incluye el motor DWSIM. Al terminar, pulsá **Siguiente**.

![Instalación completada](../assets/instalacion/windows-03b-completada.png){ width="420" }

### 4. Final

![Fin del asistente](../assets/instalacion/windows-04-finalizado.png){ width="420" }

Dejá tildado **Ejecutar SimProX Desktop** y, si querés, **Crear acceso directo en el escritorio** (si tu escritorio está sincronizado con OneDrive, el acceso directo se crea ahí). El enlace **Ver las novedades de esta versión** abre `NOVEDADES.txt`, sin Internet.

### 5. Primera apertura

La pantalla de carga muestra el estado del servicio local, de DWSIM y del catálogo termodinámico; el editor se abre solo al terminar.

![Pantalla de carga](../assets/instalacion/windows-05-primera-apertura.png){ width="480" }

Para confirmar la versión, abrí **Ayuda → Acerca de SimProX Desktop**.

![Acerca de SimProX Desktop](../assets/instalacion/windows-09-acerca-de.png){ width="380" }

### Cómo reconocer el ícono

Desktop tiene ícono propio, con la palabra **Desktop** en **azul**. La versión Online instalada desde el navegador lleva **Online** en **verde**. En la barra de tareas el ícono es chico y puede mostrar solo el logo.

![Ícono de Desktop (insignia azul) e ícono de Online (insignia verde)](../assets/instalacion/iconos-desktop-online.png){ width="200" }

### Actualizar, reinstalar y desinstalar

Si ejecutás el instalador con SimProX ya instalado, el asistente lo detecta: **Añadir o reinstalar componentes** actualiza a la versión nueva y conserva tus proyectos y tu configuración; **Desinstalar** lo quita. Antes de actualizar, guardá tu proyecto y cerrá SimProX.

![El asistente detecta que ya está instalado](../assets/instalacion/windows-06-ya-instalado.png){ width="420" }

También se desinstala desde *Configuración → Aplicaciones → SimProX Desktop*. El desinstalador ofrece borrar los datos de la aplicación (desmarcado por defecto). Tus proyectos `.sim` no se tocan.

![Desinstalador](../assets/instalacion/windows-07-desinstalar.png){ width="420" }

### Detalles útiles

- **Ícono con dos flechas azules:** es la marca de Windows para archivos *comprimidos* (NTFS), no de SimProX. El instalador ya deja su carpeta sin comprimir; si pasa con un acceso directo, desmarcá *Comprimir contenido* en las propiedades de la carpeta.
- **Archivos `.sim`:** el instalador los asocia a SimProX; con doble clic se abren en la ventana ya abierta.

## Debian 12

Requisitos: Debian 12 (amd64) con entorno gráfico, 4 GB de RAM y 2 GB libres.

### Con Internet: el paquete `.deb`

```bash
sudo apt install ./simprox_VERSIÓN_amd64.deb
```

(En `VERSIÓN` va el número de Debian, por ejemplo `0.61.0~alpha.6`.) APT descarga solo las dependencias que falten.

### Sin Internet: el kit completo

El kit trae el `.deb` y las dependencias; sirve para llevarlo en un pendrive.

```bash
sha256sum -c simprox_VERSIÓN-debian12-amd64-offline.tar.gz.sha256
tar -xzf simprox_VERSIÓN-debian12-amd64-offline.tar.gz
sudo apt-get -o Dir::Etc::sourcelist=/dev/null -o Dir::Etc::sourceparts=- install ./dependencias/*.deb ./simprox_VERSIÓN_amd64.deb
```

Después abrí **SimProX** desde el menú de aplicaciones o escribí `simprox` en una terminal. Si aparecen puntos blancos al abrir menús, mirá el [modo de compatibilidad gráfica](desktop.md#modo-de-compatibilidad-grafica).

## ¿Algo no salió bien?

Revisá [Instalar y usar Desktop](desktop.md) y los [problemas frecuentes](manual/problemas-frecuentes.md), o escribinos con una captura del error.
