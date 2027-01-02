# Instrucciones para agentes de código

## Descripción del proyecto

Blog personal y profesional de **Aunitz Giménez Mendiburu**, consultor y director de proyectos digitales especializado en UX/usabilidad. URL: https://www.aunitz.net

El blog publica contenido educativo en español sobre UX, usabilidad, accesibilidad digital, sesgos cognitivos, leyes de UX, diseño de formularios, desarrollo de soluciones digitales y herramientas de trabajo (Git, etc.). La audiencia principal son profesionales de UX, desarrolladores y product managers del mercado hispanohablante.

El blog es también una herramienta de posicionamiento SEO y de autoridad profesional para Aunitz y su empresa asociada Adimedia (adimedia.net).

---

## Stack tecnológico

- **Generador:** Jekyll (sitio estático)
- **Hospedaje:** GitHub Pages con dominio personalizado `aunitz.net`; Cloudflare para cache (hay un GitHub Actions workflow que invalida la cache tras cada deploy). Ver «Infraestructura: DNS y HTTPS» más abajo antes de tocar nada de Cloudflare
- **Plugins Jekyll:** `github-pages`, `jekyll-paginate`, `jekyll-feed`, `jekyll-redirect-from`, `jekyll-sitemap`
- **CSS:** solo se sirven dos hojas, ambas compiladas localmente. Bootstrap 3.4.1 desde `bootstrap-sass/` → `css/bootstrap.min.css` (con `npm run build:bootstrap`: `sass` + `autoprefixer`; `sass` va fijado en la 1.78.0 a propósito, ver «Compilar Sass» en el README; también lo recompila el agente cuando cambia algo bajo `bootstrap-sass/`), recortado por módulos: `forms` y `tooltip` están desactivados (ver aviso en el README antes de reactivarlos). Plantilla Clean Blog desde `less/clean-blog.less` → `css/clean-blog.min.css`, que absorbe además los `@font-face` y los iconos del footer vía los parciales `less/fonts.less` y `less/icons.less`. Ya no se compila con la extensión Easy LESS de VS Code: **es el propio agente quien recompila** con `npm run build:css` (`lessc --compress`, el mismo modo de compresión nativa que usaba Easy LESS) cada vez que cambia algo bajo `less/`. Ver «Compilar LESS» en el README
- **Tipografías:** Lora (cuerpo), Open Sans (nav), Caveat (decorativa) — Google Fonts autoalojadas en `fonts/`, declaradas en `less/fonts.less`. Son **fuentes variables**: un `.woff2` por familia y estilo cubre todo el rango de pesos, y se declaran con `font-weight: min max`. No volver a una declaración por peso: los ficheros serían idénticos y el navegador se descargaría los mismos bytes varias veces. Se precargan tres en `_includes/head.html`: Lora recta, Lora cursiva y Open Sans recta. La cursiva de Lora es imprescindible pronto porque `body` lleva el mixin `.serif` y todas las cursivas del blog resuelven a Lora, incluidas `.meta` y `.post-preview .post-meta`, que van sobre el pliegue
- **Iconos:** SVG inline en el footer (`less/icons.less`); no se usa ninguna librería de iconos
- **Accesibilidad del CSS:** hay un bloque `prefers-reduced-motion` al final de `less/clean-blog.less` que anula las animaciones de traslación; al añadir animaciones nuevas, contemplarlas ahí. Aviso conocido: el texto blanco de `.intro-header` va directo sobre la foto de cabecera, sin velo ni sombra, así que su contraste depende por completo de la imagen que se elija (por decisión estética, tras probar un velo y descartarlo). Al escoger cabecera para un post nuevo conviene mirar el contraste del bloque `.meta`, que es texto normal de 20px y necesita 4,5:1. Aparte de eso, `@brand-primary` y `@gray` en `less/variables.less` tienen sus valores fijados por contraste, no por gusto: se usan como texto sobre blanco y están justo por encima de 4,5:1. No aclararlos sin recalcular el ratio (ver el comentario del propio fichero)
- **JavaScript:** `js/clean-blog.js` (JavaScript nativo, sin dependencias) y su versión minificada `js/clean-blog.min.js`. Cubre el menú desplegable en móvil y la cabecera que se oculta al hacer scroll. Ya no se cargan jQuery ni Bootstrap JS
- **Analytics:** Google Analytics 4 (ID: G-PJWXCNEVTP) + Microsoft Clarity (heatmaps y grabaciones de sesión, ID: x62p7a3dnf)
- **Datos estructurados:** Schema.org via includes: BlogPosting, BreadcrumbList, WebSite, Organization
- **Lenguajes de plantilla:** Liquid (layouts e includes), HTML + SCSS

