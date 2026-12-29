(cap-suelos)=
# Mecánica de suelos: origen, descripción y clasificación

:::{important}
**Objetivos de aprendizaje**

- Relacionar el origen geológico de un suelo (residual o transportado) con su comportamiento ingenieril.
- Describir un perfil de meteorización con las clasificaciones de Dearman y de Deere y Patton.
- Reconocer los minerales de arcilla y su influencia en la plasticidad y el cambio de volumen.
- Calcular las relaciones de fase de un suelo.
- Clasificar un suelo con la granulometría, los límites de Atterberg y el Sistema Unificado (USCS).
:::

## ¿Qué es un suelo?

La palabra suelo tiene significados distintos según quien la use. Para el edafólogo es el material terrestre alterado por procesos físicos, químicos y biológicos que permite el desarrollo de la vida vegetal: un cuerpo natural organizado en horizontes. Para el ingeniero es, de manera pragmática, cualquier material terrestre que se puede excavar sin explosivos, un agregado de partículas sólidas con vacíos llenos de agua y aire. El geólogo combina ambas visiones: el suelo es un producto de la meteorización de las rocas, que puede permanecer en el sitio donde se formó o haber sido transportado, y cuyas propiedades heredan la historia de ese origen.

Esta visión geológica no es un detalle académico. Dos suelos con la misma granulometría y los mismos límites de Atterberg pueden comportarse de manera muy diferente si uno es un depósito aluvial normalmente consolidado y el otro un saprolito con las diaclasas de la roca parental todavía presentes. Los ensayos de laboratorio sobre muestras pequeñas no capturan esas estructuras; la descripción geológica sí.

## Meteorización

La meteorización es el proceso de alteración y separación de la roca y de los materiales del suelo sobre y cerca de la superficie terrestre, por descomposición química o desintegración física {cite:p}`anon_1995`. Ocurre porque los minerales que se formaron en condiciones de alta presión y temperatura son inestables en el ambiente superficial, con agua, oxígeno y dióxido de carbono abundantes.

```{figure} images/1A/s04_0289.webp
:width: 70%
:name: fig-meteorizacion

La meteorización transforma la roca en suelo como respuesta al desequilibrio entre las condiciones de formación de los minerales y el ambiente superficial.
```

Se distinguen dos tipos de meteorización. La **mecánica** desintegra la roca sin cambiar su composición: reduce el tamaño de los fragmentos por expansión térmica, crecimiento de cristales de sal o hielo, descompresión o acción de las raíces. La **química** descompone los minerales y altera la composición química y mineralógica: la hidrólisis de los feldespatos produce minerales de arcilla, la oxidación libera hierro y la disolución remueve los cationes más móviles. En ambientes tropicales húmedos como los Andes colombianos predomina la meteorización química, y los perfiles de alteración pueden alcanzar decenas de metros de espesor.

Los factores que controlan la meteorización son el **clima** (precipitación y temperatura), la **litología** (mineralogía, textura, estructura y enlaces minerales), la **topografía y el drenaje**, que determinan el tiempo de residencia del agua, la **biosfera** y el **tiempo**. La serie de Goldich ordena los silicatos según su susceptibilidad a la meteorización, que es la inversa del orden de cristalización de la serie de Bowen: el olivino y la plagioclasa cálcica se alteran rápidamente, mientras que el cuarzo es casi inalterable. La movilidad relativa de los cationes durante la meteorización sigue el orden Ca > Na > Mg > K > Si > Fe > Al, por lo que los perfiles muy meteorizados se empobrecen en bases y se enriquecen en hierro y aluminio.

```{figure} images/1A/s12_0296.webp
:width: 60%
:name: fig-goldich

Susceptibilidad de los silicatos a la meteorización (serie de Goldich).
```

El grado de meteorización se cuantifica con índices químicos que comparan la proporción de elementos móviles e inmóviles, como el índice químico de alteración (CIA) de {cite:t}`nesbitt_early_1982`. En suelos residuales del Valle de Aburrá, {cite:t}`aristizabal_weathering_2005` mostraron que estos índices permiten diferenciar los horizontes del perfil y seguir la evolución desde la roca fresca hasta el suelo residual en granitoides y anfibolitas.

## Suelos residuales y transportados

Los **suelos residuales** se forman por meteorización in situ y permanecen sobre la roca de la que derivan. Los **suelos transportados** fueron movilizados por la gravedad (coluviones), el agua (aluviones, depósitos lacustres y marinos), el viento (loess, dunas), el hielo (morrenas) o la actividad volcánica (cenizas y flujos piroclásticos), y se depositaron en un sitio diferente al de su origen.

