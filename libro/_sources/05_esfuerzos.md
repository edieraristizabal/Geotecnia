(cap-esfuerzos)=
# Estado de esfuerzos

:::{important}
**Objetivos de aprendizaje**

- Definir esfuerzo normal y cortante, y el tensor de esfuerzos en un punto.
- Calcular los esfuerzos sobre un plano cualquiera y los esfuerzos principales en dos dimensiones.
- Construir el círculo de Mohr y usar el método del polo.
- Representar estados de esfuerzos y trayectorias en diagramas p-q.
:::

## El terreno como medio esforzado

El terreno, bajo la acción de su propio peso y de las cargas que le transmiten las estructuras, está sometido en cada punto a un estado de esfuerzos. Conocerlo es el primer paso para resolver los dos grandes tipos de problemas de la geotecnia. En los **problemas de deformación** los esfuerzos se mantienen muy por debajo de la resistencia del material y lo que interesa es cuánto se deforma el terreno: asentamientos de cimentaciones o desplazamientos de excavaciones. En los **problemas de estabilidad** interesa si los esfuerzos alcanzan la resistencia en alguna superficie y el terreno falla: capacidad portante, estabilidad de taludes y empujes sobre muros.

Para el geólogo el concepto no es nuevo. El estado de esfuerzos de la corteza se estudia en geología estructural para explicar el fallamiento y el plegamiento, y las mismas herramientas (el tensor de esfuerzos y el círculo de Mohr) sirven para entender por qué una falla normal buza 60° o por qué se abre una grieta de tracción en la corona de un talud. La diferencia es de convención: en geotecnia y en geología los esfuerzos de **compresión se consideran positivos**, al contrario de la mecánica de materiales.

## Definiciones

Una fuerza $F$ que actúa sobre un plano de área $A$ se puede descomponer en una componente normal $F_n$ y una tangencial $F_t$. Se definen el esfuerzo normal y el esfuerzo cortante como:

$$
\sigma=\frac{F_n}{A}\qquad\tau=\frac{F_t}{A}
$$

```{figure} images/4/esfuerzo_plano.webp
:width: 90%
:name: fig-esfuerzo-plano
Descomposición de la fuerza $F$ sobre un plano en sus componentes normal $F_n$ y tangencial $F_t$, y esfuerzos resultantes al dividir por el área $A$ del plano.
```

La {numref}`fig-esfuerzo-plano` ilustra la definición: la componente normal empuja o separa las dos partes del suelo a ambos lados del plano, mientras que la tangencial tiende a hacerlas deslizar una respecto a la otra. Con la convención de la geotecnia, el esfuerzo normal de compresión es positivo.

En un suelo, que es un medio particulado, estos esfuerzos son promedios sobre un área que contiene muchos granos; las fuerzas reales se transmiten por los contactos entre partículas. Esta idealización como medio continuo es razonable cuando el área considerada es grande respecto al tamaño de los granos.

### Tensor de esfuerzos

El estado de esfuerzos en un punto queda definido considerando un cubo elemental orientado según un sistema de ejes $x$, $y$, $z$. Sobre cada cara actúan un esfuerzo normal y dos cortantes, que se agrupan en el tensor de esfuerzos:

$$
\boldsymbol{\sigma}=\begin{bmatrix}\sigma_x & \tau_{xy} & \tau_{xz}\\ \tau_{yx} & \sigma_y & \tau_{yz}\\ \tau_{zx} & \tau_{zy} & \sigma_z\end{bmatrix}
$$

Por equilibrio de momentos el tensor es simétrico ($\tau_{xy}=\tau_{yx}$, etc.), de modo que bastan seis componentes independientes. Para cualquier estado de esfuerzos existen tres planos perpendiculares entre sí, los **planos principales**, sobre los cuales el esfuerzo cortante es nulo. Los esfuerzos normales sobre ellos son los esfuerzos principales, $\sigma_1\ge\sigma_2\ge\sigma_3$.

```{figure} images/4/s05_0470.webp
:width: 55%
:name: fig-cubo

Componentes del esfuerzo sobre un cubo elemental.
```

## Análisis bidimensional

Muchos problemas geotécnicos se pueden reducir a dos dimensiones. En muros, terraplenes, cortes de carreteras y cimentaciones corridas, una dimensión es mucho mayor que las otras y la deformación en esa dirección es despreciable: es la condición de **deformación plana**. El estado de esfuerzos queda definido entonces por $\sigma_x$, $\sigma_z$ y $\tau_{xz}$.

Sobre un plano cuya normal forma un ángulo $\theta$ con el eje $x$, el equilibrio de un elemento triangular da:

$$
\sigma_\theta=\frac{\sigma_x+\sigma_z}{2}+\frac{\sigma_x-\sigma_z}{2}\cos2\theta+\tau_{xz}\sin2\theta
$$

