# Auditoría UI — baseline (rama `skills_test`)

Generada con `@web-design-guidelines` (snapshot vercel-labs/web-interface-guidelines@434b7f9) +
`@playwright-cli` sobre `http://localhost:4321` (Chromium 131, macOS 12).
Capturas de referencia: `docs/baseline/baseline-{1440,1024,768,390}.png`.

## Bloqueantes (a11y / funcional)

| id | hallazgo | ubicación |
| --- | --- | --- |
| B1 | `outline-none` en inputs sin reemplazo: `focus:border-secondary` repite el color base, así que el foco es invisible | `src/sections/Contact.astro:7` |
| B2 | Ningún elemento interactivo tiene `:focus-visible`: solo queda el outline UA (1px, contraste bajo sobre cream) | global |
| B3 | Enlace sin nombre accesible: un `<a href="#about">` solo contiene un `<img alt="">` | `src/sections/Hero.astro:28` |
| B4 | `lang="en"` con todo el contenido en español | `src/layouts/Layout.astro:2` |
| B5 | Sin skip link a `<main>`; el header `fixed` tapa el foco y los destinos de ancla | `src/sections/Header.astro:12` |
| B6 | El marquee del header duplica los 4 enlaces 8 veces: 32 tab stops idénticos. `aria-hidden` no saca los duplicados del orden de tabulación | `src/sections/Header.astro:14-18` |
| B7 | Flip cards: la cara trasera usada como contenido expandible no tiene `aria-expanded` y su texto queda siempre en el árbol de accesibilidad | `src/components/FlipCard.astro:13-25` |
| B8 | `<p>` dentro de `<button>` (HTML inválido: button solo admite phrasing content) | `src/components/FlipCard.astro:21` |

## Alto

| id | hallazgo | ubicación |
| --- | --- | --- |
| A1 | Contraste: insignias `text-secondary` sobre `bg-tertiary` = **3.02:1** (falla AA 4.5) | `src/sections/Projects.astro:33`, `Qualifications.astro:32` |
| A2 | Contraste: etiquetas `text-primary/60` sobre cream = **3.57:1** (falla AA) | `src/sections/Contact.astro:29,38,50,62` |
| A3 | Contraste: `bg-tertiary` (3.55:1 sobre primary) también se usa como color de texto/acento | `Layout.astro:87` |
| A4 | Jerarquía de encabezados: `<h2>` usado como subtítulo decorativo en el hero, y todas las secciones saltan h2 → h3 | `src/sections/Hero.astro:37` |
| A5 | Formulario `action="mailto:"` + `enctype="text/plain"`: no envía de forma fiable, no hay estado de éxito/error ni `aria-live` | `src/sections/Contact.astro:77-80` |
| A6 | Autoplay de 2 vídeos en loop sin control de pausa y sin póster; se pausan solo con `reduced-motion` (si existe) | `src/sections/Hero.astro:1-21` |
| A7 | Navegación por anclas sin `scroll-margin-top` (el header fijo tapa el inicio de cada sección) | `src/sections/*.astro` |
| A8 | `text-md` no existe en Tailwind → tamaño de fuente silenciosamente heredado | `ProfessionalExperience.astro:37`, `FlipCard.astro:21` |
| A9 | `scrollbar-none` no es una clase de Tailwind (código muerto; el ocultado real está en CSS a mano) | `Projects.astro:25`, `ProfessionalExperience.astro:47` |

## Medio

| id | hallazgo | ubicación |
| --- | --- | --- |
| M1 | Párrafo largo en mayúsculas a `text-3xl` (legibilidad) | `src/sections/About.astro:14` |
| M2 | Sin `<meta name="theme-color">` ni `color-scheme` | `src/layouts/Layout.astro:3-19` |
| M3 | Sin `preload` de la fuente display crítica ni `<link rel="preconnect">` | `src/layouts/Layout.astro:3-19` |
| M4 | Carrusel de proyectos duplica el contenido 3× en el DOM (peso + duplicados para bots) | `src/sections/Projects.astro:6-8` |
| M5 | `src/styles/global.css` vacío (0 líneas) y aun así referenciado con `@reference` | `src/styles/global.css`, `ProfessionalExperience.astro:98` |
| M6 | Números de sección dentro del `<h2>` se leen como parte del título ("01 Soy Asier") | `src/components/SectionTitle.astro:34` |
| M7 | Sin `overflow-x` clipping por contenedor: los carruseles usan `-mx-6` y `100vw` (riesgo de scroll horizontal en anchos raros) | `Projects.astro:93`, `ProfessionalExperience.astro:105` |
| M8 | Iconos decorativos sin `aria-hidden` (usan `alt=""`, correcto, pero inconsistente con el resto) | `Hero.astro:29`, `Skills.astro:26` |
| M9 | Hover/focus sin diferencia de contraste: `hover:opacity-70` reduce contraste en lugar de aumentarlo | `Header.astro:21`, `Contact.astro:43` |
| M10 | Sin `touch-action: manipulation` ni `-webkit-tap-highlight-color` intencional | global |

