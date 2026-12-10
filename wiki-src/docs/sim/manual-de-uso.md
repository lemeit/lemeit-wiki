# Manual de uso de SimProX

Esta es la **guía operativa central** de [SimProX · Simulación de procesos](https://sim.lemeit.ar/). Se actualiza junto con la aplicación. Para los fundamentos científicos, ejercicios y modelos, consultá los [16 capítulos de la wiki](ruta-de-aprendizaje.md). Para enseñar con un ejemplo, abrí la biblioteca de **ejemplos** desde el menú *Ejemplos* del simulador.

SimProX es un editor web para preparar diagramas estacionarios y estudiar la dinámica de tanque mediante DWSIM o un modelo didáctico independiente. **No es la versión de escritorio de DWSIM**, ni incluye todas sus operaciones. Los resultados de cálculo son predicciones de modelos y no equivalen a una validación experimental.

## Capítulos del manual

<div class="grid cards" markdown>

-   :material-login:{ .lg } **[Entrar, abrir y guardar proyectos](manual/proyectos.md)**

    Ingreso, nuevo proyecto, ejemplos, guardado en nube, apariencia, vistas Simple y Avanzado, ayuda.

-   :material-sitemap-outline:{ .lg } **[Diagrama, equipos y conexiones](manual/diagrama-y-equipos.md)**

    Biblioteca de equipos, propiedades, modos de especificación y resultados junto al equipo.

-   :material-view-dashboard-outline:{ .lg } **[Organizar el espacio de trabajo](manual/espacio-de-trabajo.md)**

    Paneles acoplables y flotantes, ventanas separadas, barra y ajustes visuales.

-   :material-flask-outline:{ .lg } **[Termodinámica, composición y unidades](manual/termodinamica-y-unidades.md)**

    Elección del modelo, configuración de unidades, bases másica y molar.

-   :material-play-circle-outline:{ .lg } **[Comprobar, calcular e interpretar](manual/calcular.md)**

    Diagnóstico, motor, cálculo, Explorar proceso y lectura energética del intercambiador.

-   :material-file-export-outline:{ .lg } **[Exportar, comparar y documentar](manual/exportar-e-informes.md)**

    CSV, Excel, reporte PDF y prácticas reproducibles.

-   :material-chart-bell-curve-cumulative:{ .lg } **[Dinámica y Gráficas](manual/dinamica-y-graficas.md)**

    Ejemplo 20 de tanque dinámico, dos curvas, ejes y exportación de gráficas.

-   :material-pencil-box-outline:{ .lg } **[Ejercicios y ayuda contextual](manual/ejercicios.md)**

    Ejemplos como casos de estudio, anotaciones y actividades de predicción.

-   :material-lifebuoy:{ .lg } **[Problemas frecuentes](manual/problemas-frecuentes.md)**

    Qué revisar cuando no calcula, faltan resultados o no cierra la composición.

-   :material-monitor-arrow-down:{ .lg } **[SimProX Desktop](desktop.md)**

    Instalación en Windows y Debian, guardado `.sim` y biblioteca local.

</div>

## Alcance y fuentes

El cálculo general del PFD es estacionario; la dinámica del tanque es un módulo específico experimental, no un integrador de cualquier diagrama. El gateway incluye un primer soporte de recirculación simple; los Ejemplos 17–19 requieren todavía validación cruzada y pruebas de convergencia antes de considerarse consolidados. Los Ejemplos 21 y 22 usan las columnas shortcut y rigurosa. El Ejemplo 23 compara un CSTR y un PFR cinéticos; los Ejemplos 24 y 25 usan cada uno por separado. El reactor de polimerización no está en la paleta desde la versión 0.68.0 ([implementación futura](reactor-polimerizacion-futuro.md)). El catálogo de SimProX cubre un conjunto de las operaciones de DWSIM.

**Documentación fuente:** [Repositorio SimProX](https://github.com/lemeit/lemeit-sim) · [DWSIM: tutoriales oficiales](https://dwsim.org/tutorials/en/index.html). Esta guía es documentación propia de SimProX, no una traducción oficial de DWSIM.

<script>
/* Los enlaces viejos apuntaban a secciones de este manual cuando era una sola
   página (por ejemplo #6-comprobar-y-calcular). Se redirigen al capítulo nuevo. */
(function () {
  var map = {
    "1-entrar-al-portal": "manual/proyectos/#entrar-al-portal",
    "2-comenzar-y-abrir-proyectos": "manual/proyectos/#comenzar-y-abrir-proyectos",
    "elegir-la-apariencia": "manual/proyectos/#elegir-la-apariencia",
    "vista-simple-y-vista-avanzada": "manual/proyectos/#vista-simple-y-vista-avanzada",
    "abrir-la-ayuda": "manual/proyectos/#abrir-la-ayuda",
    "arranque-y-guardado-en-desktop": "desktop/",
    "3-diagrama-equipos-corrientes-y-conexiones": "manual/diagrama-y-equipos/",
    "modos-de-especificacion-de-los-equipos-vista-avanzado": "manual/diagrama-y-equipos/#modos-de-especificacion-de-los-equipos-vista-avanzado",
    "resultados-junto-al-equipo": "manual/diagrama-y-equipos/#resultados-junto-al-equipo",
    "4-organizar-el-espacio-de-trabajo": "manual/espacio-de-trabajo/",
    "ajustes-visuales-y-de-navegacion": "manual/espacio-de-trabajo/#ajustes-visuales-y-de-navegacion",
    "5-modelos-termodinamicos-composicion-y-unidades": "manual/termodinamica-y-unidades/",
    "6-comprobar-y-calcular": "manual/calcular/",
    "7-exportar-comparar-y-documentar": "manual/exportar-e-informes/",
    "8-ejercicios-y-ayuda-contextual": "manual/ejercicios/",
    "9-problemas-frecuentes": "manual/problemas-frecuentes/",
    "10-interpretacion-energetica-del-intercambiador": "manual/calcular/#interpretacion-energetica-del-intercambiador",
    "11-dinamica-y-graficas": "manual/dinamica-y-graficas/",
    "12-alcance-y-fuentes": "manual-de-uso/#alcance-y-fuentes"
  };
  var h = decodeURIComponent(location.hash.slice(1));
  if (h && map[h]) location.replace(new URL("../" + map[h], location.href.split("#")[0]).href);
})();
</script>
