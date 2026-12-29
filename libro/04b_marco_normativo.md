(cap-normativo)=
# Marco normativo colombiano

:::{important}
**Objetivos de aprendizaje**

- Ubicar la NSR-10 dentro de la jerarquía legal colombiana (Ley 400 de 1997, decretos reglamentarios y sus modificaciones).
- Identificar qué exigen los Títulos A, E y H de la NSR-10 en materia de amenaza sísmica, tipo de perfil de suelo, estudios geotécnicos y vivienda de uno y dos pisos.
- Aplicar las tablas de categoría de la unidad de construcción, número y profundidad de sondeos y factores de seguridad mínimos.
- Reconocer las demás normas que tocan la geotecnia en Colombia: gestión del riesgo, ordenamiento territorial e infraestructura vial.
- Distinguir qué parte del estudio geotécnico corresponde al geólogo y qué parte exige la firma de un ingeniero civil.
:::

Este capítulo sigue a la introducción de la Parte I y antes de los materiales (suelos, rocas, agua), que a su vez preceden a los capítulos que los someten a esfuerzos y a obras. Entre el material y la obra hay un paso que en Colombia no es opcional: lo que el geólogo cartografía y mide termina en un informe que debe cumplir una norma, y esa norma define cuánto hay que explorar, qué se debe ensayar, con qué factores de seguridad se verifica y quién puede firmar. Conocerla permite planear la exploración con criterio y entender por qué un estudio se pide como se pide.

## Jerarquía legal

La base es la **Ley 400 de 1997**, que adopta las normas sobre construcciones sismo resistentes y crea la Comisión Asesora Permanente para el Régimen de Construcciones Sismo Resistentes, encargada de interpretar y aplicar el régimen {cite:p}`ley400_1997`. La **Ley 1229 de 2008** la modificó en lo relativo a las definiciones y requisitos de los profesionales (constructor, interventor, director de construcción y supervisor técnico) {cite:p}`ley1229_2008`. La ley fija los principios y las responsabilidades; el contenido técnico lo da un reglamento que se expide por decreto.

El reglamento vigente es la **NSR-10**, adoptada por el **Decreto 926 de 2010** {cite:p}`decreto926_2010`. Desde entonces ha tenido correcciones y modificaciones por los Decretos 2525 de 2010, 92 de 2011, 340 de 2012 y 945 de 2017, y el propio Decreto 926 aparece modificado después por los Decretos 2113 de 2019, 1711 de 2021 y 1401 de 2023 {cite:p}`decreto2525_2010,decreto92_2011,decreto340_2012,decreto945_2017`. La **Resolución 017 de 2017** de la Comisión Asesora Permanente aclaró aspectos de aplicación {cite:p}`resolucion017_2017`. Para trabajar con la norma hay que usar el texto de los títulos con todas esas modificaciones incorporadas, no solo el documento de 2010.

:::{admonition} La NSR-10 está en actualización
:class: warning
La NSR-10 lleva más de quince años vigente y la Comisión Asesora Permanente adelanta su actualización, en bloque y luego título por título, con mesas técnicas {cite:p}`minvivienda_actualizacion_nsr`. Al momento de escribir este capítulo no encontré un decreto que reemplace el Título H, así que todo lo que sigue se refiere al texto vigente. Antes de usar una cifra en un trámite o en un informe real, hay que verificar en el sitio del Ministerio de Vivienda que no haya entrado en vigencia una versión nueva.
:::

La NSR-10 se organiza en once títulos, de la A a la K. Cuatro de ellos tocan el trabajo del geólogo, y el Título H es el central:

| Título | Contenido | Qué le interesa al geólogo |
|---|---|---|
| **A** | **Requisitos generales de diseño y construcción sismo resistente** | **Amenaza sísmica, tipo de perfil de suelo, Fa y Fv, espectro de diseño** |
| **B** | **Cargas** | **Empuje del suelo y presión hidrostática (B.4)** |
| C | Concreto estructural | Diseño estructural |
| D | Mampostería estructural | Diseño estructural |
| **E** | **Casas de uno y dos pisos** | **Investigación mínima del suelo y casos que exigen el Título H** |
| F | Estructuras metálicas | Diseño estructural |
| G | Estructuras de madera y de guadua | Diseño estructural |
| **H** | **Estudios geotécnicos** | **Exploración, ensayos, análisis, cimentaciones, taludes, licuación y recomendaciones** |
| I | Supervisión técnica | Control de la construcción |
| J | Requisitos de protección contra incendios en edificaciones | Sin relación directa |
| K | Requisitos complementarios | Sin relación directa |

El **Título A** define la amenaza sísmica, los efectos locales del suelo y el espectro de diseño. El **Título B** da las cargas que el estudio geotécnico debe conocer para los muros de contención, en particular el empuje del suelo y la presión hidrostática. El **Título E** establece qué se exige a la vivienda pequeña, con una investigación mínima del suelo y las condiciones en que ese mínimo no basta. Y el **Título H** es el reglamento de la geotecnia de edificaciones. Los demás títulos corresponden al diseño estructural y a otros requisitos, y el geólogo solo los consulta cuando el estudio geotécnico interactúa con ellos.

El reglamento exige además que los estudios geotécnicos de cimentaciones de edificaciones sean dirigidos y avalados por ingenieros civiles titulados, con matrícula del COPNIA y tarjeta profesional vigente, con más de cinco años de experiencia en diseño geotécnico de cimentaciones o con estudios de posgrado en geotecnia (H.1.1.2.1). Esto no excluye al geólogo del equipo, y el Título H lo reconoce explícitamente en laderas: el análisis de estabilidad lo hace el ingeniero geotecnista con la asesoría de un geólogo o ingeniero geólogo (H.5.2.1). Pero el informe lo firma el ingeniero civil, y el cumplimiento de la norma no lo exime de hacer todas las investigaciones necesarias para identificar las amenazas geotécnicas del sitio (H.1.1.2.2).

## Título A: amenaza sísmica y efectos locales

El Título A es la puerta de entrada al diseño sismo resistente, y el estudio geotécnico le entrega dos datos: el **tipo de perfil de suelo** y, cuando hace falta, los efectos locales particulares del sitio. La referencia es {cite:t}`nsr10_titulo_a`.

