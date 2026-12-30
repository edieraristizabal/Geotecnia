# CLAUDE.md

Guía para Claude Code (y para cualquier persona) que actualice este repositorio.

## Qué es

Curso **Geotecnia para geólogos** (Ingeniería Geológica, Universidad Nacional de Colombia, sede Medellín, Prof. Edier Aristizábal). Un solo repositorio contiene tres productos:

| Producto | Fuente en `main` | URL publicada |
|---|---|---|
| Página del curso (Jekyll, tema minimal) | `index.md`, `_config.yml`, `Programa_GEOTECNIA.pdf`, `assets/` | https://edieraristizabal.github.io/Geotecnia/ |
| Diapositivas (Reveal.js) | `html/Geotecnia.html`, `html/images/`, `html/dist/`, `html/plugin/` | https://edieraristizabal.github.io/Geotecnia/html/Geotecnia.html |
| Libro (Jupyter Book 1.x) | `libro/` | https://edieraristizabal.github.io/Geotecnia/libro/ |

Remoto: https://github.com/edieraristizabal/Geotecnia

## Ramas: dónde hacer pull y push

**Siempre se trabaja en `main`.** Ese es el único lugar donde se edita, se hace `git pull` y `git push`, tanto para cambios de la página como de las diapositivas o del libro.

**Nunca editar ni hacer push a `gh-pages` a mano.** Esa rama la genera el workflow `.github/workflows/deploy.yml` en cada push a `main`: construye Jekyll en `_site/`, construye el libro y lo copia en `_site/libro/`, y publica todo en `gh-pages` con `force_orphan` (cualquier cambio manual en `gh-pages` se pierde en el siguiente despliegue).

¿Por qué no "main = página y gh-pages = libro"? GitHub Pages sirve un solo sitio por repositorio desde una sola fuente. Si el libro se publicara solo en `gh-pages`, la página del curso dejaría de verse. Por eso ambos se combinan en el Action.

Flujo normal:

```bash
git pull origin main
# ... editar ...
git add -A
git commit -m "Descripción del cambio"
git push origin main      # el Action publica en 2 a 4 minutos
```

Para revisar el despliegue: pestaña **Actions** del repositorio. En **Settings → Pages** la fuente debe ser *Deploy from a branch*, rama `gh-pages`, carpeta `/ (root)`.

## Estructura

```
Geotecnia/
├── CLAUDE.md                  # este archivo
├── README.md
├── _config.yml                # Jekyll: tema minimal; excluye libro/, build/, *.tex
├── index.md                   # página del curso: descripción, enlaces, contenido, evaluación
├── Programa_GEOTECNIA.tex     # programa en LaTeX (fuente)
├── Programa_GEOTECNIA.pdf     # programa compilado (se publica; se enlaza desde index.md y las diapositivas)
├── assets/img/unal2.png       # logo UNAL (programa, diapositivas)
├── html/
│   ├── Geotecnia.html         # presentación Reveal.js única, un bloque <section> por tema
│   ├── images/<código>/*.webp # figuras extraídas de las presentaciones de CLASES (código = prefijo del pptx: 0, 1A, 1B, ..., 13B, RESISTENCI, NSR10)
│   ├── dist/, plugin/         # motor Reveal.js 4 (menu, math, notes, ...), copiado del curso de Geomorfología
├── libro/
│   ├── _config.yml            # Jupyter Book 1.x (no 2.x): bibtex, MyST, baseurl .../Geotecnia/libro/
│   ├── _toc.yml               # partes y capítulos
│   ├── requirements.txt       # jupyter-book>=1.0.2,<2 y sphinxcontrib-bibtex
│   ├── references.bib         # bibliografía citada con {cite:t}`clave` / {cite:p}`clave`
│   ├── intro.md
│   ├── 01_introduccion.md ... 15_empujes.md, A_ensayos.md, referencias.md
│   └── images/<código>/*.webp, images/logo.png
├── .github/workflows/deploy.yml
└── build/                     # salida de pdflatex (ignorada por git)
```

Fuera del repo, en la carpeta del curso (`C:\Users\edier\Documents\CATEDRA\GEOTECNIA`), está el material fuente que **no** se sube: `CLASES/` (pptx originales), `LIBROS GUIA_Geotecnia/` (≈1 GB, con derechos de autor), `DOCUMENTOS DE REFERENCIA/`, `LECTURAS/`, `PARCIALES/` y el programa original en Word. No copiar estos archivos al repo.

## Correspondencia de temas

