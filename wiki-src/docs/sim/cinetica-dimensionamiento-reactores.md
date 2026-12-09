# Cinética química y dimensionamiento de reactores

**Nivel intermedio · Capítulo 14.** Los reactores de conversión y equilibrio disponibles en SimProX sirven para explorar la estequiometría y el estado de salida, pero **no son modelos de cinética ni calculan por sí mismos el tamaño de un CSTR o PFR**. Para calcular la conversión a partir de la velocidad de reacción, SimProX incluye desde la versión 0.64 los reactores **CSTR y PFR cinéticos** (sección 5 bis).

[Reactores y estequiometría](reactores-estequiometria.md)

## 1. Tres preguntas diferentes

- **Estequiometría:** ¿qué especies se consumen y producen?
- **Equilibrio:** ¿cuál es la composición permitida por la termodinámica?
- **Cinética:** ¿a qué velocidad avanza la reacción y cuánto volumen o tiempo se requiere?

Una conversión fijada como entrada no explica qué volumen de reactor logra esa conversión. La composición de equilibrio tampoco proporciona necesariamente la velocidad.

## 2. Ejemplo de reacción de primer orden

Consideremos \(A\to B\), fase líquida con densidad y caudal volumétrico constantes. Sea \(-r_A=kC_A\), con \(k=0{,}20\ \mathrm{min^{-1}}\), y supongamos operación isotérmica.

Para un reactor tubular ideal de flujo pistón (PFR):

\[
V=\frac{\dot V}{k}\ln\left(\frac{1}{1-X}\right)
\]

Para un reactor de mezcla perfecta continuo (CSTR):

\[
V=\frac{\dot V X}{k(1-X)}
\]

Los modelos provienen del balance estacionario junto con la ley de velocidad y requieren sus hipótesis de mezcla y transporte.

## 3. Ejercicio resuelto: comparar volúmenes

Si el caudal volumétrico es \(\dot V=2\ \mathrm{m^3/min}\) y la conversión objetivo \(X=0{,}80\):

**PFR:**

\[
V=\frac{2}{0{,}20}\ln(5)=16{,}0944\ \mathrm{m^3}
\]

**CSTR:**

\[
V=\frac{2(0{,}80)}{0{,}20(0{,}20)}=40\ \mathrm{m^3}
\]

Este resultado es **analítico y didáctico**. No ha sido obtenido ni validado mediante SimProX. El PFR requiere menor volumen que el CSTR en este caso particular de cinética positiva de primer orden; no es una regla universal para todas las reacciones.

## 4. Efectos térmicos y selectividad

Cuando la velocidad depende de la temperatura, la ley de Arrhenius suele representarse como \(k(T)=A\exp[-E_a/(RT)]\). En reacciones exotérmicas, un aumento de temperatura puede acelerar la reacción y modificar el equilibrio; en reacciones múltiples la selectividad puede depender de la trayectoria térmica y de mezcla. Dimensionar sin balance energético puede producir errores grandes.

## 5. Qué permite practicar ahora

En los ejemplos **07 y 08** de SimProX se pueden comparar un reactor de conversión y uno de equilibrio según su contrato actual, con una reacción por equipo y salidas vapor/líquido. Registrar la composición calculada, el balance elemental y el resultado energético.

**No presentar** un valor de conversión especificado en esos reactores como predicción de cinética ni inferir volumen o tiempo de residencia a partir de él. Para eso están los reactores cinéticos de la sección siguiente.

## 5 bis. Reactores CSTR y PFR cinéticos (desde la versión 0.64)

En el grupo **Reacción** de la paleta, el **reactor de tanque agitado (CSTR)** y el **tubular (PFR)** calculan la conversión a partir de la cinética. Cada uno tiene una alimentación y una salida de materia; las corrientes de energía las crea el simulador.

**Ley de velocidad.** Potencias con Arrhenius: \(r=A\,e^{-E_a/RT}\prod_i C_i^{n_i}\), con \(C_i\) en mol/m³ y \(r\) en mol/(m³·s). Se indican:

