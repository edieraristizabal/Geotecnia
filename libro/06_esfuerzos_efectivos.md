(cap-efectivos)=
# Esfuerzos efectivos

:::{important}
**Objetivos de aprendizaje**

- Enunciar y deducir el principio de esfuerzo efectivo de Terzaghi.
- Calcular los perfiles de esfuerzo total, presión de poros y esfuerzo efectivo en un terreno estratificado.
- Evaluar el efecto del flujo vertical sobre los esfuerzos efectivos y calcular el gradiente crítico.
- Reconocer el papel de los esfuerzos efectivos en la resistencia y la deformación de los suelos.
:::

## Resistencia y deformación de los materiales

La resistencia es la capacidad de un material para soportar una carga sin fallar. En los suelos interesa principalmente la resistencia al corte, porque los suelos fallan por deslizamiento entre partículas. La relación entre esfuerzo y deformación de un suelo puede ser elástica, elastoplástica o elastoplástica con ablandamiento, en la que la resistencia alcanza un pico y luego desciende a un valor residual. Las arcillas sobreconsolidadas y las arenas densas muestran este ablandamiento, mientras que las rocas suelen tener un comportamiento frágil.

Para simplificar el análisis, muchas soluciones clásicas suponen que el suelo es un medio continuo, homogéneo, isotrópico y linealmente elástico. Es una idealización útil para calcular esfuerzos bajo cargas de trabajo (capítulo {ref}`cap-distribucion`), pero no describe el comportamiento cerca de la falla. Tanto la resistencia como la deformación de un suelo dependen de los esfuerzos que soporta su esqueleto de partículas, no del esfuerzo total. Ese es el contenido del principio de esfuerzo efectivo.

## El principio de esfuerzo efectivo

Terzaghi (1936) formuló el principio que es la base de la mecánica de suelos moderna. En sus palabras, todos los efectos medibles de un cambio de esfuerzo, como la compresión, la distorsión y el cambio de resistencia al corte, se deben exclusivamente a cambios en los esfuerzos efectivos. Por lo tanto, cualquier investigación sobre la estabilidad de un suelo saturado requiere conocer tanto el esfuerzo total como la presión de poros.

### Deducción

Considérese una columna de suelo saturado de área $A$, con un plano horizontal a una profundidad $z$ bajo el nivel freático, que coincide con la superficie. El peso total de la columna es la suma del peso de las partículas, $W_s$, y del peso del agua, $W_w=\gamma_wV_w$. Las partículas sumergidas reciben el empuje de Arquímedes, $U=\gamma_wV_s$, de modo que su peso efectivo es $W'_s=W_s-U$. Sustituyendo:

$$
W=W'_s+\gamma_w(V_s+V_w)=W'_s+\gamma_w\,A\,z
$$

Al dividir por el área se obtienen tres términos con significado físico. $W/A$ es el **esfuerzo total** $\sigma$, debido al peso de todo lo que hay sobre el plano. $W'_s/A$ es el **esfuerzo efectivo** $\sigma'$, transmitido por los contactos entre partículas. $\gamma_wz$ es la **presión de poros** $u$, que actúa en el agua con igual intensidad en todas las direcciones. Así:

$$
\boxed{\sigma'=\sigma-u}
$$

```{figure} images/5/s18_0507.webp
:width: 65%
:name: fig-efectivo

Esfuerzo total, presión de poros y esfuerzo efectivo.
```

El esfuerzo efectivo no es una fuerza que se pueda medir directamente en un contacto: es una diferencia de esfuerzos. Su utilidad radica en que controla el comportamiento del suelo. Un cambio de la presión de poros a esfuerzo total constante produce cambios de volumen y de resistencia, mientras que un aumento igual de $\sigma$ y de $u$ no produce efecto alguno. Por eso un suelo en el fondo de un lago profundo no se consolida por el peso del agua que tiene encima.

:::{admonition} Implicaciones geológicas
:class: tip
El principio explica fenómenos que el geólogo observa en campo. La subsidencia de ciudades por bombeo de acuíferos se debe al aumento del esfuerzo efectivo al bajar el nivel piezométrico. Los deslizamientos detonados por lluvia ocurren porque el aumento de la presión de poros reduce el esfuerzo efectivo normal sobre la superficie de falla. Y la resistencia de un sedimento que no se compactó, por estar sometido a sobrepresiones durante su depósito rápido, es anormalmente baja.
:::

## Perfiles de esfuerzos en un terreno estratificado

En condiciones hidrostáticas el esfuerzo total vertical a una profundidad $z$ es la suma de los pesos de los estratos suprayacentes, la presión de poros es $u=\gamma_wz_w$, donde $z_w$ es la profundidad bajo el nivel freático, y el esfuerzo efectivo resulta de la diferencia. Sobre el nivel freático se usa el peso unitario húmedo y, si se ignora la succión, $u=0$; bajo el nivel freático se usa el peso unitario saturado.

:::{admonition} Ejemplo resuelto: perfil de esfuerzos y efecto del descenso del nivel freático
:class: note
Un perfil se compone de 5 m de arena sobre 4 m de grava que descansa sobre roca. El nivel freático está a 2 m de profundidad. El peso unitario de la arena es 17 kN/m³ sobre el nivel freático y 20,5 kN/m³ por debajo; el de la grava saturada es 21,5 kN/m³. Use $\gamma_w=10$ kN/m³. Calcule $\sigma$, $u$ y $\sigma'$ hasta la roca, y analice qué ocurre si el nivel freático desciende hasta el contacto arena-grava.

| $z$ (m) | $\sigma$ (kPa) | $u$ (kPa) | $\sigma'$ (kPa) | $\sigma'$ con NF a 5 m (kPa) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 2 | $2\times17=34$ | 0 | 34 | 34 |
| 5 | $34+3\times20{,}5=95{,}5$ | 30 | 65,5 | $5\times17=85$ |
| 9 | $95{,}5+4\times21{,}5=181{,}5$ | 70 | 111,5 | $85+86-40=131$ |

Con el descenso del nivel freático, la arena entre 2 y 5 m pasa a estar húmeda (17 kN/m³) en lugar de saturada, y la presión de poros en la base disminuye de 70 a 40 kPa. El esfuerzo efectivo en la base aumenta de 111,5 a 131 kPa, un incremento de 17 %. Si bajo la grava hubiera una arcilla compresible, este aumento produciría asentamientos por consolidación.
:::

## Flujo vertical y esfuerzos efectivos

Cuando el agua fluye verticalmente a través del suelo, la presión de poros deja de ser hidrostática y el esfuerzo efectivo cambia. Con flujo **descendente** la fuerza de filtración actúa en el mismo sentido que el peso y el esfuerzo efectivo aumenta. Con flujo **ascendente** ocurre lo contrario. A una profundidad $z$ dentro de un suelo con flujo ascendente y gradiente $i$:

$$
\sigma'=z\,\gamma'-i\,z\,\gamma_w
$$

El esfuerzo efectivo se anula cuando el gradiente alcanza el valor crítico:

$$
i_{cr}=\frac{\gamma'}{\gamma_w}=\frac{G_s-1}{1+e}
$$

En ese momento la arena pierde toda su resistencia y se comporta como un líquido denso. Es la condición de **ebullición** o arena movediza, que se produce aguas abajo de presas, en el fondo de excavaciones bajo el nivel freático y en surgencias naturales. Los suelos finos no llegan a este estado tan fácilmente porque la cohesión los mantiene unidos.

```{figure} images/5/s26_0515.webp
:width: 50%
:name: fig-ascendente

Flujo ascendente a través de una muestra de suelo.
```

:::{admonition} Ejemplo resuelto: gradiente crítico
:class: note
Una arena tiene $G_s=2{,}65$ y $e=0{,}60$. Calcule el gradiente crítico y el factor de seguridad contra la ebullición si en el fondo de una excavación el gradiente de salida es 0,45.

$i_{cr}=(2{,}65-1)/(1+0{,}60)=1{,}03$. El factor de seguridad es $FS=i_{cr}/i=1{,}03/0{,}45=2{,}3$. En excavaciones se suele exigir un valor mínimo entre 1,5 y 2 (en obras hidráulicas como pies de presa se exigen 3 a 5), porque el gradiente se concentra en los bordes de la excavación y porque la erosión interna puede comenzar con gradientes menores que el crítico. Aquí el valor de 2,3 cumple.
:::

### Flujo descendente

Con flujo descendente ocurre lo contrario: la fuerza de filtración, $j=i\gamma_w$, se suma al peso sumergido del suelo y el esfuerzo efectivo aumenta,

$$
\sigma'=z\,\gamma'+i\,z\,\gamma_w
$$

Es el caso de la infiltración de la lluvia o de un embalse hacia un estrato permeable inferior, y del abatimiento del nivel freático por bombeo. El aumento del esfuerzo efectivo hace que el suelo se consolide, y en depósitos compresibles es una causa frecuente de subsidencia.

::::{admonition} Ejemplo resuelto: infiltración descendente a través de un estrato de arena limosa
:class: note
Una lámina de agua de 2 m cubre un estrato de arena limosa de 5 m de espesor ($\gamma_{sat}=19$ kN/m³) que descansa sobre una grava drenante. Un piezómetro instalado en la grava indica una carga total de 4 m sobre la base de la arena (cota 0), mientras que la carga en la superficie del agua es 7 m. Use $\gamma_w=10$ kN/m³. Calcule el gradiente, y los esfuerzos total, de poros y efectivo en el centro y en la base del estrato, y compárelos con la condición sin flujo.

**Gradiente:** $\Delta h=7-4=3$ m a través de $L=5$ m, de modo que $i=3/5=0{,}6$ hacia abajo. La fuerza de filtración es $j=i\gamma_w=6$ kN/m³, que se suma al peso sumergido $\gamma'=19-10=9$ kN/m³.

**En la base ($z=5$ m):** $\sigma=2(10)+5(19)=115$ kPa. La presión de poros se obtiene de la carga medida: $u=\gamma_w(h-z_{elev})=10(4-0)=40$ kPa. Entonces $\sigma'=115-40=75$ kPa.

**En el centro ($z=2{,}5$ m):** la carga varía linealmente de 7 a 4 m, de modo que $h=5{,}5$ m a la cota 2,5 m. Así $u=10(5{,}5-2{,}5)=30$ kPa, $\sigma=20+2{,}5(19)=67{,}5$ kPa y $\sigma'=37{,}5$ kPa.

**Comprobación:** $\sigma'=z\gamma'+iz\gamma_w=5(9)+0{,}6(5)(10)=45+30=75$ kPa.

**Sin flujo** (hidrostática), la presión de poros en la base sería $10(2+5)=70$ kPa y $\sigma'=45$ kPa. El flujo descendente reduce la presión de poros en 30 kPa y aumenta por esa misma cantidad el esfuerzo efectivo, un incremento de 67 %. Si debajo hubiera una arcilla blanda, ese incremento se transmitiría a ella y produciría asentamientos por consolidación. En este caso el flujo es estable: el gradiente descendente no genera riesgo de ebullición, que solo se presenta cuando el flujo es ascendente.

```{figure} images/5/flujo_descendente.webp
:width: 100%
:name: fig-flujo-descendente

Infiltración descendente a través de un estrato de arena limosa (izquierda) y perfiles de esfuerzos con y sin flujo (derecha).
```
::::

## Suelos parcialmente saturados

En la zona no saturada el agua y el aire comparten los poros y el principio de Terzaghi no se aplica directamente. Bishop (1959) propuso una extensión:

$$
\sigma'=(\sigma-u_a)+\chi\,(u_a-u_w)
$$

donde $(u_a-u_w)$ es la succión matricial y $\chi$ un parámetro que varía entre 0 (suelo seco) y 1 (suelo saturado). La succión aumenta el esfuerzo efectivo y con él la resistencia. Cuando la lluvia satura el suelo, la succión desaparece y la resistencia disminuye, aunque no se forme un nivel freático. Este mecanismo, estudiado por {cite:t}`fredlund_unsaturated_1993` y {cite:t}`lu_unsaturated_2004`, es esencial para entender la estabilidad de las laderas en suelos residuales tropicales.

## Lecturas recomendadas

- {cite:t}`das_fundamentos_2001`, capítulo 7.
- {cite:t}`terzaghi_soil_1996`, capítulo sobre el principio de esfuerzo efectivo.
- {cite:t}`lu_unsaturated_2004`, capítulo 5, sobre esfuerzo efectivo en suelos no saturados.

## Ejercicios

1. Calcule los esfuerzos total y efectivo y la presión de poros a 15 m bajo el fondo de un lago de 6 m de profundidad, en una arcilla con $w=40\,\%$ y $G_s=2{,}65$.
2. Repita el ejemplo del perfil arena-grava suponiendo que un acuífero confinado en la grava tiene una carga piezométrica 3 m sobre la superficie del terreno.
3. Explique por qué una excavación en arena bajo el nivel freático puede fallar por el fondo aunque sus taludes sean estables.
