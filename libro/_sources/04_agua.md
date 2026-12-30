(cap-agua)=
# El agua en el suelo y en el macizo rocoso

:::{important}
**Objetivos de aprendizaje**

- Describir los estados del agua en el suelo, la capilaridad y la succión en suelos parcialmente saturados.
- Aplicar la ley de Darcy y estimar la conductividad hidráulica de suelos y macizos.
- Calcular la conductividad equivalente de un medio estratificado.
- Interpretar una red de flujo y calcular el caudal de filtración.
- Explicar las fuerzas de filtración, el sifonamiento y los criterios de diseño de filtros.
:::

## Por qué el agua importa

La mayoría de los problemas geotécnicos son, en el fondo, problemas de agua. La presión del agua en los poros reduce el esfuerzo efectivo y con él la resistencia al corte; el flujo arrastra partículas y produce erosión interna; los cambios de humedad hacen expandir o colapsar ciertos suelos; y la lluvia es el principal detonante de los deslizamientos en Colombia. Para el geólogo, el agua subterránea es además una variable que se puede predecir a partir de la geología: la estratigrafía, la estructura y el perfil de meteorización definen por dónde fluye el agua y dónde se acumula.

```{figure} images/3A/s03_0415.webp
:width: 55%
:name: fig-efectos-agua

El agua es el factor común en la mayoría de las fallas geotécnicas.
```

## El agua en el ciclo hidrológico y en el perfil de suelo

La lluvia que llega a una ladera se reparte entre la intercepción por la vegetación, la escorrentía superficial, la evapotranspiración y la infiltración. El agua infiltrada atraviesa primero la **zona no saturada** o vadosa, donde los poros contienen agua y aire, y alcanza la **zona saturada**, limitada en su parte superior por el nivel freático, donde la presión del agua es igual a la atmosférica. Por debajo del nivel freático la presión de poros es positiva; por encima es negativa, y se denomina **succión**. Cuando la capacidad de infiltración del suelo se excede o cuando el agua encuentra un contraste de permeabilidad, como el contacto entre un coluvión y un saprolito, se forman niveles colgados y flujo subsuperficial paralelo a la ladera.

```{figure} images/3A/s08_0421.webp
:width: 70%
:name: fig-agua-ladera

Estados del agua en el perfil de suelo, desde la zona seca hasta la saturada.
```

## Tensión superficial, capilaridad y succión

La tensión superficial es la energía necesaria para aumentar la superficie de un líquido por unidad de área. Surge porque las moléculas de la superficie reciben una fuerza neta de atracción hacia el interior, mientras que en el seno del líquido las fuerzas se anulan. Combinada con la adhesión entre el agua y las superficies sólidas, produce la **capilaridad**: en un tubo de diámetro $d$ el agua asciende hasta una altura

$$
h_c=\frac{4\,T\cos\alpha}{\gamma_w\,d}
$$

donde $T\approx0{,}073$ N/m a 20 °C y $\alpha$ es el ángulo de contacto. Para agua y vidrio limpio ($\alpha\approx0$) resulta aproximadamente $h_c\,(\text{m})\approx 0{,}03/d\,(\text{mm})$. En los suelos los poros se comportan como tubos capilares irregulares, y Hazen propuso estimar el ascenso capilar con $h_c=C/(e\,D_{10})$, con $C$ entre 0,1 y 0,5 cm². En arenas gruesas el ascenso es de pocos centímetros; en limos y arcillas puede alcanzar varios metros.

```{figure} images/3A/s13_0428.webp
:width: 65%
:name: fig-capilaridad

Efectos capilares y succión en el suelo.
```

En la zona capilar el agua está a presión negativa ($u=-\gamma_w z$ sobre el nivel freático en condiciones hidrostáticas). Esa presión negativa, o **succión matricial** $(u_a-u_w)$, tira de las partículas entre sí y genera una resistencia adicional que en la práctica se percibe como cohesión aparente. Es la razón por la que la arena húmeda permite hacer castillos que se desmoronan al secarse o al saturarse. Además de la matricial existe una **succión osmótica**, función de la química del fluido de poros.

