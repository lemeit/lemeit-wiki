# Manual de uso de SimProX

Esta es la **guía operativa central** de [SimProX · Simulación de procesos](https://sim.lemeit.ar/). Se actualiza junto con la aplicación. Para los fundamentos científicos, ejercicios y modelos, consultá los [16 capítulos de la wiki](ruta-de-aprendizaje.md). Para enseñar con un ejemplo, abrí la biblioteca de **ejemplos** desde el menú *Ejemplos* del simulador.

SimProX es un editor web para preparar diagramas estacionarios y estudiar la dinámica de tanque mediante DWSIM o un modelo didáctico independiente. **No es la versión de escritorio de DWSIM**, ni incluye todas sus operaciones. Los resultados de cálculo son predicciones de modelos y no equivalen a una validación experimental.

## 1. Entrar al portal

Accedé a [sim.lemeit.ar/online](https://sim.lemeit.ar/online): ahí se ingresa con la cuenta y está el simulador. La portada [sim.lemeit.ar](https://sim.lemeit.ar/) solo reúne la presentación, las descargas y los documentos. Se ingresa con **usuario y clave** (el alumnado, con la cuenta individual o con el usuario y el código del curso), sin registrar una cuenta de correo personal. En el pie del editor se informa la clase, la vigencia de la sesión y la opción **Salir**. Guardá el trabajo antes de salir: una sesión puede vencer o ser desactivada.

La administración de clases exige credenciales y permisos específicos: consultar [Acceso y clases](acceso.md). Las operaciones de administración no están disponibles para alumnos.

## 2. Comenzar y abrir proyectos

1. Elegí **Archivo → Nuevo proyecto** y seleccioná los componentes y el paquete de propiedades.
2. También podés abrir un caso desde **Ejemplos** o retomar un trabajo desde **Archivo → Abrir biblioteca en la nube…**.
3. Pulsá **Guardar en nube** en la barra. Si es tu primer guardado, ingresá con tu alias y clave de alumno o creá una identidad dentro de la clase. Los cambios posteriores se guardan automáticamente.
4. Desde **Archivo** y **Gráficas**, exportá las tablas, las imágenes o el PDF que necesites para el informe. Administración puede consultar trabajos por clase y descargar una copia JSON de respaldo desde **Archivo**. El nombre de esa copia se arma con el título del proyecto.

Cuando abrís un proyecto, SimProX recupera la última corrida DWSIM si se guardó con él. Los proyectos anteriores pueden abrirse y requieren un cálculo si todavía no tienen una corrida guardada. Si cambiás condiciones físicas, los resultados anteriores dejan de representar el estado actual y deben recalcularse.

### Elegir la apariencia

En la barra superior del editor, abrí **Apariencia** y elegí **Claro original**, **Oscuro original**, **Papel cálido** o **Petróleo**. La aplicación recuerda la última selección en ese navegador o instalación de Desktop.

### Vista Simple y vista Avanzada

SimProX tiene **dos niveles de uso**. El interruptor **Simple | Avanzado** de la cabecera (o **Alt + Mayús + V**) muestra siempre las dos opciones y resalta la activa. Cambiar de vista conserva el proyecto, el zoom y la corrida vigente; el motor y los resultados son los mismos.

- **Simple** es el primer nivel, pensado para empezar y para el aula: menús Archivo, Ejemplos y Ayuda, y los botones **＋ Equipos y corrientes**, **Calcular**, **Explorar**, **Balances** y **Gráficas**. Cada equipo se especifica de una sola forma, la habitual. **Explorar proceso** pide predecir antes de mostrar el resultado.
- **Avanzado** es el editor completo y agrega mucho más: menús Proyecto, Simulación, Diagrama, Ver y Herramientas; régimen dinámico; bloques lógicos Ajuste y Especificación; **modos de especificación** y caídas de presión de los equipos (sección 3); corriente de energía en bomba, compresor y expansor; opciones completas de Gráficas; ficha, rótulo y reporte PDF; paneles acoplables y temas extra.

La lista completa, área por área y equipo por equipo, está en [Modo Simple y modo Avanzado](modos-simple-avanzado.md).

Un equipo que usa un modo avanzado sigue calculándose en Simple, pero su ficha muestra el aviso «Este equipo usa opciones avanzadas». Para ver o cambiar esas opciones, pasá a Avanzado.

### Abrir la ayuda

En Desktop, **F1** y **Ayuda → Manual de usuario · F1** abren la guía breve incluida con la aplicación. En Online, **Ayuda → Manual de uso** abre esta wiki. La guía local de Desktop está disponible sin conexión.

### Arranque y guardado en Desktop

La bienvenida de Online y Desktop muestra el PFD al centro y seis bocetos animados: cinética, balance de materia, intercambio térmico, equilibrio líquido-vapor, separación flash y recirculación. La marca se arma a partir del monograma Σ/X; sobre petróleo, Σ y Pro van en óxido e im y X en blanco. El ajuste de movimiento reducido mantiene los bocetos estáticos. [Ver la galería](https://sim.lemeit.ar/identidad.html).

SimProX Desktop es una aplicación Tauri en desarrollo que usa el motor local. En la versión **0.54.30-alpha.3**, el disquete, **Ctrl + S** y **Archivo → Guardar copia de proyecto (.sim)…** abren el selector del sistema. Confirmá nombre y carpeta. El aviso posterior indica la ruta escrita. Si cancelás, podés seguir trabajando en el proyecto.

En Debian 12 (amd64), el paquete se llama `simprox`. Instalá el archivo descargado con `sudo apt install ./simprox_0.54.30~alpha.3_amd64.deb`. Si está instalado el piloto `sim-desktop`, APT lo reemplaza. [Guía de instalación y configuración](https://github.com/lemeit/lemeit-sim/blob/main/desktop/README.md).

La copia `.sim` conserva el diagrama, la configuración de Gráficas y la última corrida válida, cuando existe. **Archivo → Abrir proyecto…** admite `.sim` y los archivos `.json` de Online. **Biblioteca local…** guarda dentro de Desktop en el equipo actual y **Recuperar borrador local** retoma el último borrador.

| Dónde estás trabajando | Acción | Dónde queda |
| --- | --- | --- |
| Online | **Guardar en nube** | En la biblioteca de tu identidad de alumno |
| Online | **Descargar copia JSON** | En las descargas del navegador o en la ubicación elegida |
| Desktop | **Guardar copia de proyecto (.sim)…** | En la carpeta elegida en el selector nativo |
| Desktop | **Biblioteca local…** | En el almacenamiento local de Desktop |

[Guía de ejecución de Desktop](https://github.com/lemeit/lemeit-sim/tree/main/desktop).

## 3. Diagrama, equipos, corrientes y conexiones

La **biblioteca Equipos y corrientes** contiene los símbolos disponibles. Se pueden agregar al diagrama con clic o arrastre, mover los símbolos y conectar los extremos de las corrientes con los puertos del equipo. Cada conexión debe enlazar una corriente y una operación, no dos equipos directamente.

Seleccioná una corriente o un equipo para editar sus datos en **Propiedades**: caudal, temperatura, presión, composición, paquete o parámetros del equipo según corresponda. Los enlaces bajo cada objeto apuntan a los capítulos técnicos de esta wiki.

### Modos de especificación de los equipos (vista Avanzado)

Por defecto, cada equipo se especifica como siempre: temperatura de salida en calentadores y enfriadores, presión de salida en bomba, compresor, expansor y válvula, calor en el intercambiador, fracción en el divisor. En **Avanzado**, la ficha del equipo agrega una sección **Modo de cálculo** para elegir qué dato se fija y qué dato calcula el motor DWSIM.

| Equipo | Qué se puede especificar | Observación |
|---|---|---|
| Calentador y enfriador | Temperatura de salida (por defecto), calor agregado o retirado, aumento o descenso de temperatura, fracción de vapor de salida; caída de presión | La caída de presión vacía equivale a 0 kPa |
| Válvula | Presión de salida (por defecto), caída de presión, o coeficiente Kv y apertura (líquido) | |
| Divisor | Fracción hacia la salida 1, caudal másico o caudal molar de la salida 1 | La salida 2 recibe el resto. En una recirculación hay que usar la fracción |
| Mezclador | Presión de salida: la menor de las entradas (por defecto), mínima, promedio o máxima | |
| Bomba | Presión de salida (por defecto), aumento de presión o potencia requerida; corriente de energía opcional | La eficiencia se sigue indicando. La corriente de energía, en el conector inferior, muestra la potencia de eje |
| Compresor | Presión de salida, aumento de presión, relación de presiones o potencia requerida; camino adiabático o politrópico | Cada camino usa su eficiencia |
| Expansor | Presión de salida, caída de presión o potencia generada | Solo adiabático |
| Intercambiador | Calor intercambiado, temperatura de salida caliente o fría, o área y coeficiente global U; sentido del flujo; caída de presión por lado | El sentido del flujo solo cambia el resultado al especificar área y U |
| Reactores de conversión y de equilibrio | Temperatura de salida (por defecto), isotérmico o adiabático; caída de presión | El modo adiabático solo se ofrece en el reactor de conversión |
| Reactores CSTR y PFR cinéticos (0.64) | Reacción de ley de potencias: estequiometría, órdenes, A, Ea; volumen (CSTR) o longitud, diámetro y tubos (PFR); modo térmico | Calcula conversión, tiempo de residencia y calor. Ver [Cinética y dimensionamiento](cinetica-dimensionamiento-reactores.md). |
| Columnas shortcut y rigurosa (0.63) | Shortcut: componentes clave, recuperaciones, reflujo y presiones. Rigurosa: etapas, etapa de alimentación, especificación de condensador y reboiler y presiones | Salidas: destilado y fondo. La rigurosa con condensador parcial agrega vapor de cabeza. Ver [Destilación](destilacion-etapas-equilibrio.md). |

Los modos son campos opcionales: los proyectos guardados y la vista Simple no cambian. Se comprobaron con el motor DWSIM real y los resultados se leen en **Balances y corrientes**. Si el modo elegido es incompatible con las condiciones (por ejemplo, una presión de salida menor que la de entrada en una bomba), el diagnóstico lo indica antes de calcular. Siguen fuera de alcance el separador flash con temperatura o presión especificadas, las columnas con extracciones laterales, y los reactores con reacciones reversibles o múltiples.

Un dibujo coherente es condición necesaria, pero no suficiente, para obtener un cálculo físicamente válido. Consultá [Diagramas y conexiones](diagramas-conexiones.md) y [Grados de libertad](grados-libertad-especificaciones.md).

### Resultados junto al equipo

Después de un cálculo válido, el diagrama muestra en globos con línea guía **Qc** (carga del condensador) y **Qr** (carga del reboiler) para las columnas, y **X** (conversión, en porcentaje) para los reactores cinéticos. Los valores completos se consultan en **Balances y corrientes**. En la columna rigurosa con condensador parcial, conectá la corriente de vapor a la salida 3, en la cabeza de la columna.

## 4. Organizar el espacio de trabajo

En pantallas de escritorio, **Equipos y corrientes** y **Propiedades** pueden cambiar de lado y abrirse como paneles flotantes dentro de la página. Cuando un panel está flotante, arrastrá su **cabecera** para desplazarlo y utilizá **Acoplar** para regresarlo al editor. La distribución se puede ajustar acoplando los paneles en distintos bordes y cambiando sus tamaños. La distribución se conserva localmente en ese navegador, no dentro del JSON del proceso.

Los bordes laterales permiten ajustar el ancho de los paneles acoplados. **Balances y corrientes** puede separarse en otra ventana sincronizada mediante su icono **↗**, cambiar de altura arrastrando el borde superior, ocultarse y recuperarse desde **Ver**.

El **diagrama** puede ampliarse mediante **Solo diagrama**, separarse en otra ventana sincronizada mediante **Ver → Abrir diagrama en otra ventana** y mostrarse en pantalla completa. Las ventanas separadas requieren que el navegador permita ventanas emergentes. Los paneles flotantes internos no son ventanas independientes del sistema operativo.

En teléfonos o pantallas pequeñas se prioriza la disposición acoplada y adaptable: algunas funciones de flotación se desactivan para evitar superposiciones.

### Ajustes visuales y de navegación

- Arrastrá los separadores verticales para ajustar el ancho y el separador horizontal ↕ para repartir la altura entre paneles apilados en un mismo lateral. El doble clic centra este último; también admite teclado.
- La barra sigue el orden Archivo, Proyecto, Simulación, Diagrama, Vista y Herramientas en Online y Desktop. Al achicar la ventana, los grupos pasan a otra fila. Los paneles del área de trabajo se ajustan desde sus cabeceras o desde Ver.
- El selector claro/oscuro está en la cabecera y se comparte con acceso y administración. Los símbolos de equipos del diagrama son los de DWSIM; las corrientes de energía se distinguen por trazos.
- Los indicadores +/− abren o cierran detalles. Explorar proceso mantiene su tamaño y desplaza internamente ecuaciones y balances sin mover el lienzo.
- En el catálogo de compuestos aparecen favoritos, contador de coincidencias y Mostrar más; la búsqueda abarca el catálogo completo.

## 5. Modelos termodinámicos, composición y unidades

Elegí un modelo apropiado antes de calcular. Por ejemplo, **IAPWS-IF97** es adecuado para agua pura dentro de sus límites; mezclas como agua–etanol pueden requerir modelos de coeficientes de actividad y parámetros aplicables. Consultá [Modelos termodinámicos](modelos-termodinamicos.md).

Desde **Herramientas → Configuración** se puede cambiar la representación de unidades, manteniendo las condiciones físicas internas. La calculadora de unidades y composición ayuda a convertir caudales y fracciones. Distinguir base **másica** de **molar**, y presión **absoluta** de **manométrica**. Las estimaciones de gas ideal y presión parcial no sustituyen un cálculo de equilibrio.

Ver [Unidades y bases](unidades-bases-conversiones.md).

## 6. Comprobar y calcular

1. Completá las condiciones de alimentación y los parámetros de cada operación.
2. Usá **Herramientas → Diagnóstico del proyecto** para revisar especificaciones y conexiones. Corregí advertencias sobre puertos, datos incompletos o límites de operaciones.
3. En el pie, seleccioná explícitamente el motor **Windows** o **Debian** y comprobá su disponibilidad. Con motor fijado no hay conmutación automática. El modo Automático verifica disponibilidad antes de calcular, sin reenviar una solicitud incierta.
4. Pulsá **▶ Calcular** y verificá la luz de estado. La solicitud llega al gateway y luego al motor DWSIM seleccionado.
5. Consultá el panel de **Balances y corrientes**, el modelo, las temperaturas, presiones, caudales y los residuos de cada equipo.
6. Si el cálculo es válido, seleccioná **Explorar proceso…** para recorrer sus resultados, ecuaciones y balances sin volver a ejecutar DWSIM.

Si un motor no está disponible, todavía podés editar y guardar el proyecto, pero **no inventar resultados**. Un cálculo completado tampoco garantiza por sí solo que se eligió un buen modelo físico.

Ver [Diagnóstico y validación](diagnostico-validacion.md).

## 7. Exportar, comparar y documentar

Desde **Archivo → Exportar tablas** descargá corrientes y balances en **CSV** o **Excel**, o prepará el **Reporte PDF · diagrama y balances…** con tamaño A4/A3/Oficio y rótulo. Revisá las unidades de las columnas, porque las descargas pueden utilizar unidades canónicas diferentes de la representación elegida para la pantalla.

Para una práctica reproducible conservá el proyecto en la biblioteca, la fecha, el motor seleccionado, las condiciones, el paquete termodinámico, los resultados y las advertencias. Se recomienda contrastar balances de materia y energía por componente y por equipo. Ver [Reproducibilidad e informes](reproducibilidad-informes.md).

## 8. Ejercicios y ayuda contextual

Los ejemplos sirven como casos de estudio: mezcla, operaciones térmicas, divisor, mezclas multicomponentes, reactores, flash, bomba/válvula e intercambiador. La guía de ejercicios del portal contiene los resultados documentados por caso; se accede desde **Ejemplos** y permite volver al editor sin sustituir el proyecto.

En el diagrama se pueden agregar anotaciones editables; el editor de proyecto reúne actividad, notas y datos de informe. El **Ejemplo 13** incluye una actividad de predicción y comparación de temperaturas que se inicia desde el inspector del intercambiador cuando está cargado el ejemplo. Sus valores históricos se distinguen de los resultados nuevos del motor.

Ruta sugerida para estudiar: [Fundamentos de corrientes](fundamentos-corrientes-balances.md) → [Energía](energia-operaciones-termicas.md) → [Bombas y válvulas](bombas-valvulas-presion.md) → [Flash](equilibrio-fases-flash.md) → [Prácticas integradoras](practicas-integradoras.md).

## 9. Problemas frecuentes

| Situación | Qué revisar |
|---|---|
| No se puede calcular | Motor seleccionado, conexión, sesión válida y diagnóstico de parámetros |
| Faltan resultados después de un cambio | Recalcular el proyecto; se invalidaron los resultados previos |
| No se ve una ventana separada | Permisos de ventanas emergentes en el navegador |
| Se perdió un panel flotante de vista | Recuperarlo desde **Ver → Paneles** o volver a acoplarlo |
| La composición no cierra | Suma de fracciones, base másica/molar y conversiones |
| El motor responde pero el cálculo falla | Datos de equipo, conexiones, paquete de propiedades y validación |

Para problemas de acceso: [Acceso y clases](acceso.md). Para los límites y la interpretación científica: [Diagnóstico y validación](diagnostico-validacion.md).

## 10. Interpretación energética del intercambiador

Un intercambiador puede transferir aproximadamente **40 kW entre sus dos circuitos** y, al mismo tiempo, tener un cambio neto de entalpía global cercano a cero. Este último valor **no significa ausencia de intercambio térmico**. Antes de informar una potencia, distinguí calor cedido por el lado caliente, recibido por el frío y residuo global.

La corrección de etiquetas y columnas está integrada desde 0.47.5. Comprobá la versión efectiva en Ayuda → Acerca de y contrastá los lados mediante entalpías y caudales.

## 11. Dinámica y Gráficas

1. Abrí **Ejemplos → 20**. El proyecto abre en **Dinámico**. Comprobá que el motor tenga capacidad dinámica y revisá duración y paso desde **Configuración dinámica**.
2. Pulsá **Calcular**. DWSIM integra el circuito de agua con tanque y dos válvulas. **Gráficas** abre con el nivel frente al tiempo. El Ejemplo 15 sigue en régimen estacionario.
3. En **Ver → Gráficas** podés volver al panel, cambiar las variables XY y añadir una segunda curva. Si las unidades de Y difieren, la segunda curva usa el eje derecho. Podés ajustar las escalas por separado.
4. Ajustá el subtítulo, la paleta, el color, la representación y el grosor de cada serie. El proyecto guarda el formato, la selección de variables y la última corrida de DWSIM. Al retomarlo, podés volver a ver la curva y las muestras. Exportá SVG, PNG o JPG para un informe y CSV para usar los datos en una planilla.

La comprobación con DWSIM en Windows y Debian registró 121 muestras en 600 s, con paso de 5 s, nivel final de aproximadamente 0,333 m y descarga final de aproximadamente 10 kg/s. El modelo didáctico del tanque tiene su propio cálculo y reproducción temporal. Ante un fallo de DWSIM, el simulador informa el error. Consultá la [guía de Gráficas](https://github.com/lemeit/lemeit-sim/blob/main/docs/graficas-cientificas.md) y el [registro del Ejemplo 20](https://github.com/lemeit/lemeit-sim/blob/main/docs/ejemplo-20-tanque-dinamico-dwsim.md).

## 12. Alcance y fuentes

El cálculo general del PFD es estacionario; la dinámica del tanque es un módulo específico experimental, no un integrador de cualquier diagrama. El gateway incluye un primer soporte de recirculación simple; los Ejemplos 17–19 requieren todavía validación cruzada y pruebas de convergencia antes de considerarse consolidados. Los Ejemplos 21 y 22 usan las columnas shortcut y rigurosa. El Ejemplo 23 compara un CSTR y un PFR cinéticos; los Ejemplos 24 y 25 usan cada uno por separado. El reactor de polimerización no está en la paleta desde la versión 0.68.0 ([implementación futura](reactor-polimerizacion-futuro.md)). El catálogo de SimProX cubre un conjunto de las operaciones de DWSIM.

**Documentación fuente:** [Repositorio SimProX](https://github.com/lemeit/lemeit-sim) · [DWSIM: tutoriales oficiales](https://dwsim.org/tutorials/en/index.html). Esta guía es documentación propia de SimProX, no una traducción oficial de DWSIM.