| Dato | Detalle |
|---|---|
| Estequiometría y reactivo base | Coeficientes molares: reactivos negativos, productos positivos |
| Fase de reacción | Líquido o mezcla |
| Orden \(n_i\) de cada compuesto | 0 si no interviene; el agua en exceso suele ir en 0 |
| \(A\) y \(E_a\) | \(A\) tiene unidades de 1/s si el orden global es 1; \(E_a\) en kJ/mol |
| Tamaño | CSTR: volumen. PFR: longitud, diámetro interno y cantidad de tubos |
| Modo térmico | Isotérmico, adiabático o temperatura de salida especificada |

Los resultados son la **conversión** del reactivo base, el **tiempo de residencia** \(\tau\), el volumen, el calor aportado al fluido y la temperatura de salida.

### Ejemplo 23 · hidrólisis del acetato de etilo en un CSTR y un PFR

Reacción AcOEt + H₂O → EtOH + AcOH, en fase líquida con modelo NRTL, de primer orden en el éster (orden 0 en el agua). Cada reactor recibe 1 kg/s a 50 °C con 10 % másico de éster. Se toma \(k=A=0{,}001\ \mathrm{s^{-1}}\) con \(E_a=0\), operación isotérmica y 1 m³ de volumen en ambos (el PFR, de 0,5 m de diámetro y 5,093 m de longitud).

| | CSTR | PFR |
|---|---|---|
| Tiempo de residencia | 981,1 s | 984,6 s |
| Conversión del motor | 49,52 % | 62,55 % |
| Fórmula analítica | \(X=k\tau/(1+k\tau)=0{,}4952\) | \(X=1-e^{-k\tau}=0{,}6264\) |
| Calor aportado al fluido | 10,34 kW | 13,06 kW |

El CSTR coincide con la fórmula en cuatro cifras; el PFR difiere un 0,15 % porque el motor integra con la densidad real, que cambia a lo largo del tubo. **Conclusión:** con el mismo volumen y una reacción de orden positivo, el PFR convierte más, porque ninguna porción del fluido reacciona con la concentración baja de la salida; para igualar la conversión del PFR (\(k\tau\approx1{,}67\)) el CSTR necesitaría aproximadamente 1,7 veces más volumen.

**Otras comprobaciones hechas con el motor.** Con \(E_a=50\ \mathrm{kJ/mol}\) a 60 °C, el CSTR da 62,95 %, igual al cálculo con la constante de Arrhenius (\(k=1{,}75\cdot10^{-3}\ \mathrm{s^{-1}}\)). En modo adiabático, la reacción endotérmica enfría la corriente unos 2,6 K, lo que coincide con \(Q/(\dot m\,c_p)\).

**Límites.** Una sola reacción irreversible de ley de potencias, en fase líquida o mezcla. No incluye reacciones reversibles ni múltiples, catalizadores sólidos, expresiones cinéticas personalizadas ni pérdida de presión. Resultados de modelo, no mediciones.

**Cómo se hace.** Como en las columnas, SimProX completa la reacción cinética en el archivo exportado de DWSIM y lo recarga, sin modificar el motor. Requiere un gateway actualizado.

## 6. Actividades

1. Repetir el cálculo PFR y CSTR con \(X=0,50\). **Resultados:** PFR ≈ 6,9315 m³; CSTR = 10 m³.
2. Explicar por qué \(k\) debe tener unidades coherentes con el tiempo.
3. Identificar dos hipótesis que invalidan el ejemplo si el sistema real cambia mucho de volumen.
4. Diferenciar \(X\), rendimiento y selectividad en reacciones múltiples.

**Referencia:** [DWSIM — Reaction Systems](https://dwsim.org/tutorials/en/intermediate/index.html). Ejercicios y derivación originales; los reactores cinéticos de SimProX están descritos en la sección 5 bis.
