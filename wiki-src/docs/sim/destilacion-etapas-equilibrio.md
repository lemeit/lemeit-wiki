# Destilación y separación por etapas

**Nivel intermedio · Capítulo 13.** Un separador flash y una columna de destilación no son equivalentes. El primero distribuye fases para un estado de equilibrio; la columna permite múltiples contactos vapor–líquido, con reflujo, condensador, rehervidor y especificaciones de diseño.

[Equilibrio de fases y flash](equilibrio-fases-flash.md) · [Modelos termodinámicos](modelos-termodinamicos.md)

## 1. Una etapa de equilibrio

Para un sistema binario idealizado escribimos:

\[
y_i=K_i x_i
\]

donde \(x_i\) y \(y_i\) son fracciones molares en las fases líquida y vapor, y \(K_i\) depende de la temperatura, presión y modelo de propiedades. En una mezcla real como agua–etanol, el modelo NRTL puede ser más pertinente que la idealidad, dentro de su dominio de parámetros.

La condición de equilibrio **no implica** que ambas fases tengan igual composición. Una separación útil exige una diferencia de volatilidades.

## 2. Balance de una columna

Tomamos el conjunto de columna, condensador y rehervidor como un único volumen de control, con una alimentación \(F\), destilado \(D\) y fondos \(B\). En régimen estacionario:

\[
F=D+B
\]

\[
Fz_i=Dx_{D,i}+Bx_{B,i}
\]

Estas ecuaciones relacionan caudales y composiciones, pero **no** determinan por sí mismas el número de etapas, el reflujo, el consumo térmico ni la ubicación de la alimentación.

## 3. Ejemplo de balance binario resuelto

Se alimentan **100 kmol/h**, con fracción molar del componente más volátil \(z_F=0{,}40\). Se desea obtener destilado \(x_D=0{,}90\) y fondos \(x_B=0{,}10\). Estos valores son **especificaciones de un ejercicio de balances**, no resultados de una columna calculada.

\[
D+B=100
\]

\[
0{,}40(100)=0{,}90D+0{,}10B
\]

Sustituimos \(B=100-D\):

\[
40=0{,}9D+0{,}1(100-D)=0{,}8D+10
\]

Por tanto **D = 37,5 kmol/h** y **B = 62,5 kmol/h**. La comprobación del componente más volátil es \(33{,}75+6{,}25=40\ \mathrm{kmol/h}\).

**Advertencia:** este cierre no demuestra que una columna física alcance esas purezas; todavía faltan el equilibrio de fases, las etapas y las cargas térmicas.

## 4. Variables de operación

- **Relación de reflujo:** cambia la circulación interna y habitualmente el compromiso entre separación y energía.
- **Número de etapas:** influye en la separación alcanzable.
- **Presión:** altera el equilibrio y las temperaturas.
- **Condición y posición de alimentación:** afectan los perfiles internos.
- **Condenser y rehervidor:** establecen intercambios térmicos que deben calcularse y verificarse.

Cuando se especifican demasiadas variables independientes, la columna puede estar sobreespecificada; cuando faltan, el sistema queda indeterminado.

## 5. Columnas en SimProX (desde la versión 0.63)

El Ejemplo 11 es un **flash de una etapa**, no una destilación por múltiples etapas. Para columnas, SimProX ofrece dos equipos en el grupo **Separación y almacenamiento** de la paleta: la columna **shortcut** y la columna **rigurosa**. Ambos reciben una alimentación y entregan **destilado** (salida 1) y **fondo** (salida 2). En la rigurosa, el condensador parcial agrega una **salida 3 de vapor de cabeza**. El puerto se dibuja sobre el tubo superior. Las corrientes de energía del condensador y del reboiler las crea el simulador por dentro.

| | Columna shortcut (Fenske–Underwood–Gilliland) | Columna rigurosa (etapa por etapa) |
|---|---|---|
| Para qué sirve | **Dimensionar**: cuántas etapas y qué reflujo mínimo hacen falta | **Verificar** una columna dada: qué pureza y qué perfiles resultan |
| Datos | Componentes clave ligero y pesado, fracción del ligero en el fondo, fracción del pesado en el destilado, relación de reflujo, presiones, condensador total o parcial | Número de etapas (4 a 100), etapa de alimentación, especificación del condensador (reflujo o caudal de destilado), del reboiler (caudal de fondo o carga térmica) y presiones |
| Resultados | Reflujo mínimo, etapas mínimas y reales, etapa óptima de alimentación, cargas del condensador y del reboiler | Cargas, temperaturas de cabeza y fondo, **perfil de temperatura por etapa** y composiciones de ambas salidas |
| Costo de cálculo | Muy bajo | Mayor, pero sigue siendo de segundos |