## Runtime (navegador real, 390/768/1024/1440)

- Consola: **0 errores, 0 warnings**. Red: todas las peticiones `200/206`, sin 404.
- `overflowX = 0` a 390 px (sin scroll horizontal).
- Los 2 vídeos del hero reportan `videoWidth = 0` en headless al cargar (metadatos no resueltos); sin `preload`/`poster`.
- 9 elementos `<img>`, todos con `width`/`height`; 7 con `alt=""`, 2 decorativos con `alt` descriptivo.
- Duplicados accesibles: 14 tarjetas de proyecto visibles para AT (3 grupos, 2 `aria-hidden`).

## Contraste calculado (WCAG 2.1)

| combinación | ratio | AA normal (4.5) | AA grande (3.0) |
| --- | --- | --- | --- |
| secondary sobre primary | 10.72 | ✅ | ✅ |
| primary sobre secondary | 10.72 | ✅ | ✅ |
| secondary/70 sobre primary | 6.09 | ✅ | ✅ |
| secondary/50 sobre primary (placeholder) | 3.89 | ❌ | ✅ |
| primary/60 sobre secondary | 3.57 | ❌ | ✅ |
| tertiary sobre primary | 3.55 | ❌ | ✅ |
| secondary sobre tertiary | 3.02 | ❌ | ✅ |
| borde secondary/30 sobre primary | 2.29 | — | ❌ (no-texto 3.0) |

## Notas para el rediseño

- El proyecto **ya tiene identidad** (espresso/cream/strawberry, CoasterSans + Pilcrow, separadores curvos,
  secciones numeradas, marquee). No es "slop genérico": el rediseño debe reforzar el sistema, no sustituirlo.
- Deuda estructural: tokens dispersos (`Layout.astro` + clases ad-hoc + `global.css` vacío).
- Los carruseles son el punto más frágil (duplicación + JS propio + scroll-snap + 100vw).

---

# Estado tras la primera pasada

## Resuelto

- B1–B8: foco propio en todos los interactivos, `lang="es"`, skip link, enlace del hero con nombre
  accesible, duplicados del marquee y del carrusel con `inert`, flip cards con `aria-expanded` y
  `aria-hidden` en la cara oculta, sin `<p>` dentro de `<button>`.
- A1–A9: insignias con `--color-accent-ink` (4.70:1), metadatos con `--color-primary-muted` (5.87:1),
  `<h2>` del hero → `<p>`, formulario con `submit` controlado + `role="status"` + `aria-live`,
  `scroll-margin-top`, `text-md` → `text-base`, `scrollbar-none` eliminado.
- M1–M10: párrafo de About en minúsculas, `theme-color`, `color-scheme`, preload de fuentes,
  carrusel duplicado con `inert`, `global.css` es ahora la única fuente de tokens (`@theme` + `@font-face`
  + base), números de sección `aria-hidden`, `touch-action: manipulation` y tap highlight explícito.
- Extra: `--animate-float` no existía en `@theme`, así que la flecha del hero no se animaba. Arreglado.
- Extra: el header fijo tenía texto cream sobre secciones cream al hacer scroll. Ahora tiene fondo
  espresso translúcido con `backdrop-blur`.

## Hallazgos nuevos

| id | hallazgo | impacto |
| --- | --- | --- |
| N1 | Los 2 MP4 del hero son H.264; el Chromium de Playwright no trae ese códec, así que no se pueden verificar automáticamente (ni generar póster) | medio |
| N2 | `copy-lint` de `design-taste-frontend`: 0 FAIL, 1 WARN (`copy-stat-strip`: los números 1–4 de las flip cards se leen como tira de cifras) | bajo |
| N3 | `dist/` está en `.gitignore` (correcto), pero el `dist/` del repo se generó antes; no se versiona | informativo |

