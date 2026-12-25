# CLAUDE.md

Guía para Claude Code (y para cualquier persona) que actualice este repositorio. **Cada cambio que se haga en el repositorio debe registrarse al final, en "Registro de cambios".**

## Qué es

Curso **Avenidas Torrenciales** (Universidad Nacional de Colombia, sede Medellín, Prof. Edier Aristizábal). Un solo repositorio contiene tres productos:

| Producto | Fuente en `main` | URL publicada |
|---|---|---|
| Página del curso (Jekyll, tema minimal) | `index.md`, `_config.yml`, programa en PDF | https://edieraristizabal.github.io/AvenidasTorrenciales/ |
| Diapositivas (Reveal.js) | `html/AvenidasTorrenciales.html` y sus recursos en `html/` | https://edieraristizabal.github.io/AvenidasTorrenciales/html/AvenidasTorrenciales.html |
| Libro (Jupyter Book 1.x) | `libro/` | https://edieraristizabal.github.io/AvenidasTorrenciales/libro/ |

Remoto: https://github.com/edieraristizabal/AvenidasTorrenciales

## Resumen del contenido

El curso de Avenidas Torrenciales está orientado para estudiantes de ingeniería que deseen adquirir conocimientos sobre métodos para la evaluación y zonificación de la susceptibilidad y amenaza por avenidas torrenciales. 
El curso es teórico - práctico, en el cual se hace una revisión detallada del estado del arte y las diferentes

El libro está escrito en MyST Markdown, sin código ejecutable, con la bibliografía en `libro/references.bib`. Las diapositivas incluyen videos en `html/videos/` (32 MB en total).

Contenido del libro (orden de `libro/_toc.yml`; el título es el primer encabezado de cada archivo):

- `intro`: Avenidas Torrenciales

**Parte I: Caracterización de las avenidas torrenciales**

- `01_Intro`: Introducción
- `02_Flujos`: Qué son las Avenidas torrenciales?
- `02_Entrainment`: Incorporación de sedimentos (Entrainment)
- `02_Hidrometeorologia`: La Lluvia como factor detonante
- `02_EvidenciasCampo`: Evidencias de campo

**Parte II: Cuencas torrenciales**

- `C01_Morfometria`: Morfometría de cuencas torrenciales
- `C02_RespuestaHidrologica`: Respuesta hidrológica de la cuenca
- `C03_Conectividad`: Conectividad de sedimentos

**Parte III: Reología y Dinámica**

- `03b_EvolucionModelos`: Evolución histórica de los modelos de flujos
- `03_Ecuaciones`: Ecuaciones de Saint-Venant y técnicas numéricas de solución
- `04_TiposFlujos`: Tipos de flujos
- `04_ModelosReologicos`: Modelos reológicos
- `05_DosFases`: Modelos de dos fases (granular-fluido):
- `07_Routing`: Modelos de propagacion

**Parte IV: Modelos Numéricos**

- `08_Flow-R`: Flow-R
- `09_OpenLisem`: OpenLISEM
- `10_RandomWalk`: r.randomwalk
- `11_Predictor`: DebrisFlow Predictor
- `12_FlowPy`: Flow-Py
- `13_GMP`: Gravitational Process Path (GPP)
- `14_ravaflow`: r.avaflow
- `15_Grfin`: Grfin Tools
- `16_Iber_NNF`: Iber-NNF
- `17_FLO2D`: FLO-2D
- `18_HECRAS`: HEC-RAS

**Parte V: Aplicación normativa en Colombia**

- `21_GuiaSGC`: Metodología del Servicio Geológico Colombiano

**Referencias**

- `19_Referencias`: Referencias

## Ramas: dónde hacer pull y push

**Siempre se trabaja en `main`.** Ese es el único lugar donde se edita, se hace `git pull` y `git push`, tanto para cambios de la página como de las diapositivas o del libro.