$$
\tau_\theta=\frac{\sigma_x-\sigma_z}{2}\sin2\theta-\tau_{xz}\cos2\theta
$$

Los esfuerzos principales y el cortante máximo son:

$$
\sigma_{1,3}=\frac{\sigma_x+\sigma_z}{2}\pm\sqrt{\left(\frac{\sigma_x-\sigma_z}{2}\right)^2+\tau_{xz}^2}\qquad
\tau_{max}=\frac{\sigma_1-\sigma_3}{2}
$$

y la orientación de los planos principales cumple $\tan2\theta_p=2\tau_{xz}/(\sigma_x-\sigma_z)$.

## El círculo de Mohr

Mohr (1882) observó que las ecuaciones anteriores son las ecuaciones paramétricas de una circunferencia en el plano $\sigma$-$\tau$, con centro en $\left((\sigma_x+\sigma_z)/2,\,0\right)$ y radio igual a $\tau_{max}$. Cada punto del círculo representa los esfuerzos sobre un plano que pasa por el punto analizado. Para construirlo:

1. Se grafican los puntos $(\sigma_x,\tau_{xz})$ y $(\sigma_z,-\tau_{xz})$, que representan los esfuerzos sobre los planos perpendiculares a los ejes $x$ y $z$.
2. Se unen los dos puntos con una línea, que corta el eje $\sigma$ en el centro del círculo.
3. Se traza la circunferencia con ese centro que pasa por ambos puntos.

Los cortes del círculo con el eje $\sigma$ son los esfuerzos principales; el punto más alto da el cortante máximo, que actúa sobre planos a 45° de los principales. Un ángulo $\theta$ entre dos planos en el terreno corresponde a un ángulo $2\theta$ entre los puntos que los representan en el círculo.

```{figure} images/4/s12_0475.webp
:width: 65%
:name: fig-mohr

Construcción del círculo de Mohr.
```

### El método del polo

Sobre todo círculo de Mohr existe un punto único llamado **polo** u origen de planos, con la siguiente propiedad: una línea trazada desde el polo paralela a un plano cualquiera del terreno corta el círculo en el punto cuyas coordenadas son los esfuerzos sobre ese plano. El polo permite trabajar directamente con la geometría del problema, sin ángulos dobles. Para encontrarlo se parte de un punto con esfuerzos conocidos, por ejemplo el que representa el plano horizontal, y se traza una paralela a ese plano: donde corta el círculo está el polo. Las líneas que unen el polo con $\sigma_1$ y $\sigma_3$ dan las orientaciones de los planos principales.

```{figure} images/4/s16_0479.webp
:width: 60%
:name: fig-polo

Método del polo u origen de planos.
```

::::{admonition} Ejemplo resuelto: esfuerzos principales y esfuerzos sobre un plano
:class: note
En un punto del terreno $\sigma_x=100$ kPa, $\sigma_z=40$ kPa y $\tau_{xz}=20$ kPa. Calcule los esfuerzos principales, su orientación y los esfuerzos sobre un plano a $\theta=30°$.

**Centro y radio:** $c=(100+40)/2=70$ kPa; $R=\sqrt{30^2+20^2}=36{,}1$ kPa.

**Esfuerzos principales:** $\sigma_1=70+36{,}1=106{,}1$ kPa y $\sigma_3=70-36{,}1=33{,}9$ kPa. El cortante máximo es 36,1 kPa.

**Orientación:** $\tan2\theta_p=2(20)/(100-40)=0{,}667$, de donde $2\theta_p=33{,}7°$ y $\theta_p=16{,}8°$.

**Plano a 30°:**
$\sigma_\theta=70+30\cos60°+20\sin60°=70+15+17{,}3=102{,}3$ kPa;
$\tau_\theta=30\sin60°-20\cos60°=26{,}0-10=16{,}0$ kPa.

**Círculo de Mohr y polo:** se grafican los puntos $(100;\,20)$, que representa el plano vertical (sobre el que actúa $\sigma_x$), y $(40;\,-20)$, que representa el plano horizontal, tomando el cortante positivo en sentido horario. El círculo tiene centro en 70 kPa y radio 36,1 kPa. Para hallar el polo se traza, por el punto del plano vertical, una paralela a ese plano, es decir una vertical: corta de nuevo el círculo en $(100;\,-20)$, que es el polo $P$. Se comprueba con el plano horizontal, ya que la horizontal que pasa por $(40;\,-20)$ llega al mismo punto.

