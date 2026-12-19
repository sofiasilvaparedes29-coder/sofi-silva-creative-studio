# Brief de la marca

> **Estudiante:** este archivo lo genera la IA (fase 2) a partir de tu plan aprobado. Revísalo antes de usar Cline: todo lo que dice aquí es lo que se va a construir.
> Si algo dice `POR DEFINIR`, decídelo tú y pídele a la IA que lo actualice.
>
> **Agente:** este brief es la única fuente de decisiones de diseño y contenido.
> Si un campo que necesitas dice `POR DEFINIR` o está vacío, **detente y pregunta**: no inventes, no busques en otros archivos, no supongas.
> Copia los textos tal cual están escritos (no los reescribas ni "mejores").

## 1. Marca

| Campo | Decisión |
| --- | --- |
| Nombre de la marca | Sofi Silva Creative Studio |
| Tipo | marca personal / estudio creativo de Social Media Management |
| Qué hace, en una frase | gestión estratégica y creativa de redes sociales y desarrollo de contenido para marcas personales, profesionales y creadores de contenido. |
| Para quién es (público) | Marcas personales, profesionales independientes y creadores de contenido que necesitan comunicar con mayor claridad, coherencia visual y constancia en sus plataformas digitales. |
| Personalidad (3 adjetivos) | Creativa · estratégica · expresiva |
| Eslogan | POR DEFINIR |
| Descripción para Google (máx. 155 caracteres) | POR DEFINIR |

## 2. Referencias

Qué tomar de cada sitio de referencia (las capturas están en el plan, `pack/plan.pdf`).

| Ref | Sitio | Detalle que tomamos | Dónde se aplica |
| --- | --- | --- | --- |
| 1a | POR DEFINIR | POR DEFINIR | POR DEFINIR |
| 1b | POR DEFINIR | POR DEFINIR | POR DEFINIR |
| 2a | POR DEFINIR | POR DEFINIR | POR DEFINIR |
| 2b | POR DEFINIR | POR DEFINIR | POR DEFINIR |

## 3. Paleta de color

Exactamente estos 7 colores, en hex (`#1a1a1a`). No se agregan otros.
`npm run verificar` exige contraste 4.5:1 o más en: `texto` sobre `fondo` y `superficie`, `texto-suave` sobre `fondo`, `marca-contraste` sobre `marca`.

| Token | Hex | Para qué se usa |
| --- | --- | --- |
| `fondo` | #F5EFE6 | Fondo general de páginas |
| `superficie` | #FFFCF7 | Tarjetas y bloques destacados |
| `texto` | #111111 | Texto principal y titulares de lectura |
| `texto-suave` | #650014 | Etiquetas y texto secundario destacado |
| `borde` | POR DEFINIR | Divisores, contornos y líneas |
| `marca` | #650014 | Botones, enlaces y acentos |
| `marca-contraste` | #FFFFFF | Texto que va encima de `marca` |

## 4. Tipografías

Archivos (`.woff2`, `.woff`, `.ttf` u `.otf`) en `pack/fuentes/`. Solo fuentes con licencia libre.

| Uso | Nombre de la fuente | Archivo(s) en `pack/fuentes/` | Grosores |
| --- | --- | --- | --- |
| Títulos | Anton | POR DEFINIR | Regular 400 |
| Texto | Poppins | POR DEFINIR | Regular 400, Medium 500, SemiBold 600 |

## 5. Forma

| Decisión | Opciones | Decisión |
| --- | --- | --- |
| Esquinas (`radio`) | `0px` recto · `4px` · `8px` · `16px` · `9999px` píldora | 4px |
| Grosor de borde | `0px` sin borde · `1px` · `2px` · `3px` | 1px |
| Sombra | `none` · suave `0 4px 12px rgb(0 0 0 / 0.12)` · dura `4px 4px 0 0 <hex de borde>` | POR DEFINIR (el plan indica "sin sombra o muy sutil") |
| Ancho máximo del contenido | `max-w-3xl` estrecho · `max-w-5xl` medio · `max-w-7xl` ancho | max-w-5xl |

## 6. Animación

| Decisión | Opciones | Decisión |
| --- | --- | --- |
| Intensidad | `ninguna` · `sutil` · `marcada` | sutil |

## 7. Logo y menú

| Decisión | Opciones | Decisión |
| --- | --- | --- |
| Logo (archivo en `pack/logos/` + texto alternativo) | o "sin logo, solo nombre" | POR DEFINIR (el plan indica que se utilizará el logotipo proporcionado; falta el nombre exacto del archivo y el texto alternativo) |
| Tipo de menú | `barra` (enlaces siempre visibles) · `desplegable` (botón "Menú" en celular y tablet, barra en computadora) · `desplegable-siempre` (botón en todas las pantallas) | desplegable |
| Encabezado fijo arriba al bajar | `sí` · `no` | POR DEFINIR (el plan indica que no está definido; incluye una recomendación de no fijo, no una decisión aprobada) |

## 8. Mapa del sitio

Una fila por página. La primera es Inicio.

| Página | Ruta | Archivo | Texto en el menú | Título de la pestaña |
| --- | --- | --- | --- | --- |
| Inicio | `/` | `src/pages/index.astro` | Inicio | POR DEFINIR |
| Servicios | `/servicios` | `src/pages/servicios.astro` | Servicios | POR DEFINIR |
| Proyectos | `/proyectos` | `src/pages/proyectos.astro` | Proyectos | POR DEFINIR |
| Sobre mí | `/sobre-mi` | `src/pages/sobre-mi.astro` | Sobre mí | POR DEFINIR |
| Contacto | `/contacto` | `src/pages/contacto.astro` | Contacto | POR DEFINIR |