**Nunca editar ni hacer push a `gh-pages` a mano.** Esa rama la genera el workflow `.github/workflows/deploy.yml` en cada push a `main`: construye Jekyll en `_site/`, construye el libro y lo copia en `_site/libro/`, y publica todo en `gh-pages` con `force_orphan` (cualquier cambio manual en `gh-pages` se pierde en el siguiente despliegue).

GitHub Pages sirve un solo sitio por repositorio; por eso la página y el libro se combinan en el Action. En **Settings → Pages** la fuente debe ser *Deploy from a branch*, rama `gh-pages`, carpeta `/ (root)`.

Flujo normal:

```bash
git pull origin main
# ... editar ...
# ... agregar una línea al Registro de cambios de este archivo ...
git add -A
git commit -m "Descripción del cambio"
git push origin main      # el Action publica en 2 a 5 minutos (pestaña Actions)
```

## Estructura

```
.github/
    workflows/
.gitignore
CLAUDE.md
Programa_AvenidasTorrenciales.pdf
Programa_AvenidasTorrenciales.tex
README.md
_config.yml
_layouts/
    default.html
build/
html/
    .github/
    AvenidasTorrenciales.html
    AvenidasTorrenciales_old.html
    videos/
index.md
libro/
```

Material fuente que **no** se sube (libros guía, presentaciones originales, documentos con derechos): está en `C:\Users\edier\Documents\CATEDRA\AVENIDASTORRENCIALES`, fuera de este repositorio.

## Cómo actualizar

**Página del curso.** Editar `index.md`. Los enlaces internos deben ser relativos (`Programa.pdf`, `html/...`), nunca empezar por `/`, porque el sitio vive en `/AvenidasTorrenciales/`. El libro se enlaza como `https://edieraristizabal.github.io/AvenidasTorrenciales/libro/<capítulo>.html`. Si cambia la evaluación, actualizarla también en el programa (`.tex` + PDF) y en las diapositivas.

**Diapositivas.** Editar `html/AvenidasTorrenciales.html` directamente (Reveal.js; ecuaciones con MathJax). Previsualizar con `python -m http.server` desde la raíz y abrir `http://localhost:8000/html/AvenidasTorrenciales.html`.

**Libro.** Capítulos en MyST Markdown (`.md`) o notebooks (`.ipynb`) dentro de `libro/`; un capítulo nuevo debe agregarse a `libro/_toc.yml`; las citas `{cite:t}` / `{cite:p}` deben existir en el archivo `.bib` del libro.

- **El Action no ejecuta los notebooks** (`execute_notebooks: "off"`): publica las salidas guardadas en cada `.ipynb`. Si se cambia código, ejecutar el notebook localmente y guardarlo con sus salidas antes del commit.
- `libro/requirements.txt` contiene solo lo necesario para construir el libro; `libro/requirements-notebooks.txt` (si existe) lista las librerías para ejecutar los notebooks.
- Si git falla con `bad object refs/desktop.ini` o `failed to perform geometric repack`, es porque Windows/Google Drive creó archivos `desktop.ini` dentro de `.git/`: borrarlos con `find .git -name desktop.ini -delete` y repetir el comando.
- Compilar localmente: `C:\Users\edier\.jbenv\Scripts\jupyter-book.exe build libro` y abrir `libro/_build/html/index.html`.

## Notas del libro (CLAUDE.md anterior del repositorio Libro_AvTorrenciales)

Lo siguiente proviene del CLAUDE.md del libro. Las rutas relativas se refieren ahora a `libro/`, y el libro se construye con `jupyter-book build libro` desde la raíz.

### Project Overview

This is a **Jupyter Book** for the course "Avenidas Torrenciales" (Torrential Flows/Debris Flows) taught at Universidad Nacional de Colombia sede Medellín. The book covers the science of debris flows, including hydrology, rheology, numerical modeling tools, and risk assessment — written in Spanish.

### Book Structure

The book uses **MyST Markdown** (`.md` files) as its source format. The table of contents is defined in [_toc.yml](_toc.yml) and book settings (title, author, bibtex, execute config) are in [_config.yml](_config.yml).