Desde el polo se leen las orientaciones. La línea hacia $\sigma_1=106{,}1$ kPa tiene una pendiente de $\arctan(20/6{,}1)=73{,}2°$ respecto a la horizontal, que es el plano principal mayor (el mismo $\theta_p=16{,}8°$ medido desde la vertical), y la línea hacia $\sigma_3$ es perpendicular. El plano a $30°$ del vertical, es decir a $60°$ de la horizontal, se obtiene trazando desde $P$ una paralela a él: corta el círculo en $(102{,}3;\,-16{,}0)$, de modo que $\sigma_\theta=102{,}3$ kPa y $|\tau_\theta|=16{,}0$ kPa, igual que con las ecuaciones (el signo de $\tau$ cambia porque el círculo grafica el cortante horario como positivo).

```{figure} images/4/mohr_polo_libro.webp
:width: 100%
:name: fig-mohr-polo-ejemplo

Planos del ejemplo en el terreno (izquierda) y su representación en el círculo de Mohr (derecha). Cada línea que sale del polo es paralela al plano del mismo color.
```
::::

::::{admonition} Ejemplo resuelto: plano inclinado con el método del polo
:class: note
Un elemento de suelo soporta $\sigma_1=52$ kPa en dirección vertical y $\sigma_3=12$ kPa en dirección horizontal. Calcule los esfuerzos normal y cortante sobre un plano que forma $\alpha=35°$ con la horizontal.

**Círculo:** $c=(52+12)/2=32$ kPa y $R=(52-12)/2=20$ kPa.

**Polo:** el plano horizontal, sobre el que actúa $\sigma_1$, se representa por el punto $(52;\,0)$. La paralela a ese plano, una horizontal, vuelve a cortar el círculo en $(12;\,0)$: ese es el polo, que en este caso coincide con $\sigma_3$.

**Plano a 35°:** desde el polo se traza una línea con 35° de inclinación respecto a la horizontal. Corta el círculo en $(38{,}8;\,18{,}8)$, es decir $\sigma=38{,}8$ kPa y $\tau=18{,}8$ kPa.

**Comprobación:** $\sigma=\sigma_1\cos^2\alpha+\sigma_3\sin^2\alpha=52(0{,}671)+12(0{,}329)=38{,}8$ kPa y $\tau=\tfrac{\sigma_1-\sigma_3}{2}\sin2\alpha=20\sin70°=18{,}8$ kPa.

```{figure} images/4/mohr_ej_A.webp
:width: 100%
:name: fig-mohr-ej-a

Elemento con los esfuerzos principales vertical y horizontal (izquierda) y construcción con el polo (derecha).
```
::::

::::{admonition} Ejemplo resuelto: elemento con los planos principales inclinados
:class: note
El mismo estado de esfuerzos ($\sigma_1=52$ kPa y $\sigma_3=12$ kPa) se presenta ahora en un elemento cuyo plano principal mayor está inclinado $20°$ respecto a la horizontal, descendiendo hacia la derecha. Encuentre el polo y los esfuerzos sobre los planos horizontal y vertical.

**Círculo:** es el mismo del ejemplo anterior, porque depende solo de los esfuerzos principales: $c=32$ kPa y $R=20$ kPa.

**Polo:** el plano de $\sigma_1$ tiene una dirección de $-20°$ y se representa por $(52;\,0)$. La paralela a esa dirección vuelve a cortar el círculo en $P=(16{,}7;\,12{,}9)$. Ahora el polo ya no está sobre el eje $\sigma$. El plano de $\sigma_3$ es la línea de $P$ a $(12;\,0)$, con una dirección de $70°$.

**Plano horizontal:** la horizontal trazada desde $P$ corta el círculo en $(47{,}3;\,12{,}9)$, de modo que $\sigma=47{,}3$ kPa y $|\tau|=12{,}9$ kPa.

**Plano vertical:** la vertical trazada desde $P$ corta el círculo en $(16{,}7;\,-12{,}9)$, de modo que $\sigma=16{,}7$ kPa y $|\tau|=12{,}9$ kPa.

**Comprobación:** $47{,}3+16{,}7=64=\sigma_1+\sigma_3$, y analíticamente, para el plano horizontal, que forma $20°$ con el plano de $\sigma_1$: $\sigma=52\cos^220°+12\sin^220°=47{,}3$ kPa y $\tau=20\sin40°=12{,}9$ kPa.

```{figure} images/4/mohr_ej_B.webp
:width: 100%
:name: fig-mohr-ej-b

Elemento girado $20°$ (izquierda) y construcción con el polo fuera del eje $\sigma$ (derecha).
```
::::

## Estado de esfuerzos geostático

En un terreno de superficie horizontal sin cargas externas, los planos horizontal y vertical son principales por simetría. El esfuerzo vertical se debe al peso del material suprayacente, $\sigma_v=\sum\gamma_i h_i$, y el horizontal se relaciona con él mediante el **coeficiente de presión de tierras en reposo**, $K_0=\sigma'_h/\sigma'_v$, definido en términos de esfuerzos efectivos (capítulo {ref}`cap-efectivos`). En un suelo normalmente consolidado $K_0<1$ y suele estimarse con la fórmula de Jaky, $K_0\approx1-\sin\phi'$. En suelos sobreconsolidados, en zonas sometidas a erosión intensa o en regiones tectónicamente activas, $K_0$ puede ser mayor que 1, con el esfuerzo horizontal como principal mayor. Esta situación es común en los macizos rocosos y tiene consecuencias importantes en túneles y excavaciones profundas.