```{figure} images/1B/s03_0317.webp
:width: 55%
:name: fig-tipos-suelos

Suelos residuales, formados por meteorización in situ, y suelos transportados, formados por meteorización seguida de transporte.
```

Esta distinción tiene consecuencias directas. Los suelos transportados suelen estar estratificados, con propiedades relativamente homogéneas dentro de cada capa y una historia de esfuerzos que se puede reconstruir con la teoría de la consolidación. Los suelos residuales, en cambio, presentan una variación gradual de propiedades con la profundidad, conservan con frecuencia estructuras heredadas de la roca (diaclasas, foliación, venas, diques) que actúan como planos de debilidad, y su resistencia proviene en buena parte de la cementación y de la succión, no de la historia de carga. Por eso los conceptos de consolidación normal o sobreconsolidación, desarrollados para arcillas sedimentarias, no se aplican directamente a los suelos residuales tropicales {cite:p}`wesley_tropical_2010`.

## Perfil de meteorización

El perfil de un suelo es la sección vertical del terreno constituida por una secuencia de horizontes separables por sus características morfológicas, físicas, químicas y mineralógicas. En un perfil típico de meteorización en roca cristalina se reconocen, de arriba hacia abajo, el suelo residual, en el que se ha perdido toda la estructura de la roca; el saprolito, que conserva la fábrica y las estructuras de la roca aunque esta se ha descompuesto a un material que se puede excavar; la roca meteorizada, en la que bloques de roca se separan por zonas alteradas; y la roca parental fresca. El conjunto de los materiales sobre la roca fresca se denomina **regolito**. La frontera entre lo que se estudia con la mecánica de suelos y lo que se estudia con la mecánica de rocas cae dentro de este perfil y suele ser difusa.

Las dos clasificaciones más usadas son la de Dearman, adoptada por la Sociedad Geológica de Londres {cite:p}`anon_1995`, y la de {cite:t}`deere_slope_1971`.

```{figure} images/1B/s08_0322.webp
:width: 75%
:name: fig-dearman

Perfil de meteorización de un suelo residual tropical según la clasificación de Dearman. Fuente: Anon (1990).
```

```{figure} images/1B/s09_0323.webp
:width: 75%
:name: fig-deere

Perfil de meteorización según Deere y Patton (1971).
```

| Dearman | Deere y Patton (1971) | Zona |
|---|---|---|
| VI. Suelo residual: sin estructura ni fábrica de la roca parental | IA. Suelo residual con materia orgánica; IB. Suelo residual sin estructura heredada | Suelo residual |
| V. Completamente meteorizada: conserva estructura y fábrica | IC. Saprolito: conserva estructura y fábrica | Suelo saprolítico |
| IV. Muy meteorizada: menos de 50 % de bloques | IIA. Transición entre saprolito y roca meteorizada | Roca meteorizada |
| III. Moderadamente meteorizada: más de 50 % de bloques | IIA | Roca meteorizada |
| II. Ligeramente meteorizada: decoloración | IIB. Roca parcialmente meteorizada | Roca meteorizada |
| I. Roca fresca | III. Roca sin meteorizar | Roca parental |

:::{admonition} Implicaciones geotécnicas del perfil
:class: tip
La zona de transición (grados IV y III, o IIA) es la más problemática: combina bloques de roca resistente con una matriz débil y permeable, concentra el flujo de agua subterránea y es el nivel donde se ubica con frecuencia la superficie de falla de los deslizamientos en suelos residuales. Los sondeos con recuperación baja en esta zona deben interpretarse con cuidado, porque lo que no se recupera suele ser justamente el material más débil.
:::

### La catena

La catena describe la variación lateral de los suelos a lo largo de una ladera, desde la divisoria hasta el fondo del valle, como resultado de la posición topográfica, el drenaje y el transporte de materiales. En la parte alta, bien drenada, predominan los suelos residuales delgados; en la ladera media actúan la erosión y los movimientos en masa; y en la base se acumulan los coluviones y los aluviones, con drenaje deficiente ({numref}`fig-catena`). La catena recuerda que el perfil de suelo no es una propiedad de un punto sino de un paisaje, y que su espesor y composición cambian sistemáticamente con la geomorfología.

