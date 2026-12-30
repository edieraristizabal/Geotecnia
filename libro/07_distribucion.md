(cap-distribucion)=
# Distribución de esfuerzos verticales

:::{important}
**Objetivos de aprendizaje**

- Reconocer los supuestos de la teoría elástica aplicada a los suelos.
- Calcular el incremento de esfuerzo vertical bajo cargas puntuales, lineales, de franja, circulares y rectangulares.
- Aplicar el principio de superposición y la carta de Newmark.
- Interpretar el bulbo de presiones y su relación con la profundidad de exploración.
:::

## La teoría elástica en geotecnia

Para calcular asentamientos es necesario conocer cuánto aumenta el esfuerzo en el terreno por efecto de una carga aplicada en la superficie. Cuando los esfuerzos son pequeños respecto a la resistencia, en la parte inicial y aproximadamente lineal de la curva esfuerzo-deformación, se puede suponer que el suelo está en equilibrio elástico y aplicar las soluciones de la teoría de la elasticidad. Estas soluciones suponen un medio continuo, homogéneo, isotrópico y linealmente elástico, un semiespacio infinito. Ningún suelo real cumple estas condiciones, pero la distribución del esfuerzo vertical resulta poco sensible a ellas y las soluciones dan resultados razonables para el diseño.

Como las ecuaciones son lineales, se cumple el **principio de superposición**: el incremento de esfuerzo producido por varias cargas es la suma de los incrementos que produce cada una por separado. Esto permite construir la solución para áreas cargadas de cualquier forma a partir de soluciones elementales.

## Carga puntual: solución de Boussinesq

Boussinesq (1885) obtuvo el incremento de esfuerzo vertical a una profundidad $z$ y a una distancia horizontal $r$ de una carga puntual $P$ aplicada en la superficie:

$$
\Delta\sigma_z=\frac{P}{z^2}\,I_1\qquad I_1=\frac{3}{2\pi}\,\frac{1}{\left[(r/z)^2+1\right]^{5/2}}
$$

donde $r=\sqrt{x^2+y^2}$ es la distancia horizontal al punto de aplicación de la carga y $I_1$ es el factor de influencia. Los esfuerzos horizontales $\Delta\sigma_x$ y $\Delta\sigma_y$ también se pueden calcular, pero dependen además de la relación de Poisson $\mu$. El esfuerzo vertical no depende de las constantes elásticas del medio; solo depende de la geometría. Disminuye con el cuadrado de la profundidad bajo la carga y se dispersa lateralmente.

```{figure} images/6/s05_0527.webp
:width: 55%
:name: fig-boussinesq

Esfuerzo vertical bajo una carga puntual. Fuente: Das (2001).
```

:::{admonition} Ejemplo resuelto: carga puntual
:class: note
Una torre transmite una carga concentrada de 500 kN. Calcule el incremento de esfuerzo vertical a 3 m de profundidad, directamente bajo la carga y a 1, 2 y 3 m de distancia horizontal.

Con $P=500$ kN y $z=3$ m, $P/z^2=500/9=55{,}6$ kPa. Bajo la carga ($r=0$): $I_1=3/(2\pi)=0{,}4775$ y $\Delta\sigma_z=55{,}6\times0{,}4775=26{,}5$ kPa.

| $r$ (m) | $r/z$ | $I_1$ | $\Delta\sigma_z=(P/z^2)I_1$ (kPa) |
|---|---|---|---|
| 0 | 0 | 0,4775 | 26,5 |
| 1 | 0,33 | 0,3669 | 20,4 |
| 2 | 0,67 | 0,1904 | 10,6 |
| 3 | 1,00 | 0,0844 | 4,7 |
:::

## Bulbo de presiones

Las curvas que unen los puntos de igual incremento de esfuerzo se denominan **isóbaras**, y el volumen que encierran forma el **bulbo de presiones**. En la {numref}`fig-bulbo` se ve cómo, al aumentar la profundidad, la carga se reparte sobre un área cada vez mayor y el esfuerzo disminuye, y cómo las isóbaras se ensanchan lateralmente. Esta zona es la que se ve afectada por la carga, y es la que debe investigarse en la exploración: la NSR-10 relaciona la profundidad mínima de los sondeos con el ancho de la cimentación y con la profundidad a la que el incremento de esfuerzo se vuelve despreciable.