| # | Tema | Diapositivas (pptx de CLASES) | Capítulo del libro |
|---|---|---|---|
| 1 | Introducción | 0_INTRODUCCION | 01_introduccion |
| 1b | Marco normativo colombiano | NSR-10 | 04b_marco_normativo (segundo capítulo de la Parte I, tras la introducción) |
| 2 | Mecánica de suelos | 1A, 1B | 02_suelos |
| 3 | Mecánica de rocas | 2A, 2B | 03_rocas |
| 4 | Agua en suelo y macizo | 3A, 3B, 3C | 04_agua |
| 5 | Estado de esfuerzos | 4 | 05_esfuerzos |
| 6 | Esfuerzos efectivos | 5 | 06_esfuerzos_efectivos |
| 7 | Distribución de esfuerzos | 6 | 07_distribucion |
| 8 | Compactación | 7 | 08_compactacion |
| 9 | Consolidación | 8 | 09_consolidacion |
| 10 | Cimentaciones | 9A, 9B | 10_cimentaciones |
| 11 | Resistencia al cortante | 10A, 10B | 11_resistencia_corte |
| 12 | Resistencia de rocas | RESISTENCIA DE ROCAS | 12_resistencia_rocas |
| 13 | Movimientos en masa | 11 | 13_movimientos_masa |
| 14 | Estabilidad de laderas | 12A–12D (+ diapositiva pseudoestática) | 14_estabilidad |
| 15 | Empujes y muros | 13A, 13B | 15_empujes |
| — | Ensayos geotécnicos | — | A_ensayos |

## Cómo actualizar

**Página del curso.** Editar `index.md` (horario y aula están "por definir"). Si cambia la evaluación, actualizarla en los tres lugares donde aparece: `index.md`, `Programa_GEOTECNIA.tex` (y recompilar el PDF) y la diapositiva "Evaluación" al inicio de `html/Geotecnia.html`.

**Programa.** Editar `Programa_GEOTECNIA.tex` y compilar desde la raíz del repo:

```bash
pdflatex -interaction=nonstopmode -output-directory=build Programa_GEOTECNIA.tex
cp build/Programa_GEOTECNIA.pdf .
```

Se hace commit del `.pdf` (el Action no compila LaTeX).

**Diapositivas.** Editar `html/Geotecnia.html` directamente. Cada tema es un `<section>` horizontal con una portada `<h1>` y diapositivas verticales `<section>`; las diapositivas generadas desde los pptx llevan `data-src="<código>:<n.º de diapositiva>"` para ubicar su origen. Ecuaciones con MathJax: `\( ... \)` en línea y `$$ ... $$` en bloque. Clases CSS disponibles (definidas en el `<head>`): `figs`, `cols2`, `txt`, `txt small`, `tabla`, `nota`, `fuente`. Nuevas imágenes: convertirlas a `.webp` (ancho máximo ~1400 px) y guardarlas en `html/images/<código>/`. Previsualizar con un servidor local desde la raíz del repo (`python -m http.server`) y abrir `http://localhost:8000/html/Geotecnia.html`.