### Amenaza sísmica

Los movimientos sísmicos de diseño se expresan con la aceleración pico efectiva $A_a$ y la velocidad pico efectiva $A_v$, para una probabilidad de 10 % de ser excedidas en 50 años (periodo de retorno de 475 años). Los valores salen de los mapas de regiones y de la tabla A.2.2-1; para las capitales de departamento están en la tabla A.2.3-2 y para todos los municipios en el apéndice A-4. Según el mayor valor entre $A_a$ y $A_v$, el sitio queda en zona de amenaza sísmica baja ($\le 0{,}10$), intermedia (mayor de $0{,}10$ y hasta $0{,}20$) o alta (mayor de $0{,}20$). Medellín, por ejemplo, tiene $A_a=0{,}15$ y $A_v=0{,}20$ (amenaza intermedia); Cali, $0{,}25$ y $0{,}25$ (alta); Quibdó, $0{,}35$ y $0{,}35$ (alta).

```{figure} images/1B/mapa_amenaza_sismica.webp
:width: 60%
:name: fig-amenaza-sismica

Zonas de amenaza sísmica de Colombia para edificaciones según la NSR-10 en función de $A_a$ y $A_v$. La zona alta sigue el piedemonte y el eje andino occidental (Pacífico, Cauca, Eje Cafetero, Piedemonte Llanero), la intermedia ocupa las cordilleras interiores y la baja los llanos orientales, la Amazonia y buena parte del Caribe. Reproducido de {cite:t}`nsr10_titulo_a`, figura A.2.3-1, con las zonas coloreadas (verde, baja; amarillo, intermedia; rojo, alta).
```

### Tipo de perfil de suelo

El efecto del suelo se incorpora clasificando los 30 m superiores del perfil en uno de seis tipos (tabla A.2.4-1). El criterio preferido es la velocidad de onda de corte $v_s$; si no se cuenta con ella se puede usar el número de golpes del SPT, $N$, o la resistencia al corte no drenada $s_u$ en los estratos cohesivos.

| Tipo | Descripción | $v_s$ (m/s) | $N$ (golpes/pie) | $s_u$ (kPa) |
|---|---|---|---|---|
| A | Roca competente | $\ge 1500$ | | |
| B | Roca de rigidez media | $1500 > v_s \ge 760$ | | |
| C | Suelos muy densos o roca blanda | $760 > v_s \ge 360$ | $\ge 50$ | $\ge 100$ |
| D | Suelos rígidos | $360 > v_s \ge 180$ | $50 > N \ge 15$ | $100 > s_u \ge 50$ |
| E | Suelos blandos | $v_s < 180$ | $N < 15$ | $s_u < 50$ |
| F | Suelos especiales | requieren estudio particular de sitio | | |

El perfil E también se asigna cuando hay 3 m o más de arcilla blanda, definida como la que tiene $s_u<50$ kPa, contenido de agua mayor de 40 % e índice de plasticidad mayor de 20. El **perfil F** agrupa los suelos que no se pueden clasificar con una tabla y exigen un estudio sísmico particular de sitio (A.2.10): F1, suelos susceptibles a falla o colapso por el sismo (licuables, arcillas sensitivas, dispersivos, débilmente cementados); F2, turba y arcillas orgánicas con más de 3 m; F3, arcillas de muy alta plasticidad ($H>7{,}5$ m con $IP>75$); F4, arcillas blandas a medias de gran espesor ($H>36$ m).

Este es uno de los puntos donde el criterio geológico pesa más. Asignar el perfil F o descartar un estrato de arcilla blanda depende de reconocer el depósito (una llanura de inundación, un coluvión con matriz arcillosa, un suelo volcánico alterado), y no de un número aislado de un sondeo.


:::{admonition} Procedimiento normativo cuando el perfil tiene varios estratos
:class: important
Un perfil real rara vez es homogéneo, y la norma no se clasifica por el estrato más superficial ni por el más espeso, sino por un promedio de los 30 m superiores (A.2.4.2 a A.2.4.5). El procedimiento es:

1. **Dividir el perfil.** Los 30 m superiores se subdividen en $n$ estratos claramente diferenciables, numerados de $i=1$ en la superficie a $i=n$ a los 30 m, con espesor $d_i$ y $\sum d_i = 30$ m. Los ensayos deben tener una muestra o un dato al menos cada 1,50 m.
2. **Paso 1, perfil F.** Si algún estrato es susceptible a licuación, colapso, es una arcilla sensitiva o dispersiva, turba, arcilla muy plástica o hay un gran espesor de arcilla blanda a media (F1 a F4), el perfil es F y no se promedia: hace falta un estudio sísmico de sitio (A.2.10).
3. **Paso 2, arcilla blanda.** Si el espesor acumulado de estratos con $s_u<50$ kPa, $w>40\,\%$ e $IP>20$ suma 3 m o más, el perfil es E, sin importar los promedios.
4. **Paso 3, promedio de los 30 m.** Se calcula uno de estos criterios, en este orden de preferencia:
   - Si hay $v_s$ medida en el sitio, esta prevalece: $\bar v_s=\dfrac{\sum d_i}{\sum d_i/v_{si}}$.
   - Si no, el número de golpes del SPT con corrección de energía ($N_{60}$), usando todos los estratos: $\bar N=\dfrac{\sum d_i}{\sum d_i/N_i}$, con $N_i\le100$.
   - O, de forma alternativa, por separado los estratos no cohesivos ($IP\le20$) con $\bar N_{ch}=\dfrac{d_s}{\sum_{m} d_i/N_i}$ y los cohesivos ($IP>20$) con $\bar s_u=\dfrac{d_c}{\sum_{k} d_i/s_{ui}}$, con $s_{ui}\le250$ kPa. Si los dos dan perfiles distintos se adopta el más blando.
5. **Clasificar** con la tabla A.2.4-1 y, si los tres criterios no coinciden, regirse por el orden de prioridad anterior.

El promedio es armónico, es decir, se pondera por el tiempo de viaje o el esfuerzo de penetración, de modo que un estrato delgado y blando pesa más que uno espeso y rígido. Esto es consistente con la física del problema: la onda de corte tarda más en atravesar el estrato lento.
:::