La relación entre el contenido de agua y la succión se describe con la **curva característica suelo-agua**. Muestra que el suelo permanece saturado hasta un valor de entrada de aire y que, a partir de ese punto, pierde agua rápidamente. La curva presenta **histéresis**: el secado y el humedecimiento siguen caminos diferentes.

```{figure} images/3A/s16_0433.webp
:width: 60%
:name: fig-swcc

Curva característica suelo-agua.
```

:::{admonition} Succión y deslizamientos tropicales
:class: tip
En las laderas andinas los suelos residuales suelen estar no saturados durante buena parte del año, y la succión aporta una fracción importante de su resistencia. Durante una lluvia prolongada el frente de humedecimiento avanza, la succión desaparece y la resistencia cae sin que necesariamente se forme un nivel freático. Este mecanismo explica muchos deslizamientos superficiales que se producen en laderas donde los piezómetros no registran presiones positivas.
:::

## Flujo unidimensional y ley de Darcy

### Carga hidráulica y pérdida de energía

El agua se mueve porque tiene energía, y la pierde al moverse. Si se expresa la energía por unidad de peso de agua, cada término tiene unidades de longitud y recibe el nombre de **carga**. Según el principio de Bernoulli, la carga total en un punto de un fluido en movimiento es la suma de tres términos: la carga de elevación, la de presión y la de velocidad:

$$
h = z+\frac{u}{\gamma_w}+\frac{v^2}{2g}
$$

En los suelos la velocidad es tan pequeña (del orden de $10^{-3}$ a $10^{-9}$ m/s) que la carga de velocidad es despreciable frente a las otras dos, y la carga total se reduce a la **altura piezométrica**:

$$
h = z+\frac{u}{\gamma_w}
$$

Aquí $z$ es la **carga de elevación**, medida desde un plano de referencia arbitrario hasta el punto, y $u/\gamma_w$ es la **carga de presión**, la altura a la que sube el agua en un piezómetro abierto instalado en ese punto. La carga total es entonces la cota del nivel del agua en el piezómetro respecto del plano de referencia ({numref}`fig-carga`). El plano de referencia puede elegirse donde convenga, porque lo único que importa para el flujo son las diferencias de carga entre puntos, no su valor absoluto.

```{figure} images/3B/carga_gradiente.webp
:width: 90%
:name: fig-carga

Carga hidráulica y gradiente en una muestra de suelo inclinada. En los puntos A y B la carga total es la suma de la elevación $z$ y de la carga de presión $u/\gamma_w$, que se lee como la altura del agua en cada piezómetro. La diferencia de niveles entre los dos piezómetros es la pérdida de carga $\Delta h$ ocurrida en la distancia $L$.
```

El agua fluye de los puntos de mayor carga total a los de menor carga, **no necesariamente de mayor a menor presión**. Dos puntos pueden tener la misma presión de poros y, sin embargo, haber flujo entre ellos si están a distinta elevación; y dos puntos a distinta presión pueden estar en equilibrio, sin flujo, si su carga total es la misma. En agua en reposo la carga es igual en todos los puntos y la presión crece linealmente con la profundidad (condición hidrostática).

Al atravesar el suelo el agua roza con las partículas y pierde energía por fricción viscosa. Esa energía no desaparece: se transforma en calor, que es despreciable, y en la fuerza de arrastre que el agua ejerce sobre el esqueleto sólido. La **pérdida de carga** entre dos puntos A y B es la diferencia entre sus cargas totales:

$$
\Delta h = h_A - h_B
$$

Cuanto más corta es la distancia en la que se pierde esa carga, más intensa es la pérdida de energía por unidad de recorrido. Esa intensidad es el **gradiente hidráulico**, una cantidad adimensional:

$$
i=\frac{\Delta h}{L}
$$

donde $L$ es la distancia recorrida por el agua entre A y B, medida a lo largo de la línea de flujo. El gradiente es, por tanto, la **pérdida de energía por unidad de longitud** (o la pérdida de carga por unidad de recorrido), y es la fuerza motriz del flujo: la ley de Darcy establece que la velocidad es proporcional a $i$. Multiplicado por el peso unitario del agua se obtiene el **gradiente de presión**, $\gamma_w\,i$ (en kN/m³), que es la fuerza de filtración por unidad de volumen que actúa sobre el suelo y que se estudia más adelante.