Chapter files are numbered by topic area:
- `01_*` — Introduction
- `02_*` — Fundamentals (flows, climate change, dating, interactions)
- `03_*` — Governing equations
- `04_*` — Rheology
- `05_*` — Two-phase flows
- `07_*` to `16_*` — Numerical modeling tools (Routing, Flow-R, OpenLISEM, r.randomwalk, Predictor, FlowPy, GMP, r.avaflow, Grfin, Iber/NNF)
- `20_*` — Risk assessment

To add a new chapter, create a `.md` file and add its filename (without extension) to the `chapters:` list in [_toc.yml](_toc.yml).

### Citations

References are managed via [references.bib](references.bib) (BibTeX). In-text citations use MyST syntax: `` {cite}`AuthorYear` ``. The bibliography is rendered by the `bibtex_bibfiles` setting in `_config.yml`.

### Content Conventions

- Each chapter begins with an HTML `<p>` credits line attributing sources.
- Math equations use standard LaTeX inline (`$...$`) and display (`$$...$$`) syntax, rendered via MathJax.
- Figures use MyST `{figure}` directives.
- The book language is Spanish; all chapter content and headings should be in Spanish.

### Notebook Execution

`_config.yml` sets `execute_notebooks: force`, meaning any `.ipynb` or MyST notebook with executable code cells will be re-run on every build. If a chapter contains computational examples (matplotlib/numpy plots), ensure the Python environment from `requirements.txt` is active before building.

## Preferencias del autor

- Proponer los cambios de contenido del curso y esperar aprobación antes de editarlos.
- Prosa en párrafos, español, sin rayas (em dash): usar comas o paréntesis.
- Las figuras nuevas se buscan primero en los tableros de Pinterest del autor.

## Pendientes conocidos

- En Settings → Pages elegir *Deploy from a branch*, rama `gh-pages`, carpeta `/ (root)` (al 2026-10-25 Pages seguía sin activar y el sitio daba 404, aunque la rama `gh-pages` ya existe).
- Borrar el repositorio viejo `Libro_AvTorrenciales` cuando se verifique el libro nuevo.
- En `libro/` hay archivos que parecen temporales del trabajo anterior (`out.txt`, `zz_permtest.txt`, `_g2021.txt`) y listas de trabajo (`missing_citations.txt`, `missing_context.txt`); revisar si se eliminan.
- Advertencias menores del libro (contenido, no corregidas sin aprobación): saltos de nivel de encabezado (H1 a H3, H2 a H4) en varios capítulos de modelos.
- `html/AvenidasTorrenciales_old.html` es una versión anterior de la presentación.

## Registro de cambios

Cada cambio al repositorio se anota aquí, el más reciente primero, con el formato `- **AAAA-MM-DD**: qué se cambió y por qué (archivos principales).` Esta sección es la memoria del curso entre sesiones: leerla antes de empezar a trabajar.