## 9. Contenido por página

Una sub-sección por página del mapa, y dentro sus secciones en orden de arriba hacia abajo.
La **disposición** describe el boceto en palabras (el agente no ve imágenes).
La primera sección de Inicio lleva el título principal (`<h1>`); en las demás páginas, la primera sección también lleva el `<h1>` de esa página.

### Página: Inicio (`/`)

#### Sección: Presentación principal

- **id:** presentacion-principal
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): POR DEFINIR
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica del boceto está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

#### Sección: Propuesta de valor

- **id:** propuesta-de-valor
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): POR DEFINIR
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: ancho máximo medio, con márgenes amplios. La distribución específica del boceto está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

#### Sección: Servicios destacados

- **id:** servicios-destacados
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): Gestión de redes sociales; Estrategia de contenido; Creación de contenido visual; Diseño de posts y carruseles; Edición de reels y videos; Branding e identidad visual; Asesorías para marcas personales.
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: contenido dentro de un ancho máximo medio, con márgenes amplios. La disposición concreta de los elementos está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

#### Sección: Proyectos seleccionados

- **id:** proyectos-seleccionados
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): Selección de proyectos; imágenes y piezas; videos; resultados o descripción del proceso.
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La disposición específica del boceto está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

#### Sección: Llamada a la acción

- **id:** llamada-a-la-accion
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): POR DEFINIR
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: contenido dentro de un ancho máximo medio. La distribución específica del boceto está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

### Página: Servicios (`/servicios`)

#### Sección: Servicios

- **id:** lista-de-servicios
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): Gestión de redes sociales; Estrategia de contenido; Creación de contenido visual; Diseño de posts y carruseles; Edición de reels y videos; Branding e identidad visual; Asesorías para marcas personales.
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La disposición específica está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

### Página: Proyectos (`/proyectos`)

#### Sección: Selección de proyectos

- **id:** seleccion-de-proyectos
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): Selección de proyectos; imágenes y piezas; videos; resultados o descripción del proceso.
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

### Página: Sobre mí (`/sobre-mi`)

#### Sección: Presentación de Sofi

- **id:** presentacion-de-sofi
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): Presentación de Sofi; enfoque de trabajo; experiencia y habilidades; fotografía.
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

### Página: Contacto (`/contacto`)

#### Sección: Invitación a conversar

- **id:** invitacion-a-conversar
- **Título:** POR DEFINIR
- **Texto:** POR DEFINIR
- **Elementos** (lista: título + descripción de cada uno, o "ninguno"): correo profesional; redes sociales; formulario o enlace de contacto.
- **Imágenes** (archivo en `pack/imagenes/` + texto alternativo, o "ninguna"): POR DEFINIR
- **Botones** (texto → destino, o "ninguno"): POR DEFINIR
- **Disposición** (celular / computadora): celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica está POR DEFINIR.
- **Referencia aplicada** (1a, 1b, 2a, 2b o "ninguna"): POR DEFINIR

## 10. Contacto y pie de página

| Campo | Decisión |
| --- | --- |
| Correo | POR DEFINIR |
| Redes (nombre → enlace) | POR DEFINIR |
| Texto del pie | POR DEFINIR |

## Preguntas

- ¿Cuál es el eslogan, si tendrá uno?
- ¿Qué descripción para Google debe utilizarse?
- ¿Cuáles son los dos sitios de referencia y qué detalle concreto se toma de cada captura (1a, 1b, 2a, 2b)?
- ¿Cuál es el séptimo color, correspondiente a `borde`?
- ¿Cuáles son los nombres exactos de los archivos de Anton y Poppins que se guardarán en `pack/fuentes/`?
- ¿Cuál es el nombre exacto del archivo del logo y su texto alternativo?
- ¿La sombra será `none` o suave?
- ¿El encabezado será fijo (`sí` o `no`)?
- ¿Cuáles son los títulos de pestaña definitivos de cada página?
- ¿Cuáles son los textos definitivos, títulos, elementos, botones y destinos de cada sección?
- ¿Qué imágenes se utilizarán, con qué nombres exactos y textos alternativos?
- ¿Cuál es la disposición específica de cada sección en los bocetos de celular y computadora?
- ¿Qué correo, enlaces de redes y texto de pie de página se utilizarán?

## Notas de contraste

- `texto` #111111 sobre `fondo` #F5EFE6: 16.52:1; cumple AA (≥ 4.5:1).
- `texto` #111111 sobre `superficie` #FFFCF7: 18.45:1; cumple AA (≥ 4.5:1).
- `texto-suave` #650014 sobre `fondo` #F5EFE6: 11.75:1; cumple AA (≥ 4.5:1).
- `marca-contraste` #FFFFFF sobre `marca` #650014: 13.43:1; cumple AA (≥ 4.5:1).
- No se puede comprobar el contraste del color `borde` porque está `POR DEFINIR`.

## Archivos que debo tener

- `pack/fuentes/`: archivos de Anton y Poppins; nombres exactos `POR DEFINIR`.
- `pack/imagenes/`: fotografías propias y ejemplos de trabajos o piezas visuales; nombres exactos `POR DEFINIR`.
- `pack/logos/`: logotipo en SVG o PNG transparente; nombre exacto `POR DEFINIR`.
- `pack/plan.pdf`: plan visual aprobado.