---

## Infraestructura: DNS y HTTPS

⚠️ **Configuración crítica y frágil. No modificar sin leer esta sección entera.**

Cloudflare va por delante de GitHub Pages en modo proxy (nube naranja) tanto en el CNAME `www` como en los cuatro registros A del apex.

**Modo SSL/TLS de Cloudflare: debe estar en «Custom SSL/TLS» → «Full».**

- **Nunca «Full (strict)».** Exige un certificado válido en el origen, y GitHub Pages no puede emitir ni renovar el suyo mientras Cloudflare esté en modo proxy (ve el dominio resolviendo a IPs de Cloudflare, no a las suyas, y lo marca como *«not properly configured to support HTTPS»*). Funcionó 564 días hasta que el certificado caducó; entonces el sitio cayó con error 526 y el pipeline de Pages dejó de compilar los commits (agosto de 2026).
- **Nunca «Automatic SSL/TLS».** Cloudflare sube el modo de cifrado por su cuenta de forma progresiva y, según su documentación, no vuelve a bajarlo aunque eso rompa el sitio. Acabaría reintroduciendo Full (strict).
- **Nunca «Flexible».** El tramo Cloudflare→origen viaja en texto plano.

Con «Full», el tramo Cloudflare→GitHub va cifrado pero sin validar el certificado del origen, lo que elimina por completo la dependencia del ciclo de renovación de 90 días de GitHub. Los visitantes reciben el certificado propio de Cloudflare (Universal SSL), que se autorrenueva solo.

**Consecuencias esperadas y aceptadas en la pantalla de GitHub Pages. Ninguna de las dos es un problema que haya que resolver, y no deben intentar arreglarse:**

- El checkbox **«Enforce HTTPS» queda permanentemente deshabilitado**. En esta arquitectura es irrelevante: quien termina el TLS con el visitante es Cloudflare.
- El estado del dominio se queda en **«DNS Check in Progress» y nunca pasa a verde**. GitHub busca un CNAME hacia `aunitz.github.io` o registros A con sus propias IPs, pero desde fuera el proxy de Cloudflare oculta el CNAME y publica sus propias IPs (`188.114.x.x`), así que el check no puede concluir. No afecta al servicio: GitHub decide qué servir a partir del fichero `CNAME` del repo y de la cabecera `Host`, no de este check.

