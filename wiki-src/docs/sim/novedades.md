# Novedades de SimProX

Resumen de los cambios visibles en la interfaz. La versión instalada se consulta en **Ayuda → Acerca de**; el historial detallado está en el [CHANGELOG del repositorio](https://github.com/lemeit/lemeit-sim/blob/main/docs/CHANGELOG.md).

- El selector **Apariencia** permite elegir Claro original, Oscuro original, Papel cálido o Petróleo.
- El interruptor **Simple | Avanzado** cambia entre una vista mínima para el aula y el editor completo. En Avanzado, calentadores, enfriadores, válvulas, divisores, mezcladores, bombas, compresores, expansores, intercambiadores y reactores permiten elegir qué dato se especifica y qué calcula el motor. Ver [modos de especificación](manual/diagrama-y-equipos.md#modos-de-especificacion-de-los-equipos-vista-avanzado) y la guía [Modo Simple y modo Avanzado](modos-simple-avanzado.md).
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
