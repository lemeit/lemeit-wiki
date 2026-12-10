# SimProX · Simulación de procesos

![SimProX · Simulación de procesos](../assets/logos/simprox.svg){: width="360" }

[![sitio: sim.lemeit.ar](https://img.shields.io/badge/sitio-sim.lemeit.ar-009688?style=flat-square&labelColor=555555)](https://sim.lemeit.ar/)
[![código: lemeit-sim](https://img.shields.io/badge/c%C3%B3digo-lemeit--sim-009688?style=flat-square&labelColor=555555)](https://github.com/lemeit/lemeit-sim)

Simulador educativo de procesos con interfaz web en español y motor DWSIM 10.2.15. La versión disponible se puede consultar en Ayuda → Acerca de. La aplicación está publicada y continúa en desarrollo; no reproduce todo el editor de escritorio de DWSIM.

SimProX reúne Sim de simulación y Pro de procesos. Todo empieza con una pregunta que aparece al mirar un diagrama: ¿qué pasa si cambio algo? Esa pregunta le da sentido a la X de SimProX. Puede ser un caudal que decidís cambiar o un resultado que todavía no conocés. En el logotipo, la Σ se lee como S y recuerda el otro lado de la historia: sumar lo que entra y lo que sale para entender qué pasa en el proceso.

El paquete Debian y el comando se llaman `simprox`. El repositorio se llama `lemeit-sim`.

## Accesos y documentación

- [Ingresar al simulador](https://sim.lemeit.ar/online).
- [Acceso por clase y administración](acceso.md).
- [Manual de uso de SimProX](manual-de-uso.md) (esta wiki), [20 ejemplos del portal](https://sim.lemeit.ar/ejemplos.html) y [catálogo de equipos](https://sim.lemeit.ar/catalogo.html). Las páginas del portal requieren una sesión válida.
- [Índice técnico](https://github.com/lemeit/lemeit-sim/blob/main/docs/README.md), [historial](https://github.com/lemeit/lemeit-sim/blob/main/docs/CHANGELOG.md) y [comprobaciones](https://github.com/lemeit/lemeit-sim/blob/main/CHECKS.md).
- [Ficha docente](https://profe.lemeit.ar/projects/sim/).

## Ingreso y clases

Se ingresa en [sim.lemeit.ar/online](https://sim.lemeit.ar/online) con **usuario y clave**, en un único formulario: el servidor determina el rol. El alumnado usa su cuenta individual o el usuario y el código del curso; no hace falta correo. El pie muestra la clase, la vigencia y la opción Salir. La administración dispone de un panel privado para crear, consultar y desactivar accesos. Detalles en [Acceso y clases](acceso.md).

Los nuevos códigos de clases activas se pueden volver a copiar desde el panel, incluso después de recargar. Los anteriores a 0.17.0 siguen funcionando, pero no pueden recuperarse si no se conservaron. El acceso y los permisos se validan en servidor: cambiar una opción del formulario no concede rol administrativo.

**Estado de motores** es una consulta de disponibilidad para usuarios autenticados; **Administración de clases** requiere administrador. No hay botones remotos para encender o reiniciar equipos. Ver [guía de acceso](acceso.md).

## Novedades de la interfaz

- El selector **Apariencia** permite elegir Claro original, Oscuro original, Papel cálido o Petróleo.
- El interruptor **Simple | Avanzado** cambia entre una vista mínima para el aula y el editor completo. En Avanzado, calentadores, enfriadores, válvulas, divisores, mezcladores, bombas, compresores, expansores, intercambiadores y reactores permiten elegir qué dato se especifica y qué calcula el motor. Ver [modos de especificación](manual-de-uso.md#modos-de-especificacion-de-los-equipos-vista-avanzado) y la guía [Modo Simple y modo Avanzado](modos-simple-avanzado.md).
- La portada [sim.lemeit.ar](https://sim.lemeit.ar/) reúne Online, las descargas de Desktop y la [historia gráfica de versiones](https://sim.lemeit.ar/historia.html). El simulador en línea está en [sim.lemeit.ar/online](https://sim.lemeit.ar/online).
- Quien quiera ayudar al proyecto puede hacerlo con [un tecito](https://tecito.app/simprox).
- Desktop abre con un monograma animado y un PFD de flujo abierto. El editor se abre automáticamente al completar el arranque.

- Menús y barra por categorías (Archivo, Proyecto, Diagrama, Simulación y Vista), inserción por equipos y corrientes y paleta lateral.
- Diagramas con desplazamiento mediante Espacio + arrastre o rueda central; puertos de conexión visibles.
- Resultados separados en vistas de balances y corrientes, con paneles acoplables, flotantes o en ventana independiente.
- ▶ Calcular y **Explorar proceso…**: navegación didáctica de equipos y corrientes con ecuaciones, valores y balances. No vuelve a ejecutar DWSIM.
- Ficha de proyecto, actividad y anotaciones editables en el diagrama, reportes PDF A4/A3/Oficio y guardado de proyectos en nube por alumno.
- La distinción entre potencia térmica intercambiada y cierre energético está integrada desde 0.47.5.
- Barra con orden fijo y ajuste automático al ancho, controles +/−, tema claro/oscuro común y separadores mínimos entre paneles apilados.
- Catálogo de compuestos con favoritos, búsqueda completa y Mostrar más; explorador de proceso con altura estable.
- Ejemplo 20: dinámica de tanque con DWSIM comprobada en Windows y Debian (121 muestras por motor). Gráficas admite dos curvas, un segundo eje Y para unidades distintas, formato por serie y exportación SVG, PNG, JPG y CSV. Ver [manual de uso](manual-de-uso.md).

- Desktop 0.54.30-alpha.3 guarda copias `.sim` desde el selector del sistema. Online conserva la biblioteca en nube y la descarga JSON.
- La barra concentra **Calcular** junto a los controles de simulación. Las viñetas de exploración se pueden anclar al diagrama, mover y redimensionar.

## Fundamentos para aprender simulación

Comenzamos una serie de guías propias en español basada en conceptos de ingeniería química y vinculada a prácticas reproducibles del simulador. La serie comienza con [**Corrientes, estado termodinámico y balances**](fundamentos-corrientes-balances.md), y continúa con [**Grados de libertad y especificaciones**](grados-libertad-especificaciones.md), para distinguir datos independientes de resultados, elegir pares flash y reconocer errores de subespecificación y sobreespecificación. El [**capítulo 3: selección de modelos termodinámicos**](modelos-termodinamicos.md) compara IAPWS-IF97, NRTL, UNIQUAC, UNIFAC, Peng–Robinson y SRK con criterios de validez y prácticas. Cada capítulo contiene ejercicios en SimProX y referencias a los tutoriales oficiales de DWSIM. No se presenta como traducción oficial.

## Itinerario completo de fundamentos

| Capítulo | Tema | Práctica relacionada |
|---|---|---|
| [01](fundamentos-corrientes-balances.md) | Corrientes, estado y balances | Mezclador |
| [02](grados-libertad-especificaciones.md) | Grados de libertad y especificaciones | Divisor, calentador, bloques Ajuste y Especificación |
| [03](modelos-termodinamicos.md) | Selección termodinámica | Agua y agua–etanol |
| [04](equilibrio-fases-flash.md) | Equilibrio de fases y flash | Ejemplo 11 |
| [05](energia-operaciones-termicas.md) | Energía y operaciones térmicas | Ejemplos 01–03, 13 |
| [06](bombas-valvulas-presion.md) | Bombas, válvulas y presión | Ejemplo 12 |
| [07](reactores-estequiometria.md) | Reactores y estequiometría | Ejemplos 07–08 |
| [08](diagramas-conexiones.md) | Diagramas y conexiones | Mezclador y divisor |
| [09](unidades-bases-conversiones.md) | Unidades y composición | Agua–etanol |
| [10](diagnostico-validacion.md) | Diagnóstico y validación | Auditoría del flash |
| [11](practicas-integradoras.md) | Taller integrador y rúbrica | Biblioteca de ejemplos |

## Nivel intermedio: profundización de ingeniería

La serie continúa con cinco capítulos **conceptuales y didácticos**. Varios temas requieren DWSIM de escritorio y aún no están implementados en el editor SimProX: no se confunde la explicación teórica con una función disponible.

| Capítulo | Contenido | Modalidad |
|---|---|---|
| [12](recirculaciones-convergencia.md) | Recirculaciones, corriente de corte y convergencia | Balance, iteración y ensayos de recirculación; validación física de los lazos aún en curso |
| [13](destilacion-etapas-equilibrio.md) | Destilación y balances de columna | Balance binario resuelto; columnas shortcut y rigurosa (ejemplos 21 y 22) |
| [14](cinetica-dimensionamiento-reactores.md) | Cinética, CSTR y PFR | Dimensionamiento analítico; CSTR y PFR cinéticos (ejemplo 23) |
| [15](sensibilidad-escenarios.md) | Derivadas, escenarios y comparación de modelos | Variaciones manuales de ejemplos disponibles |
| [16](reproducibilidad-informes.md) | Trazabilidad, evidencia y rúbrica de informes | Aplicable a los ejemplos disponibles |

**Recorrido sugerido:** estudiar los capítulos 01–11, resolver los ejercicios de 12–14 de forma analítica y usar 15–16 para documentar prácticas reproducibles. Ningún ejemplo didáctico nuevo de esta ampliación se presenta como ejecución nueva del motor.

Los once capítulos forman una **primera serie introductoria completa**, no un manual exhaustivo del DWSIM de escritorio. Los ejercicios distinguen cálculos analíticos nuevos de resultados DWSIM documentados previamente.

## Qué permite estudiar

Corrientes de materia y energía; mezcladores, divisores, calentadores y enfriadores; separador flash vapor–líquido; bomba, compresor, expansor y válvula; intercambiador de dos corrientes; reactores de conversión y equilibrio dentro del alcance documentado. Los modos de especificación alternativos de estos equipos están en la vista Avanzado. El selector termodinámico y la composición se configuran por proyecto.

La biblioteca contiene casos introductorios y otros de recirculación en desarrollo; algunos requieren validación numérica adicional. Además dispone de conversión de unidades, bases másica/molar, exportaciones CSV/Excel y herramientas de revisión. La guía integrada permite volver al mismo proyecto. Los diálogos se cierran por botón, Escape o clic fuera.

El cálculo general es estacionario, con un módulo de dinámica de tanque específico en desarrollo. El gateway admite un primer modo de recirculación simple, con validación cruzada y convergencia aún pendientes para los ejercicios 17–19; no representa todos los métodos de DWSIM. Los Ejemplos 21 y 22 usan las columnas shortcut y rigurosa. El Ejemplo 23 compara reactores cinéticos CSTR y PFR, y los Ejemplos 24 y 25 los usan por separado (CSTR de segundo orden y PFR de primer orden). El reactor de polimerización salió de la paleta en la versión 0.68.0 y queda como [implementación futura](reactor-polimerizacion-futuro.md). El diagrama muestra las cargas Qc y Qr de las columnas y la conversión X de los reactores en globos con línea guía. Los resultados de los ejemplos son modelos calculados, no mediciones experimentales ni validación física independiente.

## Recorrido de trabajo

La referencia operativa para los controles de la aplicación, la organización de paneles y las exportaciones es el [manual de uso del simulador](manual-de-uso.md). Para temas científicos se utilizan los capítulos de fundamentos y el nivel intermedio.


1. Ingresar con el código de clase y comprobar la identidad en el pie.
2. Crear un proyecto con compuestos/modelo o abrir explícitamente un ejemplo.
3. Agregar equipos y corrientes, conectar puertos y completar condiciones.
4. Seleccionar manualmente Windows o Debian en el pie, comprobar disponibilidad y pulsar ▶ Calcular.
5. Revisar corrientes y balances, y explorar las ecuaciones del proceso con resultados vigentes.
6. Usar **Guardar en nube** con identidad de alumno y retomar desde **Mis proyectos en la nube**. Para el informe, exportar las tablas, las gráficas o el PDF.

Con motor fijado no hay cambio automático de motor; el modo Automático comprueba disponibilidad antes de calcular. Un servicio caído no impide preparar o guardar el proyecto en nube con una sesión válida, pero no se generan resultados sin cálculo. En la nube quedan el diagrama, las condiciones y el formato de Gráficas. Al abrir un proyecto, podés consultar los resultados de su última corrida DWSIM guardada. Exportá CSV para usar las muestras en una planilla.

## Disponibilidad del cálculo

En modo automático el editor elige solo el motor: primero el principal, luego el alternativo y, únicamente si ninguno responde, un motor de respaldo en la nube (al alumnado el pie le muestra solo «Motor habitual» o «Motor de respaldo»; si el respaldo estaba inactivo, el primer cálculo puede demorar unos segundos). Los administradores también pueden fijar un motor. Si ningún servicio está disponible, podés seguir preparando y guardando el proyecto. Consultá los detalles de infraestructura en la documentación técnica del repositorio.


## Identidad y licencias

La marca es **SimProX · Simulación de procesos**. El portal conserva su dominio y el repositorio conserva el nombre `lemeit-sim`.

El proyecto usa DWSIM y declara GPL-3.0-or-later; consultar atribuciones y condiciones en el repositorio. No es un producto oficial de DWSIM. Es distinto de [Bestiario · Seres Térmicos](https://profe.lemeit.ar/projects/simus/bestiario/).

## Identidad visual y bienvenida

La [galería de identidad](https://sim.lemeit.ar/identidad.html) reúne nueve muestras para superficies claras y oscuras, incluido el diseño histórico y el monograma Σ/X. La bienvenida de Online y Desktop muestra el mismo PFD, con bocetos de cinética, balance de materia, intercambio térmico, equilibrio líquido-vapor, separación flash y recirculación.
