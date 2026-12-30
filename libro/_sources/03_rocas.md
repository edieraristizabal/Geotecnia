(cap-rocas)=
# Mecánica de rocas: el macizo rocoso y su clasificación

:::{important}
**Objetivos de aprendizaje**

- Diferenciar la roca intacta del macizo rocoso y explicar por qué las discontinuidades controlan el comportamiento de este último.
- Distinguir las características de la matriz rocosa, de las discontinuidades y del macizo, y la escala con que se describe cada una.
- Describir los tipos de discontinuidades y cuantificar sus parámetros con las tablas de la ISRM.
- Calcular el RQD y clasificar un macizo con los sistemas RMR, Q y GSI, e interpretar el soporte recomendado por cada uno.
- Construir un modelo geotécnico de un macizo rocoso a partir de la información geológica.
:::

## Roca intacta y macizo rocoso

La mecánica de rocas distingue dos objetos de estudio. La **roca intacta**, o matriz rocosa, es el material sin discontinuidades que se ensaya en el laboratorio en probetas de pocos centímetros. Puede idealizarse como un medio continuo, homogéneo, isotrópico y elástico lineal. El **macizo rocoso** es el conjunto de bloques de roca intacta separados físicamente por discontinuidades (diaclasas, fallas, planos de estratificación, foliación) que pueden contener o no material de relleno. Mecánicamente, el macizo es un medio discontinuo, heterogéneo, anisotrópico y no elástico, con una resistencia a la tracción que en la práctica puede considerarse nula.

```{figure} images/2A/s03_0356.webp
:width: 60%
:name: fig-roca-macizo

Roca intacta frente a macizo rocoso: el cambio de escala introduce las discontinuidades.
```

Las propiedades mecánicas e hidráulicas del macizo están gobernadas por las de la roca intacta y, sobre todo, por el número, la orientación, la naturaleza y las condiciones de las discontinuidades. Una cuarcita con resistencia a la compresión de 200 MPa puede formar un talud inestable si tiene un sistema de diaclasas persistentes que buzan hacia la cara del corte. Una lutita débil puede ser estable si su estratificación es favorable. Esta es la razón por la que la mecánica de rocas aplicada es, en buena medida, geología estructural cuantitativa.

### Qué se describe en cada ámbito

Para describir un macizo rocoso se separan tres ámbitos de estudio: la matriz rocosa, las discontinuidades y el macizo en conjunto. Cada uno tiene sus propias características, que se observan o miden con métodos distintos y se expresan con escalas normalizadas. La {numref}`tab-caracteristicas` reúne todas ellas; las secciones siguientes desarrollan la escala de cada una.

```{list-table} Características de la matriz rocosa, de las discontinuidades y del macizo, con su método de determinación y su escala de clasificación.
:name: tab-caracteristicas
:header-rows: 1
:widths: 14 22 34 30

* - Ámbito
  - Característica o propiedad
  - Método de determinación
  - Clasificación o escala
* - Matriz rocosa
  - Identificación (litología, mineralogía, textura, color)
  - Observación visual y con lupa
  - Clasificación geológica y geotécnica
* - Matriz rocosa
  - Meteorización
  - Observación visual
  - Grados de meteorización ISRM (I a VI)
* - Matriz rocosa
  - Resistencia a la compresión simple, $\sigma_{ci}$
  - Índices de campo (picota, martillo de Schmidt), carga puntual y ensayo uniaxial de laboratorio
  - Clases de resistencia ISRM (R0 a R6)
* - Matriz rocosa
  - Peso unitario, porosidad, velocidad de ondas, módulo de Young y relación de Poisson
  - Ensayos de laboratorio
  - Valores numéricos (kN/m³, %, m/s, GPa)
* - Discontinuidades
  - Orientación (dirección de buzamiento y buzamiento)
  - Medida directa con brújula de geólogo
  - Notación $\alpha/\beta$ y proyección estereográfica
* - Discontinuidades
  - Espaciado
  - Medidas de campo con cinta métrica
  - Siete clases ISRM
* - Discontinuidades
  - Continuidad o persistencia
  - Medidas de campo
  - Cinco clases ISRM
* - Discontinuidades
  - Rugosidad
  - Observación y comparación con perfiles estándar
  - Nueve clases ISRM y JRC (0 a 20)
* - Discontinuidades
  - Resistencia de las paredes
  - Martillo de Schmidt, picota
  - JCS y clases R0 a R6
* - Discontinuidades
  - Abertura
  - Medidas de campo
  - Clases de abertura (Barton, 1978)
* - Discontinuidades
  - Relleno
  - Observación y medidas de campo
  - Tipo, espesor, resistencia y meteorización del relleno
* - Discontinuidades
  - Filtraciones
  - Observación
  - Seis clases ISRM
* - Macizo
  - Número de familias
  - Medidas de campo
  - Índice $J_n$ del sistema Q
* - Macizo
  - Tamaño y forma de los bloques
  - Medidas de campo
  - Clases de tamaño ($J_v$) y seis formas de bloque
* - Macizo
  - Intensidad de fracturación
  - Testigos de perforación y conteo en afloramiento
  - RQD, frecuencia $\lambda$ y $J_v$
* - Macizo
  - Grado de meteorización
  - Observación del perfil
  - Grados de meteorización ISRM (I a VI)
* - Macizo
  - Calidad global
  - Observaciones de campo y ensayos
  - RMR, Q y GSI
```

En la práctica, la matriz rocosa se describe una vez por unidad litológica, las discontinuidades se describen por familias y por estructuras singulares, y el macizo se describe por unidad de comportamiento homogéneo. Esa jerarquía es el hilo conductor del capítulo.

## La matriz rocosa

La identificación de la matriz comprende la litología, la mineralogía, la textura y el tamaño de grano, el color y la fábrica (isótropa o con foliación). Estas observaciones son el trabajo habitual del geólogo y determinan buena parte del comportamiento esperado: una roca con minerales de arcilla o micas orientadas es más anisótropa y menos durable que una con textura granular entrelazada.

Las propiedades ingenieriles de la matriz se agrupan en propiedades índice (peso unitario, porosidad, humedad, durabilidad), de resistencia (compresión simple $\sigma_{ci}$, tracción, parámetros de Mohr-Coulomb) y de deformabilidad (módulo de Young $E$, relación de Poisson $\nu$, velocidad de ondas $V_p$ y $V_s$). La más usada para clasificar es la resistencia a la compresión simple, que {cite:t}`isrm_1978` clasifica en siete clases estimables en campo ({numref}`tab-resistencia-roca`).

```{list-table} Clasificación de la resistencia de la roca intacta (ISRM, 1978) con su identificación en campo.
:name: tab-resistencia-roca
:header-rows: 1
:widths: 8 18 16 58

* - Clase
  - Descripción
  - $\sigma_{ci}$ (MPa)
  - Identificación en campo
* - R0
  - Extremadamente blanda
  - 0,25 a 1
  - Se marca con la uña
* - R1
  - Muy blanda
  - 1 a 5
  - Se desmenuza con golpes firmes de la punta de la picota; se raya con navaja
* - R2
  - Blanda
  - 5 a 25
  - Se raya con dificultad con la navaja; golpes firmes de picota dejan marcas superficiales
* - R3
  - Moderadamente dura
  - 25 a 50
  - No se raya con la navaja; una muestra se rompe con un golpe firme del martillo
* - R4
  - Dura
  - 50 a 100
  - La muestra se rompe con más de un golpe del martillo
* - R5
  - Muy dura
  - 100 a 250
  - Se necesitan muchos golpes del martillo para romper la muestra
* - R6
  - Extremadamente dura
  - Más de 250
  - Solo se astilla con el martillo
```

La meteorización degrada la matriz y las paredes de las discontinuidades. Se describe con seis grados ({numref}`tab-meteorizacion`) que se aplican tanto a la roca como al macizo y que se relacionan con los perfiles de meteorización estudiados en el capítulo de suelos.

```{list-table} Grados de meteorización de la roca y del macizo rocoso (ISRM, 1978).
:name: tab-meteorizacion
:header-rows: 1
:widths: 8 24 68

* - Grado
  - Término
  - Descripción
* - I
  - Fresca
  - Sin signos visibles de meteorización; a lo sumo, ligera decoloración en las discontinuidades principales
* - II
  - Ligeramente meteorizada
  - La decoloración indica meteorización de la roca y de las superficies de discontinuidad; toda la roca puede estar decolorada
* - III
  - Moderadamente meteorizada
  - Menos de la mitad del material está descompuesto o desintegrado a suelo; la roca fresca o decolorada forma un armazón continuo o bloques aislados
* - IV
  - Muy meteorizada
  - Más de la mitad del material está descompuesto o desintegrado a suelo; la roca fresca o decolorada aparece como armazón discontinuo o bloques aislados
* - V
  - Completamente meteorizada
  - Todo el material está descompuesto a suelo; se conserva la estructura original del macizo
* - VI
  - Suelo residual
  - Todo el material se ha transformado en suelo; la estructura original y la fábrica se han destruido
```

## Las discontinuidades

Una discontinuidad es cualquier plano de origen mecánico o sedimentario que separa los bloques de roca intacta. Su resistencia a la tracción es muy baja o nula, y su comportamiento mecánico queda caracterizado por la resistencia al corte de sus paredes o del material de relleno. Pueden ser planares, como los planos de estratificación, las diaclasas, la foliación, las fallas y los diques, o lineales, como los ejes de pliegues y las lineaciones de intersección.

```{figure} images/2A/s08_0362.webp
:width: 60%
:name: fig-tipos-discontinuidad

Clasificación de las discontinuidades en sistemáticas (se repiten en familias, con orientación y espaciado comunes) y singulares (estructuras individuales, como fallas y diques).
```

### Tipos de discontinuidades

Reconocer el tipo de discontinuidad es el primer paso porque indica su origen, su geometría esperable y su persistencia. A continuación se presentan los tipos principales con un ejemplo de campo de cada uno.

