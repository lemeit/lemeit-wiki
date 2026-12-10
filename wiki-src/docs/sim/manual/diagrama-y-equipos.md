# Diagrama, equipos y conexiones

La **biblioteca Equipos y corrientes** contiene los símbolos disponibles. Se pueden agregar al diagrama con clic o arrastre, mover los símbolos y conectar los extremos de las corrientes con los puertos del equipo. Cada conexión debe enlazar una corriente y una operación, no dos equipos directamente.

Seleccioná una corriente o un equipo para editar sus datos en **Propiedades**: caudal, temperatura, presión, composición, paquete o parámetros del equipo según corresponda. Los enlaces bajo cada objeto apuntan a los capítulos técnicos de esta wiki.

## Modos de especificación de los equipos (vista Avanzado)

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
| Reactores CSTR y PFR cinéticos (0.64) | Reacción de ley de potencias: estequiometría, órdenes, A, Ea; volumen (CSTR) o longitud, diámetro y tubos (PFR); modo térmico | Calcula conversión, tiempo de residencia y calor. Ver [Cinética y dimensionamiento](../cinetica-dimensionamiento-reactores.md). |
| Columnas shortcut y rigurosa (0.63) | Shortcut: componentes clave, recuperaciones, reflujo y presiones. Rigurosa: etapas, etapa de alimentación, especificación de condensador y reboiler y presiones | Salidas: destilado y fondo. La rigurosa con condensador parcial agrega vapor de cabeza. Ver [Destilación](../destilacion-etapas-equilibrio.md). |

Los modos son campos opcionales: los proyectos guardados y la vista Simple no cambian. Se comprobaron con el motor DWSIM real y los resultados se leen en **Balances y corrientes**. Si el modo elegido es incompatible con las condiciones (por ejemplo, una presión de salida menor que la de entrada en una bomba), el diagnóstico lo indica antes de calcular. Siguen fuera de alcance el separador flash con temperatura o presión especificadas, las columnas con extracciones laterales, y los reactores con reacciones reversibles o múltiples.

Un dibujo coherente es condición necesaria, pero no suficiente, para obtener un cálculo físicamente válido. Consultá [Diagramas y conexiones](../diagramas-conexiones.md) y [Grados de libertad](../grados-libertad-especificaciones.md).

## Resultados junto al equipo

Después de un cálculo válido, el diagrama muestra en globos con línea guía **Qc** (carga del condensador) y **Qr** (carga del reboiler) para las columnas, y **X** (conversión, en porcentaje) para los reactores cinéticos. Los valores completos se consultan en **Balances y corrientes**. En la columna rigurosa con condensador parcial, conectá la corriente de vapor a la salida 3, en la cabeza de la columna.

---

[← Volver al manual de uso](../manual-de-uso.md)