El gradiente depende de la geometría y de las condiciones de frontera, no del suelo. En una muestra de arena y en una de arcilla sometidas a la misma diferencia de carga y con la misma longitud, el gradiente es igual; lo que cambia es la velocidad, porque $k$ es distinta.

:::{admonition} Ejemplo resuelto: carga total y gradiente en una muestra
:class: tip

En una muestra inclinada, con el plano de referencia en la base, el punto A está a $z_A=2{,}7$ m y el B a $z_B=1{,}9$ m. Los piezómetros indican presiones de poros $u_A=26$ kPa y $u_B=20$ kPa, y la distancia entre A y B medida a lo largo de la muestra es $L=5$ m. Determine el sentido del flujo y el gradiente.

**Cargas totales.** $h_A=2{,}7+26/9{,}81=5{,}35$ m y $h_B=1{,}9+20/9{,}81=3{,}94$ m.

**Sentido.** $h_A>h_B$, de modo que el agua fluye de A hacia B, que además es el sentido de la menor elevación y de la menor presión.

**Gradiente.** $\Delta h=5{,}35-3{,}94=1{,}41$ m y $i=1{,}41/5=0{,}28$.

Si el piezómetro de B marcara $u_B=30$ kPa, la carga en B sería $h_B=1{,}9+30/9{,}81=4{,}96$ m, todavía menor que $h_A$, y el agua seguiría yendo de A hacia B (con $\Delta h=0{,}39$ m e $i=0{,}08$) aunque la presión en B (30 kPa) fuera mayor que en A (26 kPa). El agua se mueve hacia el punto de menor carga total, no de menor presión, y por eso un manantial artesiano o una surgencia al pie de una ladera pueden drenar agua hacia zonas de presión mayor o hacia puntos más altos que el punto de partida.
:::

:::{admonition} Criterio geológico
:class: note

En una ladera la carga total se interpreta con el perfil topográfico y con la posición del nivel freático. Un piezómetro profundo en una zona de recarga (parte alta) marca una carga mayor que uno somero en la zona de descarga (pie de ladera), y el gradiente entre ambos controla si el agua tiende a salir por el talud. Cuando las capas permeables están confinadas por arcillas o por rocas poco fracturadas, la carga en el acuífero puede superar la cota del terreno y generar presiones artesianas, que reducen el esfuerzo efectivo en el pie de un talud o en el fondo de una excavación sin que el nivel freático «se vea».
:::

### Flujo estacionario y transitorio

Cuando cambian las condiciones de frontera, por ejemplo al llenar un embalse o al excavar, la presión de poros evoluciona con el tiempo hasta equilibrarse con las nuevas condiciones. Mientras tanto el flujo es **transitorio**; una vez alcanzado el equilibrio es **estacionario**. En arenas y gravas el periodo transitorio es casi instantáneo; en suelos finos puede durar años, y su estudio es el objeto de la teoría de la consolidación.

### La ley de Darcy

Darcy (1856) demostró experimentalmente que, en flujo laminar a través de un medio poroso saturado, la velocidad de descarga es proporcional al gradiente hidráulico:

$$
v=k\,i\qquad q=k\,i\,A
$$

La constante $k$ es la **conductividad hidráulica** o coeficiente de permeabilidad, con unidades de velocidad. La velocidad $v$ es ficticia, porque supone que el agua circula por toda el área. La velocidad media real en los poros, o **velocidad de filtración**, es mayor: $v_s=v/n$. La velocidad de las partículas de agua es todavía mayor, porque las trayectorias reales son tortuosas.

```{figure} images/3B/s09_0443.webp
:width: 60%
:name: fig-darcy

Experimento de Darcy.
```

### Conductividad hidráulica

La conductividad hidráulica depende de la relación de vacíos, del tamaño, la forma y la conectividad de los poros, de la distribución granulométrica, de la homogeneidad del depósito, del grado de saturación y, en los suelos finos, de la mineralogía. Varía en más de diez órdenes de magnitud, desde $10^{-1}$ m/s en gravas limpias hasta menos de $10^{-10}$ m/s en arcillas.

```{figure} images/3B/s14_0447.webp
:width: 55%
:name: fig-k

Conductividad hidráulica en función de la relación de vacíos para caolinita, illita y montmorillonita: la mineralogía de las arcillas cambia k en varios órdenes de magnitud.
```