**Planos de estratificación.** Son superficies que separan capas sucesivas de roca sedimentaria. Son muy persistentes (decenas de metros o más), de espaciado regular y suelen tener relleno o superficies suaves de lutita. Definen la anisotropía principal de las secuencias sedimentarias.

```{figure} images/2A/s09_0363.webp
:width: 55%
:name: fig-tipo-estratificacion

Planos de estratificación en una secuencia sedimentaria.
```

**Diaclasas o juntas.** Son fracturas sin desplazamiento apreciable, generadas por enfriamiento, descompresión o tectónica. Se agrupan en familias de orientación similar y son las discontinuidades más frecuentes en rocas ígneas y metamórficas.

```{figure} images/2A/s10_0364.webp
:width: 55%
:name: fig-tipo-diaclasas

Diaclasas (señaladas con flechas) que cortan un macizo en bloques.
```

**Planos de foliación o esquistosidad.** Son superficies de debilidad que resultan de la orientación de minerales planares (micas, cloritas) por metamorfismo y deformación. El espaciado es pequeño, de milímetros a centímetros, y la resistencia al corte es baja a lo largo del plano.

```{figure} images/2A/s11_0365.webp
:width: 55%
:name: fig-tipo-foliacion

Foliación en una roca metamórfica.
```

**Contactos litológicos.** Son los límites entre dos unidades de roca distintas, sean estratigráficos, intrusivos o tectónicos. Suelen coincidir con cambios fuertes de resistencia, meteorización y permeabilidad, y con frecuencia con zonas de alteración.

```{figure} images/2A/s12_0366.webp
:width: 55%
:name: fig-tipo-contacto

Contacto litológico entre un mineral y su roca encajante.
```

**Venas o venillas.** Son fracturas rellenas de minerales (cuarzo, calcita, epidota) que cementan el plano. Pueden ser más resistentes que la roca encajante o, cuando el relleno se disuelve o es débil, convertirse en planos de debilidad.

```{figure} images/2A/s13_0367.webp
:width: 55%
:name: fig-tipo-venillas

Venillas de cuarzo en una roca oscura.
```

**Pliegues.** Son ondulaciones de las capas por deformación. El eje del pliegue es una discontinuidad lineal, y los flancos y la zona de charnela presentan orientaciones y fracturación distintas dentro de un mismo afloramiento.

```{figure} images/2A/s14_0368.webp
:width: 55%
:name: fig-tipo-pliegues

Pliegues en una secuencia estratificada.
```

**Diques.** Son cuerpos tabulares de roca ígnea que intruyen el macizo. Sus contactos son planos de debilidad, con frecuencia meteorizados, y el propio dique puede ser más resistente o más alterado que la roca encajante.

```{figure} images/2A/s15_0369.webp
:width: 55%
:name: fig-tipo-diques

Dique (banda central) que atraviesa la roca encajante.
```

**Fallas y zonas de cizalla.** Son fracturas con desplazamiento relativo de los bloques. Una falla puede ser un plano único o una zona con núcleo de arcilla de falla (salbanda), brecha o milonita, y una zona dañada a ambos lados. Se tratan como estructuras individuales porque su resistencia, muy inferior a la del macizo, controla la estabilidad.

```{figure} images/2A/falla_zona.webp
:width: 60%
:name: fig-tipo-falla

Estructura típica de una falla: núcleo, zona dañada y bloques de roca de pared desplazados.
```

El conjunto de las discontinuidades de un macizo y sus parámetros se resume en el esquema de la {numref}`fig-discontinuidades`.

```{figure} images/2A/s16_0370.webp
:width: 75%
:name: fig-discontinuidades

Parámetros de las discontinuidades en un macizo rocoso: familias, espaciado, continuidad, abertura, rugosidad, relleno, resistencia de las paredes, tamaño de bloque y filtraciones.
```

### Parámetros ISRM y cómo se cuantifican

La Sociedad Internacional de Mecánica de Rocas {cite:p}`isrm_1978` recomienda describir cada familia de discontinuidades con diez parámetros. Para cada uno se presenta a continuación qué controla y la tabla con la que se describe o cuantifica.

#### Orientación

Se expresa con la **dirección de buzamiento** ($\alpha$, de 0 a 360° medida desde el norte) y el **buzamiento** ($\beta$, de 0 a 90°), por ejemplo 135/60. Se mide con la brújula de geólogo sobre un plano accesible y se repite en un número suficiente de puntos para tratar los datos con estereogramas. Su relación con la geometría de la obra determina qué mecanismos de falla son cinemáticamente posibles ({numref}`tab-orientacion`).

```{figure} images/2A/s18_0372.webp
:width: 55%
:name: fig-orientacion

Medida del rumbo y el buzamiento de un plano de discontinuidad con la brújula de geólogo.
```

```{list-table} Condiciones cinemáticas de orientación para los principales mecanismos de falla en taludes en roca.
:name: tab-orientacion
:header-rows: 1
:widths: 20 40 40

* - Mecanismo
  - Orientación de las discontinuidades
  - Condición cinemática
* - Falla planar
  - Un plano que buza hacia el frente del talud
  - Dirección de buzamiento del plano cercana a la del talud (diferencia menor de 20°); buzamiento del plano menor que el del talud y mayor que el ángulo de fricción
* - Falla en cuña
  - Dos planos cuya línea de intersección aflora en el talud
  - La inclinación de la línea de intersección es menor que la del talud y mayor que el ángulo de fricción
* - Volcamiento
  - Un plano que buza en contra del talud, con espaciado pequeño
  - Los planos buzan hacia el interior del macizo con rumbo paralelo (menos de 30°) al del talud, y se cumple la condición de deslizamiento entre capas
```

#### Espaciado

Es la distancia perpendicular entre discontinuidades adyacentes de una misma familia y determina el tamaño de los bloques. Cuanto menor sea el espaciado, más pequeños los bloques y más se acerca el macizo al comportamiento de un suelo. Se mide con cinta a lo largo de una línea de muestreo y se corrige por el ángulo entre la línea y la normal a las discontinuidades ({numref}`tab-espaciado`).

```{figure} images/2A/s20_0375.webp
:width: 55%
:name: fig-espaciado

Espaciado entre discontinuidades de una misma familia.
```

```{list-table} Clasificación del espaciado de las discontinuidades (ISRM, 1978).
:name: tab-espaciado
:header-rows: 1
:widths: 50 50

* - Descripción
  - Espaciado
* - Extremadamente junto
  - Menos de 20 mm
* - Muy junto
  - 20 a 60 mm
* - Junto
  - 60 a 200 mm
* - Moderadamente junto
  - 200 a 600 mm
* - Separado
  - 600 mm a 2 m
* - Muy separado
  - 2 a 6 m
* - Extremadamente separado
  - Más de 6 m
```

Para los planos de estratificación la terminología es similar: laminada (menos de 6 mm), muy delgada, delgada, media, gruesa, muy gruesa y masiva (más de 2 m).

#### Continuidad o persistencia

Es la extensión del plano. Una discontinuidad persistente puede formar una superficie de falla completa; una no persistente obliga a que la falla corte a través de puentes de roca intacta. Se mide como la longitud de la traza visible en el afloramiento ({numref}`tab-persistencia`). Como el afloramiento es limitado, la persistencia suele subestimarse.

```{figure} images/2A/s19_0373.webp
:width: 55%
:name: fig-persistencia

Persistencia o longitud de la traza de una discontinuidad.
```

```{list-table} Clasificación de la persistencia (ISRM, 1978).
:name: tab-persistencia
:header-rows: 1
:widths: 50 50

* - Descripción
  - Longitud de la traza
* - Persistencia muy baja
  - Menos de 1 m
* - Persistencia baja
  - 1 a 3 m
* - Persistencia media
  - 3 a 10 m
* - Persistencia alta
  - 10 a 20 m
* - Persistencia muy alta
  - Más de 20 m
```

#### Rugosidad

Es la irregularidad de las superficies, que contribuye de manera decisiva a la resistencia al corte. Se describe a dos escalas, la **ondulación** (a gran escala, en metros) y la **aspereza** (a pequeña escala, en centímetros). La ISRM combina la forma (escalonada, ondulada, plana) con la aspereza (rugosa, lisa, pulida o con espejo de falla) en nueve clases ({numref}`fig-rugosidad-isrm`), y {cite:t}`barton_1977` propone cuantificarla con el coeficiente JRC, que se estima comparando el perfil de la discontinuidad con perfiles tipo ({numref}`tab-rugosidad`).

```{figure} images/2A/s27_0382.webp
:width: 55%
:name: fig-rugosidad-campo

Superficie de discontinuidad ligeramente rugosa en campo.
```

```{list-table} Clases de rugosidad de las discontinuidades (ISRM, 1978).
:name: tab-rugosidad
:header-rows: 1
:widths: 12 38 50

* - Clase
  - Forma (gran escala)
  - Aspereza (pequeña escala)
* - I
  - Escalonada
  - Rugosa
* - II
  - Escalonada
  - Lisa
* - III
  - Escalonada
  - Pulida (espejo de falla)
* - IV
  - Ondulada
  - Rugosa
* - V
  - Ondulada
  - Lisa
* - VI
  - Ondulada
  - Pulida (espejo de falla)
* - VII
  - Plana
  - Rugosa
* - VIII
  - Plana
  - Lisa
* - IX
  - Plana
  - Pulida (espejo de falla)
```

El JRC varía entre 0 (superficie plana y pulida) y 20 (superficie muy rugosa) y se estima por comparación con los diez perfiles de Barton y Choubey ({numref}`fig-jrc`). El sistema Q usa un índice equivalente, $J_r$, que se asigna según la forma y la aspereza de las paredes ({numref}`tab-jr`).

```{figure} images/2A/s28_0383.webp
:width: 45%
:name: fig-rugosidad-isrm

Perfiles típicos de las nueve clases de rugosidad ISRM (I a IX).
```