**Cómo se hace.** El conector del motor no expone estas opciones, así que SimProX arma la columna, exporta el proceso, completa en el archivo los datos de la columna y lo vuelve a cargar en DWSIM. Para quien usa el simulador no hay pasos extra, pero el cálculo requiere un gateway actualizado.

### Ejemplo 21 · Columna shortcut benceno–tolueno

Alimentación de 1 kg/s con 50 % molar de benceno y 50 % de tolueno, a 80 °C y 101,325 kPa; Peng-Robinson. Se pide que el fondo conserve solo 1 % del benceno (clave ligera) y el destilado solo 1 % del tolueno (clave pesada), con relación de reflujo 2 y condensador total a 101,325 kPa.

| Resultado | Valor |
|---|---|
| Destilado | 0,45963 kg/s a 79,87 °C |
| Fondo | 0,54037 kg/s a 110,20 °C |
| Reflujo mínimo | 1,1526 (el reflujo 2 es mayor, como exige el método) |
| Etapas mínimas / reales | 9,51 / 16,05 |
| Etapa óptima de alimentación | 8,02 |
| Condensador / reboiler | 535,25 kW / 565,48 kW |

**Contraste a mano.** Con la ecuación de Fenske y las presiones de vapor de Antoine para una volatilidad relativa media se obtienen unas 10,15 etapas mínimas, un 6 % por encima de las 9,51 del motor, diferencia razonable porque el motor usa volatilidades del modelo Peng-Robinson. Si se **intercambian** las claves ligera y pesada, el motor devuelve valores negativos sin sentido físico y SimProX lo rechaza con un mensaje; un reflujo menor que el mínimo también se informa.

### Ejemplo 22 · Columna rigurosa benceno–tolueno

Misma alimentación. Columna de 20 etapas (condensador y reboiler incluidos), alimentación en la etapa 10, condensador total, reflujo 2 y caudal de fondo de 5,8737 mol/s, con 101,325 kPa en ambos extremos.

| Resultado | Valor |
|---|---|
| Destilado | 0,45966 kg/s a 79,87 °C, 98,96 % de benceno |
| Fondo | 0,54034 kg/s a 110,19 °C, 98,96 % de tolueno |
| Condensador / reboiler | 535,30 kW / 565,52 kW |
| Balance de energía | 565,52 − 535,30 = 30,22 kW, igual al calor neto que gana el fluido |

La pureza del diseño shortcut era 99 %, y la columna rigurosa de 20 etapas llega a 98,96 %: el método corto y el cálculo etapa por etapa son coherentes. Variando el número de etapas con la alimentación en el centro, la pureza del destilado resulta 97,54 % con 16 etapas, 98,38 % con 18, 98,96 % con 20 y 99,34 % con 22.

**Alcance.** El Ejemplo 22 usa condensador total y dos productos. Desde Online 0.65.0, la columna rigurosa admite condensador parcial con caudal de vapor especificado, eficiencia de etapa de Murphree y subenfriamiento con condensador total. Las extracciones laterales y los rehervidores intermedios quedan fuera de este modelo. No se pueden fijar a la vez el caudal de destilado y el de fondo (la columna quedaría sobreespecificada) y SimProX lo rechaza. Si la columna no converge, lo informa y conviene revisar las etapas, el reflujo y el caudal de fondo. Los resultados son de modelo, no mediciones.

## 6. Actividad de diseño

Con los datos del ejemplo, cambiar \(x_D\) a 0,95 manteniendo \(F=100\), \(z_F=0,40\) y \(x_B=0,10\). Calcular \(D\) y \(B\) solo por balances; luego debatir por qué una pureza mayor podría aumentar las exigencias de separación y energía.

**Resultado analítico:** \(D=(40-10)/(0{,}95-0{,}10)=35{,}2941\ \mathrm{kmol/h}\) y \(B=64{,}7059\ \mathrm{kmol/h}\). No confundir con una simulación rigurosa.

**Referencia conceptual:** [DWSIM — Intermediate Tutorials: Distillation Column](https://dwsim.org/tutorials/en/intermediate/index.html). Guía original con cálculos de balances independientes del motor.
