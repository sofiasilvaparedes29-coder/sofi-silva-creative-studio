# Prompts

> Los prompts siguientes se prepararon únicamente con la información disponible en el plan. Hay decisiones marcadas `POR DEFINIR`; no ejecutar una tarea que dependa de ellas hasta completar el brief. No inventar contenido ni recursos.

## Prompt 01 · Global · Identidad

**Tarea:** aplicar la identidad visual definida en el brief: paleta de colores, tipografías, forma, ancho máximo y animación.
**Datos:** brief, secciones 3, 4, 5 y 6.
**Archivos:** modificar los archivos globales de estilos y configuración de Tailwind que existan en la plantilla; no crear archivos adicionales salvo que la estructura de la plantilla lo requiera.
**Terminado cuando:**
- Los tokens definidos del brief se aplican de forma consistente en todo el sitio.
- Anton Regular 400 se utiliza en títulos y Poppins en textos, con los grosores definidos en el brief, una vez disponibles los archivos de fuente.
- Esquinas de 4px, bordes de 1px, ancho max-w-5xl y animación sutil quedan aplicados.
- Detenerse y preguntar antes de aplicar el token `borde`, la sombra o cualquier valor que siga `POR DEFINIR`.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 02 · Global · Marco y navegación

**Tarea:** configurar los datos generales del sitio, encabezado, menú, pie de página y crear todas las páginas vacías del mapa del sitio.
**Datos:** brief, secciones 1, 7, 8 y 10.
**Archivos:** crear `src/pages/index.astro`, `src/pages/servicios.astro`, `src/pages/proyectos.astro`, `src/pages/sobre-mi.astro` y `src/pages/contacto.astro`; modificar los componentes de encabezado y pie de página existentes y los archivos de configuración que correspondan.
**Terminado cuando:**
- El menú muestra Inicio, Servicios, Proyectos, Sobre mí y Contacto y cada enlace navega a su ruta.
- El menú es barra en computadora y desplegable en celular y tablet.
- Las páginas existen y tienen títulos de pestaña solo cuando estén definidos en el brief; si no, detenerse y preguntar.
- Correo, redes, texto del pie, logo y encabezado fijo no se inventan: preguntar si siguen `POR DEFINIR`.
- Se eliminan de Inicio las secciones de ejemplo de la plantilla `Portada`, `Comprobacion` y `Pasos` de `src/components/inicio/`.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 03 · Inicio · Presentación principal

**Tarea:** construir la sección Presentación principal de Inicio usando únicamente los textos, imágenes y botones definidos en el brief.
**Datos:** brief, sección 9, Página Inicio, Sección Presentación principal.
**Archivos:** crear `src/components/inicio/PresentacionPrincipal.astro` y modificar `src/pages/index.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica del boceto está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- La sección utiliza exclusivamente el contenido confirmado en el brief.
- No se muestran textos, imágenes ni botones que estén POR DEFINIR.
- La primera sección de Inicio contiene el único H1 de esa página.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 04 · Inicio · Propuesta de valor

**Tarea:** construir la sección Propuesta de valor de Inicio con el contenido confirmado en el brief.
**Datos:** brief, sección 9, Página Inicio, Sección Propuesta de valor.
**Archivos:** crear `src/components/inicio/PropuestaDeValor.astro` y modificar `src/pages/index.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: ancho máximo medio, con márgenes amplios. La distribución específica del boceto está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- La sección utiliza exclusivamente el contenido confirmado en el brief.
- No se inventan título, texto, imágenes ni botones que estén POR DEFINIR.
- La sección mantiene la jerarquía tipográfica y cromática del brief.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 05 · Inicio · Servicios destacados

**Tarea:** construir la sección Servicios destacados de Inicio con los siete servicios enumerados en el brief.
**Datos:** brief, sección 9, Página Inicio, Sección Servicios destacados.
**Archivos:** crear `src/components/inicio/ServiciosDestacados.astro` y modificar `src/pages/index.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: contenido dentro de un ancho máximo medio, con márgenes amplios. La disposición concreta de los elementos está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- Se muestran los siete nombres de servicios exactamente como aparecen en el brief.
- No se inventan descripciones, imágenes ni botones.
- La sección respeta los estilos globales.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 06 · Inicio · Proyectos seleccionados

**Tarea:** construir la sección Proyectos seleccionados de Inicio con la selección de proyectos, imágenes y piezas, videos y resultados o descripción del proceso que estén definidos en el brief.
**Datos:** brief, sección 9, Página Inicio, Sección Proyectos seleccionados.
**Archivos:** crear `src/components/inicio/ProyectosSeleccionados.astro` y modificar `src/pages/index.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica del boceto está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- Solo se utilizan proyectos y recursos con nombre de archivo y texto alternativo confirmados.
- No se inventan resultados ni descripciones.
- Los elementos visuales mantienen una composición espaciosa y no saturada.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 07 · Inicio · Llamada a la acción