```{figure} images/6/bulbo_puntual.webp
:width: 60%
:name: fig-bulbo

Bulbo de presiones de una carga puntual de 1000 kN: isóbaras del incremento de esfuerzo vertical.
```

:::{admonition} El bulbo de presiones y la geología
:class: tip
El bulbo de presiones dice hasta dónde llega la influencia de la obra, y la geología dice qué hay dentro de ese volumen. Una zapata ancha o una losa de un edificio puede tener un bulbo que alcance un estrato compresible profundo, invisible para una exploración diseñada con zapatas pequeñas. En valles aluviales con lentes de turba o arcillas lacustres, esta es una causa clásica de asentamientos inesperados.
:::

## Otras geometrías de carga

Integrando la solución de Boussinesq sobre el área cargada se obtienen expresiones para otras geometrías. En todas ellas $q$ es la presión uniforme aplicada en la superficie, salvo en la carga lineal, donde es una carga por unidad de longitud.

### Carga lineal

Para una **carga lineal** $q$ (kN/m) de longitud infinita, a una profundidad $z$ y a una distancia horizontal $x$ de la línea:

$$
\Delta\sigma_z=\frac{2q\,z^3}{\pi\,(x^2+z^2)^2}
$$

### Carga de franja

Para una **franja** de ancho $B$ y longitud infinita con presión uniforme $q$, que representa una zapata corrida o un terraplén largo:

$$
\Delta\sigma_z=\frac{q}{\pi}\left[\alpha+\sin\alpha\cos(\alpha+2\delta)\right]
$$

donde $\alpha$ y $\delta$ son los ángulos que definen la posición del punto respecto a los bordes de la franja. Para un punto a una profundidad $z$ y a una distancia horizontal $x$ del eje de la franja, la misma solución se escribe:

$$
\Delta\sigma_z=\frac{q}{\pi}\left\{\tan^{-1}\!\left[\frac{z}{x-B/2}\right]-\tan^{-1}\!\left[\frac{z}{x+B/2}\right]-\frac{Bz\left[x^2-z^2-(B^2/4)\right]}{\left[x^2+z^2-(B^2/4)\right]^2+B^2z^2}\right\}
$$

con los ángulos en radianes, tomando el arco tangente en el cuadrante correcto.

### Área circular

Bajo el centro de un **área circular** de radio $R$ cargada con una presión $q$ (un tanque, un silo o un terraplén circular), la integración de Boussinesq tiene una solución cerrada:

$$
\Delta\sigma_z=q\left\{1-\left[\frac{1}{1+(R/z)^2}\right]^{3/2}\right\}
$$

El incremento depende solo de la relación $z/R$. Para puntos que no están bajo el centro no hay una expresión sencilla y se usan tablas o gráficas de factores de influencia {cite:p}`das_fundamentos_2001`.

| $z/R$ | 0,5 | 1 | 1,5 | 2 | 2,5 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|---|
| $\Delta\sigma_z/q$ | 0,9106 | 0,6465 | 0,4240 | 0,2845 | 0,1996 | 0,1462 | 0,0869 | 0,0572 |

```{figure} images/6/s14_0548.webp
:width: 30%
:name: fig-circular

Esfuerzo vertical bajo el centro de un área circular cargada. Fuente: Das (2001).
```

### Área rectangular

Para un **área rectangular** de lados $B\times L$, el incremento bajo una esquina se expresa como $\Delta\sigma_z=q\,I$, donde el factor de influencia $I$ depende de $m=B/z$ y $n=L/z$ {cite:p}`das_fundamentos_2001`:

$$
I=\frac{1}{4\pi}\left[\frac{2mn\sqrt{m^2+n^2+1}}{m^2+n^2+m^2n^2+1}\cdot\frac{m^2+n^2+2}{m^2+n^2+1}+\tan^{-1}\frac{2mn\sqrt{m^2+n^2+1}}{m^2+n^2-m^2n^2+1}\right]
$$