## Verificación

- `pnpm build`: OK, 1 página, sin warnings.
- Consola en navegador: 0 errores, 0 warnings tras recarga limpia.
- `overflowX = 0` a 390 px.
- Orden de encabezados: `h1 → h2 → h2 → h3…` sin saltos.
- Contraste: todas las combinaciones de texto pasan AA; bordes de tarjeta a `primary/45` (~3:1).
- `copy-lint`: 0 FAIL.

---

# Segunda pasada: `design-taste-frontend` (`consistency.mjs`)

Ejecutado contra el servidor de desarrollo con el Chromium 131 instalado a mano:

```sh
CHROME_PATH=~/Library/Caches/ms-playwright/chromium-1148/chrome-mac/Chromium.app/Contents/MacOS/Chromium \
  node .agents/skills/design-taste-frontend/scripts/consistency.mjs \
  http://localhost:4321 --page service --widths 1440,1024,768,390 \
  --profile .taste-skill/chrome-check
```

| ronda | FAIL | WARN | notas |
| --- | --- | --- | --- |
| 1 (baseline, 1440+390) | 127 | 54 | primera pasada, sin tocar nada |
| 2 (tras a11y + tokens) | 76 | 48 | ejecución contaminada por HMR (INCOMPLETE a 390) |
| 3 (tras hero, jerarquía y skills) | PENDIENTE | PENDIENTE | PENDIENTE |

El checker es un sistema cerrado pensado para su propio starter (`.wrap`, secciones de 100vh,
fotografía obligatoria); una parte de sus FAIL no aplica a un CV editorial. Aun así destapó
problemas reales que la auditoría manual no vio:

| check | problema real | arreglo |
| --- | --- | --- |
| `empty-area` / `section-air` / `hero-screen` | el hero dependía solo del `.mp4`: sin códec H.264 (o con autoplay bloqueado) quedaba una pantalla espresso vacía | póster JPEG extraído con AVFoundation (Swift) y `poster` en ambos `<video>` |
| `cta` | el hero no tenía acción | botón **Ver proyectos** + enlace **Contacto** |
| `copy-fact` | el primer pantallazo no tenía dato duro | línea de plataformas `Microsoft 365 · SharePoint · SPFx · React · TypeScript` |
| `heading-scale` | el `h2` de sección (48 px) era mayor que el `h1` (36 px) | `h1` 36/60 px, `h2` 24/48 px |
| `stagger` | las filas de skills empezaban a 4 sangrías distintas | rejilla `categoría | pills` en `lg` |
| `focus-visible` | el foco por teclado caía sobre enlaces del marquee fuera de pantalla | `:focus-within` devuelve el marquee al origen |
| `overlap-text` | el badge de capítulo tapaba el título de sección | separación de 12 px |
| `loop-pause` | movimiento continuo sin control de pausa (WCAG 2.2.2) | botón **Pausar animaciones** en el footer |
| `row-gap` | última fila de skills con 68 % vacío | pills en `flex-wrap` centrado / columna de categoría |

## FAIL que se quedan a propósito

| check | motivo |
| --- | --- |
| `phone-number` | es un CV: el teléfono es el canal de contacto que publica su autor |
| `nav`, `cut-text`, `row-lines` | el marquee del header recorta su propio texto por diseño; además pausa con hover y foco |
| `section-height`, `one-section`, `section-air`, `section-tile`, `container-edges`, `off-grid` | el proyecto usa secciones de altura de contenido separadas por curvas, no la rejilla de 100vh del starter |
| `no-visual`, `text-only`, `card-visual`, `card-family` | no hay fotografía propia ni mock de producto; las tarjetas son texto a propósito |
| `shader-lint` | falso positivo: lee `--default-transition-duration` y `input` de `global.css` como nombres reservados de GLSL |

Cualquier intento de "aprobar" esos puntos implica rehacer el site con el starter de la skill
(`system.css`, `.wrap`, fotos de stock). Se descarta: el objetivo era un CV con identidad propia,
no una landing comercial.