:::{admonition} Ejemplo resuelto: clasificación de un perfil estratificado
:class: note
Un sondeo de 30 m en la zona de piedemonte del Valle de Aburrá, con SPT cada 1,5 m y ensayo de velocidad de onda de corte, atraviesa los siguientes estratos (datos de ejemplo):

| i | Estrato | $d_i$ (m) | $N_i$ | $IP$ | $s_{ui}$ (kPa) | $v_{si}$ (m/s) |
|---|---|---|---|---|---|---|
| 1 | Coluvión de limo arenoso | 4 | 8 | 10 | | 150 |
| 2 | Suelo residual de anfibolita, limo arcilloso | 6 | 18 | 15 | | 220 |
| 3 | Arcilla de plasticidad alta (llanura de inundación antigua) | 4 | 10 | 32 | 60 | 180 |
| 4 | Saprolito, arena limosa | 8 | 35 | 8 | | 330 |
| 5 | Saprolito grueso, roca blanda | 8 | 60 | 5 | | 520 |

**Paso 1.** Ningún estrato es licuable, orgánico ni sensitivo, y el espesor de arcilla es de solo 4 m, de modo que no es F.

**Paso 2.** Solo el estrato 3 es arcilloso, con $s_u=60$ kPa $>50$ kPa. Aunque el espesor (4 m) supera los 3 m, no es arcilla blanda, así que el perfil no es E por este paso.

**Paso 3 con velocidad de onda de corte.** $\sum d_i/v_{si}=4/150+6/220+4/180+8/330+8/520=0{,}0267+0{,}0273+0{,}0222+0{,}0242+0{,}0154=0{,}1158$ s/m, y $\bar v_s=30/0{,}1158=259$ m/s. Como $180\le\bar v_s<360$, el perfil es **D**.

**Verificación con SPT.** $\sum d_i/N_i=4/8+6/18+4/10+8/35+8/60=0{,}500+0{,}333+0{,}400+0{,}229+0{,}133=1{,}595$ y $\bar N=30/1{,}595=18{,}8$, que también cae en el rango D (entre 15 y 50). Con el criterio alternativo, los estratos no cohesivos (1, 2, 4 y 5) suman $d_s=26$ m, $\sum d_i/N_i=1{,}195$ y $\bar N_{ch}=21{,}8$ (D), y el estrato cohesivo da $\bar s_u=60$ kPa (D). Los tres criterios coinciden, y como se dispone de $v_s$ esa clasificación prevalece.

**Lectura geológica.** El perfil D es coherente con el contexto: un coluvión suelto y un suelo residual de rigidez media, una intercalación de arcilla de llanura de inundación y un saprolito cada vez más denso hacia la roca. Lo que impide que el perfil sea C es que ningún estrato supera 360 m/s hasta los 22 m, y el promedio lo dominan los estratos lentos. También es un perfil sensible a un cambio del estrato 3: si esa arcilla tuviera $s_u=35$ kPa, $w=48\,\%$ e $IP=38$, con 4 m de espesor habría que clasificar el perfil como **E** por el Paso 2, sin necesidad de promediar nada. Por eso la descripción del geólogo (identificar la arcilla, medir su plasticidad y su humedad, y cartografiar su extensión) cambia la clasificación y, con ella, los coeficientes $F_a$ y $F_v$ y el espectro de diseño.
:::

### Coeficientes de sitio y espectro

El perfil de suelo amplifica el movimiento de la roca mediante dos coeficientes: $F_a$ para periodos cortos y $F_v$ para periodos intermedios (tablas A.2.4-3 y A.2.4-4), que se interpolan linealmente con $A_a$ y $A_v$.

| Perfil | $F_a$ ($A_a\le0{,}1$) | $F_a$ (0,2) | $F_a$ (0,3) | $F_a$ (0,4) | $F_a$ ($\ge0{,}5$) | $F_v$ ($A_v\le0{,}1$) | $F_v$ (0,2) | $F_v$ (0,3) | $F_v$ (0,4) | $F_v$ ($\ge0{,}5$) |
|---|---|---|---|---|---|---|---|---|---|---|
| A | 0,8 | 0,8 | 0,8 | 0,8 | 0,8 | 0,8 | 0,8 | 0,8 | 0,8 | 0,8 |
| B | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 |
| C | 1,2 | 1,2 | 1,1 | 1,0 | 1,0 | 1,7 | 1,6 | 1,5 | 1,4 | 1,3 |
| D | 1,6 | 1,4 | 1,2 | 1,1 | 1,0 | 2,4 | 2,0 | 1,8 | 1,6 | 1,5 |
| E | 2,5 | 1,7 | 1,2 | 0,9 | 0,9 | 3,5 | 3,2 | 2,8 | 2,4 | 2,4 |

Nótese que la amplificación es mayor cuanto más blando el suelo y cuanto más débil el sismo: un perfil E llega a amplificar 2,5 veces las ordenadas en periodos cortos si $A_a\le0{,}1$, pero solo 0,9 si $A_a\ge0{,}4$, porque en sismos fuertes el suelo blando se degrada y deja de amplificar. Los coeficientes no incluyen efectos de ladera (A.2.4.5.7); cuando existen, hay que evaluarlos aparte.

El espectro elástico de aceleraciones de diseño, para 5 % de amortiguamiento, queda definido por:

$$
S_a = 2{,}5\,A_a F_a I \quad (T_0\le T\le T_C), \qquad
S_a = \frac{1{,}2\,A_v F_v I}{T} \quad (T_C< T\le T_L)
$$

con $T_C=0{,}48\,\dfrac{A_v F_v}{A_a F_a}$, $T_0=0{,}1\,\dfrac{A_v F_v}{A_a F_a}$ y $T_L=2{,}4\,F_v$. Para periodos mayores que $T_L$, $S_a=1{,}2\,A_v F_v T_L I/T^2$.