```{figure} images/1B/catena_perfiles.webp
:width: 75%
:name: fig-catena

Catena: perfiles de suelo en cuatro posiciones de una ladera (A divisoria, B ladera media, C pie de ladera, D fondo de valle). El suelo residual y el saprolito son delgados arriba, el coluvión se acumula al pie, el aluvión llena el fondo del valle y el nivel freático se acerca a la superficie hacia abajo.
```

## Los minerales de arcilla

Las arcillas son productos de la meteorización con partículas generalmente menores de 2 µm, constituidas por aluminosilicatos hidratados de origen secundario cuyo comportamiento está dominado por la actividad electroquímica de su superficie. Su estructura cristalina se construye con dos unidades básicas: láminas de tetraedros de sílice y láminas de octaedros de alúmina o magnesia. La forma en que se apilan estas láminas define los grupos principales.

La **caolinita** (estructura 1:1) se forma por meteorización de los feldespatos en condiciones de precipitación abundante y alta temperatura, típicas del trópico húmedo. Sus láminas están unidas por enlaces de hidrógeno fuertes, por lo que tiene baja absorción de agua y baja susceptibilidad a la expansión y la retracción. La haloisita, del mismo grupo, es frecuente en suelos derivados de rocas volcánicas y cenizas.

La **illita** (estructura 2:1) resulta de la meteorización de las micas. Los iones de potasio entre las láminas limitan la entrada de agua, de modo que su actividad es intermedia.

La **montmorillonita** (grupo de las esmectitas, estructura 2:1) se forma en ambientes con drenaje deficiente y abundancia de bases, con frecuencia a partir de la plagioclasa en depósitos de ceniza volcánica. Los enlaces débiles entre láminas permiten la entrada de agua, lo que produce un aumento de volumen considerable. Los suelos ricos en esmectitas son **expansivos** y tienen resistencia residual muy baja, con ángulos de fricción que pueden caer por debajo de 10°.

```{figure} images/1A/s19_0304.webp
:width: 55%
:name: fig-arcillas

Estructura de los minerales de arcilla a partir de láminas tetraédricas y octaédricas.
```

## Relaciones de fase

Un suelo es un sistema de tres fases: sólidos, agua y aire. Para describirlo se separan idealmente las fases en un diagrama en el que se indican los volúmenes y los pesos de cada una.

```{figure} images/1B/s30_0348.webp
:width: 65%
:name: fig-fases

Diagrama de fases de un suelo. Fuente: Das (2001).
```

Las relaciones volumétricas más usadas son la relación de vacíos, la porosidad y el grado de saturación:

$$
e=\frac{V_v}{V_s}\qquad n=\frac{V_v}{V}=\frac{e}{1+e}\qquad S=\frac{V_w}{V_v}
$$

La relación gravimétrica fundamental es el contenido de agua o humedad, $w=W_w/W_s$, y la densidad de los sólidos se expresa con la gravedad específica $G_s=\gamma_s/\gamma_w$, que para la mayoría de los suelos minerales está entre 2,60 y 2,80. Estas variables se relacionan mediante la ecuación $S\,e = w\,G_s$, y los pesos unitarios se expresan como:

$$
\gamma=\frac{(G_s+S\,e)\,\gamma_w}{1+e}\qquad
\gamma_d=\frac{G_s\,\gamma_w}{1+e}=\frac{\gamma}{1+w}\qquad
\gamma_{sat}=\frac{(G_s+e)\,\gamma_w}{1+e}\qquad
\gamma'=\gamma_{sat}-\gamma_w
$$

En los suelos granulares el estado de compacidad se describe con la **densidad relativa**, que compara la relación de vacíos natural con los valores máximo y mínimo que el suelo admite:

$$
D_r=\frac{e_{max}-e}{e_{max}-e_{min}}
$$

:::{admonition} Ejemplo resuelto: relaciones de fase
:class: note
Una muestra de arena de una terraza aluvial de un río andino, tomada en un apique a 2 m de profundidad y por encima del nivel freático, tiene un peso unitario húmedo $\gamma=18{,}0$ kN/m³, una humedad $w=12\,\%$ y una gravedad específica $G_s=2{,}65$. En laboratorio se determinaron $e_{max}=0{,}85$ y $e_{min}=0{,}45$. Calcule $\gamma_d$, $e$, $n$, $S$ y $D_r$.

**Peso unitario seco:** $\gamma_d=\gamma/(1+w)=18{,}0/1{,}12=16{,}07$ kN/m³.