Se mide en laboratorio con permeámetros de carga constante (suelos gruesos) o de carga variable (suelos finos), y en campo con ensayos de bombeo, ensayos Lefranc en sondeos de suelo y ensayos Lugeon en roca. Para arenas uniformes la fórmula empírica de Hazen da una primera estimación, $k\,(\text{cm/s})\approx C\,D_{10}^2$, con $D_{10}$ en mm y $C$ entre 1,0 y 1,5.

En los suelos no saturados la conductividad disminuye rápidamente con la succión, porque el agua solo circula por los poros que siguen llenos. En los macizos rocosos el flujo ocurre casi exclusivamente por las discontinuidades, y la conductividad depende de la abertura, la persistencia y la conectividad de las fracturas más que de la porosidad de la roca.

### Medios estratificados

Los depósitos sedimentarios y los perfiles de meteorización están formados por capas de diferente conductividad. Para flujo paralelo a la estratificación, todas las capas tienen el mismo gradiente y la conductividad equivalente es el promedio ponderado; para flujo perpendicular, todas las capas transmiten el mismo caudal y domina la capa menos permeable:

$$
k_h=\frac{\sum k_i\,H_i}{\sum H_i}\qquad k_v=\frac{\sum H_i}{\sum H_i/k_i}
$$

Siempre se cumple $k_h>k_v$. Esta anisotropía explica por qué el agua tiende a fluir lateralmente sobre las capas menos permeables y a emerger en los cortes de las laderas.

:::{admonition} Ejemplo resuelto: conductividad equivalente
:class: note
Un perfil tiene 2 m de coluvión con $k=1\times10^{-4}$ m/s, sobre 1 m de suelo residual arcilloso con $k=1\times10^{-7}$ m/s y 2 m de saprolito con $k=1\times10^{-5}$ m/s. Calcule las conductividades equivalentes.

$k_h=(2\times10^{-4}+1\times10^{-7}+2\times10^{-5})/5=4{,}4\times10^{-5}$ m/s.

$k_v=5/(2/10^{-4}+1/10^{-7}+2/10^{-5})=5/(1{,}022\times10^{7})=4{,}9\times10^{-7}$ m/s.

La relación $k_h/k_v$ es cercana a 90. La capa arcillosa de solo 1 m controla el flujo vertical y favorece la formación de un nivel colgado en el coluvión durante las lluvias.
:::

## Flujo bidimensional: redes de flujo

En problemas como el flujo bajo una presa o alrededor de una tablestaca, el agua se mueve en dos dimensiones. Combinando la ley de Darcy con la continuidad, para un medio saturado e isotrópico se obtiene la ecuación de Laplace:

$$
\frac{\partial^2h}{\partial x^2}+\frac{\partial^2h}{\partial z^2}=0
$$

Su solución gráfica es la **red de flujo**, formada por dos familias de curvas ortogonales: las **líneas de flujo**, que representan las trayectorias del agua, y las **líneas equipotenciales**, que unen los puntos de igual carga total. Si se dibujan de modo que formen elementos aproximadamente cuadrados, el caudal por unidad de longitud es:

$$
q=k\,H\,\frac{N_f}{N_d}
$$

donde $H$ es la pérdida total de carga, $N_f$ el número de canales de flujo y $N_d$ el número de caídas equipotenciales. La red de flujo permite calcular además la presión de poros en cualquier punto y los gradientes de salida, que son críticos para la erosión interna.

```{figure} images/3C/s06_0459.webp
:width: 65%
:name: fig-red-flujo

Red de flujo completa en torno a una tablestaca hincada en un suelo isótropo ($k_x=k_z=k$), con $N_f=4$ canales de flujo y $N_d=6$ caídas equipotenciales. Las líneas continuas son las de flujo y las discontinuas las equipotenciales; ambas familias se cortan en ángulo recto. Adaptado de Das.
```

### La carga total con y sin flujo: el caso de una tablestaca

La {numref}`fig-tablestaca` compara tres situaciones con piezómetros cuyas puntas están a la misma profundidad. En todas, la lectura de cada piezómetro es la carga total $h=z+u/\gamma_w$ medida desde el plano de referencia, y la presión de poros se obtiene como $u=\gamma_w\,(h-z)$.