Los tres periodos que delimitan el espectro tienen un significado físico. $T_0$ es el periodo donde empieza la **meseta de aceleración máxima**; para $T<T_0$ el espectro crece linealmente desde $0{,}4$ de la meseta ($S_a=2{,}5A_aF_aI\,(0{,}4+0{,}6\,T/T_0)$), tramo que la norma permite usar solo en análisis dinámico para modos distintos del fundamental. $T_C$ marca la **transición** entre la zona de aceleración constante, propia de las estructuras rígidas de periodo corto, y la rama descendente, donde la aceleración cae como $1/T$. $T_L$ marca el **inicio de la zona de desplazamiento aproximadamente constante**, propia de las estructuras muy flexibles, donde el espectro cae como $1/T^2$. Como $T_C$ y $T_L$ dependen de $F_a$ y $F_v$, un suelo más blando no solo sube la ordenada del espectro: también alarga la meseta y desplaza la zona de desplazamiento constante hacia periodos mayores. El **coeficiente de importancia** $I$ depende del grupo de uso de la edificación: 1,00 para el grupo I (ocupación normal), 1,10 para el grupo II (ocupación especial), 1,25 para el grupo III (atención a la comunidad: colegios, universidades, bomberos) y 1,50 para el grupo IV (edificaciones indispensables: hospitales con urgencias, aeropuertos, centrales de energía y telecomunicaciones).

### Microzonificación y estudios de sitio

Las capitales de departamento y las ciudades de más de 100 000 habitantes en zonas de amenaza intermedia y alta deben armonizar su ordenamiento territorial con un estudio de microzonificación sísmica (A.2.9). Cuando existe una microzonificación aprobada, la autoridad municipal puede expedir una reglamentación obligatoria que reemplaza los efectos locales y el espectro de los capítulos A.2.4 y A.2.6; Medellín y Bogotá, entre otras, tienen la suya. Además, el estudio sísmico particular de sitio (A.2.10) es obligatorio para los perfiles tipo F y se prevé para edificaciones cuya altura, grupo de uso o tamaño lo ameriten, o cuando los efectos de sitio tabulados no representen la situación local.

::::{admonition} Ejemplo resuelto: espectro de diseño de una escuela en Medellín
:class: note
Una escuela de dos pisos (grupo III, $I=1{,}25$) se proyecta en Medellín, con $A_a=0{,}15$ y $A_v=0{,}20$ (tabla del Título A), sobre un perfil D. Se pide construir el espectro y compararlo con el que resultaría si el perfil fuera C o E.

**Coeficientes de sitio.** Para $A_a=0{,}15$, interpolando entre $A_a=0{,}1$ ($F_a=1{,}6$) y $A_a=0{,}2$ ($F_a=1{,}4$) se obtiene $F_a=1{,}5$. Para $A_v=0{,}20$ la tabla da directamente $F_v=2{,}0$.

**Periodos característicos.** $A_aF_a=0{,}225$ y $A_vF_v=0{,}400$, de modo que $T_0=0{,}1\times0{,}400/0{,}225=0{,}18$ s, $T_C=0{,}48\times0{,}400/0{,}225=0{,}85$ s y $T_L=2{,}4\times2{,}0=4{,}8$ s.

**Ordenadas.** La meseta vale $S_a=2{,}5\times0{,}15\times1{,}5\times1{,}25=0{,}70\,g$, entre $T_0$ y $T_C$. Para $T_C<T\le T_L$, $S_a=1{,}2\times0{,}20\times2{,}0\times1{,}25/T=0{,}60/T$; por ejemplo, para $T=1{,}0$ s, $S_a=0{,}60\,g$, y para $T=2{,}0$ s, $0{,}30\,g$. Para $T>T_L$, $S_a=0{,}60\times4{,}8/T^2=2{,}88/T^2$.

**Comparación con otros perfiles.** Para un perfil C, $F_a=1{,}2$ y $F_v=1{,}6$, con meseta $0{,}56\,g$, $T_C=0{,}85$ s y $T_L=3{,}8$ s. Para un perfil E, $F_a=2{,}1$ y $F_v=3{,}2$ (interpolando en la fila E), con meseta $0{,}98\,g$, $T_C=0{,}97$ s y $T_L=7{,}7$ s. La {numref}`fig-espectro-ejemplo` muestra los tres espectros.

```{figure} images/1B/espectro_ejemplo.webp
:width: 80%
:name: fig-espectro-ejemplo

Espectro elástico de aceleraciones de diseño (5 % de amortiguamiento) para $A_a=0{,}15$, $A_v=0{,}20$ e $I=1{,}25$, en perfiles C, D y E.
```

**Lectura geológica.** El mismo edificio, con la misma amenaza sísmica y el mismo grupo de uso, se diseña con una fuerza lateral un 25 % mayor si el suelo es D en vez de C, y un 40 % mayor si es E en vez de D. El geólogo no calcula el espectro, pero sí decide el tipo de perfil: reconocer un depósito blando, medir su espesor y cartografiar su extensión cambia directamente las fuerzas con las que se dimensiona la estructura. Además, el suelo blando desplaza la meseta hacia periodos mayores, que son los de edificios más altos y flexibles, de modo que un perfil E afecta a más tipologías estructurales que un perfil C. (En Medellín rige además la microzonificación sísmica municipal, que reemplaza estos valores.)
::::

## Título H: estudios geotécnicos

El Título H es el reglamento de la geotecnia de edificaciones. Su objetivo (H.1.1.1) es establecer los criterios básicos para realizar estudios geotécnicos con base en la investigación del subsuelo y las características de la edificación, de modo que se puedan dar recomendaciones de diseño y construcción para excavaciones, rellenos, estructuras de contención, cimentaciones y rehabilitación de edificaciones, y definir los espectros de diseño sismo resistente. Los estudios geotécnicos definitivos son obligatorios para todas las edificaciones urbanas y suburbanas de cualquier grupo de uso, y para las edificaciones de los grupos II, III y IV en terrenos no aptos para uso urbano (H.1.1.2) {cite:p}`nsr10_titulo_h`.

### Tipos de estudio