**Libro.** Los capítulos son MyST Markdown en `libro/`. Convenciones: cada capítulo empieza con una etiqueta `(cap-xxx)=` y un bloque `:::{important}` de objetivos; los ejemplos resueltos van en `:::{admonition} Ejemplo resuelto: ... ` con `:class: note`; las figuras con ```` ```{figure} images/<código>/<archivo>.webp ```` y leyenda con la fuente; las citas con `{cite:t}` / `{cite:p}` y la clave debe existir en `references.bib`. Un capítulo nuevo debe agregarse a `_toc.yml`. El público son geólogos: priorizar la interpretación geológica y los ejemplos con números verificados. Para compilar localmente:

```bash
# entorno ya creado en C:\Users\edier\.jbenv (Jupyter Book 1.0.4)
C:\Users\edier\.jbenv\Scripts\jupyter-book.exe build libro
# abrir libro/_build/html/index.html
```

El Action compila con `--warningiserror` y, si hay advertencias, vuelve a compilar sin esa opción para no bloquear la publicación; conviene revisar el log y corregirlas.

## Preferencias del autor

- Proponer los cambios de contenido del curso y esperar aprobación antes de editarlos.
- Prosa en párrafos, español, sin rayas (em dash): usar comas o paréntesis.
- Las figuras nuevas se buscan primero en los tableros de Pinterest del autor o en los pptx de `CLASES/`.

## Pendientes conocidos

- Horario y aula del curso están "por definir" en `index.md`, el programa y las diapositivas.
- Las diapositivas se generaron desde los pptx de `CLASES/` con un script; las figuras que contienen texto en inglés (copiadas de libros) no se pueden traducir.

## Registro de cambios

Cada cambio al repositorio se anota aquí, el más reciente primero, con el formato `- **AAAA-MM-DD**: qué se cambió y por qué (archivos principales).` Esta sección es la memoria del curso entre sesiones: leerla antes de empezar a trabajar.

- **2026-12-29**: Libro, capítulo de suelos (`libro/02_suelos.md`, sección "Relaciones de fase"): el ejemplo de la arena de terraza aluvial conserva sus cifras y suma una lectura geológica (mineralogía por $G_s$, historia de depósito y compacidad, succión capilar al saturarse, licuación según el Título H, decisiones de campo). Nuevo recuadro "relaciones de fase en un suelo residual y su saprolito" (anfibolitas del Valle de Aburrá, dos muestras con datos de ejemplo, no de un sitio real): porosidad heredada de la meteorización, efecto de $G_s$, saturación y presión de poros, zona de transición como superficie de falla.
- **2026-12-29**: Espectro de diseño NSR-10. Presentación: la diapositiva 32 define T0 (inicio de la meseta), TC (fin de la meseta, caída como 1/T) y TL (inicio de desplazamiento constante, caída como 1/T²); nueva diapositiva 33 "Ejemplo: espectro de diseño en Medellín" con la figura `html/images/1B/espectro_ejemplo.webp` (matplotlib: Aa 0,15, Av 0,20, I 1,25, perfiles C, D y E; meseta D 0,70 g, T0 0,18 s, TC 0,85 s, TL 4,8 s). Libro (`libro/04b_marco_normativo.md`): párrafo que define T0, TC y TL y recuadro "Ejemplo resuelto: espectro de diseño de una escuela en Medellín" (reemplaza el recuadro corto anterior) con la figura `fig-espectro-ejemplo`. Total de diapositivas: 615.
- **2026-12-29**: Presentación, diapositiva 32 "Título A: coeficientes de sitio (F) y espectro" (`html/Geotecnia.html`): se agregó un párrafo con la definición de los coeficientes de sitio (Fa amplifica el espectro en periodos cortos, Fv en periodos intermedios; dependen del perfil y de Aa o Av, con interpolación lineal) y la tabla bajó a 14 px para que todo quepa. Revisado en Chrome.
- **2026-12-29**: Libro, `libro/04b_marco_normativo.md` (sección "Tipo de perfil de suelo"): dos recuadros nuevos, el procedimiento normativo (A.2.4.2 a A.2.4.5) para clasificar un perfil con varios estratos (subdivisión, pasos F y arcilla blanda, promedios armónicos de vs, N, Nch y su, prioridad vs > N > Nch/su) y un ejemplo resuelto con cinco estratos de un perfil de piedemonte del Valle de Aburrá (datos de ejemplo): vs medio 259 m/s, N medio 18,8, Nch 21,8, su 60 kPa, todos perfil D; variante con arcilla blanda que lo vuelve E.
- **2026-12-29**: Mapa de zonas de amenaza sísmica de Colombia (NSR-10, Título A, figura A.2.3-1, recortado del PDF de `DOCUMENTOS DE REFERENCIA/` y coloreado por zonas con un script de Pillow: verde baja, amarillo intermedia, rojo alta; se conservan líneas, textos y rejilla del original): en la presentación, diapositiva 30 "Título A: amenaza sísmica" (`html/images/1B/mapa_amenaza_sismica.webp`, texto y tabla a la izquierda, mapa a la derecha con la fuente), y en el libro, sección "Amenaza sísmica" de `libro/04b_marco_normativo.md` (`fig-amenaza-sismica`, `libro/images/1B/mapa_amenaza_sismica.webp`).
- **2026-12-29**: Libro, `libro/04b_marco_normativo.md`: la lista de tres títulos se reemplazó por la tabla con los 11 títulos de la NSR-10 (A a K), con los títulos A, B, E y H en negrita como los de interés para el geólogo, igual que la diapositiva 29. Se corrigió la frase inicial que decía que el capítulo cierra la Parte I.
- **2026-12-29**: Presentación, diapositiva 29 "Estructura de la NSR-10 para el geólogo" (`html/Geotecnia.html`): la tabla pasa de 3 a los 11 títulos completos (A a K), con contenido y lo que le interesa al geólogo. Los títulos A, B (empuje del suelo y presión hidrostática, B.4), E y H van resaltados en amarillo con la letra en azul oscuro (clases CSS `tabla nsr`, `tr.clave`, `tr.otro`); los demás en gris. Revisado en Chrome: cabe en una sola diapositiva.
- **2026-12-29**: Libro: el capítulo `04b_marco_normativo` pasa de cerrar la Parte I a ir justo después de `01_introduccion` en `libro/_toc.yml` (el archivo conserva el nombre `04b`); se ajustó la descripción de la Parte I en `libro/intro.md`.
- **2026-12-29**: Libro, capítulo de suelos (`libro/02_suelos.md`, sección "La catena"): la figura `s12_0327.webp` (esquema hidrológico) se reemplazó por una figura propia (matplotlib, `libro/images/1B/catena_perfiles.webp`) con cuatro perfiles de suelo según la posición en la ladera (divisoria, ladera media, pie, fondo de valle), con nivel freático; el texto remite a `fig-catena`. La diapositiva `1B:12` conserva la figura anterior.
- **2026-12-29**: Diagrama de flujo de uso de la norma con el papel del geólogo por etapa (5 etapas: definir el proyecto, reconocer el sitio, sismo y perfil de suelo, explorar y ensayar, analizar y recomendar; estrellas de importancia del geólogo). Figura propia (matplotlib) en dos versiones: `libro/images/1B/flujo_uso_norma.webp` (detallada, `fig-flujo-norma` en `04b_marco_normativo.md`, sección "Cómo se usa la norma en un proyecto", con párrafo explicativo) y `html/images/1B/flujo_uso_norma.webp` (resumida; diapositiva 44 "Cómo se usa la norma y dónde pesa el geólogo", justo antes de "Fuentes originales"; total 616).
- **2026-12-29**: Corrección en `libro/04b_marco_normativo.md` (resumen H.5) y en la diapositiva de Título H de `html/Geotecnia.html`: la tabla H.5.2-1 da la relación mínima K_ST/a_max (0,80 suelos; 1,00 macizos con RQD>50 %; 0,67 y 0,50 con análisis de amplificación de onda 1D y 2D), no el valor de K_ST·a_max; a_max es la aceleración del espectro para periodo cero (A_a·F_a·I). Verificado contra `DOCUMENTOS DE REFERENCIA/NSR_10_Titulo H_Estudios Geotecnicos.pdf`, p. H-24.
- **2026-12-29**: Nuevo PDF de 10 ejercicios resueltos paso a paso sobre uso de la NSR-10 (Títulos A, E, H, Ley 400, Decreto 1077/2015), con recuadro de criterio del geólogo en cada uno: `../ejercicios/Ejercicios_uso_NSR10_geotecnia.pdf` (carpeta `GEOTECNIA/ejercicios`, fuera de este repositorio). Generado desde HTML con Chrome headless; cifras de la norma verificadas contra los PDF del Título A, E y H del curso; datos de campo son ejemplos.
- **2026-12-29**: Nuevo PDF `../ejercicios/Casos_integrados_uso_NSR10_geotecnia.pdf` (carpeta `GEOTECNIA/ejercicios`): 10 casos de proyecto integrados (Medellín, Pereira, Quibdó, Ibagué, Cali, Pasto, Bucaramanga, Cúcuta, Cartagena, Mocoa), cada uno con nueve tareas (marco normativo, Aa/Av/I, perfil de suelo, espectro, exploración, condiciones especiales, estabilidad, cimentación, informe del geólogo) y desarrollo paso a paso. Reemplaza en la práctica al PDF por temas `Ejercicios_uso_NSR10_geotecnia.pdf`, que se conserva. Cifras calculadas por script y verificadas contra los Títulos A, E y H del curso; datos de campo son ejemplos.
- **2026-12-28**: Diapositiva "Estado de esfuerzos en una masa de suelo" (`4:8`, `html/Geotecnia.html`): se agregó una figura propia (matplotlib, `html/images/4/s08_0600.webp`) con la sección de un terraplén largo, el elemento de suelo (σx, σz, τxz) y la condición ε_y ≈ 0 de deformación plana; texto a la izquierda y figura a la derecha (`cols2`). Wikimedia no respondió a la búsqueda, por eso no se usó figura externa; pendiente anclarla en el tablero de Pinterest si se desea.
- **2026-12-28**: Diapositiva "Lluvia vs meteorización" (`1A:6`): la figura de Peltier (`html/images/1A/s06_0292.webp`) venía girada 90° a la derecha; se rotó el archivo 90° a la izquierda para que el texto se lea en horizontal.
- **2026-12-28**: Presentación: las 20 tablas (`table.tabla`) cierran ahora con una línea horizontal en la última fila; el tema de Reveal quitaba el borde inferior de la última fila (`tr:last-child`) y se agregó una regla de CSS en `html/Geotecnia.html` que lo restituye.
- **2026-12-28**: Presentación: las portadas de tema (14 temas más el bloque de marco normativo) pasan de fondo azul oscuro a fondo blanco; se quitaron los colores en línea blancos de su título, subtítulo y enlace para que se lean con los estilos por defecto (título en azul `#1f3b57`).
- **2026-12-28**: Presentación: nuevo bloque horizontal "Marco normativo colombiano" (17 diapositivas, sin número) entre el tema 1 y el tema 2 en `html/Geotecnia.html`, con el contenido del capítulo `04b` (jerarquía legal, Títulos A, H y E, gestión del riesgo, INVIAS y fuentes con enlaces). La antigua diapositiva `NSR10:3` (Título H) se retiró del tema 1 y su contenido se reorganizó en el bloque nuevo. La lista "Contenido" indica que el tema 1 incluye el marco normativo. Revisado con capturas en Chrome.
- **2026-12-28**: Marco normativo colombiano. Nuevo capítulo `libro/04b_marco_normativo.md` al final de la Parte I (`_toc.yml`), que saca de `01_introduccion.md` la sección del Título H y la amplía: jerarquía legal (Ley 400/1997, Ley 1229/2008, Decreto 926/2010 y modificaciones), Título A (amenaza sísmica, perfiles de suelo, Fa/Fv, espectro), Título H a fondo (tipos de estudio, categorías, sondeos, factores de seguridad, resumen H.4 a H.10), Título E (casas de 1 y 2 pisos), gestión del riesgo (Ley 1523, Decreto 1807/2014 en el 1077/2015, guía SGC), INVIAS, y una sección de fuentes originales con enlaces. Las cifras de las tablas salen de los PDF de `DOCUMENTOS DE REFERENCIA/` (Títulos A, E y H); el capítulo recuerda que la NSR-10 está en proceso de actualización y que hay que verificar la versión vigente. Se agregaron las entradas BibTeX correspondientes a `references.bib`. Pendiente: añadir enlace estable del Título E y verificar la adopción del Manual de Estabilidad de Taludes de INVIAS. El capítulo se numera "04b" para no renombrar los capítulos 05 a 15.
- **2026-12-28**: Diapositiva de la torre de Pisa (`0:9`, `html/Geotecnia.html`): la foto de internet (manos sosteniendo la torre, `s09_0007.webp`) se reemplazó por una foto propia del autor en la torre (`images/0/s09_0008.webp`, desde `Downloads/IMG_7045.jpg`); se eliminó `html/images/0/s09_0007.webp`. El esquema técnico (`s09_0006.webp`) se conserva. El libro (`libro/01_introduccion.md`) sigue usando su propia copia de la foto anterior.
- **2026-12-28**: Diapositiva de definición (`0:3`, `html/Geotecnia.html`): el término que abre cada uno de los tres párrafos (Geotecnia, Ingeniería geotécnica, Ingeniería geotécnica) quedó en negrilla con `<strong>`.
- **2026-10-25**: `README.md` con la sección "Enlaces del curso" (página, presentación y libro publicados) y el enlace a la página personal https://edieraristizabal.github.io/.
- **2026-10-24**: Interfaz en español: `_layouts/default.html` traducido ("Ver el proyecto en GitHub", "Este proyecto es mantenido por", `lang` = es), reemplaza el texto en inglés del tema minimal de Jekyll. Si git falla con `bad object refs/desktop.ini`, borrar los `desktop.ini` dentro de `.git/` (`find .git -name desktop.ini -delete`): los crea Windows/Google Drive.
- **2026-10-24**: Revisión de idioma: la única diapositiva con texto en inglés (cita "Geotechnical Engineering is the art...", diapositiva `0:5`) se tradujo al español. Se mantienen en inglés los títulos de lecturas y referencias bibliográficas. Se agregaron a este archivo las secciones de pendientes y registro de cambios.
- **2026-10-24**: `_config.yml` con `url` y `baseurl: /Geotecnia` para que el tema de Jekyll cargue el CSS y el logo (la página se veía sin estilos).
- **2026-10-24**: Nueva evaluación (trabajo 1 sobre el perfil de meteorización de una ladera: escrito 10 % y presentación 20 %; trabajo 2 de análisis de estabilidad de la misma ladera con escenarios de agua y sismo: escrito 10 % y presentación 20 %; parcial teórico 30 %; participación 10 %) en `index.md`, `Programa_GEOTECNIA.tex/.pdf` y diapositivas; sección de análisis pseudoestático en `libro/14_estabilidad.md` y diapositiva correspondiente.
- **2026-10-24**: Creación del repositorio: página Jekyll, programa en LaTeX, presentación Reveal.js generada desde los pptx de `CLASES/`, libro de 15 capítulos y apéndice de ensayos, y GitHub Action que publica página y libro en `gh-pages`.
- **2026-12-29**: Nuevo ejercicio resuelto de 6 diapositivas al final de la sección «Mecánica de suelos» (granulometría y fases) de `html/Geotecnia.html`, después de «RELACIONES DE FASE: resumen» (ahora 622 diapositivas): muestra 1 arena SW (Cu, Cc, fases, Dr) y muestra 2 arcilla residual CH (Casagrande, actividad, IL, sensibilidad, fases) con interpretación geológica. Figuras propias `images/1B/curva_ej.webp` y `images/1B/carta_ej.webp`; datos de ejemplo.
- **2026-12-29**: Ampliación de `libro/03_rocas.md` (macizo rocoso): tabla general de características de la matriz, las discontinuidades y el macizo con su método y escala; tablas ISRM de resistencia (R0 a R6), meteorización, espaciado, persistencia, rugosidad, abertura, relleno y filtraciones; imágenes de cada tipo de discontinuidad (estratificación, diaclasas, foliación, contactos, venas, pliegues, diques y falla, esta última figura propia `images/2A/falla_zona.webp`); forma y tamaño de bloques y Jn; RQD con métodos de medida y tabla de clases; RMR con tablas A1 a A6, clases y soporte; Q con tablas Jn, Jr, Ja, Jw, SRF, ESR, clases, categorías y ábaco de soporte; GSI con tablas de estructura y superficie, clases y cuantificación. Nuevas referencias en `references.bib` (priest_1976, barton_1974, sonmez_1999, hoek_2013). Imágenes copiadas desde `html/images/2A` y `2B` a `libro/images`. Tablas transcritas de memoria y de las diapositivas del curso: conviene contrastar los valores de RMR y de soporte con Bieniawski (1989) y Grimstad y Barton (1993).
- **2026-12-29**: Limpieza de pantallazos (screenshots) en la presentación y el libro. Regla: no usar capturas de pantalla con la interfaz de Acrobat, PowerPoint, SlidePlayer o la barra de tareas de Windows; se recortan al contenido útil, se rehacen o se eliminan. Recortadas 30 imágenes de `html/images`: `12A` (s04_0110, s04_0111, s06_0114), `12B` (s10_0162, s10_0163, s11_0164, s11_0165), `12D` (s09_0212, s11_0215), `3B` (s06_0438, s07_0441), `5` (s07_0503, s19_0508), `6` (s05_0529, s05_0530, s07_0534), `8` (s04_0583, s06_0585, s11_0589, s13_0590, s13_0591, s14_0592, s15_0593, s16_0594, s17_0595 a s17_0597) y `RESISTENCI` (s06_0684, s07_0685, s08_0686); la copia de `12B/s10_0162` en `libro/images` también. `RESISTENCI/s15_0693` (captura de Acrobat con una etiqueta flotante sobre la gráfica) se sustituyó por una figura propia del efecto de escala, σc(d)=σc,50·(50/d)^0,18. Al agregar imágenes nuevas, revisar que no sean pantallazos.
- **2026-12-29**: Ejemplos con contexto y criterio geológico para cada clasificación del macizo en `libro/03_rocas.md`: RQD (esquistos con foliación, sondeo paralelo a la foliación, roturas mecánicas, comparación con Jv y Priest-Hudson), RMR (corte en granodiorita, agua de época de lluvias, ajuste por orientación en taludes), Q (túnel en esquistos que cruza una zona de falla, calificación por unidades y soporte según ábaco) y GSI (lutitas y areniscas plegadas, piel meteorizada, parámetros de Hoek-Brown); el ejemplo integrado anterior se renombró «Ejemplo integrado». En `html/Geotecnia.html`, al final de la sección de rocas (después de «CLASIFICACIONES»), 8 diapositivas «EJEMPLO RESUELTO» paso a paso de RQD, RMR, Q con soporte, GSI, comparación y criterio del geólogo, con datos de ejemplo (portal de túnel en granodiorita; la presentación pasa a 630 diapositivas). Las categorías de soporte leídas en el ábaco de Q son aproximadas.
- **2026-12-29**: Segunda pasada contra pantallazos: `2B/s27_0414` (modelo geotécnico de un macizo rocoso, usado en el libro, `libro/03_rocas.md`) aún era una captura de Acrobat con barra de tareas; recortada al esquema en `html/images` y `libro/images`. Revisadas de nuevo todas las imágenes del libro (104) y las 684 de la presentación (miniaturas, franjas superior e inferior): no quedan otros pantallazos. Revisar siempre las imágenes del libro, no solo las de la presentación.
- **2026-12-29**: Diapositiva «EFECTOS CAPILARES» (`3A:14`, antes tres imágenes pequeñas de Venka 2006) rehecha: figura propia `images/3A/capilar_esfuerzos.webp` (perfil de suelo con franja capilar y diagramas de σ, u y σ') y tabla con las fórmulas en los niveles h<hc, nivel freático y P. Las tres imágenes originales (`s14_0429` a `s14_0431`) quedan en la carpeta sin uso. Además la diapositiva se MOVIÓ al bloque de «Principio de esfuerzo efectivo» (tras el Ejemplo 3, ahora `5:25b`, «ESFUERZOS EFECTIVOS EN LA FRANJA CAPILAR»), porque en el bloque de efectos capilares aún no se ha explicado el esfuerzo efectivo.
- **2026-12-29**: Capítulo del agua (`libro/04_agua.md`): sección «Carga hidráulica y pérdida de energía» ampliada (Bernoulli, carga de elevación y de presión, plano de referencia, pérdida de carga como energía disipada por fricción, gradiente hidráulico y de presión, ejemplo resuelto con A y B, criterio geológico) y figura propia `images/3B/carga_gradiente.webp`. Diapositiva 174 (`3B:6`) rehecha con esa figura grande en lugar de las dos imágenes pequeñas de texto (`s06_0438`, `s06_0439`, sin uso).
- **2026-12-29**: Diapositiva «EJEMPLO 1: permeámetro de carga constante» (`3B:19`, hoy 186): la imagen original tenía L = 25 m (error, es 25 cm), por lo que se redibujó (`images/3B/permeametro_ejemplo1.webp`) y se resolvió en la misma diapositiva con los datos de la presentación original (L = 25 cm, A = 30 cm², h = 40 cm, 200 cm³ en 116 s, e = 0,506): i = 1,6; Q = 1,72 cm³/s; v = 0,0575 cm/s; k = 0,036 cm/s; n = 0,336 y vs = 0,171 cm/s.
- **2026-12-29**: Diapositiva «REDES DE FLUJO» (`3C:5`, 188): la figura de la derecha (tablestaca de Das con tres piezómetros, `s05_0458`, sin uso) se redibujó como figura propia a dos paneles, sin flujo (tablestaca hasta el estrato impermeable: la carga es igual al nivel de agua de cada lado) y con flujo (tablestaca parcial: la carga cae a lo largo de la trayectoria), con h = z + u/γw y valores numéricos en P1, P2 y P3. Por legibilidad pasó a una diapositiva nueva `3C:5b` «CARGA TOTAL CON Y SIN FLUJO» (189, `images/3C/tablestaca_con_sin_flujo.webp`); la 188 conserva el texto y la figura izquierda. La presentación queda en 630 diapositivas.
- **2026-12-29**: La figura de `3C:5b` (diapositiva 189) pasó a tres paneles: sin flujo, con flujo, y con flujo con las puntas de P1 y P2 sobre una misma línea equipotencial (misma carga total h = z + u/γw = 7,6 m aunque z y u/γw difieran). La equipotencial va desde el estrato impermeable hasta la cara de aguas arriba de la tablestaca (perpendicular a ambos, abombada hacia aguas arriba), no desde la superficie del terreno, que es en sí una equipotencial.
- **2026-12-29**: Libro, `04_agua.md`: se eliminó la figura de la tablestaca de Das (`3C/s05_0458`, fig. 56) y se la reemplazó por la red de flujo completa de la diapositiva 190 (`3C/s06_0459`, Nf = 4, Nd = 6). Nueva subsección «La carga total con y sin flujo: el caso de una tablestaca» con la figura de tres paneles (`3C/tablestaca_con_sin_flujo.webp`) y su explicación: sin flujo, con flujo, y misma línea equipotencial (forma de la equipotencial, perpendicular al estrato impermeable y a la tablestaca).
- **2026-12-29**: Ejemplo de fuerza de filtración. Presentación: nueva diapositiva `3C:12b` «EJEMPLO: fuerza de filtración en una excavación con tablestaca» (contexto en aluvial del Valle de Aburrá, H = 6 m, Nd = 10, l = 1,5 m: i = 0,40, j = 3,9 kN/m³, FS = 2,5; con H = 4 m FS = 3,8; implicaciones y medidas). Libro (`04_agua.md`): recuadro con un ejemplo distinto del mismo alcance, el pie de una presa de tierra sobre aluvión arenoso (H = 15 m, Nd = 12, l = 2,5 m: i = 0,50, j = 4,9 kN/m³, FS = 2,1; con berma filtrante de grava FS = 4,2). Nota: en el HTML el usuario eliminó a mano las diapositivas `3B:11`, `3C:10` y `3C:11`.
- **2026-12-29**: Diagramas y soluciones. Presentación: el ejemplo de fuerza de filtración quedó en dos diapositivas (`3C:12b` planteamiento con el diagrama `images/3C/filtracion_excavacion.webp` y los datos; `3C:12c` solución e implicaciones). Nueva diapositiva `3C:15b` con la solución paso a paso del ejemplo de diseño de filtros y el diagrama de las tres curvas granulométricas (`images/3C/filtro_curvas_deck.webp`: suelo fino D15 = 0,02, D50 = 3, D85 = 16 mm; filtro D15 = 2, D50 = 6, D85 = 17 mm; material grueso D15 = 25, D50 = 60, D85 = 120 mm; intervalos admisibles 0,08 a 64 mm y 8 a 68 mm). Libro (`04_agua.md`): el ejemplo de la presa lleva el diagrama `images/3C/filtracion_presa.webp` (sección y detalle del pie con la berma) y el ejemplo del filtro lleva la curva granulométrica `images/3C/filtro_curvas_libro.webp` (suelo D15 = 0,02 y D85 = 0,30 mm, filtro paralelo con D15 = 0,4 mm). Todas las curvas y datos son ilustrativos.
- **2026-12-29**: Ejemplo de fuerza de filtración de la presentación (`3C:12b` y `3C:12c`) rehecho sin Nd ni Nf (muy subjetivos de dibujar): el gradiente sale de un piezómetro a L = 1,5 m bajo el fondo junto a la tablestaca (u = 25,5 kPa, H = 6 m, γsat = 19,8 kN/m³): h = +1,1 m, i = 0,73, j = 7,2 kN/m³, FS = 1,4, σ' = 4,2 kPa; con Δh = 0,55 m, FS = 2,8. Se corrigió además el criterio: FS = 1 es la ebullición; en excavaciones se pide FS de 1,5 a 2 y en estructuras hidráulicas de 3 a 5 (antes se decía que 2,5 estaba cerca de la ebullición). En el libro se ajustó esa misma frase del ejemplo de la presa; el ejemplo del libro sigue usando Nd.
- **2026-12-29**: Libro, `04_agua.md`: el ejemplo de la presa se reescribió sin Nd ni longitud de salida; el gradiente sale de un piezómetro sobre la roca (z = 3 m, u = 44,1 kPa) y de γsat = 20,2 kN/m³: h = +1,5 m, i = 0,50, j = 4,9 kN/m³, FS = 2,1, σ' = 16,5 kPa; con berma de grava FS = 4,2. Figura `images/3C/filtracion_presa.webp` actualizada con el piezómetro.

### 2026-12-30
- Diapositiva `4:4` (Estado de esfuerzos) y libro `05_esfuerzos.md` (Definiciones): nueva figura `esfuerzo_plano.webp` (`images/4/`) que muestra la descomposición de la fuerza en un plano en Fn y Ft y los esfuerzos σ = Fn/A, τ = Ft/A.
- Libro `06_esfuerzos_efectivos.md`: corregido el FS mínimo en excavaciones del ejemplo de gradiente crítico (1,5 a 2; obras hidráulicas 3 a 5), antes decía 3 a 4.
- Libro `04_agua.md`: reescrito el ejemplo de fuerza de filtración del pie de presa con datos medidos (piezómetro, γsat), sin Nd ni Nf.

### 2026-12-30 (círculo de Mohr y polo)
- Libro `05_esfuerzos.md`: el ejemplo resuelto de esfuerzos principales incluye ahora el círculo de Mohr y la definición del polo, con la figura `mohr_polo_libro.webp`.
- Diapositivas `4:22b` y `4:22c`: nuevo ejemplo 5 para hallar el polo desde un plano inclinado con esfuerzo normal y cortante (no un plano principal), figura `mohr_polo_deck.webp`.

### 2026-12-30 (ejemplos de Mohr y trayectorias p-q)
- Libro `05_esfuerzos.md`: dos cajas de ejemplo resuelto del círculo de Mohr con el método del polo (`mohr_ej_A`, `mohr_ej_B`, figuras propias equivalentes a los ejemplos 1 y 2 de la presentación, sin las imágenes escaneadas de Holtz y Kovacs); en la sección p-q, figuras `pq_serie` (círculos sucesivos a puntos) y `pq_casos` (tres trayectorias: carga con confinamiento constante, descarga lateral, terraplén).

- Diapositiva `5:4` (Curvas esfuerzo-deformación): añadida la figura `curvas_esfuerzo_deformacion.webp` (`images/5/`) con las cuatro curvas: elástico, elastoplástico, elastoplástico con ablandamiento (F, R) y frágil; la lista pasa a la columna izquierda.

- Libro `06_esfuerzos_efectivos.md`: nueva subsección "Flujo descendente" con la ecuación σ′ = zγ′ + izγw y un ejemplo resuelto de infiltración descendente (lámina de agua de 2 m sobre 5 m de arena limosa y grava drenante, Δh = 3 m, i = 0,6, σ′ = 75 kPa en la base frente a 45 kPa sin flujo), con la figura `flujo_descendente.webp` (`libro/images/5/`).

### 2026-12-30 (esfuerzo por carga puntual)
- Diapositiva `6:5` (259): rehecha sin el pantallazo repetido (la imagen `s05_0529` era una captura de la propia diapositiva con interfaz). Ahora muestra la figura `s05_0527` y las ecuaciones en LaTeX con la notación P e I1 (Δσz = (P/z²) I1; Δσx y Δσy de Das). Se corrigió "Boussinesq (1983)" a "(1885)" en todo el deck.
- Libro `07_distribucion.md`: la carga puntual pasa de Q a P y de la forma 3Q/(2πz²)[...]^(5/2) a Δσz = (P/z²) I1, igual que la diapositiva; el ejemplo resuelto incluye la columna de I1; se añadió la forma de la franja en función de x, que es la que aparece en el deck.

- Diapositiva `6:7` (261, Bulbo de presiones): se eliminó la captura con interfaz de PowerPoint (`s07_0534`) y la imagen de las esferas (`s07_0535`). Ahora muestra la figura propia `bulbo_isobaras.webp` (isóbaras de una carga puntual y de una zapata corrida, calculadas con las soluciones de Boussinesq) y una diapositiva nueva `6:7b` con la tabla de I1 en HTML.
- Libro `07_distribucion.md`: la figura del bulbo de presiones pasa a ser `bulbo_isobaras.webp`; la figura anterior era el esquema de esferas apiladas, que no correspondía a su pie. Se corrige además que la isóbara del 10 % bajo una zapata corrida llega a unos 6B (no 4B).

- Corrección: la figura del bulbo de presiones (diapositiva `6:7` y libro) se limita a la carga puntual (`bulbo_puntual.webp`); se retira el panel de la zapata corrida porque aún no se ha visto en esa parte del curso.

- Libro `07_distribucion.md`: la sección "Bulbo de presiones" ya no menciona zapatas; la referencia de 2B (cuadrada) y 6B (corrida) para el 10 % pasó al final de "Otras geometrías de carga", después de haber presentado esas geometrías.

### 2026-12-30 (otras geometrías y área irregular)
- Deck, capítulo de distribución de esfuerzos: las diapositivas de carga lineal (`6:9`), franja (`6:11`), circular (`6:14`) y rectangular (`6:16`) ahora llevan sus ecuaciones en LaTeX; en `6:11` se quitó la imagen de la ecuación que quedaba repetida. Nuevas diapositivas `6:20b` y `6:20c`: ejemplo de losa en L por superposición de rectángulos (suma de dos y resta del traslape), figura `area_irregular.webp`.
- Libro `07_distribucion.md`: "Otras geometrías de carga" se reorganizó en subsecciones (carga lineal, franja, área circular, área rectangular, áreas irregulares). Área circular con su ecuación propia (arreglo de una frase que había quedado incompleta), tabla de Δσz/q frente a z/R y figura; nuevo ejemplo resuelto de losa en L con la misma figura y datos que el deck (Δσz = 35,0 kPa a 4 m bajo la esquina exterior).

### 2026-12-30 (ejemplo con la carta de Newmark)
- Deck: nueva diapositiva `6:22b` con la solución numérica del ejemplo de la zapata 3×3 m / 660 kN (figura propia `newmark_ej.webp`, carta con la planta a escala AB = z; M ≈ 48, Δσz ≈ 17,6 kPa, comprobado con rectángulos de esquina). Libro `07_distribucion.md`: ejemplo resuelto con la misma figura en la sección de la carta de Newmark.

### 2026-12-30 (solución del ejemplo de la diapositiva 275)
- Deck: nueva diapositiva `6:20a` (276) con la solución del ejemplo del área con semicírculo (q = 150 kPa, z = 3 m, punto A en el centro del semicírculo): semicírculo R = 1,5 m (21,3 kPa) + rectángulo 8×3 m como dos de 8×1,5 m con esquina en A (41,0 kPa) = 62,3 kPa.