**Relación de vacíos:** de $\gamma_d=G_s\gamma_w/(1+e)$ se obtiene $e=G_s\gamma_w/\gamma_d-1=2{,}65\times9{,}81/16{,}07-1=0{,}618$.

**Porosidad:** $n=e/(1+e)=0{,}618/1{,}618=0{,}382$.

**Grado de saturación:** $S=wG_s/e=0{,}12\times2{,}65/0{,}618=0{,}515$, es decir, 51,5 %.

**Densidad relativa:** $D_r=(0{,}85-0{,}618)/(0{,}85-0{,}45)=0{,}58$. La arena está en estado medianamente denso.

**Lectura geológica.** Un $G_s$ de 2,65 es el valor típico del cuarzo y los feldespatos, de modo que se trata de una arena madura, sin fracción apreciable de minerales pesados ni de fragmentos de roca alterada. Que la terraza sea de arena limpia indica un depósito de canal de energía media, bien lavado, y su compacidad no es una propiedad del material sino de su historia: una arena bien seleccionada se acomoda peor que una bien gradada, y un depósito reciente, sin sobrecarga ni vibración, suele quedar más suelto de lo que sugiere su edad. Con $S=51{,}5\,\%$ el agua ocupa solo la mitad de los vacíos y se retiene por capilaridad entre los granos, lo que le da a la arena una cohesión aparente que desaparece al saturarse. Si el depósito se inundara o el nivel freático ascendiera, el peso unitario pasaría de 18,0 a $\gamma_{sat}=(2{,}65+0{,}618)\times9{,}81/1{,}618=19{,}8$ kN/m³ y se perdería esa succión, de modo que una excavación que hoy se sostiene vertical podría fallar tras una lluvia prolongada. Además, una arena limpia, saturada y con $D_r$ cercana al 60 % está en el límite superior de la susceptibilidad a la licuación bajo sismo, por lo que en un sitio de amenaza sísmica intermedia o alta la evaluación se hace con SPT o CPT según el Título H de la NSR-10 ({ref}`cap-normativo`).

Para el geólogo, los números de la muestra se convierten en decisiones de campo: confirmar con una exploración si el depósito es continuo y cuál es su espesor, ubicar el nivel freático en época lluviosa y no solo el del día del muestreo, y pedir ensayos sobre muestras inalteradas o ensayos in situ, ya que la compacidad natural de una arena se destruye al muestrear sin cuidado.
:::

:::{admonition} Ejemplo resuelto: relaciones de fase en un suelo residual y su saprolito
:class: note
En una ladera del Valle de Aburrá desarrollada sobre anfibolitas se abrió un apique profundo en época lluviosa y se tomaron dos muestras inalteradas de bloque: una del suelo residual maduro (horizonte IB, a 1,5 m) y otra del saprolito (horizonte IIB, a 5 m). Los datos de laboratorio, que se toman aquí como valores de ejemplo y no de un sitio real, son:

| Muestra | $\gamma$ (kN/m³) | $w$ (%) | $G_s$ |
|---|---|---|---|
| Suelo residual maduro (IB) | 17,5 | 30 | 2,75 |
| Saprolito (IIB) | 18,2 | 24 | 2,72 |

Calcule $\gamma_d$, $e$, $n$ y $S$ de cada una, y la humedad y el peso unitario que alcanzarían saturadas.

**Suelo residual maduro:** $\gamma_d=17{,}5/1{,}30=13{,}46$ kN/m³; $e=2{,}75\times9{,}81/13{,}46-1=1{,}004$; $n=1{,}004/2{,}004=0{,}501$; $S=0{,}30\times2{,}75/1{,}004=0{,}82$. Saturada, $w_{sat}=e/G_s=36{,}5\,\%$ y $\gamma_{sat}=(2{,}75+1{,}004)\times9{,}81/2{,}004=18{,}4$ kN/m³.

**Saprolito:** $\gamma_d=18{,}2/1{,}24=14{,}68$ kN/m³; $e=2{,}72\times9{,}81/14{,}68-1=0{,}818$; $n=0{,}818/1{,}818=0{,}450$; $S=0{,}24\times2{,}72/0{,}818=0{,}80$. Saturado, $w_{sat}=30{,}1\,\%$ y $\gamma_{sat}=(2{,}72+0{,}818)\times9{,}81/1{,}818=19{,}1$ kN/m³.