```{figure} images/2A/s28_0384.webp
:width: 50%
:name: fig-jrc

Perfiles típicos de rugosidad y rango de JRC asociado a cada uno (de 0 a 2 hasta 18 a 20). Fuente: Barton y Choubey (1977).
```

```{list-table} Índice $J_r$ de rugosidad de las discontinuidades en el sistema Q (Barton et al., 1974).
:name: tab-jr
:header-rows: 1
:widths: 70 30

* - Condición de las paredes
  - $J_r$
* - Discontinuidades no continuas
  - 4
* - Rugosa o irregular, ondulada
  - 3
* - Lisa, ondulada
  - 2
* - Pulida o con espejo de falla, ondulada
  - 1,5
* - Rugosa o irregular, plana
  - 1,5
* - Lisa, plana
  - 1,0
* - Pulida o con espejo de falla, plana
  - 0,5
```

#### Resistencia de las paredes

Se estima en campo con el martillo de Schmidt o con la picota, y se expresa como JCS, la resistencia a la compresión de la pared de la discontinuidad. Las paredes suelen estar más meteorizadas que la roca interior, de modo que JCS es menor que $\sigma_{ci}$. Se clasifica con las mismas clases R0 a R6 de la matriz ({numref}`tab-resistencia-roca`) y con los grados de meteorización de la {numref}`tab-meteorizacion`.

#### Abertura

Es la separación entre las paredes cuando no hay relleno. Controla la permeabilidad y la resistencia de la discontinuidad: una discontinuidad cerrada conserva el contacto entre las asperezas, y una abierta pierde resistencia por falta de contacto ({numref}`tab-abertura`).

```{figure} images/2A/s24_0379.webp
:width: 55%
:name: fig-abertura

Medida de la abertura entre las paredes de una discontinuidad.
```

```{list-table} Clasificación de la abertura de las discontinuidades (Barton, 1978; ISRM, 1978).
:name: tab-abertura
:header-rows: 1
:widths: 25 40 35

* - Condición
  - Descripción
  - Abertura
* - Cerrada
  - Muy cerrada
  - Menos de 0,1 mm
* - Cerrada
  - Cerrada
  - 0,1 a 0,25 mm
* - Cerrada
  - Parcialmente abierta
  - 0,25 a 0,5 mm
* - Con separación
  - Abierta
  - 0,5 a 2,5 mm
* - Con separación
  - Moderadamente ancha
  - 2,5 a 10 mm
* - Con separación
  - Ancha
  - Más de 10 mm
* - Abierta
  - Muy ancha
  - 10 a 100 mm
* - Abierta
  - Extremadamente ancha
  - 100 a 1000 mm
* - Abierta
  - Cavernosa
  - Más de 1 m
```

#### Relleno

Es el material entre las paredes. Un relleno arcilloso blando puede reducir la resistencia de la discontinuidad a la del relleno, y con espesores mayores que la amplitud de las asperezas el contacto roca con roca desaparece. Se describe el tipo de material, el espesor, la resistencia (o consistencia), la meteorización y el contenido de agua ({numref}`tab-relleno`).

```{figure} images/2A/s26_0381.webp
:width: 55%
:name: fig-relleno

Discontinuidad con relleno de material más claro entre las paredes.
```

```{list-table} Aspectos que se describen del relleno de una discontinuidad y escalas asociadas.
:name: tab-relleno
:header-rows: 1
:widths: 22 40 38

* - Aspecto
  - Qué se registra
  - Escala o referencia
* - Tipo de material
  - Arcilla, limo, arena, brecha, milonita, calcita, cuarzo, óxidos, material meteorizado
  - Clasificación USCS en el caso de rellenos de tipo suelo
* - Espesor
  - Espesor del relleno frente a la amplitud de las asperezas
  - Menos de 5 mm o más de 5 mm; en mm o cm
* - Resistencia o consistencia
  - Relleno duro o blando, o consistencia de la arcilla
  - Clasificación de consistencia de suelos y escala R0 a R6
* - Meteorización
  - Grado de alteración del relleno
  - Grados I a VI ({numref}`tab-meteorizacion`)
* - Humedad y presión de agua
  - Seco, húmedo, mojado, lavado
  - Clases de filtración ({numref}`tab-filtraciones`)
* - Historia de corte
  - Superficies pulidas, estrías, relleno remoldeado
  - Descripción cualitativa
```

#### Filtraciones

Indican la presencia de agua, que reduce la resistencia efectiva y genera presiones sobre los bloques. Se observan en el afloramiento, el túnel o el testigo, y se clasifican según la discontinuidad esté limpia o con relleno ({numref}`tab-filtraciones`).

```{list-table} Clasificación de las filtraciones en discontinuidades (ISRM, 1978).
:name: tab-filtraciones
:header-rows: 1
:widths: 8 46 46

* - Clase
  - Discontinuidad sin relleno
  - Discontinuidad con relleno
* - I
  - Muy cerrada y seca; no parece posible el flujo de agua
  - Relleno muy consolidado y seco; no es posible un flujo significativo
* - II
  - Seca, sin evidencia de flujo de agua
  - Relleno húmedo, sin agua libre
* - III
  - Seca, pero con evidencia de flujo anterior (óxidos, manchas)
  - Relleno mojado, con goteo ocasional
* - IV
  - Húmeda, sin agua libre
  - Relleno con flujo continuo de agua (estimar en l/min)
* - V
  - Con filtraciones, goteo ocasional sin flujo continuo
  - Relleno lavado localmente, con flujo considerable por canales
* - VI
  - Flujo continuo de agua (estimar en l/min y la presión)
  - Relleno completamente lavado, con presiones de agua muy altas
```

## El macizo rocoso

El macizo resulta de la combinación de la matriz y de todas las familias de discontinuidades. Sus características propias son el número de familias, el tamaño y la forma de los bloques, la intensidad de fracturación, el grado de meteorización y las condiciones hidrogeológicas.

### Número de familias

La combinación de las familias define la forma de los bloques y el grado de libertad del macizo. El sistema Q lo cuantifica con el índice $J_n$ ({numref}`tab-jn`).

```{list-table} Índice $J_n$ del número de familias de discontinuidades (Barton et al., 1974).
:name: tab-jn
:header-rows: 1
:widths: 70 30

* - Número de familias
  - $J_n$
* - Masivo, sin o con pocas diaclasas
  - 0,5 a 1,0
* - Una familia
  - 2
* - Una familia más diaclasas aleatorias
  - 3
* - Dos familias
  - 4
* - Dos familias más diaclasas aleatorias
  - 6
* - Tres familias
  - 9
* - Tres familias más diaclasas aleatorias
  - 12
* - Cuatro o más familias, roca muy fracturada
  - 15
* - Roca triturada, similar a un suelo
  - 20
```

### Forma y tamaño de los bloques

La forma de los bloques indica qué mecanismos de inestabilidad son posibles: los bloques tabulares tienden a deslizar a lo largo de los planos mayores, y los columnares a volcar. El tamaño se expresa como el volumen medio de los bloques o, de manera indirecta, con el número de discontinuidades por metro cúbico, $J_v=\sum 1/S_i$, donde $S_i$ es el espaciado de cada familia en metros ({numref}`tab-forma-bloques` y {numref}`tab-bloques`).

```{figure} images/2A/s22_0377.webp
:width: 45%
:name: fig-forma-bloques

Clases de forma de los bloques: masivo, en bloques, tabular, columnar, irregular y triturado.
```

```{list-table} Forma de los bloques del macizo rocoso (ISRM, 1978).
:name: tab-forma-bloques
:header-rows: 1
:widths: 25 75

* - Forma
  - Descripción
* - Masivo
  - Pocas diaclasas o espaciado muy grande
* - En bloques
  - Aproximadamente equidimensionales
* - Tabular
  - Una dimensión considerablemente menor que las otras dos
* - Columnar
  - Una dimensión considerablemente mayor que las otras dos
* - Irregular
  - Gran variación en el tamaño y la forma de los bloques
* - Triturado
  - Muy fracturado, tipo «cubos de azúcar»
```

```{list-table} Tamaño de los bloques del macizo rocoso (ISRM, 1978; Barton, 1978).
:name: tab-bloques
:header-rows: 1
:widths: 30 40 30

* - Tamaño
  - Volumen del bloque
  - $J_v$ (discontinuidades/m³)
* - Muy grande
  - Más de 8 m³
  - Menos de 1
* - Grande
  - 0,2 a 8 m³
  - 1 a 3
* - Mediano
  - 0,008 a 0,2 m³
  - 3 a 10
* - Pequeño
  - 0,0002 a 0,008 m³
  - 10 a 30
* - Muy pequeño
  - Menos de 0,0002 m³
  - Más de 30
```

### Intensidad de fracturación

La intensidad de fracturación se expresa con tres índices relacionados: la frecuencia de discontinuidades $\lambda$ (número por metro a lo largo de una línea), el $J_v$ y el RQD, que se describe en la sección siguiente. Con el RQD se asigna la calidad del macizo en cinco clases ({numref}`tab-rqd-clases`).

## Rock Quality Designation (RQD)

El RQD fue propuesto por {cite:t}`deere_1967` como un índice de la calidad del macizo basado en los testigos de perforación. Se define como la suma de las longitudes de los fragmentos intactos mayores de 10 cm dividida por la longitud total del tramo perforado, expresada en porcentaje:

$$
RQD=\frac{\sum \ell_i\,(\ell_i\ge 10\ \text{cm})}{L}\times100
$$

```{figure} images/2B/s06_0390.webp
:width: 70%
:name: fig-rqd-metodo

Cálculo del RQD sobre un tramo de testigos: se suman solo los fragmentos intactos de 10 cm o más. Fuente: Hutchinson y Diederichs (1996).
```

### Cómo se mide

