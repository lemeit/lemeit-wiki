# Reactor de polimerización · implementación futura

Estado: **retirado de la paleta desde SimProX Online 0.68.0**. No forma parte del editor hasta que tenga cálculo. Esta página registra qué ofrece DWSIM, por qué quedó pendiente y qué haría falta para incorporarlo.

## Qué pasó

El reactor de polimerización aparecía en el grupo **Reacción** de la paleta, pero solo se podía dibujar: SimProX no lo calculaba y, si estaba en el diagrama, pedía quitarlo antes de calcular. Para no confundir en clase, desde la versión 0.68.0 ya no está en la paleta, en **＋ Equipos y corrientes** ni en el selector del diagrama.

Los proyectos guardados que lo tienen **siguen abriendo**: el equipo se dibuja con el mismo símbolo y el inspector avisa que fue retirado y que hay que quitarlo para calcular el resto del proceso.

## Qué ofrece DWSIM 10.2.15

El motor que usa SimProX incluye un reactor de polimerización propio (objeto `Polymerization`), distinto de los reactores de conversión, equilibrio, CSTR y PFR:

| Aspecto | Qué pide o calcula DWSIM |
|---|---|
| Mecanismo | Polimerización por radicales libres (iniciación, propagación, terminación por combinación y por desproporción, transferencia de cadena al monómero y al solvente) |
| Modelo | CSTR isotérmico resuelto por el **método de los momentos**; DWSIM también trae variantes de copolimerización (CSTR y PFR) y modelos de efecto gel |
| Compuestos | Monómero (y un segundo monómero en copolímeros), iniciador, solvente opcional y un **compuesto polímero** que no es un compuesto estándar de la base de datos |
| Cinética | Constantes de Arrhenius (A y Ea) para la descomposición del iniciador k<sub>d</sub>, la propagación k<sub>p</sub>, las terminaciones k<sub>tc</sub> y k<sub>td</sub> y las transferencias k<sub>tr,M</sub> y k<sub>tr,S</sub>, más la eficiencia del iniciador |
| Resultados | Conversión del monómero, velocidad de polimerización, calor de polimerización, masas molares promedio en número (M<sub>n</sub>) y en peso (M<sub>w</sub>), índice de polidispersidad (M<sub>w</sub>/M<sub>n</sub>) y, en copolímeros, la composición del copolímero |

## Por qué queda pendiente

1. **El polímero no es un compuesto del catálogo.** Hay que caracterizarlo (masa molar del monómero, distribución de masas molares) y SimProX hoy trabaja solo con los compuestos estándar de DWSIM.
2. **Muchos parámetros cinéticos.** Son al menos seis pares A–Ea más la eficiencia del iniciador; sin un conjunto de datos de referencia (por ejemplo, estireno o metacrilato de metilo con AIBN) el ejercicio no es reproducible en clase.
3. **Resultados distintos al resto.** M<sub>n</sub>, M<sub>w</sub> y polidispersidad no son propiedades de corriente que SimProX ya muestre; habría que sumarlas a Balances, al inspector y a los globos del diagrama.
4. **Validación.** Como con las columnas y los reactores cinéticos, cada equipo nuevo se contrasta con el motor real y con una solución analítica o publicada antes de entrar al editor.

## Qué haría falta para incorporarlo

- Elegir un caso de referencia publicado y calcularlo con DWSIM 10.2.15 (Windows y Debian).
- Completar el reactor en el archivo exportado de DWSIM desde el gateway, como se hace con los CSTR y PFR cinéticos.
- Una ficha con monómero, iniciador, solvente, volumen y parámetros cinéticos, probablemente solo en el modo Avanzado.
- Resultados de M<sub>n</sub>, M<sub>w</sub>, polidispersidad y conversión en Balances y en el diagrama, más un ejemplo con resolución paso a paso.

Mientras tanto, para estudiar reactores con cinética usá el CSTR y el PFR: ver [Cinética y dimensionamiento](cinetica-dimensionamiento-reactores.md), con los Ejemplos 23, 24 y 25.