El **estudio geotécnico preliminar** es una aproximación a las características del terreno para establecer las condiciones que limitan su aprovechamiento y los problemas potenciales. Presenta el entorno geológico y geomorfológico, las características del subsuelo, la zonificación del área y las amenazas de origen geológico. No es obligatorio, pero se recomienda en proyectos grandes, y no puede reemplazar al definitivo. El **estudio geotécnico definitivo** se hace para un proyecto específico y es obligatorio. Debe contener como mínimo: la descripción del proyecto con su sistema estructural y la evaluación de cargas (no vale un estudio hecho solo con cargas preliminares o de gravedad); el resumen del reconocimiento de campo, la morfología, el origen geológico, las propiedades físico-mecánicas y los niveles freáticos; la identificación, espesor y distribución de cada unidad geológica o de suelo con los parámetros de campo y laboratorio; los análisis geotécnicos; las recomendaciones de diseño (tipo de cimentación, profundidad de apoyo, presiones admisibles, asentamientos totales y diferenciales, contención, perfil de suelo para diseño sismo resistente); las recomendaciones de protección de edificaciones y predios vecinos; las recomendaciones constructivas (sistema constructivo, H.8.1); y los anexos con planos, registros de perforación y memorias de cálculo (H.2.2.2.1).

Los proyectos de categoría media, alta o especial requieren además asesoría geotécnica en la etapa de diseño y acompañamiento de un ingeniero geotecnista durante la construcción, con acta de vecindad previa al inicio de la obra (H.2.2.3). Cuando el proyecto está en una ladera o cerca de ella, el análisis de estabilidad de laderas y taludes debe estar incluido en el estudio preliminar o en el definitivo, y debe considerar los procesos de inestabilidad aledaños o regionales (H.2.2.4).

### Categoría de la unidad de construcción y exploración mínima

El Título H gradúa el esfuerzo de exploración según la **categoría de la unidad de construcción**, que depende del número de niveles (incluyendo sótanos y terrazas) y de la carga máxima en columnas, tomando la categoría más desfavorable (tabla H.3.1-1). Una unidad de construcción es una edificación en altura, un grupo de construcciones adosadas de hasta 40 m de longitud en planta (80 m en categoría baja), cada zona separada por juntas, o cada fracción del proyecto con alturas, cargas o niveles de excavación diferentes (H.3.1).

| Categoría | Niveles | Carga máxima en columnas (kN) | Sondeos mínimos | Profundidad mínima de sondeos (m) |
|---|---|---|---|---|
| Baja | hasta 3 | menor de 800 | 3 | 6 |
| Media | 4 a 10 | 801 a 4000 | 4 | 15 |
| Alta | 11 a 20 | 4001 a 8000 | 4 | 25 |
| Especial | más de 20 | mayor de 8000 | 5 | 30 |

Esta tabla es el mínimo, y la norma insiste en que no exime al geotecnista de ejecutar los sondeos adicionales que necesite para conocer el subsuelo (H.3.2.2). Otras reglas que conviene conocer:

- Al menos 50 % de los sondeos debe tener recuperación de muestras, y se muestrea cada metro en los primeros 5 m y luego en cada cambio de material o cada 1,5 m (H.3.2.4).
- Al menos 50 % de los sondeos debe quedar dentro de la proyección en planta de las construcciones (H.3.2.4). El número total debe cubrir también las áreas afectadas por taludes de corte u otras intervenciones.
- Al menos 50 % de los sondeos debe alcanzar la profundidad de la tabla, que además se modifica por criterios de esfuerzo: la profundidad en la que el incremento de esfuerzo vertical es 10 % del esfuerzo en la interfaz suelo-cimentación; 1,5 veces el ancho de la losa; 2,5 veces el ancho de la zapata mayor; la longitud del pilote más largo más 4 diámetros; o 1,5 veces la profundidad de excavación (2,0 veces en suelos tipo E y F). La profundidad se mide desde el nivel inferior de excavación o, en rellenos, desde el terreno original (H.3.2.5).
- Si se encuentra roca firme o suelo asimilable (perfiles A, B o C del Título A) a menor profundidad, los sondeos deben penetrar 2 m en él (categoría media) o 4 m (alta y especial), siempre que se verifique la continuidad de la capa y su coherencia con el marco geológico local (H.3.2.5).
- El mínimo absoluto para cualquier estudio es de tres sondeos. En proyectos con varias unidades similares, desde la segunda unidad se cuenta el 50 % de los sondeos de la primera (H.3.2.6).
- En macizos rocosos se exige clasificar el macizo por un método usual (RMR, Q o GSI) y levantar las discontinuidades en afloramientos, apiques o muestras (H.3.2.2). Es una obligación explícita de geología de ingeniería.

:::{admonition} Cuántos sondeos: un ejemplo
:class: tip
Un edificio de 12 niveles (categoría alta) con zapatas de $B=3$ m y excavación de sótano de 6 m en un suelo tipo D. La tabla pide 4 sondeos de 25 m. El criterio de la zapata da $2{,}5\times3=7{,}5$ m y el de excavación $1{,}5\times6=9$ m, ambos menores, así que domina la tabla: 4 sondeos, con al menos 2 de ellos a 25 m medidos desde el fondo del sótano, y al menos 2 dentro de la huella del edificio. Si se hallara roca (perfil B) a 18 m, esos sondeos podrían terminar a 22 m (4 m dentro de la roca).
:::

### Ensayos de laboratorio y de campo

Las muestras se seleccionan para representar cada unidad (H.3.3.1). La norma define las **propiedades básicas** de caracterización (clasificación, límites de Atterberg, humedad, peso unitario, granulometría) y una **caracterización geomecánica detallada** (resistencia, deformabilidad, consolidación, permeabilidad) según el tipo de proyecto (H.3.3.3 y H.3.3.4). Los ensayos de campo (SPT, CPT, veleta, presiómetro, geofísica) quedan a juicio del ingeniero responsable, que debe justificarlos (H.3.3.5). El Título H incorpora como parte del reglamento una lista de normas técnicas colombianas del ICONTEC y de la ASTM que se deben seguir (H.2.6.1): por ejemplo, NTC 1493 y 1494 (límites plástico y líquido, ASTM D 4318), NTC 1495 (contenido de agua, ASTM D 2216), NTC 1504 (clasificación SUCS, ASTM D 2487), NTC 1917 (corte directo, ASTM D 3080), NTC 1967 (consolidación unidimensional, ASTM D 2435), NTC 2041 (compresión triaxial en suelos cohesivos, ASTM D 2850), NTC 2121 (muestreo con tubo de pared delgada, ASTM D 1587) y las ASTM para pruebas de carga en pilotes. Los procedimientos de los ensayos se describen en el apéndice {ref}`cap-ensayos`.