La perforación debe ser de diámetro NX (54,7 mm) o mayor, con barril doble, y el RQD se calcula por tramos o «maniobras» de longitud conocida (usualmente 1,5 m, y no más de 3 m). Se miden los fragmentos a lo largo del eje del testigo, entre extremos de rotura natural, y se excluyen las fracturas producidas por la perforación o la manipulación, que se reconocen por su superficie fresca y su orientación perpendicular al eje. Los tramos sin recuperación se cuentan como roca de mala calidad.

```{figure} images/2B/s07_0391.webp
:width: 70%
:name: fig-rqd-ejemplo

Caja de testigos con la longitud de cada fragmento. Con los fragmentos de 10 cm o más, $RQD=(25+12+14+12+25)/110=80\,\%$.
```

Cuando no hay testigos, el RQD se estima a partir de las discontinuidades observables. {cite:t}`palmstrom_1982` lo relacionó con el número de discontinuidades por metro cúbico, $J_v$, y {cite:t}`priest_1976` con la frecuencia $\lambda$ medida a lo largo de una línea de muestreo:

$$
RQD = 115-3{,}3\,J_v \qquad\qquad RQD = 100\,e^{-0{,}1\lambda}\,(0{,}1\lambda+1)
$$

La primera expresión se aplica para $J_v$ entre 4,5 y 35; para $J_v<4{,}5$ el RQD es 100 %, y para $J_v>35$ es 0 %. Otra estimación es la velocidad sísmica: la relación entre la velocidad de ondas del macizo y la de la roca intacta crece con la calidad.

### Clasificación

El RQD varía entre 0 % (muy mala calidad) y 100 % (excelente). La {numref}`tab-rqd-clases` lo relaciona con la frecuencia de fracturas por metro y con la relación de velocidades sísmicas.

```{list-table} Clasificación de la calidad de la roca según el RQD (Deere, 1967) con valores equivalentes de frecuencia de fracturas y de relación de velocidades.
:name: tab-rqd-clases
:header-rows: 1
:widths: 28 18 28 26

* - Calidad de la roca
  - RQD (%)
  - Fracturas por metro
  - $V_{macizo}/V_{roca}$
* - Muy mala
  - 0 a 25
  - Más de 15
  - 0 a 0,2
* - Mala
  - 25 a 50
  - 8 a 15
  - 0,2 a 0,4
* - Regular
  - 50 a 75
  - 5 a 8
  - 0,4 a 0,6
* - Buena
  - 75 a 90
  - 1 a 5
  - 0,6 a 0,8
* - Excelente
  - 90 a 100
  - Menos de 1
  - 0,8 a 1,0
```

```{figure} images/2B/s08_0392.webp
:width: 70%
:name: fig-rqd-tabla

Tabla original de {cite:t}`deere_1967` con las clases de calidad de la roca, la frecuencia de fracturas y la relación de velocidades.
```

El RQD es simple y reproducible, pero tiene limitaciones. No considera la orientación, la rugosidad ni el relleno de las discontinuidades. Es sensible a la dirección de la perforación respecto de las familias: un sondeo paralelo a una familia dominante puede sobrestimar la calidad, y uno perpendicular puede subestimarla. Y no distingue entre un macizo con pocas discontinuidades abiertas y otro con muchas cerradas y soldadas. Por eso el RQD es un componente de los sistemas RMR y Q y no un sistema de clasificación completo.

:::{admonition} Ejemplo con criterio geológico: RQD en esquistos con foliación
:class: note
**Contexto geológico.** Se perfora un sondeo para la cimentación de un puente sobre una quebrada de la Cordillera Central, en esquistos del Complejo Cajamarca. El mapeo de la ladera muestra una foliación penetrativa que buza 20° hacia el este, con espaciado de unos 0,10 m, y dos familias de diaclasas subverticales con espaciados de 0,5 y 1,0 m. El sondeo se hizo con inclinación de 20° respecto de la horizontal, de modo que su eje queda casi paralelo a la foliación. Entre 12,0 y 13,5 m, en esquisto moderadamente meteorizado, se recuperaron los fragmentos 31, 24, 14, 8, 9 + 9, 6, 12, 4 y 11 cm, y se perdieron 22 cm de testigo.

**Paso 1: depurar los fragmentos antes de medir.** Los dos fragmentos de 9 cm tienen una superficie de rotura fresca, perpendicular al eje y sin pátina de meteorización ni óxidos: son una rotura mecánica producida por la perforación, y deben contarse como un solo fragmento de 18 cm. Contarlos por separado daría un RQD falso y bajo. Los 22 cm perdidos no se descartan: coinciden con un plano de foliación cizallado, de modo que se tratan como roca de mala calidad y permanecen en el denominador.

**Paso 2: calcular.** Cuentan los fragmentos de 10 cm o más: $31+24+14+18+12+11=110$ cm, de modo que $RQD=110/150=73\,\%$. Con el error del paso 1 se habría obtenido $92/150=61\,\%$.

**Paso 3: contrastar con el mapeo.** Con las tres familias, $J_v=1/0{,}10+1/0{,}5+1/1{,}0=13$ discontinuidades/m³, y $RQD=115-3{,}3\times13=72\,\%$, coherente con el valor de los testigos. Pero el sondeo es casi paralelo a la foliación, la familia más frecuente, de modo que apenas la intersecta y el RQD de los testigos no refleja su efecto. Con la frecuencia total medida a lo largo de una línea perpendicular a la foliación, $\lambda\approx13$ por metro, la expresión de Priest y Hudson da $RQD=100\,e^{-1{,}3}(1{,}3+1)=63\,\%$.

**Criterio del geólogo.** El valor de 73 % sobrestima la calidad en la dirección que importa, porque el puente transmitirá carga perpendicular a la foliación. Para el diseño se adopta el RQD de 63 %, y se informa la diferencia. Además, el RQD se reporta por unidad geotécnica (litología y grado de meteorización) y no como promedio de todo el sondeo: este tramo, en esquisto moderadamente meteorizado, no debe mezclarse con el esquisto fresco más profundo. Ambos valores caen en la clase regular (50 a 75 %), pero el segundo está en el límite inferior y conviene que el modelo geotécnico lo trate como un macizo de calidad regular a mala.
:::

## Rock Mass Rating (RMR)

El RMR fue propuesto por {cite:t}`bieniawski_1989` para túneles y revisado con más datos de campo. Suma las puntuaciones de seis parámetros:

$$
RMR = A_1+A_2+A_3+A_4+A_5+A_6
$$

Los cinco primeros parámetros dan el $RMR_{básico}$, que describe el macizo, y el sexto es un ajuste que depende de la obra. Se aplican a cada unidad estructural del macizo, de modo que una obra puede tener varios valores de RMR.

```{figure} images/2B/s22_0409.webp
:width: 85%
:name: fig-rmr-tabla

Tabla original de {cite:t}`bieniawski_1989` para la puntuación de los parámetros A1 a A6.
```

### Parámetros A1 a A5

**A1. Resistencia de la roca intacta.** Es la resistencia a la compresión simple o, en rocas de resistencia menor, el índice de carga puntual ({numref}`tab-rmr-a1`).

```{list-table} Puntuación A1 por la resistencia de la roca intacta.
:name: tab-rmr-a1
:header-rows: 1
:widths: 30 30 20 20

* - $\sigma_{ci}$ (MPa)
  - Índice de carga puntual (MPa)
  - Descripción ISRM
  - A1
* - Más de 250
  - Más de 10
  - R6
  - 15
* - 100 a 250
  - 4 a 10
  - R5
  - 12
* - 50 a 100
  - 2 a 4
  - R4
  - 7
* - 25 a 50
  - 1 a 2
  - R3
  - 4
* - 5 a 25
  - No se usa
  - R2
  - 2
* - 1 a 5
  - No se usa
  - R1
  - 1
* - Menos de 1
  - No se usa
  - R0
  - 0
```

**A2. RQD.** Se obtiene de los testigos o de $J_v$ ({numref}`tab-rmr-a2`).

```{list-table} Puntuación A2 por el RQD.
:name: tab-rmr-a2
:header-rows: 1
:widths: 50 50

* - RQD (%)
  - A2
* - 90 a 100
  - 20
* - 75 a 90
  - 17
* - 50 a 75
  - 13
* - 25 a 50
  - 8
* - Menos de 25
  - 3
```

**A3. Espaciado de las discontinuidades.** Se usa el espaciado de la familia más desfavorable, o el espaciado medio de todas ({numref}`tab-rmr-a3`).

```{list-table} Puntuación A3 por el espaciado.
:name: tab-rmr-a3
:header-rows: 1
:widths: 50 50

* - Espaciado
  - A3
* - Más de 2 m
  - 20
* - 0,6 a 2 m
  - 15
* - 0,2 a 0,6 m
  - 10
* - 60 a 200 mm
  - 8
* - Menos de 60 mm
  - 5
```

**A4. Condición de las discontinuidades.** Es la suma de cinco subparámetros descritos antes: persistencia, abertura, rugosidad, relleno y meteorización de las paredes ({numref}`tab-rmr-a4`). Su máximo es 30 puntos.

```{list-table} Puntuación A4 por la condición de las discontinuidades (suma de los cinco subparámetros).
:name: tab-rmr-a4
:header-rows: 1
:widths: 22 78

* - Subparámetro
  - Puntuación según la clase
* - Persistencia
  - Menos de 1 m: 6; 1 a 3 m: 4; 3 a 10 m: 2; 10 a 20 m: 1; más de 20 m: 0
* - Abertura
  - Cerrada: 6; menos de 0,1 mm: 5; 0,1 a 1 mm: 4; 1 a 5 mm: 1; más de 5 mm: 0
* - Rugosidad
  - Muy rugosa: 6; rugosa: 5; ligeramente rugosa: 3; lisa: 1; pulida o con espejo de falla: 0
* - Relleno
  - Sin relleno: 6; duro de menos de 5 mm: 4; duro de más de 5 mm: 2; blando de menos de 5 mm: 2; blando de más de 5 mm: 0
* - Meteorización
  - Inalterada: 6; ligeramente meteorizada: 5; moderadamente: 3; muy meteorizada: 1; descompuesta: 0
```