## Diagramas p-q y trayectorias de esfuerzos

Cuando se quieren representar muchos estados de esfuerzos, por ejemplo los sucesivos estados de una muestra durante un ensayo triaxial, dibujar todos los círculos de Mohr resulta confuso. Una alternativa es representar cada círculo por un solo punto, el de su cortante máximo, con coordenadas:

$$
p=\frac{\sigma_1+\sigma_3}{2}\qquad q=\frac{\sigma_1-\sigma_3}{2}
$$

La línea que une los puntos sucesivos se denomina **trayectoria de esfuerzos**. El punto $(p,q)$ es el punto más alto del círculo de Mohr: $p$ es la abscisa de su centro y $q$ su radio. En la {numref}`fig-pq-serie` se muestran seis círculos de un ensayo en el que $\sigma_3'$ se mantiene constante y $\sigma_1'$ aumenta; cada círculo queda reducido a un punto y los puntos forman una recta de pendiente 1. Las figuras de esta sección usan esfuerzos efectivos ($p'$, $q$) y un ángulo de fricción $\phi'=30°$ sin cohesión.

```{figure} images/4/pq_serie.webp
:width: 95%
:name: fig-pq-serie

Círculos de Mohr sucesivos y su representación como trayectoria de esfuerzos en el diagrama $p'$-$q$.
```

En el diagrama p-q la envolvente de falla de Mohr-Coulomb se transforma en la línea $K_f$, de ecuación $q=a+p\tan\alpha$, cuyos parámetros se relacionan con los de resistencia mediante $\sin\phi=\tan\alpha$ y $c=a/\cos\phi$. En la figura anterior $a=0$ y $\tan\alpha=\sin30°=0{,}5$. El elemento falla cuando la trayectoria alcanza la línea $K_f$, o, de forma equivalente, cuando el círculo toca la envolvente.

La forma de la trayectoria depende de cómo cambian los esfuerzos en la obra. La {numref}`fig-pq-casos` compara tres casos partiendo del mismo estado en reposo ($\sigma_v'=100$ kPa y $\sigma_h'=50$ kPa, es decir $K_0=0{,}5$). Cuando solo aumenta el esfuerzo vertical (carga con confinamiento constante) la trayectoria sube con pendiente $+1$, porque $p$ y $q$ aumentan lo mismo. Cuando el esfuerzo vertical se mantiene y el horizontal disminuye, como detrás de un muro que cede hacia afuera, $p$ disminuye mientras $q$ aumenta, y la pendiente es $-1$; la falla se alcanza en el estado activo, con $\sigma_h'=\sigma_v'/3$. Bajo un terraplén aumentan ambos esfuerzos, el vertical más que el horizontal, y la pendiente es intermedia.

```{figure} images/4/pq_casos.webp
:width: 100%
:name: fig-pq-casos

Círculos de Mohr (arriba) y trayectorias de esfuerzos p'-q (abajo) para tres casos: carga con confinamiento constante, descarga lateral y terraplén.
```

Las trayectorias muestran de un vistazo cómo se acerca cada elemento del terreno a la falla durante la construcción o la excavación, y son especialmente útiles para comparar condiciones drenadas y no drenadas (capítulo {ref}`cap-corte`). En condiciones no drenadas el exceso de presión de poros desplaza la trayectoria de esfuerzos efectivos horizontalmente respecto a la de esfuerzos totales, sin modificar $q$.

```{figure} images/4/s43_0501.webp
:width: 70%
:name: fig-trayectorias

Trayectorias de esfuerzos en el diagrama p-q.
```

## Lecturas recomendadas

- {cite:t}`holtz_introduction_1981`, capítulo 10, sobre el círculo de Mohr y el método del polo.
- {cite:t}`lambe_soil_1969`, capítulo 8, sobre trayectorias de esfuerzos.

## Ejercicios

1. Para $\sigma_1=200$ kPa (vertical) y $\sigma_3=80$ kPa (horizontal), encuentre con el método del polo los esfuerzos sobre un plano que buza 35°.
2. Dibuje la trayectoria de esfuerzos en el diagrama p-q de un elemento bajo el centro de un terraplén al aumentar la altura, y la de un elemento detrás de un muro que se desplaza hacia afuera.
3. ¿Qué indica sobre la historia geológica de un macizo un valor medido de $K_0=1{,}8$ a 50 m de profundidad?