### Factores de seguridad mínimos

El factor de seguridad básico aplicado al material térreo no puede ser inferior a los valores de la tabla H.2.4-1, con cargas nominales sin mayorar y, para las fuerzas sísmicas de cimentaciones, $R=1{,}0$. La norma exige justificar su selección según la magnitud de la obra, las consecuencias de una falla y la calidad de la información de suelos, y en ningún caso aceptar un valor menor de 1,00.

| Condición | Diseño ($FS_{BM}$) | Construcción ($FS_{BM}$) | Diseño ($FS_{BUM}$) | Construcción ($FS_{BUM}$) |
|---|---|---|---|---|
| Carga muerta + carga viva normal | 1,50 | 1,25 | 1,80 | 1,40 |
| Carga muerta + carga viva máxima | 1,25 | 1,10 | 1,40 | 1,15 |
| Carga muerta + viva normal + sismo de diseño seudoestático | 1,10 | 1,00 | no se permite | no se permite |
| Taludes, condición estática y agua subterránea normal | 1,50 | 1,25 | 1,80 | 1,40 |
| Taludes, condición seudoestática con agua subterránea normal y coeficiente sísmico de diseño | 1,05 | 1,00 | no se permite | no se permite |

$FS_{BM}$ es el factor mínimo cuando la resistencia se expresa en esfuerzos efectivos con el criterio de Mohr-Coulomb ($c'$, $\phi'$), y $FS_{BUM}$ el que se aplica cuando se usa la resistencia no drenada $s_u$ de arcillas saturadas y no fisuradas (H.2.4.2), que es mayor porque ese caso es más incierto. La resistencia no drenada se permite en análisis estáticos de cimentaciones superficiales y profundas y de taludes temporales, pero no en estabilidad de taludes permanentes, empujes de tierras, materiales no saturados o fisurados, ni en análisis seudoestáticos o dinámicos. En construcción, los parámetros seudoestáticos son el 50 % de los de diseño. Estos son los valores contra los que se comparan los resultados del capítulo {ref}`cap-estabilidad` sobre estabilidad de taludes.

### Resumen por capítulo

El resto del Título H desarrolla los problemas que se estudian en los capítulos siguientes:

- **H.4, cimentaciones.** Estados límite de falla y de servicio para zapatas y losas, cimentaciones compensadas, pilotes y cimentaciones en roca; profundidad de cimentación; factores de seguridad indirectos; asentamientos inmediatos, por consolidación y secundarios; y límites de asentamiento total y diferencial a 20 años. Ver el capítulo {ref}`cap-cimentaciones`.
- **H.5, excavaciones y estabilidad de taludes.** Estados límite de las excavaciones y, en H.5.2, la estabilidad de laderas naturales e intervenidas: reconocimiento con asesoría de un geólogo, modelo geológico-geotécnico con al menos una sección en cada zona homogénea, evaluación de presiones de poros (preferiblemente con red de flujo o nivel freático y no con el coeficiente $r_u$), sismo de diseño y factores de seguridad de la tabla H.2.4-1. Para el análisis seudoestático, $a_{max}$ es la aceleración del espectro de diseño para periodo cero (o la de la microzonificación aprobada) y el coeficiente $K_{ST}\le a_{max}$ debe cumplir la relación mínima $K_{ST}/a_{max}$ de la tabla H.5.2-1: 0,80 en suelos, enrocados y macizos rocosos muy fracturados ($RQD<50\%$) y 1,00 en macizos rocosos con $RQD>50\%$, salvo que se haga un análisis de amplificación de onda (mínimo 0,67 con amplificación unidimensional y 0,50 con bidimensional). Ver los capítulos {ref}`cap-estabilidad` y {ref}`cap-menm`.
- **H.6, estructuras de contención.** Estados límite, presión de tierras en reposo, activa y pasiva, empujes del agua, de cargas externas y sísmicos, y factores de seguridad indirectos. Ver el capítulo {ref}`cap-empujes`.
- **H.7, efectos sísmicos.** Efecto de la litología y de la topografía en la respuesta del terreno, análisis de respuesta dinámica y, en H.7.4, licuación: licuación de flujo, movilidad cíclica, volcanes de arena, criterios de susceptibilidad (depósitos holocenos saturados, arenas finas y limosas sueltas a medias, limos de baja plasticidad cerca del límite líquido), métodos de evaluación y de mejoramiento.
- **H.8, procedimientos constructivos.** El sistema geotécnico constructivo, control del flujo de agua, secuencia de excavación, protección de taludes permanentes, plan de contingencia para excavaciones de más de 3 m, y procedimientos para cimentaciones superficiales, pilotes, pilas y cimentaciones especiales.
- **H.9, condiciones geotécnicas especiales.** Suelos expansivos (zona activa, identificación, humedad de equilibrio, medidas preventivas), suelos dispersivos o erodables (que no se pueden usar como materia prima de rellenos o terraplenes), suelos colapsables (clasificación del grado de colapsabilidad y cálculo del asentamiento por colapso) y efectos de la vegetación, que extrae agua del suelo y genera succión. Se relaciona con la sección de suelos problemáticos del capítulo {ref}`cap-suelos`.
- **H.10, rehabilitación sísmica de edificaciones existentes.** Caracterización del sitio, amenazas sísmicas locales (ruptura de falla activa, licuación, compactación diferencial, deslizamientos, avalancha o inundación), mitigación y refuerzo de cimentaciones.

## Título E: casas de uno y dos pisos

El Título E contiene los requisitos mínimos para viviendas de uno y dos pisos de mampostería confinada o bahareque encementado, del grupo de uso I, en programas de máximo 15 viviendas y menos de 3000 m² de área construida (E.1.1.1.1). Interesa al geólogo porque es la norma de la vivienda de autoconstrucción y de los programas de vivienda de interés social, donde casi nunca se hace un estudio geotécnico completo y por lo tanto se concentra buena parte de los daños por suelo {cite:p}`nsr10_titulo_e`.