**A5. Agua subterránea.** Se evalúa por el caudal por 10 m de túnel, la relación entre presión de agua y esfuerzo principal mayor, o la descripción general ({numref}`tab-rmr-a5`).

```{list-table} Puntuación A5 por las condiciones del agua.
:name: tab-rmr-a5
:header-rows: 1
:widths: 40 60

* - Condición general
  - A5
* - Completamente seco
  - 15
* - Húmedo
  - 10
* - Mojado
  - 7
* - Con goteo
  - 4
* - Con flujo
  - 0
```

### Parámetro A6: ajuste por orientación

La orientación se juzga como muy favorable, favorable, regular, desfavorable o muy desfavorable según la obra. En túneles, la valoración depende del rumbo respecto del eje y de si la excavación avanza a favor o en contra del buzamiento ({numref}`tab-rmr-orient`). El ajuste se resta del $RMR_{básico}$ ({numref}`tab-rmr-a6`).

```{list-table} Valoración de la orientación de las discontinuidades en túneles (Bieniawski, 1989).
:name: tab-rmr-orient
:header-rows: 1
:widths: 30 36 34

* - Rumbo respecto del eje
  - Dirección y buzamiento
  - Valoración
* - Perpendicular al eje
  - Avance a favor del buzamiento, 45° a 90°
  - Muy favorable
* - Perpendicular al eje
  - Avance a favor del buzamiento, 20° a 45°
  - Favorable
* - Perpendicular al eje
  - Avance en contra del buzamiento, 45° a 90°
  - Regular
* - Perpendicular al eje
  - Avance en contra del buzamiento, 20° a 45°
  - Desfavorable
* - Paralelo al eje
  - Buzamiento de 45° a 90°
  - Muy desfavorable
* - Paralelo al eje
  - Buzamiento de 20° a 45°
  - Regular
* - Cualquiera
  - Buzamiento de 0° a 20°
  - Regular
```

```{list-table} Ajuste A6 por la orientación de las discontinuidades.
:name: tab-rmr-a6
:header-rows: 1
:widths: 40 20 20 20

* - Valoración
  - Túneles
  - Cimentaciones
  - Taludes
* - Muy favorable
  - 0
  - 0
  - 0
* - Favorable
  - −2
  - −2
  - −5
* - Regular
  - −5
  - −7
  - −25
* - Desfavorable
  - −10
  - −15
  - −50
* - Muy desfavorable
  - −12
  - −25
  - −60
```

### Clases y recomendaciones

El RMR varía entre 0 y 100 y define cinco clases, a cada una de las cuales {cite:t}`bieniawski_1989` asocia el tiempo de autosoporte de una excavación y los parámetros de resistencia del macizo ({numref}`tab-rmr-clases`).

```{list-table} Clases del macizo según el RMR, con tiempo de autosoporte y parámetros de resistencia.
:name: tab-rmr-clases
:header-rows: 1
:widths: 8 18 14 26 17 17

* - Clase
  - Descripción
  - RMR
  - Tiempo de autosoporte
  - Cohesión (kPa)
  - Ángulo de fricción
* - I
  - Muy buena
  - 81 a 100
  - 20 años con luz de 15 m
  - Más de 400
  - Más de 45°
* - II
  - Buena
  - 61 a 80
  - 1 año con luz de 10 m
  - 300 a 400
  - 35° a 45°
* - III
  - Regular
  - 41 a 60
  - 1 semana con luz de 5 m
  - 200 a 300
  - 25° a 35°
* - IV
  - Mala
  - 21 a 40
  - 10 horas con luz de 2,5 m
  - 100 a 200
  - 15° a 25°
* - V
  - Muy mala
  - Menos de 20
  - 30 minutos con luz de 1 m
  - Menos de 100
  - Menos de 15°
```

Para un túnel de herradura de unos 10 m de luz excavado con perforación y voladura, las recomendaciones de soporte de Bieniawski son las de la {numref}`tab-rmr-soporte`.

```{list-table} Recomendaciones de excavación y soporte para túneles de 10 m de luz según el RMR (Bieniawski, 1989).
:name: tab-rmr-soporte
:header-rows: 1
:widths: 12 20 26 22 20

* - Clase
  - Excavación
  - Pernos (longitud, separación)
  - Concreto lanzado
  - Cerchas
* - I
  - Sección completa, avance de 3 m
  - Generalmente no necesita soporte, salvo pernos puntuales
  - No
  - No
* - II
  - Sección completa, avance de 1 a 1,5 m
  - 3 m de longitud, separados 2,5 m, con malla ocasional en la corona
  - 50 mm en la corona
  - No
* - III
  - Avance en galería y banco, de 1,5 a 3 m
  - 4 m de longitud, separados 1,5 a 2 m, con malla en la corona
  - 50 a 100 mm en la corona y 30 mm en hastiales
  - No
* - IV
  - Avance en galería y banco, de 1 a 1,5 m, con soporte inmediato
  - 4 a 5 m de longitud, separados 1 a 1,5 m, con malla
  - 100 a 150 mm en la corona y 100 mm en hastiales
  - Ligeras a medias, cada 1,5 m
* - V
  - Galerías múltiples, avance de 0,5 a 1,5 m, con soporte inmediato
  - 5 a 6 m de longitud, separados 1 a 1,5 m, con malla; solera cerrada
  - 150 a 200 mm en la corona, 150 mm en hastiales y 50 mm en el frente
  - Medias a pesadas, cada 0,75 m, con encofrado de acero
```

:::{admonition} Ejemplo con criterio geológico: RMR en un corte de granodiorita
:class: note
**Contexto geológico.** Un corte vial de 15 m de altura y cara a 65° se excava en la granodiorita del Batolito Antioqueño, en clima tropical húmedo. Por encima de los 4 m hay saprolito, que se trata aparte como suelo y se estudia con los métodos de la mecánica de suelos. La roca de abajo se clasifica por unidades: aquí se aplica el RMR a la roca moderadamente meteorizada del tramo medio. Hay tres familias de diaclasas, de las cuales la más desfavorable buza 40° hacia afuera del talud, con dirección de buzamiento a 20° de la de la cara. El mapeo se hizo en época de lluvias: las diaclasas rezuman agua sin goteo continuo.

**Paso 1: parámetros.** La resistencia a la compresión de los testigos es 70 MPa, con $A_1=7$. El RQD, calculado con $J_v$ de las tres familias, es 55 %, con $A_2=13$. El espaciado medio de la familia más desfavorable es 0,3 m, con $A_3=10$. La condición de las discontinuidades se califica así: persistencia de 3 a 10 m (2 puntos), abertura de 1 a 5 mm (1), ligeramente rugosas (3), relleno blando de menos de 5 mm, producto de la alteración de la biotita y los feldespatos (2) y paredes moderadamente meteorizadas (3), con $A_4=11$. Las diaclasas están mojadas pero sin goteo continuo, con $A_5=7$.

**Paso 2: RMR básico.** $RMR_{básico}=7+13+10+11+7=48$, clase III (regular). En la época seca las diaclasas estarían húmedas ($A_5=10$) y el valor subiría a 51.

**Paso 3: ajuste por orientación.** La familia desfavorable buza hacia afuera con un ángulo menor que el de la cara y mayor que el de fricción, una condición cinemática de falla planar. Pero su persistencia es de 3 a 10 m, mucho menor que la altura del corte, de modo que no forma por sí sola una superficie completa. El criterio del geólogo la califica como regular, con $A_6=-25$ para taludes. El RMR ajustado es $48-25=23$, clase IV (mala).

**Criterio del geólogo.** El RMR básico califica al macizo como regular, pero el ajuste por orientación lo baja a la clase IV: el número comunica que la estructura, y no la roca, domina el problema. El valor se calcula con el agua de la época de lluvias, que es la condición crítica para un talud, y no con la del día del mapeo en verano. Los parámetros de resistencia asociados a la clase IV (cohesión de 100 a 200 kPa, fricción de 15° a 25°) son una referencia gruesa y no sustituyen el análisis cinemático de la familia desfavorable con proyección estereográfica. En taludes conviene complementar el RMR con el índice SMR de Romana y con el análisis de equilibrio límite de la cuña o el plano identificados.
:::

## Índice Q

El sistema Q fue desarrollado por Barton, Lien y Lunde (1974) en el Instituto Geotécnico Noruego a partir de casos de túneles, y actualizado por Grimstad y Barton (1993). Cada factor se estima en campo o con testigos y se multiplica según:

$$
Q=\frac{RQD}{J_n}\cdot\frac{J_r}{J_a}\cdot\frac{J_w}{SRF}
$$

Los tres cocientes tienen un significado físico que ayuda a interpretar el resultado. El primero, $RQD/J_n$, representa el **tamaño de los bloques**. El segundo, $J_r/J_a$, representa la **resistencia al corte entre los bloques**: la rugosidad de las paredes dividida por su alteración o por el relleno. El tercero, $J_w/SRF$, representa el **esfuerzo activo**: el efecto del agua y de los esfuerzos sobre el macizo. Q varía en escala logarítmica entre 0,001 y 1000.

```{figure} images/2B/s10_0395.webp
:width: 60%
:name: fig-q-significado

Significado de los tres cocientes del índice Q: tamaño de bloques, resistencia al corte entre bloques y esfuerzo activo.
```

### Los seis factores

**RQD.** Es el índice descrito en la sección anterior. Si el RQD medido es menor o igual a 10 (incluido 0) se usa un valor nominal de 10 para calcular Q, y basta con registrarlo en intervalos de 5 (100, 95, 90...).

