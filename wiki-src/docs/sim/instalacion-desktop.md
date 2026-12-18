# Guía de instalación de SimProX Desktop

Esta guía te lleva paso a paso por la **instalación** de SimProX Desktop en Windows y en Debian. Para aprender a *usar* el programa, andá al [manual de uso](manual-de-uso.md) o a [Primeros pasos](primeros-pasos.md); acá solo vemos cómo dejarlo instalado y funcionando.

!!! tip "Antes de empezar"
    Descargá el instalador y su archivo de verificación (`.sha256`) desde [sim.lemeit.ar → Descargas](https://sim.lemeit.ar/#descargas). Los nombres de archivo llevan la versión vigente (por ejemplo `0.61.0-alpha.6`).

## Windows

Requisitos: Windows 10 (64 bits, 22H2) o Windows 11, 4 GB de RAM y unos 2 GB libres. No hace falta instalar DWSIM, Python ni WebView2: todo viene incluido y el instalador **funciona sin Internet**.

### 1. Verificá la descarga (opcional, recomendado)

En PowerShell, en la carpeta de descargas:

```powershell
(Get-FileHash ".\SimProX Desktop_VERSIÓN_x64-setup.exe" -Algorithm SHA256).Hash
Get-Content ".\SimProX Desktop_VERSIÓN_x64-setup.exe.sha256"
```

Los dos valores tienen que ser iguales (las mayúsculas no importan).

### 2. Abrí el instalador y el aviso de Windows

Al ejecutar el `.exe`, Windows puede mostrar **«Windows protegió su PC»**.

![Aviso de Windows SmartScreen](../assets/instalacion/windows-00-smartscreen.png){ width="420" }

!!! info "Este aviso no significa que el archivo sea una amenaza"
    SmartScreen avisa de **cualquier** programa que no conoce, y SimProX Desktop todavía es una versión de pruebas (alfa) de un autor independiente: no tiene firma digital comercial ni historial de descargas, por eso figura «Editor desconocido». Una firma de ese tipo es un trámite pago que no se justifica en esta etapa. Por eso publicamos el SHA-256 de cada instalador: si coincide con el del paso 1, el archivo es exactamente el que publicamos.

Para continuar: pulsá **Más información** y después **Ejecutar de todas formas**. Si el hash **no** coincide, no lo ejecutes y descargalo de nuevo.

### 3. Seguí el asistente

![Bienvenida del asistente](../assets/instalacion/windows-01-bienvenida.png){ width="420" }

Pulsá **Siguiente**. Después elegí la carpeta de destino; la predeterminada (dentro de tu usuario, `AppData\Local\SimProX Desktop`) no pide permisos de administrador.

![Carpeta de destino](../assets/instalacion/windows-02-destino.png){ width="420" }

La copia de archivos tarda unos minutos porque incluye el motor DWSIM.

![Instalando](../assets/instalacion/windows-03-instalando.png){ width="420" }

### 4. Terminá

![Fin del asistente](../assets/instalacion/windows-04-finalizado.png){ width="420" }

Dejá tildado **Ejecutar SimProX Desktop** y, si querés, **Crear acceso directo en el escritorio**. Desde la 0.61.0-alpha.6 también aparece el enlace **Ver las novedades de esta versión**, que abre el archivo `NOVEDADES.txt` (no hace falta Internet).

### 5. Primera apertura

La bienvenida muestra el estado del servicio local, de DWSIM y del catálogo termodinámico; el editor se abre solo cuando termina de cargar.

![Primera apertura](../assets/instalacion/windows-05-primera-apertura.png){ width="620" }

### Detalles útiles

- **Ícono con dos flechas azules:** es la marca de Windows para archivos *comprimidos* (NTFS), no de SimProX. Pasa cuando la carpeta `AppData\Local\Programs` está comprimida. Se saca en PowerShell con `compact /u /i "$env:LOCALAPPDATA\Programs"` o desmarcando *Comprimir contenido* en las propiedades de la carpeta.
- **Archivos `.sim`:** desde la 0.61.0-alpha.6 el instalador asocia los proyectos `.sim` a SimProX. Con doble clic se abren en la ventana ya abierta, sin duplicar el programa.
- **Actualizar:** guardá tu proyecto, cerrá SimProX y ejecutá el instalador de la nueva versión con el mismo usuario de Windows.
- **Desinstalar:** *Configuración → Aplicaciones → SimProX Desktop*.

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