En lugar del estudio definitivo del Título H, el Título E exige una **investigación mínima** (E.2.1.1), que debe quedar consignada en un memorial de responsabilidad firmado por el profesional responsable de la licencia: verificar el comportamiento de las casas similares de la zona (sin asentamientos diferenciales, agrietamientos, pérdida de verticalidad, expansividad o colapsabilidad), verificar la ausencia en el sector de procesos de remoción en masa, actividad minera, erosión o cuerpos de agua que afecten la estabilidad, y abrir **un apique por cada tres unidades o por cada 300 m² de construcción, de 2,0 m de profundidad como mínimo**, en el que se constate la calidad razonable del suelo de cimentación y se determinen los espesores de descapote, escombros y materia orgánica que deben retirarse.

Esa investigación mínima no basta, y se debe hacer un estudio geotécnico completo conforme al Título H, en estos casos (E.2.1.2): suelos con inestabilidad lateral, pendientes superiores a 30 %, compresibilidad excesiva, expansividad de intermedia a alta, colapsabilidad, o zonas con procesos de remoción en masa, minería, erosión o cuerpos de agua que puedan afectar las casas. Cada una de esas condiciones es un hallazgo geológico: la cartografía geomorfológica y de procesos del sitio es lo que decide si una vivienda puede ampararse en el Título E o necesita el Título H.

El Título E también regula la cimentación: un sistema reticular de vigas de concreto reforzado (de 250 mm de ancho y 200 mm de alto como mínimo en una casa de un piso de mampostería, y de 300 mm por 250 mm en dos pisos), con el nivel inferior al menos 500 mm por debajo del acabado del primer piso (E.2.2). En terrenos con pendiente superior a 20 % exige garantizar la estabilidad con medidas como pilares de concreto en las esquinas del borde inferior de la ladera, a no más de 5 m entre centros y anclados al menos 1 m en el suelo natural (E.2.2.3.1), y cuando los cortes o contenciones sean necesarios deben diseñarse según el Título H.

## Otras normas colombianas que tocan la geotecnia

La NSR-10 regula la edificación, pero no agota la normativa geotécnica del país.

### Gestión del riesgo y ordenamiento territorial

La **Ley 1523 de 2012** adopta la política nacional de gestión del riesgo de desastres y establece el sistema que la organiza; entre sus principios está la gradualidad {cite:p}`ley1523_2012`. La **Ley 388 de 1997** exige que los planes de ordenamiento territorial (POT) se formulen con base en el conocimiento de las condiciones del territorio, incluidas las amenazas {cite:p}`ley388_1997`.

El **Decreto 1807 de 2014**, hoy compilado en el Decreto Único Reglamentario 1077 de 2015 (sector Vivienda, Ciudad y Territorio), reglamenta cómo incorporar la gestión del riesgo en los POT {cite:p}`decreto1807_2014,decreto1077_2015`. Distingue dos niveles de estudio. Los **estudios básicos** identifican y delimitan las áreas de amenaza por inundación, avenidas torrenciales y movimientos en masa, y las áreas con condición de amenaza, que son las que requieren estudios detallados; la escala mínima de trabajo es 1:5000 en suelo urbano y de expansión y 1:25 000 en suelo rural y suburbano. Los **estudios detallados** determinan la categorización del riesgo y las medidas de mitigación, y son obligatorios para el desarrollo de las áreas con condición de amenaza o de riesgo. Estos estudios son un campo central del trabajo del geólogo y del ingeniero geólogo, y se apoyan en las guías del Servicio Geológico Colombiano.

La **guía metodológica del Servicio Geológico Colombiano para la zonificación de amenaza por movimientos en masa a escala 1:25 000** (2017) establece criterios de calidad, uniformidad y objetividad para elaborar y revisar esos estudios {cite:p}`sgc_guia_2017`. El resultado típico es un mapa de zonas de amenaza baja, media y alta, y la categoría de riesgo se expresa en niveles bajo, medio, alto y alto no mitigable. Los capítulos {ref}`cap-menm` y {ref}`cap-estabilidad` dan la base conceptual de esos análisis.

### Infraestructura vial

Para las obras de carretera no rige la NSR-10 sino la normativa del sector transporte. El Instituto Nacional de Vías (INVIAS) adopta por resolución las **Especificaciones Generales de Construcción de Carreteras**, organizadas en artículos numerados (por ejemplo, el 330 para base granular y el 686 para muros en suelo claveteado con paneles de concreto), como norma técnica para los proyectos de la Red Vial Nacional; según las fuentes consultadas, la edición más reciente se adoptó en 2024 y se modificó parcialmente ese mismo año. Los ensayos de materiales se rigen por las **normas de ensayo INV E**, que son el equivalente colombiano de los procedimientos ASTM y AASHTO (por ejemplo, INV E-674 para drenes horizontales en taludes). INVIAS tiene además en su agenda regulatoria la adopción de un manual de estabilidad de taludes {cite:p}`invias_agenda_2024`. Conviene consultar siempre el sitio de INVIAS para confirmar la resolución y la versión vigentes, porque se actualizan con frecuencia.

## Cómo se usa la norma en un proyecto

La secuencia práctica para un lote en el que se proyecta construir es la siguiente. Primero se define el grupo de uso y la categoría de la unidad de construcción, que fijan el nivel de exigencia. Luego se consulta la microzonificación sísmica local si existe, y si no, se obtienen $A_a$, $A_v$ y los coeficientes del Título A. La exploración se planea con las tablas del Título H, pero ajustada con criterio geológico: se hace antes la cartografía geológica y geomorfológica del predio y de su entorno, se identifican los procesos activos y se decide si el sitio cae en alguno de los casos especiales (ladera, suelos expansivos, colapsables, licuables, perfil F), que cambian el alcance del estudio. Con los resultados se define el perfil de suelo, se analizan cimentación, taludes y contención con los factores de seguridad de la tabla H.2.4-1 y se redactan las recomendaciones constructivas. Para un proyecto urbano, el estudio de amenaza del POT puede además imponer restricciones que el estudio del predio debe respetar. Para una casa de uno o dos pisos en terreno plano y sin procesos, bastará la investigación mínima del Título E.

El papel del geólogo recorre toda esa secuencia: provee la cartografía y el modelo geológico-geotécnico, reconoce los procesos y depósitos que activan los casos especiales, clasifica los macizos, planea y supervisa la exploración, y asesora el análisis de laderas. La firma del estudio, en cambio, la pone el ingeniero civil.