**$J_n$. Número de familias de discontinuidades.** Mide el grado de fracturación: a más familias, menor tamaño de bloque y valor mayor de $J_n$. Se asigna con la {numref}`tab-jn` (descrita en la sección sobre el macizo). Para intersecciones de túneles se usa $3{,}0\,J_n$ y para portales $2{,}0\,J_n$.

**$J_r$. Rugosidad de las discontinuidades.** Se asigna con la {numref}`tab-jr`, para la familia o el plano más desfavorable. Si el espaciado medio de la familia es mayor de 3 m se suma 1,0 al valor. Para planos pulidos con estrías se puede usar $J_r=0{,}5$ si las estrías están orientadas hacia la dirección de menor resistencia. En zonas con arcilla de espesor suficiente para impedir el contacto entre las paredes, $J_r=1{,}0$.

**$J_a$. Alteración y relleno de las discontinuidades.** Mide la resistencia friccional por la alteración de las paredes o por el relleno. Aumenta con la presencia de minerales de arcilla blandos. Se asigna con la {numref}`tab-ja`, que distingue tres casos: paredes en contacto, paredes en contacto antes de un desplazamiento de 10 cm, y sin contacto entre paredes.

```{list-table} Índice $J_a$ de alteración y relleno de las discontinuidades (Barton et al., 1974).
:name: tab-ja
:header-rows: 1
:widths: 8 62 12 18

* - Tipo
  - Descripción
  - $J_a$
  - $\phi_r$ (°) aprox.
* - A
  - Paredes en contacto: discontinuidad cerrada, dura, con relleno impermeable y no ablandable
  - 0,75
  - 
* - B
  - Paredes en contacto: sin alteración, solo manchas superficiales
  - 1,0
  - 25 a 35
* - C
  - Paredes en contacto: ligeramente alteradas, con recubrimientos minerales no ablandables, partículas arenosas y roca desintegrada libre de arcilla
  - 2,0
  - 25 a 30
* - D
  - Paredes en contacto: con recubrimientos limosos o areno-arcillosos y pequeña fracción de arcilla no ablandable
  - 3,0
  - 20 a 25
* - E
  - Paredes en contacto: con recubrimientos ablandables o de arcilla de baja fricción (caolinita, mica, clorita, talco, yeso, grafito) y pequeñas cantidades de arcillas expansivas, discontinuos de 1 a 2 mm
  - 4,0
  - 8 a 16
* - F
  - Contacto tras desplazamiento de menos de 10 cm: partículas arenosas y roca desintegrada libre de arcilla
  - 4,0
  - 25 a 30
* - G
  - Contacto tras desplazamiento de menos de 10 cm: rellenos de arcilla muy consolidados, no ablandables (menos de 5 mm de espesor)
  - 6,0
  - 16 a 24
* - H
  - Contacto tras desplazamiento de menos de 10 cm: rellenos de arcilla de consolidación media o baja, ablandables (menos de 5 mm)
  - 8,0
  - 12 a 16
* - J
  - Contacto tras desplazamiento de menos de 10 cm: rellenos de arcilla expansiva, como montmorillonita (menos de 5 mm); el valor depende del porcentaje de arcilla expansiva y del acceso al agua
  - 8 a 12
  - 6 a 12
* - K, L, M
  - Sin contacto entre paredes: zonas o bandas de roca desintegrada o triturada y arcilla (véanse G, H y J para las condiciones de la arcilla)
  - 6, 8 u 8 a 12
  - 6 a 24
* - N
  - Sin contacto entre paredes: zonas o bandas de limo o arena arcillosa, con pequeña fracción de arcilla no ablandable
  - 5,0
  - 
* - O, P, R
  - Sin contacto entre paredes: zonas o bandas gruesas y continuas de arcilla (véanse G, H y J para las condiciones de la arcilla)
  - 10 a 13, 6 a 24
  - 6 a 24
```

```{figure} images/2B/s14_0400.webp
:width: 60%
:name: fig-ja-original

Parte inferior de la tabla de $J_a$ en su presentación original de Barton et al. (1974).
```

**$J_w$. Reducción por agua.** Mide el efecto del agua sobre el macizo: reduce la resistencia al corte efectiva de las discontinuidades por la presión del agua, y puede lavar los rellenos. Se asigna con la {numref}`tab-jw`.

```{list-table} Factor de reducción por agua $J_w$ (Barton et al., 1974).
:name: tab-jw
:header-rows: 1
:widths: 8 52 20 20

* - Tipo
  - Condición
  - $J_w$
  - Presión aproximada del agua (kgf/cm²)
* - A
  - Excavación seca o afluencia pequeña, menos de 5 l/min localmente
  - 1,0
  - Menos de 1
* - B
  - Afluencia o presión media, con lavado ocasional de los rellenos
  - 0,66
  - 1 a 2,5
* - C
  - Afluencia grande o presión alta en roca competente con discontinuidades sin relleno
  - 0,5
  - 2,5 a 10
* - D
  - Afluencia grande o presión alta, con lavado considerable de los rellenos
  - 0,33
  - 2,5 a 10
* - E
  - Afluencia o presión excepcionalmente alta con las voladuras, y que decae con el tiempo
  - 0,2 a 0,1
  - Más de 10
* - F
  - Afluencia o presión excepcionalmente alta de forma continua, sin decaimiento notable
  - 0,1 a 0,05
  - Más de 10
```

Los valores C a F son estimaciones groseras: se aumenta $J_w$ si se instala drenaje. Los problemas especiales causados por la formación de hielo no se consideran.

**SRF. Factor de reducción por esfuerzos.** Se evalúa según el caso: zonas de debilidad que cruzan la excavación y pueden aflojar el macizo, roca competente con problemas de esfuerzos (relación entre la resistencia de la roca y los esfuerzos in situ), roca fluyente (*squeezing*) o roca expansiva ({numref}`tab-srf`). Se reducen los valores de SRF de las zonas de debilidad entre 25 y 50 % si las zonas de cizalla influyen pero no intersectan la excavación.

```{list-table} Factor de reducción por esfuerzos SRF (Barton et al., 1974).
:name: tab-srf
:header-rows: 1
:widths: 8 62 15 15

* - Tipo
  - Descripción
  - $\sigma_c/\sigma_1$ y $\sigma_t/\sigma_1$
  - SRF
* - A
  - Zonas de debilidad: varias zonas con arcilla o roca químicamente desintegrada, roca muy suelta alrededor (cualquier profundidad)
  - 
  - 10
* - B
  - Una sola zona de debilidad con arcilla o roca desintegrada (profundidad de excavación menor de 50 m)
  - 
  - 5,0
* - C
  - Una sola zona de debilidad con arcilla o roca desintegrada (profundidad de excavación mayor de 50 m)
  - 
  - 2,5
* - D
  - Varias zonas de cizalla en roca competente, sin arcilla y con roca suelta alrededor (cualquier profundidad)
  - 
  - 7,5
* - E
  - Una sola zona de cizalla en roca competente, sin arcilla (profundidad menor de 50 m)
  - 
  - 5,0
* - F
  - Una sola zona de cizalla en roca competente, sin arcilla (profundidad mayor de 50 m)
  - 
  - 2,5
* - G
  - Diaclasas abiertas sueltas, muy fracturado, «cubos de azúcar» (cualquier profundidad)
  - 
  - 5,0
* - H
  - Roca competente, esfuerzos bajos y cercanos a la superficie
  - $\sigma_c/\sigma_1>200$; $\sigma_t/\sigma_1>13$
  - 2,5
* - J
  - Roca competente, esfuerzos medios
  - 200 a 10; 13 a 0,66
  - 1,0
* - K
  - Roca competente, esfuerzos altos y estructura muy cerrada (usualmente favorable para la estabilidad, puede ser desfavorable para las paredes)
  - 10 a 5; 0,66 a 0,33
  - 0,5 a 2
* - L
  - Estallido de roca moderado (roca masiva)
  - 5 a 2,5; 0,33 a 0,16
  - 5 a 10
* - M
  - Estallido de roca fuerte (roca masiva)
  - Menos de 2,5; menos de 0,16
  - 10 a 20
* - N
  - Roca fluyente (*squeezing*): presión moderada
  - 
  - 5 a 10
* - O
  - Roca fluyente: presión fuerte
  - 
  - 10 a 20
* - P
  - Roca expansiva: presión moderada
  - 
  - 5 a 10
* - R
  - Roca expansiva: presión fuerte
  - 
  - 10 a 15
```

```{figure} images/2B/s17_0404.webp
:width: 75%
:name: fig-q-notas

Notas de Barton et al. sobre el uso de las tablas de Q: estimación del RQD a partir de $J_v$, efecto de la foliación sobre $J_n$ y elección de la familia más desfavorable para $J_r$ y $J_a$.
```

Al usar las tablas deben tenerse en cuenta algunas reglas de {cite:t}`barton_1974`. Si no hay testigos, el RQD se estima con $RQD=115-3{,}3\,J_v$. Si hay una foliación o esquistosidad fuerte, el $J_n$ se afecta: si es muy marcada se cuenta como una familia más. Los factores $J_r$ y $J_a$ deben corresponder a la familia más débil o más desfavorable, aunque si esa familia está bien orientada para la estabilidad puede tomarse la segunda más desfavorable. Y las resistencias de la roca para el SRF deben evaluarse en condición saturada si corresponde.

### Clasificación del macizo

El valor de Q define nueve clases ({numref}`tab-q-clases`).

```{list-table} Clases de calidad del macizo rocoso según el índice Q.
:name: tab-q-clases
:header-rows: 1
:widths: 50 50

* - Calidad del macizo
  - Q
* - Excepcionalmente mala
  - 0,001 a 0,01
* - Extremadamente mala
  - 0,01 a 0,1
* - Muy mala
  - 0,1 a 1
* - Mala
  - 1 a 4
* - Media
  - 4 a 10
* - Buena
  - 10 a 40
* - Muy buena
  - 40 a 100
* - Extremadamente buena
  - 100 a 400
* - Excepcionalmente buena
  - 400 a 1000
```