```{figure} images/3C/tablestaca_con_sin_flujo.webp
:width: 100%
:name: fig-tablestaca

Carga total en los piezómetros de una excavación con tablestaca. Izquierda: tablestaca hasta el estrato impermeable, sin flujo. Centro: tablestaca que no llega al estrato, con flujo por debajo de su punta. Derecha: con flujo, con las puntas de P1 y P2 sobre una misma línea equipotencial.
```

**Sin flujo.** Si la tablestaca llega hasta el estrato impermeable, el agua de cada lado queda aislada de la del otro y permanece en reposo. La carga total es constante en cada lado e igual al nivel libre: P1 y P2 marcan 8,0 m y P3 marca 6,8 m, y la presión de poros es hidrostática ($u/\gamma_w=8{,}0-3=5{,}0$ m en P1 y P2). Hay un salto de carga de 1,2 m a través de la tablestaca, pero no hay flujo, porque no existe un camino por el cual el agua pueda pasar.

**Con flujo.** Si la tablestaca no llega al estrato impermeable, el agua pasa por debajo de su punta y pierde carga a lo largo del recorrido. Los piezómetros ya no marcan el nivel libre de su lado: P2, cerca de la punta, marca 7,45 m, menos que el nivel de aguas arriba porque ya ha perdido parte de la carga, y P3 marca 7,0 m, más que el nivel de aguas abajo porque al agua todavía le falta perder carga para salir. La presión de poros deja de ser hidrostática y por eso no puede calcularse multiplicando $\gamma_w$ por la profundidad bajo el nivel libre: hay que obtener la carga en el punto, con la red de flujo (cada caída equipotencial disipa $H/N_d$), y restarle la elevación.

**Misma línea equipotencial.** Una línea equipotencial une puntos de igual carga total, no de igual presión ni de igual profundidad. En el panel derecho las puntas de P1 y P2 están sobre la misma equipotencial, a elevaciones y presiones distintas ($z=1{,}2$ m y $u/\gamma_w=6{,}4$ m en P1; $z=2{,}4$ m y $u/\gamma_w=5{,}2$ m en P2), pero la suma es la misma, 7,6 m, y el agua sube hasta el mismo nivel en los dos tubos. La forma de la línea sigue de las condiciones de frontera. El terreno bajo el agua es él mismo una equipotencial (8,0 y 6,8 m). Las equipotenciales interiores nacen en el estrato impermeable y terminan en la cara de la tablestaca (las de aguas arriba si su carga es mayor que la semisuma de los niveles, 7,4 m, y las de aguas abajo si es menor), y llegan a ambas en ángulo recto, porque ni el estrato ni la tablestaca dejan pasar el agua y las líneas de flujo corren paralelas a ellos. La equipotencial de 7,4 m pasa por la punta de la tablestaca. Las líneas de flujo cortan a todas las equipotenciales en ángulo recto y van de la zona de mayor a la de menor carga, es decir, de izquierda a derecha en la figura.

:::{admonition} Ejemplo resuelto: caudal bajo una tablestaca
:class: note
Una tablestaca hincada en un estrato de arena con $k=5\times10^{-3}$ cm/s retiene una diferencia de nivel de agua de 5 m. La red de flujo tiene $N_f=4$ canales y $N_d=8$ caídas. Calcule el caudal por metro de tablestaca.

$k=5\times10^{-5}$ m/s, así que $q=5\times10^{-5}\times5\times4/8=1{,}25\times10^{-4}$ m³/s por metro, es decir, unos 10,8 m³ por día y por metro de longitud.

La pérdida de carga por caída es $5/8=0{,}625$ m. En un punto ubicado después de la tercera caída, la carga total es $5-3\times0{,}625=3{,}125$ m sobre el nivel de referencia aguas abajo, y la presión de poros se obtiene restando la carga de elevación del punto.
:::

## Fuerzas de filtración, sifonamiento y erosión interna

El agua en movimiento ejerce sobre las partículas una fuerza de arrastre que se suma al empuje hidrostático. Por unidad de volumen de suelo, la fuerza de filtración vale $j=i\,\gamma_w$ y actúa en la dirección del flujo. Cuando el flujo es ascendente, esta fuerza se opone al peso sumergido de las partículas. Si el gradiente alcanza el valor crítico

