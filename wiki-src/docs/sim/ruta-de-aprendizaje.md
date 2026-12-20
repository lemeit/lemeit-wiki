# Ruta de aprendizaje

Comenzamos una serie de guías propias en español basada en conceptos de ingeniería química y vinculada a prácticas reproducibles del simulador. La serie comienza con [**Corrientes, estado termodinámico y balances**](fundamentos-corrientes-balances.md), y continúa con [**Grados de libertad y especificaciones**](grados-libertad-especificaciones.md), para distinguir datos independientes de resultados, elegir pares flash y reconocer errores de subespecificación y sobreespecificación. El [**capítulo 3: selección de modelos termodinámicos**](modelos-termodinamicos.md) compara IAPWS-IF97, NRTL, UNIQUAC, UNIFAC, Peng–Robinson y SRK con criterios de validez y prácticas. Cada capítulo contiene ejercicios en SimProX y referencias a los tutoriales oficiales de DWSIM. No se presenta como traducción oficial.

## Fundamentos (capítulos 01–11)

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

## Nivel intermedio (capítulos 12–17)

La serie continúa con seis capítulos **conceptuales y didácticos**. Varios temas requieren DWSIM de escritorio y aún no están implementados en el editor SimProX: no se confunde la explicación teórica con una función disponible.

| Capítulo | Contenido | Modalidad |
|---|---|---|
| [12](recirculaciones-convergencia.md) | Recirculaciones, corriente de corte y convergencia | Balance, iteración y ensayos de recirculación; validación física de los lazos aún en curso |
| [13](destilacion-etapas-equilibrio.md) | Destilación y balances de columna | Balance binario resuelto; columnas shortcut y rigurosa (ejemplos 21 y 22) |
| [14](cinetica-dimensionamiento-reactores.md) | Cinética, CSTR y PFR | Dimensionamiento analítico; CSTR y PFR cinéticos (ejemplo 23) |
| [15](sensibilidad-escenarios.md) | Derivadas, escenarios y comparación de modelos | Variaciones manuales de ejemplos disponibles |
| [16](reproducibilidad-informes.md) | Trazabilidad, evidencia y rúbrica de informes | Aplicable a los ejemplos disponibles |
| [17](modelos-ecuaciones-ejemplos.md) | Modelos termodinámicos: ecuaciones, deducción resumida y ejemplos calculados | Cálculos verificados con bibliotecas independientes; no son resultados de SimProX |

**Recorrido sugerido:** estudiar los capítulos 01–11, resolver los ejercicios de 12–14 de forma analítica y usar 15–16 para documentar prácticas reproducibles. Ningún ejemplo didáctico nuevo de esta ampliación se presenta como ejecución nueva del motor.

Los once capítulos forman una **primera serie introductoria completa**, no un manual exhaustivo del DWSIM de escritorio. Los ejercicios distinguen cálculos analíticos nuevos de resultados DWSIM documentados previamente.
