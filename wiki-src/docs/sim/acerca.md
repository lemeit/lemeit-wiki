# Acerca de SimProX

Simulador educativo de procesos con interfaz web en español y motor DWSIM 10.2.15. La versión disponible se puede consultar en Ayuda → Acerca de. La aplicación está publicada y continúa en desarrollo; no reproduce todo el editor de escritorio de DWSIM.

SimProX reúne Sim de simulación y Pro de procesos. Todo empieza con una pregunta que aparece al mirar un diagrama: ¿qué pasa si cambio algo? Esa pregunta le da sentido a la X de SimProX. Puede ser un caudal que decidís cambiar o un resultado que todavía no conocés. En el logotipo, la Σ se lee como S y recuerda el otro lado de la historia: sumar lo que entra y lo que sale para entender qué pasa en el proceso.

El paquete Debian y el comando se llaman `simprox`. El repositorio se llama `lemeit-sim`.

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