**Tarea:** construir la sección Llamada a la acción de Inicio utilizando el texto y el destino del botón definidos en el brief.
**Datos:** brief, sección 9, Página Inicio, Sección Llamada a la acción.
**Archivos:** crear `src/components/inicio/LlamadaAccion.astro` y modificar `src/pages/index.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: contenido dentro de un ancho máximo medio. La distribución específica del boceto está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- El título, texto, botón y destino coinciden exactamente con el brief.
- No se crea ningún enlace cuyo destino esté POR DEFINIR.
- La sección mantiene el sistema visual global.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 08 · Servicios · Lista de servicios

**Tarea:** construir la página Servicios con los siete servicios definidos en el brief.
**Datos:** brief, sección 9, Página Servicios, Sección Servicios.
**Archivos:** crear `src/components/servicios/ListaServicios.astro` y modificar `src/pages/servicios.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- Se muestran los siete servicios con sus nombres exactos.
- No se inventan descripciones, imágenes ni botones.
- La primera sección contiene el único H1 de la página.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 09 · Proyectos · Selección de proyectos

**Tarea:** construir la página Proyectos con la selección de proyectos, imágenes y piezas, videos y resultados o descripción del proceso que estén definidos en el brief.
**Datos:** brief, sección 9, Página Proyectos, Sección Selección de proyectos.
**Archivos:** crear `src/components/proyectos/SeleccionProyectos.astro` y modificar `src/pages/proyectos.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- Solo se muestran proyectos y recursos confirmados en el brief.
- Cada imagen tiene el texto alternativo definido en el brief.
- No se inventan resultados ni descripciones.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 10 · Sobre mí · Presentación de Sofi

**Tarea:** construir la página Sobre mí con la presentación de Sofi, enfoque de trabajo, experiencia y habilidades y fotografía, según el contenido confirmado en el brief.
**Datos:** brief, sección 9, Página Sobre mí, Sección Presentación de Sofi.
**Archivos:** crear `src/components/sobre-mi/PresentacionSofi.astro` y modificar `src/pages/sobre-mi.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- Solo se utilizan textos e imágenes confirmados en el brief.
- La fotografía tiene el texto alternativo definido.
- La primera sección contiene el único H1 de la página.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 11 · Contacto · Invitación a conversar

**Tarea:** construir la página Contacto con invitación a conversar, correo profesional, redes sociales y formulario o enlace de contacto definidos en el brief.
**Datos:** brief, sección 9, Página Contacto, Sección Invitación a conversar, y sección 10.
**Archivos:** crear `src/components/contacto/InvitacionConversar.astro` y modificar `src/pages/contacto.astro`.
**Disposición:** celular: contenido apilado en una columna; computadora: composición en dos columnas cuando haya texto e imagen. La distribución específica está POR DEFINIR.
**Referencia:** POR DEFINIR.
**Terminado cuando:**
- El correo y los enlaces coinciden exactamente con el brief.
- Los botones y enlaces funcionan y no apuntan a destinos inventados.
- La primera sección contiene el único H1 de la página.
- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- `npm run verificar` termina sin errores.

## Prompt 12 · Global · Revisión final

**Tarea:** revisar todas las páginas y corregir únicamente errores de funcionamiento, accesibilidad y adaptación responsive, sin agregar contenido ni decisiones nuevas.
**Datos:** brief completo y todas las páginas del mapa del sitio.
**Archivos:** revisar los archivos existentes del proyecto; modificar únicamente los necesarios para corregir errores comprobables.
**Terminado cuando:**
- Todas las páginas se revisan a 360, 768 y 1280 px.
- Se comprueban textos alternativos, enlaces y botones.
- No hay scroll horizontal ni errores de navegación.
- No se agrega contenido, diseño, sección, imagen ni interacción nueva.
- `npm run verificar` termina sin errores.