**Lectura geológica.** Las dos muestras son porosas ($n$ de 45 a 50 %) y tienen una humedad alta aunque no están saturadas, algo normal en suelos residuales tropicales y que no se parece al comportamiento de un suelo transportado de la misma densidad. La porosidad no viene de un depósito suelto sino de la meteorización: al hidrolizarse las plagioclasas y los anfíboles se pierde masa en solución, se forman arcillas caoliníticas y óxidos de hierro, y quedan vacíos heredados de la estructura de la roca. Por eso el saprolito, que conserva la foliación y las diaclasas de la anfibolita, tiene menos vacíos ($e=0{,}82$) que el suelo residual maduro ($e=1{,}00$), donde la estructura ya colapsó y se reorganizó en agregados con macroporos entre ellos. El $G_s$ de 2,72 a 2,75 combina dos efectos: el caolín lo baja respecto al de la roca fresca y los óxidos de hierro lo suben. Un valor muy bajo, cercano a 2,60, indicaría un perfil lixiviado y caolinizado; uno alto, un perfil rico en óxidos o con relictos de la roca.

El grado de saturación de 80 % en plena temporada de lluvias dice que el perfil está cerca de su estado crítico. Para saturarlo basta agregar unos 90 litros de agua por metro cúbico de suelo ($(1-S)\,n\approx0{,}09$ m³/m³ en ambas muestras), y el peso unitario solo aumenta un 5 % (de 17,5 a 18,4 y de 18,2 a 19,1 kN/m³). Esto indica que, en laderas de suelos residuales, el factor que desencadena un deslizamiento no es el peso adicional del agua sino la pérdida de succión y el aumento de la presión de poros, que reducen la resistencia efectiva. Por la misma razón, el contenido de agua medido en una muestra solo vale si se conserva sin secarse y se asocia con la fecha del muestreo.

Para el geólogo, el resultado ordena la exploración y el análisis. La zona donde el saprolito se acerca a la roca, con diaclasas heredadas y mayor permeabilidad que el suelo residual que la cubre, es la que concentra la infiltración y suele localizar la superficie de falla (véase el recuadro del perfil de meteorización). Los valores de $e$ y $n$ de cada horizonte alimentan después la conductividad hidráulica, la compresibilidad y la resistencia, y las muestras deben ser inalteradas porque el remoldeo destruye la estructura heredada que explica las propiedades.
:::

## Granulometría

La distribución del tamaño de las partículas se determina por tamizado para la fracción gruesa (mayor de 0,075 mm, tamiz N.º 200) y por sedimentación (hidrómetro) para la fracción fina. El resultado se presenta como una curva granulométrica del porcentaje que pasa en función del diámetro, en escala logarítmica.

```{figure} images/1B/s22_0336.webp
:width: 70%
:name: fig-granulometria

Curva granulométrica y diámetros característicos.
```

De la curva se obtienen los diámetros por debajo de los cuales está el 10, 30 y 60 % del material ($D_{10}$, $D_{30}$ y $D_{60}$), con los que se calculan el coeficiente de uniformidad y el de curvatura:

$$
C_u=\frac{D_{60}}{D_{10}}\qquad C_c=\frac{D_{30}^2}{D_{10}\,D_{60}}
$$

Un suelo está **bien gradado** cuando tiene una amplia gama de tamaños ($C_u>4$ para gravas o $C_u>6$ para arenas, y $1\le C_c\le3$). Para el ingeniero un suelo bien gradado tiene un mejor comportamiento, porque las partículas pequeñas llenan los vacíos entre las grandes. Para el geólogo ese mismo suelo está **mal seleccionado**: la terminología es opuesta y conviene no confundirla. La forma de la curva tiene además un significado genético. Las arenas eólicas y de playa son uniformes, los depósitos glaciares y los coluviones son muy bien gradados, y los suelos residuales suelen presentar curvas extendidas que reflejan la descomposición progresiva de los granos.

## Plasticidad y límites de Atterberg

La consistencia de un suelo fino, es decir, su resistencia a fluir, depende de su contenido de agua. Atterberg definió los contenidos de humedad en las transiciones entre estados: el **límite líquido** ($LL$) separa el estado líquido del plástico, el **límite plástico** ($LP$) separa el plástico del semisólido, y el **límite de contracción** ($LC$) marca el contenido de agua por debajo del cual el suelo ya no reduce su volumen al secarse. Se determinan sobre la fracción que pasa el tamiz N.º 40 (0,425 mm).

A partir de los límites se definen el índice de plasticidad, el índice de liquidez y la actividad:

$$
IP = LL - LP\qquad IL=\frac{w-LP}{IP}\qquad A=\frac{IP}{\%\ \text{arcilla}\ (<2\ \mu m)}
$$

La actividad, propuesta por Skempton (1953), es una medida aproximada de la superficie específica de las partículas y, por tanto, del tipo de mineral de arcilla: la caolinita tiene actividades del orden de 0,4, la illita cerca de 0,9 y la montmorillonita sódica valores superiores a 4. Un índice de liquidez cercano o superior a 1 indica que el suelo está en su estado natural con una humedad próxima al límite líquido, típico de arcillas sensibles que pierden gran parte de su resistencia al ser remoldeadas. La **sensibilidad** se define como el cociente entre la resistencia a la compresión inconfinada inalterada y la remoldeada.

```{figure} images/1B/s24_0341.webp
:width: 70%
:name: fig-casagrande

Carta de plasticidad de Casagrande.
```

## Sistema Unificado de Clasificación de Suelos (USCS)

El USCS (ASTM D2487) asigna a cada suelo un símbolo de dos letras. La primera indica el tipo principal: G (grava), S (arena), M (limo), C (arcilla), O (orgánico) y Pt (turba). La segunda indica la gradación en los suelos gruesos (W, bien gradado; P, mal gradado) o la plasticidad en los finos (L, baja, con $LL<50$; H, alta, con $LL\ge50$). Un suelo es grueso si más del 50 % queda retenido en el tamiz N.º 200, y fino en caso contrario. Los suelos finos se clasifican con la carta de plasticidad: los puntos por encima de la **línea A**, $IP=0{,}73\,(LL-20)$, corresponden a arcillas, y los que están por debajo a limos.

:::{admonition} Ejemplo resuelto: clasificación USCS
:class: note
Un suelo residual de anfibolita tiene 68 % de finos, $LL=45$ y $LP=25$. Clasifíquelo.

Como más del 50 % pasa el tamiz N.º 200, es un suelo fino. $IP=45-25=20$. En la línea A, para $LL=45$, $IP_A=0{,}73\,(45-20)=18{,}3$. Como $IP=20>18{,}3$ y $LL<50$, el suelo es una **arcilla de baja plasticidad, CL**.

Una advertencia para suelos residuales: el secado previo de la muestra puede cambiar los límites de forma irreversible, en especial en suelos con haloisita o alófano derivados de cenizas volcánicas. Los ensayos deben hacerse desde la humedad natural.
:::

## Suelos con comportamiento especial

Algunos suelos requieren atención particular porque su comportamiento no se describe bien con los parámetros convencionales. Los **suelos colapsables** sufren una disminución rápida de volumen al aumentar su contenido de agua bajo carga. Se caracterizan por una estructura macroporosa, con relación de vacíos alta, granulometría predominantemente fina con limos y arcillas, y una fábrica de partículas mayores separadas por espacios abiertos y unidas por puentes de arcilla o sales solubles {cite:p}`reginatto_1977`. Los loess, algunos suelos residuales muy lixiviados y ciertos depósitos de cenizas volcánicas pertenecen a este grupo. Los **suelos expansivos**, ricos en esmectitas, cambian de volumen con los ciclos de humedecimiento y secado y dañan cimentaciones livianas y pavimentos. Las **arcillas sensibles** pierden su resistencia al ser remoldeadas. La NSR-10 trata estos casos en el capítulo H.9.

## Lecturas recomendadas

- {cite:t}`das_fundamentos_2001`, capítulos 2 y 3.
- {cite:t}`gonzalez_de_vallejo_ingenieria_2002`, capítulo 2.
- {cite:t}`aristizabal_weathering_2005`, sobre perfiles de meteorización en el Valle de Aburrá.
- {cite:t}`aristizabal_2011`, sobre la caracterización geotécnica de perfiles de meteorización en rocas ígneas tropicales.

## Ejercicios

1. Una muestra saturada de arcilla tiene $w=38\,\%$ y $G_s=2{,}70$. Calcule $e$, $\gamma_{sat}$ y $\gamma'$.
2. Dibuje un perfil de meteorización de un granitoide en clima tropical húmedo, indique las zonas según Dearman y señale dónde esperaría la superficie de falla de un deslizamiento.
3. Un suelo tiene $LL=62$ y $LP=30$, con 85 % de finos y 30 % de partículas menores de 2 µm. Clasifíquelo según el USCS y estime el mineral de arcilla dominante a partir de su actividad.