Si $m^2n^2>m^2+n^2+1$ el arco tangente se toma en el segundo cuadrante (se suma $\pi$). Para calcular el esfuerzo en cualquier otro punto, el área se divide en rectángulos que tengan una esquina sobre la vertical del punto, y se suman o restan sus contribuciones.

```{figure} images/6/s16_0551.webp
:width: 50%
:name: fig-rectangular

Esfuerzo vertical bajo la esquina de un área rectangular cargada.
```

:::{admonition} Ejemplo resuelto: zapata cuadrada y método 2:1
:class: note
Una zapata de 2 m × 2 m transmite una presión de 150 kPa. Calcule el incremento de esfuerzo bajo su centro a 1, 2, 4 y 6 m de profundidad, y compárelo con el método aproximado 2:1.

Bajo el centro, la zapata se divide en cuatro rectángulos de 1 m × 1 m con una esquina común. A $z=2$ m, $m=n=1/2=0{,}5$ e $I=0{,}0840$, de modo que $\Delta\sigma_z=4\times0{,}0840\times150=50{,}4$ kPa.

El método 2:1 supone que la carga se distribuye con una pendiente de 2 vertical a 1 horizontal: $\Delta\sigma_z=qBL/[(B+z)(L+z)]=150\times4/16=37{,}5$ kPa.

| $z$ (m) | Boussinesq (kPa) | Método 2:1 (kPa) |
|---|---|---|
| 1 | 105,1 | 66,7 |
| 2 | 50,4 | 37,5 |
| 4 | 16,2 | 16,7 |
| 6 | 7,6 | 9,4 |

El método 2:1 subestima el esfuerzo bajo el centro a poca profundidad y lo sobrestima a gran profundidad. Es útil para estimaciones rápidas, pero no para cálculos de asentamientos de estratos superficiales.
:::

Como referencia para la exploración, bajo el centro de una zapata cuadrada de ancho $B$ el incremento de esfuerzo cae por debajo del 10 % de la presión aplicada a una profundidad de aproximadamente $2B$, y bajo una zapata corrida a unos $6B$. Cuanto más extenso es el área cargada, más profundo llega el bulbo de presiones.

### Áreas irregulares: superposición

Un área de forma irregular se descompone en rectángulos con una esquina común sobre la vertical del punto donde se calcula el esfuerzo. Cada rectángulo que cubre una zona **cargada** se suma y cada uno que cubre una zona **sin carga** (o que fue contada dos veces) se resta. Como se trabaja con esfuerzos, que son lineales en la teoría elástica, el resultado es exacto.

::::{admonition} Ejemplo resuelto: losa en L con superposición de rectángulos
:class: note
Una losa en forma de L transmite $q=150$ kPa al terreno (figura). Calcule el incremento de esfuerzo vertical a $z=4$ m bajo la esquina exterior $P$.

**Descomposición:** el área en L es la unión de dos rectángulos con una esquina en $P$: $R_1$ de $6\times8$ m y $R_2$ de $12\times4$ m. El rectángulo de $6\times4$ m donde se cruzan, $R_3$, queda contado dos veces, por lo que se resta:

$$
I_L=I_{R_1}+I_{R_2}-I_{R_3}
$$

| Rectángulo | $B\times L$ (m) | $m=B/z$ | $n=L/z$ | $I$ | Signo |
|---|---|---|---|---|---|
| $R_1$ | $6\times8$ | 1,5 | 2,0 | 0,2236 | $+$ |
| $R_2$ | $12\times4$ | 3,0 | 1,0 | 0,2034 | $+$ |
| $R_3$ | $6\times4$ | 1,5 | 1,0 | 0,1936 | $-$ |

$I_L=0{,}2236+0{,}2034-0{,}1936=0{,}2334$, de modo que $\Delta\sigma_z=150\times0{,}2334=35{,}0$ kPa.