### Soporte recomendado según Q

Para seleccionar el soporte, Q se combina con la **dimensión equivalente** de la excavación:

$$
D_e=\frac{\text{luz o altura de la excavación (m)}}{ESR}
$$

donde ESR (*Excavation Support Ratio*) es un factor que expresa el nivel de seguridad requerido ({numref}`tab-esr`): cuanto más crítica o permanente la obra, menor es el ESR y, por tanto, mayor la dimensión equivalente y el soporte necesario.

```{list-table} Relación de soporte de la excavación ESR (Barton et al., 1974).
:name: tab-esr
:header-rows: 1
:widths: 10 72 18

* - Categoría
  - Tipo de excavación
  - ESR
* - A
  - Excavaciones mineras temporales
  - 3 a 5
* - B
  - Excavaciones mineras permanentes, túneles de agua para hidroeléctricas (excluidas las tuberías forzadas de alta presión), túneles piloto, galerías y avances para excavaciones grandes
  - 1,6
* - C
  - Cámaras de almacenamiento, plantas de tratamiento de agua, túneles carreteros y ferroviarios menores, cámaras de compensación y túneles de acceso
  - 1,3
* - D
  - Centrales eléctricas, túneles carreteros y ferroviarios mayores, cámaras de defensa civil, intersecciones de portales
  - 1,0
* - E
  - Centrales nucleares subterráneas, estaciones de ferrocarril, instalaciones públicas y fábricas
  - 0,8
```

Con Q y $D_e$ se entra en el ábaco de soporte ({numref}`fig-q-soporte`), que divide el plano en nueve categorías de refuerzo, desde la excavación sin soporte hasta el revestimiento de concreto vaciado ({numref}`tab-q-categorias`).

```{figure} images/2B/s19_0406.webp
:width: 85%
:name: fig-q-soporte

Ábaco de soporte basado en Q: el eje horizontal es Q (escala logarítmica), el vertical es la luz o altura dividida por ESR, y las zonas numeradas indican la categoría de refuerzo, la separación de pernos y su longitud. Fuente: Grimstad y Barton (1993).
```

```{list-table} Categorías de refuerzo del ábaco de soporte basado en Q.
:name: tab-q-categorias
:header-rows: 1
:widths: 12 88

* - Categoría
  - Soporte recomendado
* - 1
  - Sin soporte
* - 2
  - Pernos puntuales
* - 3
  - Pernos sistemáticos
* - 4
  - Pernos sistemáticos con concreto lanzado sin reforzar, de 40 a 100 mm
* - 5
  - Concreto lanzado reforzado con fibras, de 50 a 90 mm, y pernos
* - 6
  - Concreto lanzado reforzado con fibras, de 90 a 120 mm, y pernos
* - 7
  - Concreto lanzado reforzado con fibras, de 120 a 150 mm, y pernos
* - 8
  - Concreto lanzado reforzado con fibras de más de 150 mm, con nervios de concreto lanzado reforzado y pernos
* - 9
  - Revestimiento de concreto vaciado
```

Además del ábaco, hay relaciones empíricas útiles. La luz máxima que se sostiene sin soporte es $B_{max}\approx 2\,ESR\,Q^{0{,}4}$ (en metros). La longitud de los pernos en la corona se estima con $L=2+0{,}15\,B/ESR$, donde $B$ es la luz de la excavación, y en los hastiales con $L=2+0{,}15\,H/ESR$.

:::{admonition} Ejemplo con criterio geológico: Q en un túnel que cruza una zona de falla
:class: note
**Contexto geológico.** Un túnel vial de 9 m de luz, con 120 m de cobertura, atraviesa esquistos del Complejo Cajamarca (resistencia a la compresión de 60 MPa) y cruza una zona de falla de unos 6 m de espesor, con núcleo de arcilla de falla. Se califican por separado el esquisto y la zona de falla, porque son unidades de comportamiento distinto.

**Zona A: esquisto.** $RQD=70$. Hay foliación, una familia de diaclasas y diaclasas aleatorias: $J_n=6$. La foliación, la discontinuidad más débil, es plana y lisa: $J_r=1{,}0$. Sus superficies tienen recubrimientos de clorita y sericita, de baja fricción: $J_a=4{,}0$. La excavación está seca: $J_w=1{,}0$. El esfuerzo vertical es $\sigma_1\approx0{,}027\times120=3{,}2$ MPa y $\sigma_c/\sigma_1=60/3{,}2\approx19$, esfuerzos medios: $SRF=1{,}0$.
$Q_A=(70/6)(1{,}0/4{,}0)(1{,}0/1{,}0)=2{,}9$, calidad mala.

**Zona B: falla.** $RQD$ nominal de 10. Roca triturada con aspecto de suelo: $J_n=15$. La arcilla de falla impide el contacto entre paredes: $J_r=1{,}0$. Roca desintegrada con arcilla: $J_a=8{,}0$. Hay afluencia grande por la zona: $J_w=0{,}5$. Una zona de debilidad con arcilla a más de 50 m de profundidad: $SRF=2{,}5$.
$Q_B=(10/15)(1{,}0/8{,}0)(0{,}5/2{,}5)=0{,}017$, calidad extremadamente mala.

**Soporte.** Para un túnel carretero menor, $ESR=1{,}3$ y $D_e=9/1{,}3=6{,}9$. La luz máxima sin soporte es $2\times1{,}3\times2{,}9^{0{,}4}\approx4{,}0$ m en el esquisto y $2\times1{,}3\times0{,}017^{0{,}4}\approx0{,}5$ m en la falla, ambas menores que 9 m. En el ábaco ({numref}`fig-q-soporte`), el esquisto cae en las categorías 4 y 5 (pernos sistemáticos y concreto lanzado, con fibras si el espesor es de 50 mm o más), y la zona de falla en las categorías 8 y 9 (concreto lanzado reforzado con nervios o revestimiento de concreto vaciado). La longitud de los pernos es $L=2+0{,}15\times9/1{,}3\approx3{,}0$ m.

**Criterio del geólogo.** Q varía en escala logarítmica: entre ambas zonas hay un factor de 170, y por eso un valor promedio no tiene sentido. Se califica con la foliación como familia crítica porque es continua, lisa y recubierta de minerales micáceos, aunque el resto de las diaclasas sea más rugoso. Q no incluye la orientación de la foliación respecto del eje del túnel: si la foliación buza en el sentido del avance con un ángulo bajo, se espera sobreexcavación en la clave, y eso exige un análisis de cuñas adicional. La zona de falla debe anticiparse con sondeos de avance (longitud y ubicación por confirmar con la geofísica), porque el cambio de Q es abrupto y obliga a avanzar con pre-soporte (paraguas de tubos) y drenaje previo al frente. También debe verificarse que $J_a$ refleje la mineralogía real de la arcilla: si el núcleo contiene arcillas expansivas, $J_a$ y SRF sube.
:::

## Geological Strength Index (GSI)

El GSI, propuesto por Hoek (1994) y {cite:t}`hoek_1995`, estima la calidad del macizo a partir de una observación geológica directa. Es el sistema más cercano al lenguaje del geólogo porque no requiere ensayos sino una buena descripción de afloramientos, y su función principal es alimentar el criterio de falla de Hoek y Brown para el macizo rocoso, que se estudia en el capítulo {ref}`cap-resistencia-rocas`.

### Los dos factores del GSI

El ábaco tiene dos ejes. El eje vertical describe la **estructura del macizo**: el grado de fracturación y la trabazón de los bloques. El eje horizontal describe la **condición de las superficies de las discontinuidades**: su rugosidad, su meteorización y su relleno. El GSI se lee en la intersección de ambos ({numref}`tab-gsi-estructura` y {numref}`tab-gsi-superficie`).

```{list-table} Estructura del macizo en el ábaco del GSI (eje vertical).
:name: tab-gsi-estructura
:header-rows: 1
:widths: 28 72

* - Estructura
  - Descripción
* - Intacta o masiva
  - Roca intacta o roca masiva *in situ* con pocas discontinuidades muy separadas
* - En bloques
  - Macizo poco perturbado, con bloques cúbicos bien trabados formados por tres familias de discontinuidades ortogonales
* - Muy fracturada en bloques
  - Macizo parcialmente perturbado, con bloques angulosos de varias caras formados por cuatro o más familias
* - Fracturada y perturbada, con estratificación
  - Macizo plegado y fallado, con bloques angulares formados por la intersección de muchas familias, y planos de estratificación o esquistosidad continuos
* - Desintegrada
  - Macizo muy fracturado, con mezcla de fragmentos angulares y redondeados, mal trabado
* - Laminada o cizallada
  - Falta de bloques por el espaciado muy pequeño de la foliación o de las zonas de cizalla
```

```{list-table} Condición de las superficies de las discontinuidades en el ábaco del GSI (eje horizontal).
:name: tab-gsi-superficie
:header-rows: 1
:widths: 20 80

* - Condición
  - Descripción
* - Muy buena
  - Superficies muy rugosas y frescas, sin meteorización
* - Buena
  - Superficies rugosas, ligeramente meteorizadas, con manchas de óxido
* - Regular
  - Superficies lisas, moderadamente meteorizadas o alteradas
* - Pobre
  - Superficies pulidas, muy meteorizadas, con recubrimientos o rellenos compactos o fragmentos angulares
* - Muy pobre
  - Superficies pulidas, muy meteorizadas, con rellenos de arcilla blanda
```

```{figure} images/2B/s25_0412.webp
:width: 70%
:name: fig-gsi

Ábaco para la estimación del GSI a partir de la estructura del macizo y de la condición de las discontinuidades.
```

### Valores y clases

El GSI varía entre 0 y 100. Los intervalos más usados para clasificar el macizo son los de la {numref}`tab-gsi-clases`.

