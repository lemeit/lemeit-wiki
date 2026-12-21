# Modelos termodinámicos: ecuaciones y ejemplos

**Nivel intermedio · Capítulo 17.** El [capítulo 3](modelos-termodinamicos.md) enseña a *elegir* un paquete de propiedades. Este capítulo muestra **qué ecuaciones resuelve cada uno** de los 18 modelos que ofrece SimProX, de dónde salen (con una deducción resumida) y cómo se aplican en un cálculo concreto.

[Capítulo 3: selección de modelos](modelos-termodinamicos.md) · [Capítulo 4: equilibrio y flash](equilibrio-fases-flash.md) · [Ejemplos de SimProX](https://sim.lemeit.ar/ejemplos.html)

!!! info "Cómo se verificaron los números"
    Los ejemplos de las secciones 2 a 6 son **cálculos independientes**: se programaron las ecuaciones de este capítulo y se contrastaron con bibliotecas de referencia (`thermo`, `chemicals`, `iapws`, `CoolProp`, `feos` y `thermopack`), con los parámetros y constantes de esas bibliotecas. SimProX **no tiene parámetros propios**: todos los datos (constantes críticas, interacciones binarias, parámetros de grupos) salen de las bases internas de DWSIM 10.2.15, el motor que usa. Por eso un cálculo en SimProX con el mismo modelo **puede diferir en las últimas cifras**. En la [sección 8](#8-comparacion-con-simprox) se comparan estos números con lo que devolvió SimProX. Donde un valor viene de una biblioteca y no de una cuenta a mano, se aclara. La lista de modelos que ofrece SimProX y su comportamiento en una prueba de humo está en el [capítulo 3](modelos-termodinamicos.md).

## 1. Marco común: qué calcula un paquete de propiedades

En equilibrio líquido–vapor, cada componente tiene la misma fugacidad en las dos fases:

\[
\hat f_i^{V} = \hat f_i^{L}
\]

Hay dos maneras de expresar cada fugacidad, y de ahí salen las dos grandes familias de modelos:

- **Enfoque φ–φ** (ecuaciones de estado): las dos fases se describen con coeficientes de fugacidad \(\hat\varphi_i\):

\[
\hat\varphi_i^{V}\,y_i = \hat\varphi_i^{L}\,x_i
\quad\Rightarrow\quad
K_i=\frac{y_i}{x_i}=\frac{\hat\varphi_i^{L}}{\hat\varphi_i^{V}}
\]

- **Enfoque γ–φ** (modelos de actividad): el líquido se describe con coeficientes de actividad \(\gamma_i\) y el vapor con \(\hat\varphi_i^V\):

\[
y_i\,\hat\varphi_i^{V}P = x_i\,\gamma_i\,\varphi_i^{sat}P_i^{sat}\exp\!\left[\frac{v_i^{L}\,(P-P_i^{sat})}{RT}\right]
\]

A presión baja o moderada, el vapor se toma ideal y el factor de Poynting vale casi 1. Queda la **ley de Raoult modificada**:

\[
y_i P = x_i\,\gamma_i\,P_i^{sat}(T)
\quad\Rightarrow\quad
K_i=\frac{\gamma_i P_i^{sat}}{P}
\]

Con los \(K_i\) calculados, el *flash* se resuelve con la ecuación de **Rachford–Rice** (β es la fracción molar de vapor, como en el [capítulo 4](equilibrio-fases-flash.md)):

\[
\sum_i \frac{z_i\,(K_i-1)}{1+\beta\,(K_i-1)}=0
\]

La entalpía y la entropía se arman como **gas ideal más una corrección residual** (función de salida), y es el modelo el que aporta la parte residual:

\[
H = H^{gi}(T) + H^{R}(T,P,\mathbf{x}),\qquad S = S^{gi}(T,P,\mathbf{x}) + S^{R}(T,P,\mathbf{x})
\]

| Familia | Modelos de SimProX | Cómo describe el equilibrio |
|---|---|---|
| Ideal | Raoult's Law | \(\gamma_i=1\), vapor ideal |
| Coeficientes de actividad | Wilson, NRTL, UNIQUAC, UNIFAC, Modified UNIFAC (Dortmund), Modified UNIFAC (NIST) | γ–φ; \(\gamma_i\) sale de una energía de Gibbs de exceso |
| Ecuaciones de estado cúbicas | Soave-Redlich-Kwong, Peng-Robinson (PR), Peng-Robinson 1978 (PR78), Peng-Robinson / Lee-Kesler (PR/LK) | φ–φ |
| Otras ecuaciones de estado | Lee-Kesler-Plöcker, PC-SAFT | φ–φ |
| Correlaciones semiempíricas de \(K\) | Chao-Seader, Grayson-Streed | \(K_i=\gamma_i\,\nu_i/\hat\varphi_i^V\) |
| Formulaciones de referencia | Steam Tables (IAPWS-IF97), Seawater IAPWS-08, CoolProp | Ecuaciones propias de una sustancia (o del agua de mar) |

## 2. Ley de Raoult: la referencia ideal

**Supuestos:** el líquido es una solución ideal (todas las moléculas se «ven» igual) y el vapor es un gas ideal. Con eso la presión parcial de cada componente es su fracción líquida por su presión de vapor:

\[
y_iP=x_iP_i^{sat}(T),\qquad P_i^{sat}\ \text{por Antoine:}\ \log_{10}P_i^{sat}=A-\frac{B}{C+T}
\]

**Deducción resumida.** Si no hay interacciones diferentes entre moléculas distintas, el potencial químico en el líquido es \(\mu_i=\mu_i^{*}+RT\ln x_i\). Igualarlo al del vapor ideal da la ley de Raoult. Es exacto para especies muy parecidas y deja de serlo cuando hay polaridad, asociación o presiones altas.

**Ejemplo 1: benceno–tolueno, 50/50 molar, 80 °C.** Constantes de Antoine (mmHg, °C): benceno \(A=6{,}90565,\ B=1211{,}033,\ C=220{,}79\); tolueno \(A=6{,}95464,\ B=1344{,}8,\ C=219{,}482\).

1. \(P^{sat}_{benc}=10^{\,6{,}90565-1211{,}033/300{,}79}=757{,}7\ \text{mmHg}=101{,}0\ \text{kPa}\). \(P^{sat}_{tol}=291{,}2\ \text{mmHg}=38{,}8\ \text{kPa}\).
2. Presión de burbuja: \(P=0{,}5\cdot 101{,}0+0{,}5\cdot 38{,}8=\mathbf{69{,}9\ kPa}\).
3. Primer vapor: \(y_{benc}=0{,}5\cdot101{,}0/69{,}9=\mathbf{0{,}722}\).

Una biblioteca con correlaciones distintas (DIPPR) da 101,1 y 38,9 kPa: la diferencia es de 0,1 %. El modelo, entonces, predice un vapor más rico en benceno que el líquido, y eso es lo que se observa en el laboratorio.

## 3. Modelos de coeficientes de actividad

### 3.1 La energía de Gibbs de exceso

Todos parten de una expresión para la energía de Gibbs de exceso \(G^E\) (lo que le agrega la mezcla respecto de la solución ideal). El coeficiente de actividad sale por derivación:

\[
\ln\gamma_i=\left[\frac{\partial\,(nG^E/RT)}{\partial n_i}\right]_{T,P,n_{j\neq i}}
\]

Los modelos difieren en cómo expresan \(G^E\) en función de la composición. En todos hay parámetros binarios que se **ajustan a datos experimentales** (Wilson, NRTL, UNIQUAC) o se **estiman a partir de grupos funcionales** (UNIFAC y sus variantes). En todas las fórmulas de esta sección, \(T\) está en kelvin y \(x\) es fracción molar.

### 3.2 Wilson

**Idea:** composición local. Una molécula \(i\) no «ve» la composición global sino una composición local, enriquecida en las moléculas con las que interactúa más favorablemente. Con volúmenes molares \(v_i\) y energías de interacción \(\lambda_{ij}\):

\[
\frac{G^E}{RT}=-\sum_i x_i\ln\!\Big(\sum_j x_j\Lambda_{ij}\Big),\qquad
\Lambda_{ij}=\frac{v_j}{v_i}\exp\!\Big(-\frac{\lambda_{ij}-\lambda_{ii}}{RT}\Big)
\]

\[
\ln\gamma_i = 1-\ln\!\Big(\sum_j x_j\Lambda_{ij}\Big)-\sum_k\frac{x_k\Lambda_{ki}}{\sum_j x_j\Lambda_{kj}}
\]

**Alcance:** buena para sistemas polares y asociados completamente miscibles. **No predice separación líquido–líquido**, por eso no sirve para equilibrio líquido–líquido, y con hidrocarburos livianos (como metano–etano) da resultados poco adecuados.

### 3.3 NRTL

**Deducción resumida.** Renon y Prausnitz parten de la misma idea de composición local, pero agregan un parámetro de «no aleatoriedad» \(\alpha_{ij}\) que mide cuánto se desvía la mezcla del reparto al azar:

\[
\frac{x_{ji}}{x_{ii}}=\frac{x_j}{x_i}\,\exp(-\alpha_{ij}\tau_{ji}),\qquad
G_{ij}=\exp(-\alpha_{ij}\tau_{ij}),\qquad
\tau_{ij}=a_{ij}+\frac{b_{ij}}{T}
\]

\[
\ln\gamma_i=\frac{\sum_j x_j\tau_{ji}G_{ji}}{\sum_k x_kG_{ki}}
+\sum_j\frac{x_jG_{ij}}{\sum_k x_kG_{kj}}\left(\tau_{ij}-\frac{\sum_m x_m\tau_{mj}G_{mj}}{\sum_k x_kG_{kj}}\right)
\]

Para una mezcla binaria queda más manejable:

\[
\ln\gamma_1=x_2^2\left[\tau_{21}\left(\frac{G_{21}}{x_1+x_2G_{21}}\right)^2+\frac{\tau_{12}G_{12}}{(x_2+x_1G_{12})^2}\right]
\]

(\(\ln\gamma_2\) se obtiene intercambiando los subíndices 1 y 2.)

**Alcance:** necesita tres parámetros por par (\(\tau_{12}\), \(\tau_{21}\), \(\alpha\)) y, a diferencia de Wilson, **puede describir inmiscibilidad parcial**. Es la elección habitual para agua–alcoholes.

### 3.4 UNIQUAC

**Idea:** separa lo que se debe al **tamaño y la forma** de las moléculas (parte combinatorial) de lo que se debe a **las interacciones energéticas** (parte residual). Con \(r_i\) (volumen relativo), \(q_i\) (superficie relativa) y número de coordinación \(z=10\):

\[
\Phi_i=\frac{r_ix_i}{\sum_j r_jx_j},\qquad \theta_i=\frac{q_ix_i}{\sum_j q_jx_j},\qquad l_i=\frac z2(r_i-q_i)-(r_i-1)
\]

\[
\ln\gamma_i^{C}=\ln\frac{\Phi_i}{x_i}+\frac z2q_i\ln\frac{\theta_i}{\Phi_i}+l_i-\frac{\Phi_i}{x_i}\sum_jx_jl_j
\]

\[
\ln\gamma_i^{R}=q_i\left[1-\ln\!\Big(\sum_j\theta_j\tau_{ji}\Big)-\sum_j\frac{\theta_j\tau_{ij}}{\sum_k\theta_k\tau_{kj}}\right]
\]

y \(\ln\gamma_i=\ln\gamma_i^C+\ln\gamma_i^R\). Los parámetros ajustables son los \(\tau_{ij}=\exp(-\Delta u_{ij}/RT)\).

### 3.5 UNIFAC y sus modificaciones

**Idea:** en vez de ajustar parámetros de cada par de moléculas, se descompone cada molécula en **grupos funcionales** (CH₃, CH₂, OH, H₂O…) y se usan las interacciones entre grupos, que se reutilizan en todas las mezclas. El modelo conserva la parte combinatorial de UNIQUAC y reemplaza la residual por una suma sobre grupos:

\[
\ln\gamma_i^{R}=\sum_k\nu_k^{(i)}\left[\ln\Gamma_k-\ln\Gamma_k^{(i)}\right]
\]

\[
\ln\Gamma_k=Q_k\left[1-\ln\!\Big(\sum_m\Theta_m\Psi_{mk}\Big)-\sum_m\frac{\Theta_m\Psi_{km}}{\sum_n\Theta_n\Psi_{nm}}\right],\qquad
\Psi_{mn}=\exp\!\Big(-\frac{a_{mn}}{T}\Big)
\]

donde \(\nu_k^{(i)}\) es la cantidad de grupos \(k\) en la molécula \(i\), \(\Theta_m\) es la fracción de superficie del grupo \(m\) en la mezcla y \(\Gamma_k^{(i)}\) es lo mismo en la sustancia \(i\) pura.

**Modified UNIFAC (Dortmund)** cambia dos cosas: la parte combinatorial usa el exponente 3/4,

\[
\ln\gamma_i^{C}=1-V_i'+\ln V_i'-5q_i\left(1-\frac{V_i}{F_i}+\ln\frac{V_i}{F_i}\right),\qquad V_i'=\frac{r_i^{3/4}}{\sum_jx_jr_j^{3/4}}
\]

con \(V_i=r_i/\sum_jx_jr_j\) y \(F_i=q_i/\sum_jx_jq_j\), y las interacciones **dependen de la temperatura**: \(\Psi_{mn}=\exp\!\big[-(a_{mn}+b_{mn}T+c_{mn}T^2)/T\big]\). **Modified UNIFAC (NIST)** sigue esa forma con un banco de parámetros más amplio (89 grupos principales según la ayuda de DWSIM, ajustado con más tipos de datos).

**Alcance:** son predictivos, pero se estiman por grupos; no reemplazan a los datos. El UNIFAC original se limita a un intervalo de unos 275 a 425 K y no cubre bien sustancias supercríticas, polímeros ni electrolitos; las versiones modificadas amplían el rango.

### 3.6 Ejemplo 2: agua–etanol con los seis modelos de actividad

**Datos:** etanol (1) y agua (2), \(x_1=x_2=0{,}5\), \(T=351{,}15\ \text{K}\) (78 °C). Los parámetros de Wilson, NRTL y UNIQUAC son los de la biblioteca de referencia usada para el cálculo; los de UNIFAC, de las tablas publicadas de grupos.

**NRTL, paso a paso.** Con \(\tau_{12}=-0{,}0831\), \(\tau_{21}=1{,}7795\) y \(\alpha=0{,}2937\):

1. \(G_{12}=\exp(0{,}2937\cdot0{,}0831)=1{,}0247\); \(G_{21}=\exp(-0{,}2937\cdot1{,}7795)=0{,}5930\).
2. \(x_1+x_2G_{21}=0{,}7965\) y \(x_2+x_1G_{12}=1{,}0123\).
3. \(\ln\gamma_1=0{,}25\left[1{,}7795\cdot\left(\tfrac{0{,}5930}{0{,}7965}\right)^2+\tfrac{-0{,}0831\cdot1{,}0247}{1{,}0123^2}\right]=0{,}25\,(0{,}9862-0{,}0830)=0{,}2258\Rightarrow\gamma_1=\mathbf{1{,}253}$.
4. Con los subíndices cambiados, \(\gamma_2=\mathbf{1{,}484}\).

**Wilson, paso a paso.** Con \(\Lambda_{12}=0{,}1782\) y \(\Lambda_{21}=0{,}8251\) (a 351,15 K): para dos componentes,

\[
\ln\gamma_1=-\ln(x_1+\Lambda_{12}x_2)+x_2\left[\frac{\Lambda_{12}}{x_1+\Lambda_{12}x_2}-\frac{\Lambda_{21}}{x_2+\Lambda_{21}x_1}\right]
=0{,}5291-0{,}3008=0{,}2283\Rightarrow\gamma_1=1{,}257
\]

**UNIQUAC.** \(r_1=2{,}1055\), \(q_1=1{,}972\); \(r_2=0{,}92\), \(q_2=1{,}40\); \(\tau_{12}=0{,}780\), \(\tau_{21}=0{,}854\). Resultan \(\Phi_1=0{,}696\), \(\theta_1=0{,}585\) y \(\gamma_1=1{,}261\), \(\gamma_2=1{,}466\).

**UNIFAC original.** El etanol se descompone en 1 CH₃ + 1 CH₂ + 1 OH y el agua es 1 H₂O. Resultan \(r_1=2{,}5755\), \(q_1=2{,}588\), \(r_2=0{,}92\), \(q_2=1{,}40\). Con los parámetros de interacción \(a_{CH_2\text{-}OH}=986{,}5\), \(a_{OH\text{-}CH_2}=156{,}4\), \(a_{CH_2\text{-}H_2O}=1318\), \(a_{H_2O\text{-}CH_2}=300{,}0\), \(a_{OH\text{-}H_2O}=353{,}5\) y \(a_{H_2O\text{-}OH}=-229{,}1\) (K):

| | \(\ln\gamma^{C}\) | \(\ln\gamma^{R}\) | \(\gamma\) |
|---|---:|---:|---:|
| Etanol | 0,0230 | 0,1852 | **1,231** |
| Agua | 0,0963 | 0,2993 | **1,485** |

**Comparación de los seis modelos** (mismo estado):

| Modelo | \(\gamma_{etanol}\) | \(\gamma_{agua}\) |
|---|---:|---:|
| Raoult | 1,000 | 1,000 |
| NRTL | 1,253 | 1,484 |
| Wilson | 1,257 | 1,480 |
| UNIQUAC | 1,261 | 1,466 |
| UNIFAC | 1,231 | 1,485 |
| Modified UNIFAC (Dortmund) | 1,241 | 1,475 |
| Modified UNIFAC (NIST) | 1,231 | 1,468 |

(Los valores de Dortmund y NIST están calculados con la biblioteca `thermo`; los demás, a mano y verificados con ella.)

**Qué cambia el modelo en un resultado.** Temperatura de burbuja del mismo líquido (50/50 molar) a 1 atm, con \(\sum x_i\gamma_iP_i^{sat}=P\):

| Modelo | Temperatura de burbuja | \(y_{etanol}\) del primer vapor |
|---|---:|---:|
| Raoult (ideal) | 86,9 °C | 0,692 |
| NRTL | 79,7 °C | 0,658 |

Raoult se equivoca más de 7 °C: ignora que el agua y el etanol se «rechazan» parcialmente (\(\gamma>1\)), lo que hace que escapen con más facilidad y baje la temperatura de burbuja. Es el motivo de fondo por el que se recomienda NRTL para este sistema (ver el [ejemplo 05](https://sim.lemeit.ar/ejemplos.html)).

## 4. Ecuaciones de estado cúbicas

### 4.1 Forma general

Las ecuaciones cúbicas corrigen la ley del gas ideal con un término de volumen propio de las moléculas (\(b\)) y otro de atracción (\(a\)):

\[
P=\frac{RT}{v-b}-\frac{a\,\alpha(T)}{v^2+u\,b\,v+w\,b^2}
\]

| | \(u\) | \(w\) | \(a\) | \(b\) | \(\alpha(T)\) |
|---|:-:|:-:|---|---|---|
| **SRK** | 1 | 0 | \(0{,}42748\,R^2T_c^2/P_c\) | \(0{,}08664\,RT_c/P_c\) | \([1+m(1-\sqrt{T_r})]^2\), \(m=0{,}480+1{,}574\omega-0{,}176\omega^2\) |
| **PR** | 2 | −1 | \(0{,}45724\,R^2T_c^2/P_c\) | \(0{,}07780\,RT_c/P_c\) | igual, \(m=0{,}37464+1{,}54226\omega-0{,}26992\omega^2\) |
| **PR78** | 2 | −1 | igual que PR | igual que PR | igual, pero si \(\omega>0{,}491\): \(m=0{,}379642+1{,}48503\omega-0{,}164423\omega^2+0{,}016666\omega^3\) |

(\(\omega\) es el factor acéntrico; \(T_c\), \(P_c\), la temperatura y presión críticas.) **Peng-Robinson 1978** es la corrección de Robinson y Peng para componentes pesados (\(\omega>0{,}491\)); para el resto es idéntico a PR.

**Mezclas.** Con las reglas de mezcla de van der Waals de un fluido, con un parámetro de interacción binaria \(k_{ij}\):

\[
a_m=\sum_i\sum_j x_ix_j\sqrt{a_ia_j}\,(1-k_{ij}),\qquad b_m=\sum_i x_ib_i
\]

**Cómo se resuelve.** Con \(A=a_mP/(RT)^2\) y \(B=b_mP/(RT)\), el factor de compresibilidad \(Z=Pv/RT\) es raíz de un polinomio cúbico:

\[
Z^3-(1+B-uB)Z^2+(A+wB^2-uB-uB^2)Z-(AB+wB^2+wB^3)=0
\]

La raíz **mayor** corresponde al vapor y la **menor** (con \(Z>B\)) al líquido. Si hay una sola raíz real, la fase no se distingue.

**Deducción resumida del coeficiente de fugacidad.** Se parte de \(\ln\hat\varphi_i=\frac1{RT}\int_V^\infty\!\left[\frac{\partial P}{\partial n_i}-\frac{RT}{V}\right]dV-\ln Z\), y al integrar la ecuación cúbica queda, para un componente puro:

\[
\ln\varphi=Z-1-\ln(Z-B)-\frac{A}{B\sqrt{u^2-4w}}\ln\frac{2Z+B\left(u+\sqrt{u^2-4w}\right)}{2Z+B\left(u-\sqrt{u^2-4w}\right)}
\]

y para el componente \(i\) de una mezcla:

\[
\ln\hat\varphi_i=\frac{b_i}{b_m}(Z-1)-\ln(Z-B)-\frac{A}{B\sqrt{u^2-4w}}\left(\frac{2\sum_jx_ja_{ij}}{a_m}-\frac{b_i}{b_m}\right)\ln\frac{2Z+B\left(u+\sqrt{u^2-4w}\right)}{2Z+B\left(u-\sqrt{u^2-4w}\right)}
\]

donde \(a_{ij}=\sqrt{a_ia_j}(1-k_{ij})\). En el equilibrio se igualan \(\hat\varphi_i^L x_i=\hat\varphi_i^V y_i\) y se itera hasta que \(K_i=\hat\varphi_i^L/\hat\varphi_i^V\) deja de cambiar.

### 4.2 Ejemplos con PR, SRK y PR78

**Ejemplo 3: nitrógeno gaseoso a 25 °C y 3 bar** (\(T_c=126{,}19\) K, \(P_c=33{,}96\) bar, \(\omega=0{,}0372\)).

| | PR | SRK |
|---|---:|---:|
| \(a\,\alpha\) (Pa·m⁶/mol²) | 0,08747 | 0,07003 |
| \(b\) (m³/mol) | 2,404·10⁻⁵ | 2,677·10⁻⁵ |
| \(A\) | 0,00427 | 0,00342 |
| \(B\) | 0,00291 | 0,00324 |
| \(Z\) | **0,99867** | **0,99984** |
| \(\varphi\) | 0,99866 | 0,99983 |

A esa presión el gas es casi ideal, y las dos ecuaciones coinciden con el gas ideal a menos del 0,2 %. Es una buena prueba de coherencia: **los modelos tienen que reducirse al gas ideal cuando \(P\to0\)**.

**Ejemplo 4: presión de saturación del propano a 300 K.** En la saturación, las fugacidades de líquido y vapor son iguales: se busca la \(P\) donde \(\ln\varphi^L=\ln\varphi^V\).

| | \(P^{sat}\) (bar) | \(Z_L\) | \(Z_V\) |
|---|---:|---:|---:|
| PR | **9,976** | 0,0347 | 0,8152 |
| SRK | 10,087 | 0,0398 | 0,8233 |
| Referencia (CoolProp, ecuación de Helmholtz) | 9,977 | — | — |

PR queda a 0,01 % de la referencia; SRK, a 1 %. Con PR, \(\varphi^L=\varphi^V=0{,}8425\) a esa presión.

**Ejemplo 5: flash de metano–etano**, 50/50 molar, 10 bar y −75 °C, con \(k_{ij}=0\).

| | PR | SRK |
|---|---:|---:|
| Fracción de vapor β | **0,523** | 0,526 |
| \(x_{metano}\) (líquido) | 0,175 | 0,170 |
| \(y_{metano}\) (vapor) | 0,796 | 0,798 |
| \(K_{metano}\) | 4,56 | 4,71 |
| \(K_{etano}\) | 0,247 | 0,243 |

El vapor es más rico en el componente liviano (metano), como corresponde.

**Ejemplo 6: PR frente a PR78 con un componente pesado.** n-Dodecano, \(\omega=0{,}574\), a \(T_r=0{,}7\):

| | PR | PR78 |
|---|---:|---:|
| \(m\) | 1,1710 | 1,1810 |
| \(\alpha\) | 1,4191 | 1,4230 |
| \(a\,\alpha\) (Pa·m⁶/mol²) | 10,692 | 10,722 |

La diferencia es de 0,3 % en el término de atracción. Alcanza para mover las presiones de vapor de los pesados, y es por esto que PR78 existe.

### 4.3 PR/LK, Lee-Kesler-Plöcker y la ecuación de Lee-Kesler

La ecuación de **Lee y Kesler** es una forma de Benedict–Webb–Rubin con **estados correspondientes**: el factor de compresibilidad de una sustancia se interpola entre el de un fluido simple (\(\omega=0\)) y el de un fluido de referencia (n-octano, \(\omega^r=0{,}3978\)), ambos con la misma \(T_r\) y \(P_r\):

\[
Z=Z^{(0)}+\frac{\omega}{\omega^{r}}\left(Z^{(r)}-Z^{(0)}\right)
\]

\[
Z^{(k)}=\frac{P_rV_r}{T_r}=1+\frac{B}{V_r}+\frac{C}{V_r^2}+\frac{D}{V_r^5}+\frac{c_4}{T_r^3V_r^2}\left(\beta+\frac{\gamma}{V_r^2}\right)\exp\!\left(-\frac{\gamma}{V_r^2}\right)
\]

con \(V_r=P_cv/(RT_c)\), \(B=b_1-b_2/T_r-b_3/T_r^2-b_4/T_r^3\), \(C=c_1-c_2/T_r+c_3/T_r^3\) y \(D=d_1+d_2/T_r\). Las doce constantes de cada fluido están en el trabajo original (Lee y Kesler, 1975). **Plöcker** extendió la ecuación a **mezclas** con reglas de pseudo-propiedades críticas:

\[
V_{c,ij}=\tfrac18\left(V_{c,i}^{1/3}+V_{c,j}^{1/3}\right)^3,\quad V_c=\sum_i\sum_jx_ix_jV_{c,ij},\quad
T_c=\frac{1}{V_c^{\,0{,}25}}\sum_i\sum_jx_ix_jV_{c,ij}^{\,0{,}25}\sqrt{T_{c,i}T_{c,j}},\quad \omega=\sum_ix_i\omega_i,\quad P_c=\frac{(0{,}2905-0{,}085\,\omega)\,RT_c}{V_c}
\]

(con el parámetro de interacción binaria igual a 1 si no hay datos).

Es el modelo recomendado para sustancias **no polares** y se usa mucho en torres de etileno. El paquete **Peng-Robinson / Lee-Kesler (PR/LK)** de SimProX combina una ecuación de Peng–Robinson con la de Lee–Kesler; en la ayuda de DWSIM no hay detalle de cómo reparte las propiedades entre una y otra, así que no lo describimos más allá de eso.

**Ejemplo 7: propano gaseoso a 400 K y 40 bar** (\(T_r=1{,}08\), \(P_r=0{,}94\), cerca del punto crítico, donde las ecuaciones sufren más):

| Modelo | \(Z\) |
|---|---:|
| Peng-Robinson | 0,676 |
| Lee-Kesler (ThermoPack, de SINTEF) | 0,688 |
| Referencia (CoolProp, Helmholtz) | **0,697** |

Lee–Kesler queda a 1,3 % de la referencia, y PR a 3 %. A cambio, PR es más simple, se extiende mejor a mezclas con \(k_{ij}\) y es el que se recomienda por defecto.

### 4.4 PC-SAFT

La ecuación **PC-SAFT** (Gross y Sadowski, 2001) no es cúbica: se construye desde la mecánica estadística, y expresa la energía de Helmholtz residual como suma de contribuciones:

\[
\frac{a^{res}}{RT}=\tilde a^{hc}+\tilde a^{disp}\ (+\ \tilde a^{assoc})
\]

- **Cadena rígida** (\(hc\)): cada molécula es una cadena de \(m\) segmentos esféricos de diámetro \(\sigma\), \(\tilde a^{hc}=m\,\tilde a^{hs}-\sum_ix_i(m_i-1)\ln g_{ii}^{hs}(\sigma_{ii})\), con \(\tilde a^{hs}\) la energía de esferas duras y \(g^{hs}\) su función de distribución radial.
- **Dispersión** (\(disp\)): \(\tilde a^{disp}=-2\pi\rho\,I_1(\eta,\bar m)\,\overline{m^2\varepsilon\sigma^3}-\pi\rho\,\bar m\,C_1\,I_2(\eta,\bar m)\,\overline{m^2\varepsilon^2\sigma^3}\), donde \(I_1\) e \(I_2\) son series de la densidad reducida \(\eta\).
- **Asociación** (\(assoc\)): sumas sobre los sitios de unión (puentes de hidrógeno), que es lo que permite tratar agua y alcoholes. SimProX ofrece la versión «with Association Support».

Cada sustancia necesita tres parámetros (\(m\), \(\sigma\), \(\varepsilon/k\)), más dos si se asocia. La presión sale de la derivada con respecto a la densidad: \(Z=1+\rho\,\partial\tilde a^{res}/\partial\rho\).

**Ejemplo 8: metano a 150 K** con \(m=1{,}0\), \(\sigma=3{,}7039\ \text{Å}\) y \(\varepsilon/k=150{,}03\ \text{K}\) (Gross y Sadowski, 2001), calculado con la biblioteca `feos`:

| | PC-SAFT | Referencia (CoolProp) |
|---|---:|---:|
| \(P^{sat}\) (bar) | 10,41 | 10,40 |
| \(\rho_L\) (kg/m³) | 360,4 | 357,9 |
| \(\rho_V\) (kg/m³) | 16,22 | 16,33 |

## 5. Correlaciones semiempíricas: Chao-Seader y Grayson-Streed

Son correlaciones **para hidrocarburos** que arman \(K_i\) como producto de tres factores, cada uno con una ecuación distinta:

\[
K_i=\frac{\gamma_i\,\nu_i}{\hat\varphi_i^{V}}
\]

- \(\nu_i\) es el **coeficiente de fugacidad del líquido puro** \(i\), por una correlación de tres parámetros (Pitzer):

\[
\log\nu_i=\log\nu^{(0)}+\omega_i\log\nu^{(1)}
\]

\[
\log\nu^{(0)}=A_0+\frac{A_1}{T_r}+A_2T_r+A_3T_r^2+A_4T_r^3+(A_5+A_6T_r+A_7T_r^2)P_r+(A_8+A_9T_r)P_r^2-\log P_r
\]

\[
\log\nu^{(1)}=-4{,}23893+8{,}65808\,T_r-\frac{1{,}2206}{T_r}-3{,}15224\,T_r^3-0{,}025\,(P_r-0{,}6)
\]

| | \(A_0\) | \(A_1\) | \(A_2\) | \(A_3\) | \(A_4\) | \(A_5\) | \(A_6\) | \(A_7\) | \(A_8\) | \(A_9\) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Chao-Seader** (fluido simple) | 5,75748 | −3,01761 | −4,98500 | 2,02299 | 0 | 0,08427 | 0,26667 | −0,31138 | −0,02655 | 0,02883 |
| **Grayson-Streed** (fluido simple) | 2,05135 | −2,10889 | 0 | −0,19396 | 0,02282 | 0,08852 | 0 | −0,00872 | −0,00353 | 0,00203 |

(Hay conjuntos propios para hidrógeno y metano, que es donde Grayson-Streed mejora a Chao-Seader.)

- \(\gamma_i\) es el coeficiente de actividad de una **solución regular** (Scatchard–Hildebrand), con parámetros de solubilidad \(\delta_i\) y volúmenes molares líquidos \(v_i\):

\[
\ln\gamma_i=\frac{v_i^L(\delta_i-\bar\delta)^2}{RT},\qquad \bar\delta=\sum_j\Phi_j\delta_j,\qquad \Phi_j=\frac{x_jv_j^L}{\sum_kx_kv_k^L}
\]

- \(\hat\varphi_i^V\) es el coeficiente de fugacidad del vapor, por una ecuación de **Redlich–Kwong**.

**Alcance según la ayuda de DWSIM.** Chao-Seader sirve para hidrocarburos pesados con \(P<10\,342\) kPa (1500 psia) y de −17,78 a 260 °C. Grayson-Streed extiende el modelo a sistemas con mucho hidrógeno. En ambos, DWSIM usa las ecuaciones de **Lee-Kesler** para entalpía y entropía; de las correlaciones solo salen los \(K\).

**Ejemplo 9: propano puro a 300 K y a su presión de saturación (9,977 bar).** Para una sustancia pura en saturación, \(K\) tiene que dar **1**: es una buena prueba de coherencia.

1. \(T_r=300/369{,}89=0{,}811\); \(P_r=9{,}977/42{,}51=0{,}2347\); \(\omega=0{,}1521\).
2. Chao-Seader: \(\log\nu^{(0)}=-0{,}0237\), \(\log\nu^{(1)}=-0{,}3944\) y \(\log\nu=-0{,}0237+0{,}1521\cdot(-0{,}3944)=-0{,}0837\), o sea \(\nu=\mathbf{0{,}825}\). Grayson-Streed da \(\nu=\mathbf{0{,}841}\).
3. Vapor por Redlich–Kwong: \(A=0{,}1693\), \(B=0{,}02507\), \(Z=0{,}8338\), \(\varphi^V=0{,}857\).
4. \(K=\nu/\varphi^V\): **0,962** (Chao-Seader) y **0,981** (Grayson-Streed).

Para esa sustancia ambas correlaciones quedan a 4 % y 2 % del valor exacto (1,000). Los coeficientes \(\nu\) se verificaron con la biblioteca `thermo`.

## 6. Formulaciones de referencia

Son ecuaciones armadas para **una sustancia (o una mezcla muy específica)** con muchísimos datos experimentales. Dan la mayor exactitud que se puede esperar, pero no sirven para otras mezclas.

### 6.1 Steam Tables (IAPWS-IF97)

La formulación industrial del agua divide el plano \(P\)–\(T\) en cinco regiones. En la **región 1** (líquido) y la **región 2** (vapor) todas las propiedades salen de una energía de Gibbs adimensional \(\gamma\) y de sus derivadas:

\[
\text{Región 1:}\quad \gamma(\pi,\tau)=\sum_i n_i(7{,}1-\pi)^{I_i}(\tau-1{,}222)^{J_i},\quad \pi=\frac{P}{16{,}53\ \text{MPa}},\ \tau=\frac{1386\ \text{K}}{T}
\]

\[
\frac{Pv}{RT}=\pi\gamma_\pi,\qquad \frac{h}{RT}=\tau\gamma_\tau,\qquad \frac sR=\tau\gamma_\tau-\gamma,\qquad \frac{c_p}{R}=-\tau^2\gamma_{\tau\tau}
\]

En la región 2, \(\gamma=\gamma^{\circ}+\gamma^{r}\) (parte de gas ideal más residual), con \(\pi=P/1\ \text{MPa}\) y \(\tau=540\ \text{K}/T\). La región 4 es la curva de saturación y las regiones 3 y 5 cubren la zona crítica y las altas temperaturas. Como la ecuación es de **una sola sustancia**, SimProX la restringe a agua pura (`Water`).

**Ejemplo 10: agua líquida a 3 MPa y 300 K** (valores de la tabla de verificación de la norma IAPWS-IF97):

| | Calculado | Valor oficial |
|---|---:|---:|
| \(v\) (m³/kg) | 0,0010021517 | 0,0010021517 |
| \(h\) (kJ/kg) | 115,3313 | 115,3313 |
| \(s\) (kJ/kg·K) | 0,392295 | 0,392295 |

Y vapor sobrecalentado a 3,5 kPa y 300 K (región 2): \(v=39{,}4914\) m³/kg, \(h=2549{,}91\) kJ/kg y \(s=8{,}5224\) kJ/kg·K, también iguales a la tabla oficial.

### 6.2 Seawater IAPWS-08

El agua de mar se describe con una **energía de Gibbs específica** \(g(S,T,P)\) que suma el agua pura y una parte salina, función de la **salinidad** \(S\) (fracción másica de sales). Todas las propiedades salen de derivadas de \(g\):

\[
\rho=\left(\frac{\partial g}{\partial P}\right)^{-1},\qquad s=-\frac{\partial g}{\partial T},\qquad h=g+Ts,\qquad c_p=-T\frac{\partial^2g}{\partial T^2}
\]

El paquete se usa con los compuestos `Water` y `Salt` y funciona hasta 12 % de sal en masa. Con sal en cero, SimProX devolvió 997,05 kg/m³ (el valor del agua pura).

**Ejemplo 11: agua de mar a 25 °C y 101,325 kPa** (calculado con la biblioteca `iapws`):

| Salinidad | \(\rho\) (kg/m³) | \(c_p\) (kJ/kg·K) |
|---:|---:|---:|
| 0 (agua pura) | 997,05 | 4,181 |
| 35 g/kg (agua de mar típica) | **1023,22** | 3,999 |
| 120 g/kg | 1087,91 | 3,635 |

La sal sube la densidad y baja la capacidad calorífica.

### 6.3 CoolProp

CoolProp usa **ecuaciones de estado de referencia** en energía de Helmholtz, una por sustancia pura. Con \(\delta=\rho/\rho_c\) y \(\tau=T_c/T\):

\[
\alpha(\delta,\tau)=\frac{a}{RT}=\alpha^{\circ}(\delta,\tau)+\alpha^{r}(\delta,\tau)
\]

\[
P=\rho RT\left(1+\delta\,\alpha^r_\delta\right),\qquad
\frac hRT=1+\tau\left(\alpha^\circ_\tau+\alpha^r_\tau\right)+\delta\,\alpha^r_\delta,\qquad
\frac sR=\tau\left(\alpha^\circ_\tau+\alpha^r_\tau\right)-\alpha^\circ-\alpha^r
\]

**Ejemplo 12: agua líquida a 20 °C y 1 atm.**

| | IAPWS-IF97 | CoolProp (Helmholtz) |
|---|---:|---:|
| \(\rho\) (kg/m³) | 998,206 | 998,207 |
| \(c_p\) (kJ/kg·K) | 4,1848 | 4,1841 |

Las dos formulaciones coinciden en 0,0001 % en densidad y 0,02 % en \(c_p\), y quedan a la par en exactitud.

## 7. ¿Qué modelo para qué? Resumen con límites

| Modelo | Ecuación central | Úsalo para | Evitalo / cuidado con |
|---|---|---|---|
| Raoult's Law | \(y_iP=x_iP_i^{sat}\) | Referencia, mezclas casi ideales, presión baja | Polares, asociados, presión alta |
| Wilson | \(G^E\) por composición local | Polares y asociados miscibles | Líquido–líquido; hidrocarburos livianos |
| NRTL | Composición local con \(\alpha\) | Agua–alcoholes, polares, inmiscibilidad parcial | Parámetros fuera del rango de ajuste |
| UNIQUAC | Combinatorial + residual | Polares, líquido–líquido | Parámetros de cada par |
| UNIFAC | Contribución de grupos | Sin datos binarios | Predicción aproximada; rango 275–425 K |
| Modified UNIFAC (Dortmund / NIST) | Igual, con \(T\) en la interacción | Rangos amplios de temperatura | Siempre contrastar con datos |
| SRK / PR / PR78 | Cúbica | Gases e hidrocarburos, presión alta | Polares fuertes (sin \(k_{ij}\) adecuados) |
| PR/LK, Lee-Kesler-Plöcker | BWR por estados correspondientes | No polares, criogenia | Polares, asociados |
| PC-SAFT | Mecánica estadística | Cadenas largas, asociación | Necesita parámetros de cada sustancia |
| Chao-Seader / Grayson-Streed | \(K=\gamma\nu/\varphi^V\) | Hidrocarburos pesados (Grayson-Streed con \(H_2\)) | Fuera de 10 342 kPa y −17,78 a 260 °C |
| Steam Tables (IF97) | \(\gamma(\pi,\tau)\) | Agua pura y vapor | Cualquier mezcla (SimProX la rechaza) |
| Seawater IAPWS-08 | \(g(S,T,P)\) | Agua de mar hasta 12 % de sal | Fuera de ese rango de salinidad |
| CoolProp | Helmholtz de referencia | Sustancias puras con máxima exactitud | Mezclas fuera de su dominio |

## 8. Comparación con SimProX

Los mismos casos se corrieron con el motor de SimProX (DWSIM 10.2.15, Calentador con la corriente de entrada indicada). La herramienta es `tools/comparar_capitulo_17.py` del repositorio; el informe completo queda en `report.json`.

**Coinciden (diferencia menor a 0,3 %)**

| Caso | Cálculo independiente | SimProX |
|---|---|---|
| Agua IF97, 3 MPa y 300 K, ρ [kg/m³] | 997,85 | 997,853 |
| Agua IF97, 20 °C y 1 atm, ρ [kg/m³] | 998,206 | 998,206 |
| Agua CoolProp, 20 °C y 1 atm, ρ [kg/m³] | 998,207 | 998,207 |
| Agua de mar 35 g/kg, 25 °C, ρ [kg/m³] | 1023,22 | 1023,220 |
| Agua de mar 120 g/kg, 25 °C, ρ [kg/m³] | 1087,91 | 1087,910 |
| Agua pura con el modelo de agua de mar, ρ [kg/m³] | 997,05 | 997,048 |
| Agua–etanol 50/50, T de burbuja con NRTL [°C] | 79,7 | 79,8 |
| Agua–etanol 50/50, T de burbuja con Raoult [°C] | 86,9 | 87,1 |
| Metano a 150 K, \(P^{sat}\) con CoolProp [bar] | 10,40 | 10,401 |
| Propano a 400 K y 40 bar, \(Z\) con CoolProp | 0,697 | 0,697 |

**Difieren por los datos internos de cada herramienta**

| Caso | Cálculo independiente | SimProX |
|---|---|---|
| Nitrógeno 25 °C y 3 bar, \(Z\) con PR | 0,99867 | 0,99917 |
| Nitrógeno 25 °C y 3 bar, \(Z\) con SRK | 0,99984 | 0,99981 |
| Propano 400 K y 40 bar, \(Z\) con PR | 0,676 | 0,681 |
| Propano 400 K y 40 bar, \(Z\) con Lee-Kesler-Plöcker | 0,688 | 0,693 |
| Metano–etano, PR: fracción de vapor / \(x_{CH_4}\) / \(y_{CH_4}\) | 0,523 / 0,175 / 0,796 | 0,521 / 0,178 / 0,796 |
| Metano–etano, SRK: fracción de vapor / \(x_{CH_4}\) / \(y_{CH_4}\) | 0,526 / 0,170 / 0,798 | 0,519 / 0,177 / 0,799 |
| Agua–etanol, \(y_{EtOH}\) con NRTL | 0,658 | 0,654 |
| Agua–etanol, \(y_{EtOH}\) con Raoult | 0,692 | 0,688 |

Las diferencias del segundo grupo son de décimas de punto porcentual. Lo esperable es que vengan de constantes críticas, factores acéntricos o parámetros de interacción distintos en cada base, pero no se verificó con las constantes de DWSIM.

**Observaciones que quedan abiertas**

- **Presión de saturación de sustancias puras.** En SimProX, el propano a 300 K dio 10,06 bar con siete modelos distintos (PR, SRK, PR78, Lee-Kesler-Plöcker, PC-SAFT, Chao-Seader y Grayson-Streed), y el metano a 150 K dio 10,415 bar con todos menos CoolProp. Los cálculos independientes sí distinguen PR (9,976) de SRK (10,087). Que el valor no cambie sugiere que, para un compuesto puro, DWSIM usa una correlación de presión de vapor y no la ecuación de estado; es una hipótesis sin comprobar. CoolProp sí difiere (9,978 y 10,401 bar).
- **Mezcla con CoolProp.** En el flash de metano–etano, CoolProp dio \(x_{CH_4}=0{,}024\) y fracción de vapor 0,61, lejos de los demás modelos (≈ 0,18 y 0,52). No se toma como valor de referencia: CoolProp se recomienda para sustancias puras.
- **UNIFAC modificado NIST.** La temperatura de burbuja se obtuvo (79,75 °C), pero no la composición del primer vapor.

## 9. Actividades propuestas

1. **Dos modelos, mismo resultado.** Armá un calentador con agua–etanol 50/50 molar y compará, con NRTL y con Raoult, la temperatura a la que aparece el primer vapor. Contrastá la diferencia con la del ejemplo 2 (sección 3.6).
2. **Reducción al gas ideal.** Con nitrógeno a baja presión, verificá que PR y SRK dan \(Z\approx1\) y que la densidad coincide con \(P\,M/(RT)\).
3. **El límite de un modelo.** Con IAPWS-IF97, intentá cargar agua más etanol y anotá el aviso. Explicá por qué la formulación de una sola sustancia no puede aceptar una mezcla.
4. **Presión de saturación.** Con propano y Peng-Robinson, buscá en el simulador la temperatura de burbuja a 9,98 bar y compará con los 300 K del ejemplo 4.

Estas actividades son propuestas didácticas: no son ejemplos validados del portal.

## Referencias

- Wilson, G. M. (1964). *J. Am. Chem. Soc.* 86, 127. · Renon, H.; Prausnitz, J. M. (1968). *AIChE J.* 14, 135 (NRTL). · Abrams, D. S.; Prausnitz, J. M. (1975). *AIChE J.* 21, 116 (UNIQUAC). · Fredenslund, A.; Jones, R. L.; Prausnitz, J. M. (1975). *AIChE J.* 21, 1086 (UNIFAC). · Weidlich, U.; Gmehling, J. (1987). *Ind. Eng. Chem. Res.* 26, 1372 (Dortmund).
- Soave, G. (1972). *Chem. Eng. Sci.* 27, 1197. · Peng, D.-Y.; Robinson, D. B. (1976). *Ind. Eng. Chem. Fundam.* 15, 59. · Robinson, D. B.; Peng, D.-Y. (1978). *GPA Research Report RR-28* (PR78).
- Lee, B. I.; Kesler, M. G. (1975). *AIChE J.* 21, 510. · Plöcker, U.; Knapp, H.; Prausnitz, J. (1978). *Ind. Eng. Chem. Process Des. Dev.* 17, 324. · Gross, J.; Sadowski, G. (2001). *Ind. Eng. Chem. Res.* 40, 1244 (PC-SAFT).
- Chao, K. C.; Seader, J. D. (1961). *AIChE J.* 7, 598. · Grayson, H. G.; Streed, C. W. (1963). *Proc. 6th World Petroleum Congress*.
- Wagner, W. et al. (2000). *J. Eng. Gas Turbines Power* 122, 150 (IAPWS-IF97). · Feistel, R. (2008). *Deep-Sea Res. I* 55, 1639 (agua de mar, IAPWS-08). · Bell, I. H. et al. (2014). *Ind. Eng. Chem. Res.* 53, 2498 (CoolProp).
- Ayuda de DWSIM: [dwsim.org](https://dwsim.org/docs/crossplatform/help/thermo.htm) (paquetes de propiedades).