$$
i_{cr}=\frac{\gamma'}{\gamma_w}=\frac{G_s-1}{1+e}\approx1
$$

el esfuerzo efectivo se anula y el suelo pierde toda su resistencia: es el fenómeno de **sifonamiento** o arena movediza, que se trata con más detalle en el capítulo {ref}`cap-efectivos`. Cuando los gradientes son menores que el crítico pero suficientes para arrastrar las partículas finas, se produce **erosión interna** y **tubificación** (*piping*), un mecanismo responsable de buena parte de las fallas de presas de tierra.

::::{admonition} Ejemplo resuelto: fuerza de filtración al pie de una presa de tierra
:class: tip

**Contexto.** Una presa de tierra homogénea de 18 m de altura se construye sobre un aluvión arenoso de unos 3 m de espesor, que descansa sobre roca sana, en el cauce de una quebrada andina. Con el embalse lleno, a 15 m sobre el pie aguas abajo, un piezómetro instalado sobre la roca, 3 m bajo la superficie del terreno en el pie, registra una presión de poros $u=44{,}1$ kPa. En una muestra inalterada de la arena se determinó un peso unitario saturado $\gamma_{sat}=20{,}2$ kN/m³. Se pide el gradiente de salida, la fuerza de filtración y el factor de seguridad contra la ebullición, y qué hacer si no es suficiente.

```{figure} images/3C/filtracion_presa.webp
:width: 100%
:name: fig-filtracion-presa

Presa de tierra sobre aluvión arenoso: sección con las dimensiones y los datos medidos, y detalle del pie aguas abajo con el piezómetro y la berma filtrante propuesta.
```

**Gradiente y fuerza de filtración.** Con la superficie del terreno en el pie como referencia, la carga en el piezómetro es

$$
h=z+\frac{u}{\gamma_w}=-3+\frac{44{,}1}{9{,}81}=-3+4{,}5=+1{,}5\ \text{m}
$$

En la superficie la carga es $h=0$, de modo que el exceso de carga es $\Delta h=1{,}5$ m, que se disipa en los $z=3$ m de arena:

$$
i=\frac{\Delta h}{z}=\frac{1{,}5}{3}=0{,}50
$$

La fuerza de filtración por unidad de volumen es $j=i\,\gamma_w=0{,}50\times9{,}81=4{,}9$ kN/m³, dirigida hacia arriba. El peso unitario sumergido es $\gamma'=\gamma_{sat}-\gamma_w=20{,}2-9{,}81=10{,}4$ kN/m³, de modo que el agua que sale al pie neutraliza cerca de la mitad del peso efectivo de la arena.

**Factor de seguridad.** El gradiente crítico es $i_{cr}=\gamma'/\gamma_w=1{,}06$ y

$$
FS=\frac{i_{cr}}{i}=\frac{1{,}06}{0{,}50}=2{,}1
$$

Se llega al mismo resultado con esfuerzos. A 3 m, $\sigma=3\times20{,}2=60{,}6$ kPa y $\sigma'=60{,}6-44{,}1=16{,}5$ kPa, frente a 31,2 kPa si el agua estuviera en reposo: el flujo elimina cerca de la mitad del esfuerzo efectivo.

**Implicaciones.** Con $FS=2{,}1$ el pie de la presa no está al borde de la ebullición ($FS=1$), pero queda por debajo de los 3 a 5 que suelen exigirse en estructuras hidráulicas, donde el gradiente se concentra en el pie y una falla local puede progresar. Una lente más suelta, una zona de menor espesor o un aumento del nivel del embalse en una creciente reducen el margen; si $\sigma'$ se anula en el pie se inicia la erosión regresiva: el agua arrastra arena, se forman canales hacia el embalse (tubificación) y la presa puede romperse en pocas horas. El piezómetro mide un gradiente promedio sobre los 3 m, y el valor local en el pie es mayor.

**Medida correctora.** Se coloca una berma filtrante de grava de 1,5 m de espesor, con $\gamma=20$ kN/m³ y granulometría que cumple las condiciones de filtro, que añade una sobrecarga $q=30$ kPa sobre la zona de salida y permite evacuar el agua sin arrastrar finos. Sin cambiar el flujo, el esfuerzo efectivo resistente y el empuje del agua dan

$$
FS=\frac{z\,\gamma'+q}{i\,z\,\gamma_w}=\frac{3\times10{,}4+30}{0{,}50\times3\times9{,}81}=\frac{61{,}2}{14{,}7}=4{,}2
$$

frente a $FS=31{,}2/14{,}7=2{,}1$ sin la berma. La berma duplica la seguridad sin modificar el flujo; las alternativas son alargar el recorrido con una pantalla impermeable (*cutoff*) aguas arriba, o aliviar la presión con pozos de alivio al pie.
::::

## Diseño de filtros

Los filtros son capas de material granular que permiten el paso del agua sin dejar pasar las partículas del suelo protegido. Sus funciones son abatir el nivel freático, drenar el agua, separar materiales de diferente granulometría y cortar el ascenso capilar. {cite:t}`terzaghi_soil_1996` establecieron dos condiciones. La condición de retención exige que los poros del filtro sean suficientemente pequeños para retener el suelo:

$$
\frac{D_{15(F)}}{D_{85(S)}}<4\ \text{a}\ 5
$$

La condición de permeabilidad exige que el filtro sea mucho más permeable que el suelo, para que no se desarrollen presiones dentro del filtro:

$$
\frac{D_{15(F)}}{D_{15(S)}}>4\ \text{a}\ 5
$$

Adicionalmente, la curva granulométrica del filtro debe ser aproximadamente paralela a la del suelo, y el contenido de finos (pasa tamiz N.º 200) debe ser menor del 5 %, para evitar la migración interna de las partículas finas del propio filtro.

```{figure} images/3C/s14_0465.webp
:width: 60%
:name: fig-filtros

Criterios granulométricos para el diseño de filtros.
```

:::{admonition} Ejemplo resuelto: rango granulométrico de un filtro
:class: note
El suelo de un núcleo de presa tiene $D_{15}=0{,}02$ mm y $D_{85}=0{,}30$ mm. Defina el rango admisible del $D_{15}$ del filtro.

Por permeabilidad, $D_{15(F)}>4\times0{,}02=0{,}08$ mm (criterio conservador con el factor 4). Por retención, $D_{15(F)}<5\times0{,}30=1{,}5$ mm. Cualquier arena con $D_{15}$ entre 0,08 y 1,5 mm cumple ambas condiciones. Se elige un valor intermedio, por ejemplo $D_{15(F)}\approx0{,}4$ mm, y se dibuja la curva del filtro paralela a la del suelo, es decir, con la misma forma desplazada 20 veces hacia los tamaños mayores. La {numref}`fig-filtro-curvas` muestra las dos curvas y el intervalo admisible del $D_{15}$ del filtro; el filtro así dibujado deja pasar menos del 5 % por el tamiz N.º 200 (0,075 mm), como exige el criterio adicional.

```{figure} images/3C/filtro_curvas_libro.webp
:width: 80%
:name: fig-filtro-curvas

Curvas granulométricas del suelo del núcleo ($D_{15}=0{,}02$ mm, $D_{85}=0{,}30$ mm) y del filtro adoptado ($D_{15F}\approx0{,}4$ mm). La flecha inferior marca el intervalo admisible del $D_{15}$ del filtro, de 0,08 a 1,5 mm.
```
:::

## Lecturas recomendadas

- {cite:t}`das_fundamentos_2001`, capítulos 5 y 6.
- {cite:t}`lu_unsaturated_2004`, capítulos 1 y 2, sobre succión y curva característica.
- {cite:t}`gonzalez_de_vallejo_ingenieria_2002`, capítulo 4, sobre hidrogeología aplicada a la ingeniería.

## Ejercicios

1. Calcule el ascenso capilar en un limo con $D_{10}=0{,}01$ mm y $e=0{,}8$ usando la fórmula de Hazen con $C=0{,}3$ cm².
2. En un permeámetro de carga constante, una muestra de 15 cm de longitud y 50 cm² de área descarga 120 cm³ en 5 minutos con una diferencia de carga de 40 cm. Calcule $k$.
3. Explique por qué una capa delgada de arcilla dentro de un coluvión puede ser más importante para la estabilidad de una ladera que el espesor total del depósito.