- **2026-12-25**: Se agregó `html/videos/video78.mp4` (flujo en un valle de montaña; autoría y lugar por confirmar) al inicio de la introducción de la presentación y al inicio de `libro/02_Flujos.md`, donde el libro enlaza el archivo publicado en la página del curso.
- **2026-12-19**: Libro, Parte II. `C01_Morfometria`: sección nueva con Arango et al. (2021) y diez figuras (© Springer Nature, en `libro/images/arango2021/`), sin el apartado de la guía SGC; el texto usa el resumen y las figuras, falta contrastarlo con el PDF. `C02_RespuestaHidrologica`: cuatro figuras de la presentación (tres con fuente por confirmar). `C03_Conectividad`: figuras de Filhol et al. (2026) y Morel et al. (2023), CC BY 4.0, y sin el apartado «Del mapa de conectividad a la amenaza». Corregida la entrada `arango_morphometrical_2021` en `references.bib`.
- **2026-12-19**: En `index.md` se quitó el apartado «Evaluación del curso» y en «Libro guía» se puso el enlace al libro del curso.
- **2026-12-19**: Edición del autor en la presentación: se retiró la sección «Lluvia y umbrales», se quitó la numeración de varios títulos y se eliminaron o fusionaron diapositivas de reología, propagación, evidencias, guía del SGC y referencias. Pendiente: el enlace a `#/s7` en «Recorrido del curso» quedó sin destino.
- **2026-12-19**: En las diapositivas finales sobre intensidad de flujo se agregaron las figuras 57, 58, 59 y 74 de la guía SGC (2026), CC BY 4.0, recortadas en `html/images/sgc2026/`. Pendiente: la figura 74 no coincide visualmente con la tabla de categorías (guía, tablas 26 a 28).
- **2026-12-19**: En la presentación, la diapositiva «Números hidráulicos y tipos de flujo» tiene una tabla con nombre, ecuación, significado sencillo y uso de Froude, Reynolds, Bingham, Savage, Bagnold y fricción.
- **2026-12-19**: Sección 6 (morfometría) de la presentación ampliada con nueve diapositivas de Arango et al. (2021), Natural Hazards 105:983 (figuras 1, 4, 5, 6, 7, 9 a 13, copiadas desde Springer a `html/images/arango2021/`, con derechos de Springer Nature) y la constante de mantenimiento del canal en la tabla de drenaje. El texto se basa en el resumen y las figuras; falta contrastarlo con el PDF completo.
- **2026-12-19**: En la presentación se agregaron figuras de Arango-Carmona et al. (2025), NHESS 25:3641, CC BY 4.0, enlazadas desde la revista: fig. 3 en «¿Dónde ocurren?», y diapositivas nuevas con la fig. 5 (sección 3), la fig. 1 (sección 4) y la fig. 8 (sección 7).
- **2026-12-19**: En la presentación, la diapositiva «Tránsito» pasa a «Tránsito en ladera» y se agregó después «Tránsito en cauce» (lahar en Santiaguito, foto de Jeff Marso, USGS, del tablero de Pinterest).
- **2026-12-19**: En la presentación, las dos familias de etiquetas de la clasificación tienen colores distintos (clases `familia-a` y `familia-b` en `html/AvenidasTorrenciales.html`).
- **2026-12-19**: En `index.md` se eliminaron los temas «Evaluación del riesgo» y «Medidas de mitigación», y en la guía en Colombia la lectura pasa a ser la guía SGC y Universidad Javeriana (2021), enlazada al catálogo de libros del SGC (el PDF local pesa 384 MB y no se sube).
- **2026-12-19**: Página del curso (`index.md`): cada tema del contenido tiene lecturas del profesor con nombre corto y enlace (DOI o ResearchGate), tomadas de su perfil y de su página personal. Pendiente: la lista de temas sigue la estructura anterior, no las 12 secciones de la presentación.
- **2026-12-19**: En la presentación, las tablas vuelven a mostrar la línea inferior (el tema de Reveal la quitaba en la última fila); regla CSS en `html/AvenidasTorrenciales.html`.
- **2026-12-19**: En la introducción de la presentación se agregaron cuatro videos del evento del 26 de agosto de 2026 en la frontera Nepal-China (`html/videos/nepal_china_2026.mp4`, `gyirong_camara_2026.mp4`, cámara de seguridad del puerto de Gyirong, `nepal_china_2026_ladera.mp4`, vista desde una ladera, y `nepal_china_2026_bloque.mp4`, bloque transportado), con la referencia del USGS. Pendiente: autoría de los cuatro por confirmar.
- **2026-12-19**: Libro reorganizado en cinco partes: nueva Parte II «Cuencas torrenciales» (`C01_Morfometria`, `C02_RespuestaHidrologica`, `C03_Conectividad`) y capítulo `02_EvidenciasCampo` al final de la Parte I. Se completaron `02_Flujos` (tipos de inundación de detritos, dónde ocurren), `02_Hidrometeorologia` (umbrales), `02_Entrainment` (leyes de erosión) y `07_Routing` (volumen, ángulo de sombra, criterio de Melton con longitud). Referencias nuevas en `references.bib` tomadas de Crossref.
- **2026-12-19**: Correcciones al libro: fórmulas de números adimensionales (`04_TiposFlujos.md`, según la tabla 4.1 de Jakob et al. 2024), tabla morfométrica (`02_Flujos.md`, según la tabla 2.2 del mismo libro), periodo del inventario de avenidas torrenciales (1921 a febrero de 2018), citas de Díez-Herrero, French y Holt y Aulitzky, y autores y títulos de los capítulos de 2024 en `references.bib`. Pendiente: verificar las entradas `@misc` del `.bib` (214 de 347), varias parecen de relleno.
- **2026-12-19**: Videos de YouTube con error de configuración del reproductor (error 153): ocurre al abrir `html/AvenidasTorrenciales.html` desde el disco (`file://`); en ese caso ahora se muestra una miniatura que abre el video en YouTube. Con servidor (`python -m http.server`) o en GitHub Pages el reproductor queda incrustado.
- **2026-12-19**: Programa del curso (`Programa_AvenidasTorrenciales.tex` y PDF) actualizado según la presentación: datos generales, enlaces (Classroom, GitHub, página, libro, diapositivas), contenido en 12 secciones, salida de campo de 2 días y 1 noche y bibliografía; se agregó `html/images/unal2.png` para que compile sin rutas externas. Pendiente: la evaluación queda «Por definir».
- **2026-12-19**: En la presentación, los enlaces del curso y la portada del libro quedan en una sola diapositiva, y la salida de campo pasa a 2 días y 1 noche (el formato oficial de la asignatura todavía dice 3 días y 2 noches).
- **2026-12-19**: Presentación `html/AvenidasTorrenciales.html` reorganizada en 12 secciones (introducción, definición y clasificación, dónde ocurren, multiamenaza, respuesta de la cuenca, morfometría, lluvia y umbrales, entrainment, modelación, propagación, evidencias de campo y guía del SGC), con cita por diapositiva y lista de referencias. Se retiraron las secciones de riesgo y mitigación (quedan en el historial de git) y se agregó `html/images/portada_libro.jpg`. Enlace de Classroom agregado. Pendientes: fuente original de 17 figuras marcadas como «por confirmar». Sin push.
- **2026-10-25**: `README.md` con la sección "Enlaces del curso" (página, presentación y libro publicados) y el enlace a la página personal https://edieraristizabal.github.io/. Se reemplazó el texto, que era una copia del README de Cartografía Geotécnica, por la descripción del curso de Avenidas Torrenciales.
- **2026-10-25**: Primer `git push -u origin main` al repositorio nuevo de GitHub; el Action terminó con éxito y creó la rama `gh-pages`.
- **2026-10-24**: Interfaz en español: `_layouts/default.html` traducido ("Ver el proyecto en GitHub", "Este proyecto es mantenido por", `lang` = es), reemplaza el texto en inglés del tema minimal de Jekyll; `language: es` en `libro/_config.yml` para la interfaz del libro.
- **2026-10-24**: Revisión de idioma: se tradujo al español la cita de Iverson (1997) en `html/AvenidasTorrenciales.html`; la referencia bibliográfica y los tweets incrustados quedan en su idioma original. El libro ya estaba en español.
- **2026-10-24**: CLAUDE.md creado con resumen del contenido, estructura, flujo de ramas, pendientes y este registro; el CLAUDE.md anterior del libro se integra en "Notas del libro" y `libro/CLAUDE.md` queda como un enlace a este archivo.
- **2026-10-24**: Creación del repositorio unificado: la carpeta de la página (sin git hasta ahora) se inicializa con rama `main`; el libro (antes `Libro_AvTorrenciales`) se copia a `libro/` con `execute_notebooks: off`; workflow `deploy.yml`; `_config.yml` con `baseurl: /AvenidasTorrenciales`; enlaces de `index.md` relativos y los enlaces al libro en `index.md` y `html/AvenidasTorrenciales.html` apuntan a `/AvenidasTorrenciales/libro/`; se quitaron de `.gitignore` las líneas `.git` y `.gitignore`.
- **2026-10-24**: Commit de respaldo en `Libro_AvTorrenciales` de los 252 cambios locales pendientes antes de unificar.