**Registros A del apex (`aunitz.net`):** `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. Las antiguas `192.30.252.153/.154` están obsoletas. Ojo: con el proxy activo estos registros son invisibles desde internet (Cloudflare publica los suyos); sirven para que Cloudflare sepa a qué origen conectarse, no para los checks de GitHub.

**Verificación de dominio:** `aunitz.net` está verificado a nivel de cuenta de GitHub mediante el registro TXT `_github-pages-challenge-aunitz` (agosto de 2026). Al ser TXT no se ve afectado por el proxy, así que es la única comprobación del lado de GitHub que sí funciona en esta arquitectura. Impide que otra cuenta pueda reclamar el dominio en sus propias GitHub Pages. **No borrar ese registro TXT.**

**Otros ajustes activos:** DNSSEC, HSTS (max-age 6 meses), Always Use HTTPS, Automatic HTTPS Rewrites, una Page Rule que redirige el apex a `www` con 301 y otra de «Cache Everything» sobre `www` (Edge Cache TTL de 31 días).

**Caché del navegador (enero de 2027).** Son dos ajustes que funcionan en pareja; no cambiar uno sin el otro:

- **Browser Cache TTL: «Respect Existing Headers».** Las páginas, el feed y el sitemap salen con el `max-age=600` (10 minutos) que envía GitHub Pages. **No volver a fijar aquí una duración larga:** estuvo en «1 year» durante años y Cloudflare la aplicaba también al HTML. El workflow purga la caché de Cloudflare, pero nada puede purgar la de los navegadores, así que un visitante recurrente podía seguir viendo una portada sin los posts nuevos.
- **Cache Rule «Navegador 1 año para estáticos».** Fija un Browser TTL de 1 año para `/css/`, `/js/`, `/fonts/` e `/img/` en `www`. Sin ella, los estáticos bajarían también a 10 minutos. Consecuencia: `css/` y `js/` se enlazan con `?v=`, pero las fuentes y las imágenes se piden por URL desnuda, así que **al sustituir una fuente o una imagen hay que cambiarle el nombre**; si lo conserva, quien ya la tenga guardada puede seguir viendo la antigua hasta un año. El workflow purga de Cloudflare las fuentes y las imágenes de `img/` que cambian en cada despliegue, pero eso solo cubre a los visitantes nuevos: no sustituye al cambio de nombre.

**Purga al cambiar un post.** El workflow purga, además del propio post y los listados (incluido `/archivo/`), los posts que muestran algo de él: el anterior y el siguiente, los que lo citan en `_data/related.yml` y los que comparten etiqueta con él. Esa lista se calcula en el workflow a partir de lo que pintan `_layouts/post.html` e `_includes/related-posts.html`: **si una página empieza a mostrar datos de otros posts, o los relacionados dejan de basarse en las etiquetas, hay que actualizar `dependent_urls()`**; si no, Cloudflare puede servir la versión antigua hasta 31 días.

**Worker `security-headers`.** Todas las peticiones a `www` pasan por él (ruta `*.aunitz.net/*`). Su código vive solo en Cloudflare, no en este repositorio, y añade al HTML las cabeceras `Content-Security-Policy` (solo `upgrade-insecure-requests`), `X-Frame-Options: DENY`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `X-XSS-Protection` y `Access-Control-Allow-Origin`. El HSTS que llega al visitante es el de la zona (6 meses), no el de 30 días que figura en el código del Worker.

- **La ruta debe seguir en «Fail open (proceed)»** (enero de 2027; antes estaba en «Fail closed»). El plan gratuito admite 100.000 peticiones al día: con «Fail closed», un pico de tráfico o de bots que agotara el cupo dejaría la web dando errores hasta el día siguiente; con «Fail open» sigue funcionando, solo que sin esas cabeceras. En diciembre de 2026 la media era de unas 2.750 peticiones diarias, con un máximo de 4.320.
- Si un día faltan estas cabeceras, mirar primero el cupo diario del Worker.

**Bloqueos de LaLiga en España (enero de 2027).** Si el blog no carga desde España pero sí con una VPN en otro país, lo más probable es que no haya ninguna avería: durante los partidos, las operadoras españolas bloquean IPs de Cloudflare que comparten webs legítimas y webs pirata. Las del blog, `188.114.96.6` y `188.114.97.6`, están entre ellas. Para comprobarlo, buscar las IPs en https://hayahora.futbol (datos en bruto en `/estado/data.json`).

- **Alcance medido** entre el 3 de noviembre de 2026 y el 2 de enero de 2027, en DIGI, MásMóvil, Movistar, Orange y Vodafone: entre 14 y 19 bloqueos por IP y operadora, de 70 a 90 horas en total (un 5-6 % del tiempo). En el mismo periodo, las dos IPs de GitHub Pages que aparecen en esos datos (`185.199.108.153` y `185.199.111.153`) solo tuvieron un bloqueo, en Orange y de menos de media hora.
- **Decisión tomada: se deja como está** y se acepta perder parte de las visitas desde España durante los partidos.
- **Nunca desactivar el proxy (nube gris) como remedio rápido durante un partido**, ni a mano ni con los scripts que lo automatizan. GitHub no tiene un certificado válido para `www.aunitz.net` (sirve el de `*.github.io`), así que la web daría error HTTPS en todo el mundo, y el HSTS impide saltarse el aviso a quien ya la haya visitado.
- **Alternativas investigadas y no aplicadas:** pagar Cloudflare Pro o quitar el proxy de forma permanente. Si algún día se quiere resolver, la preferida es quitar el proxy: es gratis y más previsible.
- **Cloudflare Pro, investigado en enero de 2027: no se recomienda pagarlo solo por esto.**
  - **Lo que se podría ganar:** el rango del blog, `188.114`, es de los peores, con una mediana de 79 horas bloqueadas por IP en el periodo medido. En `104.21` y `172.67` son unas 4 horas, y en `104.18`, `104.20`, `104.26` y `172.66`, entre 2 y 4. Aun así, todas las IPs de Cloudflare que figuran en esos datos han tenido algún bloqueo.
  - **Por qué no está garantizado:** las IPs de Pro también son compartidas, y no se pueden elegir ni conocer antes de pagar. La documentación de Cloudflare solo ofrece IPs estáticas o propias a clientes Enterprise. En su foro se menciona una web Pro con IPs `188.114` (visto en resultados de búsqueda, sin poder abrir el hilo).
  - **Coste:** 25 $ al mes, con un mínimo de un mes y sin reembolso.
  - **Si algún día se prueba:** pagar un solo mes, nunca el año, y mirar las IPs nuevas en cuanto se active. Si siguen siendo `188.114`, cancelar la renovación; si cambian, buscar su historial en hayahora.futbol. No se sabe si al volver al plan gratuito se conservarían.
- **Quitar el proxy de forma permanente, investigado en enero de 2027: viable, pero no aplicado. No ejecutarlo sin petición explícita.** El blog se serviría directamente desde GitHub Pages y Cloudflare quedaría solo para el DNS y el correo.
  - **Punto de partida:** habría que pasar a «DNS only» cinco registros, los cuatro A del apex y el CNAME `www` → `aunitz.github.io`, que ya apuntan a GitHub. No hay registros CAA ni AAAA que impidan emitir el certificado. El correo (Email Routing) y DNSSEC no dependen del proxy, y GitHub ya redirige el apex a `www`.
  - **Se ganaría:** casi ningún bloqueo, certificado emitido y renovado por GitHub, y un mantenimiento más simple, sin purga de caché, sin cupo del Worker y sin el script de JavaScript Detections que baja la nota de Lighthouse.
  - **Se perdería:** la caché de un año de los estáticos en el navegador (GitHub envía 10 minutos), las cabeceras del Worker (solo algunas pueden ir en el HTML) y las estadísticas y la protección de Cloudflare. No se espera una pérdida apreciable de velocidad, aunque solo se midió desde una VPN en Francia. GitHub recomienda no pasar de 100 GB al mes, lejos del tráfico actual.
  - **Riesgo principal:** errores HTTPS hasta que GitHub emita el certificado. Su documentación habla de hasta una hora, y de hasta 24 para la propagación del DNS. Con el HSTS activo, quien ya haya visitado el blog no puede saltarse el aviso; Cloudflare desaconseja quitar el proxy en esas condiciones.
  - **Pasos, en este orden:**
    1. Unas semanas antes, poner a 0 el max-age del HSTS en Cloudflare. Solo se borra en los navegadores que vuelvan a entrar; el resto puede conservarlo hasta 6 meses.
    2. De madrugada y sin partidos, pasar los cinco registros a «DNS only».
    3. Si el certificado no arranca, quitar y volver a añadir el dominio en GitHub Pages, comprobando que el fichero `CNAME` del repo sigue igual. Cuando esté emitido, activar «Enforce HTTPS».
    4. Si falla, volver a activar el proxy en los cinco registros (TTL de 5 minutos). Por eso no hay que borrar nada de Cloudflare (Worker, reglas, modo «Full») hasta pasadas unas semanas.
    5. Cuando sea definitivo, retirar el workflow de purga y actualizar esta sección, que da por hecho el proxy.

---

## Auditorías de Lighthouse: techos conocidos

Dos resultados están ya investigados y cerrados. **Comprobar esta sección antes de proponer nada sobre ellos**, porque las dos veces la conclusión es contraintuitiva y el análisis ya está hecho.

**Best Practices no llegará nunca a 100.** La auditoría *«Uses deprecated APIs»* marca tres avisos (Shared Storage, `StorageType.persistent`, Protected Audience) que vienen de `/cdn-cgi/challenge-platform/scripts/jsd/main.js`, un script que **Cloudflare inyecta en el borde** y que no está en el repositorio. Son las JavaScript Detections del plan Free, donde el toggle para desactivarlas **no existe**; además, encender y volver a apagar Bot Fight Mode es justo el gesto que las deja pegadas en «On». Decisión tomada: se convive con ello. **No proponer desactivarlo desde el panel ni por API.** El análisis completo, con las opciones evaluadas y las referencias, está en la sección «Cloudflare: JavaScript Detections en plan Free» del `README.md`.

**Las tipografías ya están subseteadas; no volver a proponerlo.** Los cinco `.woff2` de `fonts/` son el subset `latin` de Google, no los ficheros multiidioma completos: 227-232 puntos de código, **cero cirílico, cero griego, cero vietnamita**. Su tamaño (37-49 KB) es la tabla `gvar` de la fuente variable, no cobertura de idiomas sobrante. Medido en agosto de 2026 con `harfbuzz`:

- Recortar al juego de caracteres seguro (ASCII + Latin-1 completo + puntuación) ahorra **10,6 KB** en las tres precargadas. No compensa.
- Recortar solo a lo que el blog usa hoy ahorra 36,9 KB, pero deja la fuente en 127 puntos de código: el primer post que cite un «François», un «Gödel» o un «Citroën» pierde el glifo y cae al fallback del sistema a mitad de palabra.
- **Instanciar a pesos estáticos sale peor**, que es justo lo que uno esperaría al revés: Lora en una variable son 34,4 KB frente a 37,8 KB en dos estáticas (400 y 700); Open Sans, 43,6 KB frente a 48,4 KB en tres (400, 700 y 800). La arquitectura de fuente variable de `less/fonts.less` es la óptima y hay que dejarla como está.

---

## Convenciones de código y estilo

### Estructura de carpetas relevante

```
_layouts/       # Templates Jekyll (default, page, post, empty, fullscreen, redirected)
_includes/      # Componentes reutilizables (head, nav, footer, ga, clarity, schema, youtube)
_posts/         # Artículos en formato .markdown
css/            # Estilos compilados (no editar directamente)
js/             # JavaScript nativo (clean-blog.js y su versión minificada)
img/            # Imágenes del sitio
```

### Naming conventions

- **Posts:** `YYYY-MM-DD-slug.markdown` — slug en minúsculas, sin tildes, guiones entre palabras, sin artículos
- **Imágenes de cabecera:** `post-bg-NNN.jpg` (numeración consecutiva: post-bg-99.jpg, post-bg-100.jpg…)
- **Imágenes inline:** `nombre-descriptivo-NN.{jpg,png,webp}` (ej: `efecto-halo-01.jpg`)

### Frontmatter de posts

```yaml
---
layout:        post
title:         "Título del post"
subtitle:      "Subtítulo opcional"
date:          YYYY-MM-DD HH:MM:SS +0200
author:        "Aunitz Giménez"
header-img:    "img/post-bg-NNN.jpg"
description:   "Descripción SEO (100-150 caracteres)"
tags:          [tag1, tag2, tag3]
---
```

Atributos opcionales: `hide_from_home: true` (oculta de portada), `last_modified_at` (para schema), `canonical` (URL canónica; en duplicados sin `republished` suprime el schema de artículo), `related: false` (oculta el bloque «También te puede interesar», que va activo por defecto en todos los posts), `og-image` (ruta de la imagen para la tarjeta de LinkedIn/X; manda sobre todo lo demás. Sin él, `_includes/head.html` usa la primera imagen del post solo si es JPG o PNG y declara al menos 600×315 en `width`/`height`; si no, `header-img`. Conviene que sea JPG o PNG de 1200×630). Posts republicados de The Conversation: `republished: true` + `original_date`, `license`, `author_url`, `author_affiliation`, `source_org`, `republish_reason` (nota en HTML «Por qué he republicado este artículo»; enlaces internos como `/slug/`, porque ahí no se procesa Liquid) (activan el bloque `Article` específico en `_includes/schema.html`).

### Convenciones HTML/Markdown en posts

- El contenido de los posts se escribe en **HTML directo** (no Markdown puro) para control preciso del marcado
- Imágenes: atributo `loading="lazy"` y dimensiones reales
- Enlaces externos: `target="_blank" rel="noopener noreferrer"`
- Enlaces internos: sintaxis Jekyll `{% post_url YYYY-MM-DD-slug %}`
- Estructura de encabezados: `<h2>` y `<h3>` dentro del post (nunca `<h1>`, que es el título)
- Énfasis: `<strong>` (negrita) y `<em>` (cursiva)

### Convenciones CSS

- Bootstrap 3 para grid (`col-lg-*`, `col-md-*`, offsets)
- Clases propias de Clean Blog: `.post-preview`, `.intro-header`, `.tags`, `.center-block`, etc.
- Sin metodología BEM; estilo centrado en Bootstrap
- No editar los `.min.css` directamente

### Convenciones de commits

**Siempre con prefijo `tipo:`.** Nunca imperativo suelto («Corrige el contraste…»): hay commits así en el historial, pero son un error que no hay que propagar.

Los tipos son los de **Conventional Commits**, es decir, la lista cerrada de `@commitlint/config-conventional`, que a su vez viene de la convención de Angular:

```
build  chore  ci  docs  feat  fix  perf  refactor  revert  style  test
```

⚠️ **`docs:` en plural, nunca `doc:`.** El historial tiene 24 `doc:` frente a 21 `docs:`, así que la frecuencia del repositorio engaña: `doc` no existe en el estándar y fallaría cualquier lint de commits. Los `doc:` antiguos son deuda y se dejan como están; **a partir de agosto de 2026 se usa `docs:`**. Vale lo mismo para el resto: si el historial discrepa del estándar, manda el estándar.

Este repositorio usa además dos tipos fuera de esa lista, `content:` y `config:`, para cambios de contenido editorial y de configuración.

Sobre el mensaje:

- **Asunto** en español, en imperativo y en minúscula tras el prefijo.
- **Cuerpo** explicativo: el porqué, no el qué; con las cifras concretas cuando las haya (ratios de contraste, KB, milisegundos) y una nota de si el CSS compilado cambia.
- **Acentos bien escritos.** Varios commits antiguos los tienen comidos («anade», «Tambien»); es un artefacto de la herramienta, no la convención.
- Cerrar con `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`.

**No crear ramas salvo petición explícita**: se commitea directamente en `main`. Y no hacer `push` salvo que se pida.

---

## Contexto de negocio

- **Idioma:** 100% español
- **Volumen:** 160+ posts desde 2017
- **Frecuencia de publicación:** irregular
- **SEO:** URLs limpias (`/:title/`), meta descriptions por post, OG tags para LinkedIn, sitemap y feed RSS automáticos
- **Automatización:** existen skills de Claude Code para el blog en `.claude/skills/`: `publish-post-blog-aunitz` (conversión Word → HTML, creación del fichero de post con metadatos y procesado de las imágenes en bruto con `sharp` —devDependency del proyecto— y `ffmpeg` para las animaciones), `republish-theconversation-aunitz` (republicación de artículos de The Conversation respetando la licencia CC) y `enlazado-interno-ultimo-post-aunitz` (mejora del enlazado interno del último post publicado)
- **Paginación:** 5 posts por página en portada
- **Timezone:** Europe/Madrid

---

## Nota de mantenimiento

Este fichero es la **única fuente** de instrucciones del proyecto para todos los agentes (Codex, Claude Code, etc.). `CLAUDE.md` no duplica nada: se limita a importarlo con `@AGENTS.md`, de modo que Claude Code lo carga incluso en sesiones que no leen `AGENTS.md` por sí mismas, sin cargarlo dos veces. Cualquier cambio en las convenciones o el stack se hace **aquí**. En `CLAUDE.md` va solo lo que sea exclusivo de Claude Code, debajo del import.