**Comprobación:** un rectángulo completo de $12\times8$ m con la misma presión daría $150\times0{,}2378=35{,}7$ kPa. El resultado de la L es algo menor, como debe ser, porque falta el cuadrante de $6\times4$ m más alejado de $P$.

```{figure} images/6/area_irregular.webp
:width: 100%
:name: fig-area-irregular

Descomposición de una losa en L en rectángulos con una esquina en el punto $P$: dos se suman y el traslape se resta.
```
::::

## Carta de influencia de Newmark

Newmark (1942) propuso un método gráfico para áreas de forma irregular. La carta está formada por círculos concéntricos y radios que dividen el plano en elementos, cada uno de los cuales produce el mismo incremento de esfuerzo en el centro de la carta, a una profundidad igual a la longitud de un segmento de referencia AB. El procedimiento es el siguiente:

1. Se elige la profundidad $z$ a la que se quiere conocer $\Delta\sigma$.
2. Se dibuja la planta del área cargada a una escala en la que $z$ sea igual al segmento AB de la carta.
3. Se ubica la planta sobre la carta con el punto de interés en el centro.
4. Se cuenta el número de elementos $M$ cubiertos por el área y se calcula $\Delta\sigma_z=IV\cdot M\cdot q$, donde $IV$ es el valor de influencia de la carta (típicamente 0,005).

```{figure} images/6/s21_0560.webp
:width: 40%
:name: fig-newmark

Carta de influencia de Newmark.
```

::::{admonition} Ejemplo resuelto: zapata cuadrada con la carta de Newmark
:class: note
Una zapata cuadrada de $3\times3$ m transmite una carga de 660 kN. Determine el incremento de esfuerzo vertical a $z=3$ m bajo el punto $A$, ubicado en la mitad de uno de los lados de la zapata.

**Presión aplicada:** $q=660/(3\times3)=73{,}3$ kPa.

**Planta a escala:** como $z=3$ m, el segmento AB de la carta equivale a 3 m, de modo que la zapata se dibuja con un lado igual a AB. La planta se coloca sobre la carta con el punto $A$ en el centro (figura).

**Conteo:** la zapata cubre 38 elementos completos y 18 elementos parciales que, sumados por fracciones, equivalen a unos 10 elementos más, de modo que $M\approx48$.

$$
\Delta\sigma_z=IV\cdot M\cdot q=0{,}005\times48\times73{,}3\approx17{,}6\ \text{kPa}
$$

**Comprobación:** el punto $A$ está en el borde de la zapata, por lo que ésta se divide en dos rectángulos de $1{,}5\times3$ m con una esquina en $A$, cada uno con $m=0{,}5$ y $n=1{,}0$ (o $m=1{,}0$ y $n=0{,}5$) e $I=0{,}120$. Así, $\Delta\sigma_z=73{,}3\times2\times0{,}120=17{,}6$ kPa, igual al valor de la carta. La precisión de la carta depende del conteo de los elementos parciales, pero normalmente es suficiente para el predimensionamiento.

```{figure} images/6/newmark_ej.webp
:width: 70%
:name: fig-newmark-ej

Planta de la zapata a la escala $AB=z=3$ m sobre la carta de Newmark, con el punto $A$ en el centro. Los elementos cubiertos se resaltan: completos en naranja intenso y parciales en naranja claro.
```
::::

## Lecturas recomendadas

- {cite:t}`das_fundamentos_2001`, capítulo 8.
- {cite:t}`holtz_introduction_1981`, capítulo 10.

## Ejercicios

1. Un tanque circular de 10 m de diámetro transmite 100 kPa. Calcule el incremento de esfuerzo bajo el centro a 5 y 10 m de profundidad.
2. Calcule el incremento de esfuerzo a 3 m de profundidad bajo la esquina de una losa de 6 m × 12 m que transmite 80 kPa, y bajo un punto exterior ubicado a 2 m de uno de los lados largos.
3. ¿Qué profundidad mínima de exploración recomendaría para una losa de 20 m × 30 m en un valle aluvial? Justifique con el bulbo de presiones.