```{list-table} Clases de macizo rocoso según el GSI.
:name: tab-gsi-clases
:header-rows: 1
:widths: 50 50

* - Calidad del macizo
  - GSI
* - Muy buena
  - 80 a 100
* - Buena
  - 60 a 80
* - Regular
  - 40 a 60
* - Pobre
  - 20 a 40
* - Muy pobre
  - Menos de 20
```

### Cuantificación del GSI

Aunque el GSI se concibió como una estimación cualitativa, hay formas de cuantificarlo para reducir la subjetividad. {cite:t}`sonmez_1999` proponen estimarlo a partir de dos índices: la valoración de la estructura, $SR=-17{,}5\ln J_v+79{,}8$, y la valoración de la condición de las superficies, $SCR=R_r+R_w+R_f$, que suma las puntuaciones de rugosidad, meteorización y relleno ({numref}`tab-scr`). El GSI se lee en el gráfico a partir de ambos.

```{figure} images/2B/s24_0411.webp
:width: 80%
:name: fig-gsi-cuantitativo

Cuantificación del GSI con el índice volumétrico de diaclasas $J_v$ y la condición de las superficies (SCR).
```

```{list-table} Puntuación de la condición de las superficies, $SCR=R_r+R_w+R_f$ (Sönmez y Ulusay, 1999).
:name: tab-scr
:header-rows: 1
:widths: 22 78

* - Componente
  - Puntuación según la clase
* - Rugosidad $R_r$
  - Muy rugosa: 6; rugosa: 5; ligeramente rugosa: 3; lisa: 1; pulida o con espejo de falla: 0
* - Meteorización $R_w$
  - Ninguna: 6; ligera: 5; moderada: 3; alta: 2; descompuesta: 1
* - Relleno $R_f$
  - Ninguno: 6; duro de menos de 5 mm: 4; duro de más de 5 mm: 2; blando de menos de 5 mm: 2; blando de más de 5 mm: 0
```

También se puede estimar con el RMR: para macizos de calidad media a buena, $GSI\approx RMR_{89}-5$. {cite:t}`hoek_2013` proponen una forma más directa que usa los mismos subparámetros del RMR:

$$
GSI = 1{,}5\,J_{Cond89}+\frac{RQD}{2}
$$

donde $J_{Cond89}$ es la puntuación de la condición de las discontinuidades (A4) del RMR de 1989, con un máximo de 30 puntos para las condiciones muy buenas. El GSI no se aplica a macizos con comportamiento controlado por una sola estructura dominante, como un plano de estratificación desfavorable, ni a rocas muy anisótropas sin una estructura con aspecto de macizo isótropo.

:::{admonition} Ejemplo con criterio geológico: GSI en un macizo de lutitas y areniscas plegadas
:class: note
**Contexto geológico.** Una ladera de la cordillera expone una secuencia de lutitas con intercalaciones delgadas de arenisca, plegada, con un corte vial reciente en la charnela de un pliegue. La estratificación es continua en decenas de metros y buza 55° hacia la vía. En la charnela hay además fracturas de plegamiento, que aumentan la fracturación. Los planos son lisos, con relleno de arcilla blanda de menos de 5 mm, y las lutitas están muy meteorizadas en los primeros 3 m de profundidad.

**Paso 1: lectura cualitativa del ábaco.** La estructura es fracturada y perturbada, con estratificación continua. Las superficies son pobres: lisas, muy meteorizadas y con relleno blando. En el ábaco ({numref}`fig-gsi`), esa combinación cae entre 25 y 40.

**Paso 2: cuantificación.** Con $J_v=20$ discontinuidades/m³, el RQD estimado es $115-3{,}3\times20=49\,\%$. La condición de las discontinuidades es $J_{Cond89}=0+4+1+2+1=8$: persistencia mayor de 20 m (0), abertura de 0,1 a 1 mm (4), lisas (1), relleno blando de menos de 5 mm (2) y muy meteorizadas (1). Con la expresión de Hoek y colaboradores, $GSI=1{,}5\times8+49/2=36{,}5$. Con el método de Sönmez y Ulusay, $SR=-17{,}5\ln20+79{,}8=27$ y $SCR=1+2+2=5$, que también ubica el macizo cerca de 30.

**Paso 3: valor adoptado y parámetros.** Se adopta $GSI=35$, con un rango de 30 a 40. Con $m_i=6$ (lutita) y $D=0$ (excavación mecánica), $m_b=6\,e^{(35-100)/28}=0{,}59$, $s=e^{(35-100)/9}=7\times10^{-4}$ y $a=0{,}52$, que se usan en el capítulo {ref}`cap-resistencia-rocas`.

**Criterio del geólogo.** El GSI debe estimarse sobre superficies frescas del macizo, no sobre la piel meteorizada del afloramiento: si el valor se leyera sobre el material alterado de la superficie se subestimaría la calidad de la roca más profunda, y por eso se anotan dos valores, uno para los 3 m superiores (GSI de 25 a 30) y otro para la roca más profunda (35 a 40). La charnela del pliegue está más fracturada que los flancos, y el valor no debe extrapolarse a toda la ladera sin mapear. Y como la estratificación es continua y buza hacia la vía, la anisotropía es dominante: el criterio de Hoek y Brown supone un macizo isótropo y solo se aplica aquí si las fracturas de plegamiento rompen la continuidad de los planos. De lo contrario, la estabilidad se controla con el plano de estratificación como discontinuidad individual. Por último, el valor de $D$ depende de la forma de excavar: con voladura descontrolada $D$ sería mayor y $m_b$ y $s$ menores.
:::

:::{admonition} Ejemplo integrado: RQD, RMR, Q y GSI
:class: note
En una perforación en un granitoide moderadamente meteorizado, un tramo de 1,50 m recuperó fragmentos de 25, 18, 6, 12, 4, 30, 8 y 17 cm, además de material fino. La resistencia a la compresión uniaxial de la roca es 80 MPa. Hay tres familias de diaclasas con espaciado entre 0,2 y 0,6 m, superficies ligeramente rugosas, abertura menor de 1 mm y paredes muy meteorizadas. El macizo está húmedo.

**RQD.** Solo cuentan los fragmentos de 10 cm o más: $25+18+12+30+17=102$ cm, de modo que $RQD=102/150=68\,\%$, calidad regular ({numref}`tab-rqd-clases`).

**RMR (Bieniawski, 1989).** Resistencia de 80 MPa: 7 puntos ({numref}`tab-rmr-a1`). RQD de 68 %: 13. Espaciado de 0,2 a 0,6 m: 10. Condición de las discontinuidades: 20. Húmedo: 10. Sin ajuste por orientación, $RMR=7+13+10+20+10=60$, clase III (regular), en el límite con la clase II.

**Q.** Con $J_n=9$ (tres familias), $J_r=1{,}5$ (rugosa, plana), $J_a=2$ (paredes ligeramente alteradas), $J_w=1$ y $SRF=1$:
$Q=(68/9)(1{,}5/2)(1/1)=5{,}7$, calidad media. La correlación $RMR\approx9\ln(5{,}7)+44=59{,}7$ coincide con el valor calculado.

**Soporte según Q.** Para un túnel carretero mayor de 8 m de luz (categoría D, $ESR=1{,}0$), $D_e=8/1{,}0=8$. La luz máxima sin soporte es $2\times1{,}0\times5{,}7^{0{,}4}\approx4{,}0$ m, menor que 8 m, de modo que hace falta soporte. La longitud de los pernos en la corona es $L=2+0{,}15\times8/1{,}0=3{,}2$ m. En el ábaco ({numref}`fig-q-soporte`), con $Q=5{,}7$ y $D_e=8$, el punto cae en las categorías de pernos sistemáticos, con o sin concreto lanzado sin reforzar de 40 a 100 mm (categorías 3 y 4).

**GSI.** $GSI\approx60-5=55$, que corresponde a un macizo de bloques con superficies regulares a pobres en el ábaco.
:::

## Del macizo al modelo geotécnico

Las clasificaciones son una herramienta de comunicación y de diseño preliminar, pero no sustituyen el modelo geológico. En un mismo talud, el RMR puede ser 60 en promedio y, sin embargo, una sola falla con relleno arcilloso orientada desfavorablemente controla la estabilidad. El modelo geotécnico de un macizo debe identificar las unidades de comportamiento homogéneo, las estructuras mayores (fallas y zonas de cizalla) que se tratan individualmente, las familias de discontinuidades con su orientación estadística, el perfil de meteorización y las condiciones hidrogeológicas. Las clasificaciones se aplican a cada unidad, y las estructuras mayores se analizan como superficies de debilidad con su propia resistencia.

```{figure} images/2B/s27_0414.webp
:width: 80%
:name: fig-modelo-roca

Modelo geotécnico de un macizo rocoso.
```

## Lecturas recomendadas

- {cite:t}`gonzalez_de_vallejo_ingenieria_2002`, capítulos 3 y 6.
- {cite:t}`hoek_practical_2007`, capítulos sobre clasificación de macizos y GSI.
- {cite:t}`bieniawski_1989`.

## Ejercicios

1. Calcule el RQD de un tramo de 3 m en el que $J_v=12$ discontinuidades por metro cúbico, y compárelo con un tramo con testigos de 15, 22, 9, 40, 11 y 35 cm.
2. ¿Por qué el RQD de un macizo con una sola familia de diaclasas paralelas al eje de la perforación puede sobrestimar su calidad?
3. Con la {numref}`tab-q-categorias` y el ábaco de soporte, determine el soporte recomendado para un túnel de 12 m de luz (ESR = 1,3) en un macizo con $Q=0{,}8$ y en otro con $Q=25$.
4. Calcule el $J_v$ de un afloramiento con tres familias de espaciado 0,3, 0,5 y 1,2 m, estime el RQD y clasifique el tamaño de los bloques con la {numref}`tab-bloques`.
5. Describa en un afloramiento cercano las familias de discontinuidades con los parámetros ISRM y estime el GSI.