```{figure} images/1B/flujo_uso_norma.webp
:name: fig-flujo-norma
:width: 100%
:align: center

Cómo se usa la norma en un proyecto y dónde pesa más el geólogo. Las cinco etapas siguen el orden práctico descrito arriba; el color y las estrellas del recuadro inferior indican la importancia del criterio geológico en cada una. Elaboración propia a partir de la Ley 400 de 1997, el Decreto 926 de 2010 (NSR-10, Títulos A y H) y el Decreto 1077 de 2015.
```

La {numref}`fig-flujo-norma` resume la secuencia. Las etapas 2, 3 y 4 son las más sensibles a la geología: el reconocimiento del sitio decide si el predio cae en un caso especial y, por tanto, qué alcance tiene el estudio; la clasificación del perfil de suelo fija $F_a$, $F_v$ y el espectro de diseño; y la ubicación de los sondeos determina si la exploración encuentra o no los estratos y los rasgos que controlan el comportamiento del terreno. Un error del geólogo en cualquiera de ellas se propaga a todo el diseño estructural y geotécnico posterior.

## Fuentes originales

Los textos legales y técnicos citados en este capítulo se pueden consultar en las siguientes fuentes oficiales o de repositorios públicos de entidades del Estado. Las páginas de la Función Pública traen la advertencia de que esa entidad no se responsabiliza por la vigencia de la norma, así que conviene confirmar el texto vigente.

- Ley 400 de 1997: [Función Pública, Gestor Normativo](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=336).
- Ley 1229 de 2008: [Función Pública, Gestor Normativo](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=31437).
- Decreto 926 de 2010, que adopta la NSR-10: [Función Pública, Gestor Normativo](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=39255).
- Decreto 2525 de 2010: [Función Pública, Gestor Normativo](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=40006).
- Decreto 92 de 2011: [compilación normativa del ICBF](https://www.icbf.gov.co/cargues/avance/compilacion/docs/decreto_0092_2011.htm).
- Decreto 340 de 2012: [Ministerio de Vivienda, Ciudad y Territorio](https://minvivienda.gov.co/sites/default/files/normativa/0340%20-%202012.pdf).
- Decreto 945 de 2017: [Alcaldía de Bogotá, SISJUR](https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=71292).
- Resolución 017 de 2017 de la Comisión Asesora Permanente: [texto en PDF (Camacol)](https://camacol.co/sites/default/files/descargables/Resoluci%C3%B3n%200017%20del%2004-12-2017.pdf) y [compilación del ICBF](https://www.icbf.gov.co/cargues/avance/compilacion/docs/resolucion_caprcs_0017_2017.htm).
- Título A de la NSR-10: [PDF alojado por el IDRD](https://www.idrd.gov.co/sites/default/files/documentos/Construcciones/titulo-a-nsr-100.pdf).
- Título H de la NSR-10: [PDF alojado por el IDRD](https://www.idrd.gov.co/sites/default/files/documentos/Construcciones/8titulo-h-nsr-100.pdf).
- Actualización de la NSR: [documento del Ministerio de Vivienda (2026)](https://conocimiento.minvivienda.gov.co/sites/default/files/2026-07/Art%C3%ADculo%20NSR.%20Actualizaci%C3%B3n%2C%20Retos%2C%20Alcances%20y%20Transformaciones%20para%20el%20Territorio%20Colombiano.pdf).
- Ley 388 de 1997: [Función Pública, Gestor Normativo](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=339).
- Ley 1523 de 2012: [Función Pública, Gestor Normativo](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=47141).
- Decreto 1807 de 2014: [Función Pública, Gestor Normativo](https://www1.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=59488).
- Decreto 1077 de 2015, Decreto Único Reglamentario del sector Vivienda, Ciudad y Territorio: [Función Pública, Gestor Normativo](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=77216).
- Guía metodológica para la zonificación de amenaza por movimientos en masa, escala 1:25 000: [Servicio Geológico Colombiano (PDF)](https://www2.sgc.gov.co/Archivos/GM(2017).pdf).
- Agenda regulatoria 2024 de INVIAS: [INVIAS](https://www.invias.gov.co/index.php/archivo-y-documentos/normatividad/16547-agenda-regulatoria-2024/file).

El Título E no pude ubicarlo en un repositorio público con enlace estable al momento de escribir este capítulo; el texto usado fue el PDF del curso (`DOCUMENTOS DE REFERENCIA/NSR_10_Titulo E_casas uno y dos pisos.pdf`). Se recomienda reemplazarlo por el enlace del Ministerio de Vivienda cuando esté disponible.

## Lecturas recomendadas

- Título H de la NSR-10 {cite:p}`nsr10_titulo_h`, completo, y en particular H.2 (definiciones y factores de seguridad), H.3 (exploración) y H.5.2 (laderas).
- Título A de la NSR-10 {cite:p}`nsr10_titulo_a`, capítulo A.2 (movimientos sísmicos de diseño y efectos locales).
- Título E de la NSR-10 {cite:p}`nsr10_titulo_e`, capítulos E.1 y E.2.
- Guía del Servicio Geológico Colombiano para zonificación de amenaza por movimientos en masa {cite:p}`sgc_guia_2017`.

## Preguntas de repaso

1. ¿Qué diferencias hay entre un estudio geotécnico preliminar y uno definitivo según la NSR-10, y cuál de los dos es obligatorio?
2. Un edificio de 8 niveles con cargas máximas en columnas de 5000 kN, ¿en qué categoría de unidad de construcción queda? ¿Cuántos sondeos y de qué profundidad mínima exige el Título H?
3. Explique por qué un perfil con 4 m de arcilla blanda sobre una arenisca fracturada se clasifica como tipo E aunque la roca de base tenga $v_s>760$ m/s.
4. ¿En qué casos una casa de dos pisos no puede acogerse a la investigación mínima del Título E y debe tener un estudio geotécnico completo?
5. Un talud natural bajo una edificación proyectada tiene $FS=1{,}30$ en condición estática con agua subterránea normal. Según la tabla H.2.4-1, ¿cumple? ¿Y si el $FS$ seudoestático es 1,06?
6. ¿Qué diferencia hay entre un estudio básico y uno detallado de amenaza según el Decreto 1807 de 2014, y por qué el geólogo es protagonista de ambos?
