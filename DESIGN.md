---
version: alpha
name: Asier Aldekoa — Portfolio
description: Warm editorial portfolio system. Espresso ink on vanilla cream, rounded display lettering against a quiet rounded sans, curved section transitions, numbered chapters and one strawberry accent reserved for emphasis.

colors:
  primary: "#4c2622"          # Espresso — ink, dark worlds, borders
  on-primary: "#efe9cf"       # Vanilla cream on espresso
  secondary: "#efe9cf"        # Vanilla cream — default canvas
  on-secondary: "#4c2622"
  primary-muted: "#70504a"    # Secondary text on cream (5.87:1)
  on-primary-muted: "#cfc7ab" # Secondary text on espresso (7.4:1)
  accent: "#fb3640"           # Strawberry — surfaces only, never text
  accent-ink: "#c4262f"       # Strawberry for text/badges (4.70:1 on cream)
  hairline: "#4c26224d"       # Espresso at 30% — rules and card borders
  focus: "#c4262f"            # Focus ring, identical on both worlds

typography:
  display:
    fontFamily: CoasterSans
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0
  heading-1:
    fontFamily: CoasterSans
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.1
  heading-2:
    fontFamily: CoasterSans
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.15
  heading-3:
    fontFamily: PilcrowRoundedHeavy
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.25
  title:
    fontFamily: PilcrowRoundedHeavy
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.3
  body:
    fontFamily: PilcrowRoundedRegular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-lg:
    fontFamily: PilcrowRoundedMedium
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: PilcrowRoundedSemibold
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.12em
  eyebrow:
    fontFamily: PilcrowRoundedSemibold
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.16em

rounded:
  sm: 8px
  md: 12px
  lg: 24px
  xl: 40px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  section: 96px

components:
  nav-marquee:
    backgroundColor: transparent
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
  section-title:
    textColor: "{colors.on-primary}"
    typography: "{typography.heading-2}"
  chapter-badge:
    backgroundColor: "{colors.accent-ink}"
    textColor: "{colors.secondary}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.full}"
  card:
    backgroundColor: transparent
    borderColor: "{colors.hairline}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  button-primary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.primary}"
    rounded: "{rounded.md}"
  button-outline:
    backgroundColor: transparent
    textColor: "{colors.secondary}"
    borderColor: "{colors.secondary}"
    rounded: "{rounded.md}"
  text-input:
    backgroundColor: transparent
    textColor: "{colors.secondary}"
    borderColor: "{colors.secondary}"
    rounded: "{rounded.md}"
  text-input-focus:
    backgroundColor: transparent
    textColor: "{colors.secondary}"
    borderColor: "{colors.secondary}"
    rounded: "{rounded.md}"
    outline: "{colors.focus}"
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.secondary}"
    typography: "{typography.body}"
---

## Overview

El portfolio de Asier Aldekoa es un documento editorial, no una landing de producto: **un capítulo por
pantalla**, numerado (01–06), separado por curvas que cambian de mundo. Dos superficies alternan en
ritmo predecible: **espresso** (`{colors.primary}`) para hero, skills, formación y footer; **cream**
(`{colors.secondary}`) para proyectos, experiencia y contacto. El acento fresa no decora: marca el
número de capítulo y el aviso de una sola vez.

**Características clave**

- Canvas cream cálido (`#efe9cf`) en lugar de blanco.
- CoasterSans (display, redondeada, mayúsculas) contra Pilcrow Rounded (lectura): la tensión es el sistema.
- Un solo acento (`{colors.accent}`) y una versión accesible para texto (`{colors.accent-ink}`).
- Separadores curvos SVG entre mundos; nunca dos fondos del mismo color consecutivos.
- Tarjetas con borde de 3px y radio 24px; pills solo para etiquetas y badges.
- Movimiento discreto: entrada del hero, hover de 2px, flip de tarjetas. Nada se mueve con el scroll.

## Colors

| Token | Valor | Uso |
| --- | --- | --- |
| `{colors.primary}` | `#4c2622` | Texto, mundos oscuros, bordes de tarjeta |
| `{colors.secondary}` | `#efe9cf` | Canvas por defecto, texto sobre espresso |
| `{colors.primary-muted}` | `#70504a` | Metadatos y etiquetas sobre cream (5.87:1) |
| `{colors.on-primary-muted}` | `#cfc7ab` | Metadatos sobre espresso (7.4:1) |
| `{colors.accent}` | `#fb3640` | Superficies grandes, subrayados, detalles |
| `{colors.accent-ink}` | `#c4262f` | **Solo texto/insignias** sobre cream (4.70:1) |
| `{colors.focus}` | `#c4262f` | Anillo de foco, 2px, offset 2px |

Reglas duras: el fresa **nunca** lleva texto cream pequeño (`#efe9cf` sobre `#fb3640` = 3.02:1).
Para insignias, fondo `{colors.accent-ink}` con texto cream. Prohibido `opacity` para "apagar" texto:
usa el token muted correspondiente.

## Typography

- Display: **CoasterSans**, solo ≥ 24px y en mayúsculas.
- Lectura: **Pilcrow Rounded** (Regular/Medium/Semibold/Heavy/Bold) por peso, no por familia nueva.
- Cuerpo en **minúsculas**: nunca frases largas en `uppercase` (solo etiquetas cortas ≤ 4 palabras).
- Escala: 60 / 48 / 36 / 24 / 20 / 18 / 16 / 14 / 12.
- **Jerarquía estricta**: el `<h1>` siempre es mayor que cualquier `<h2>` en el mismo ancho
  (36px móvil / 60px escritorio frente a 24px / 48px).
- `text-wrap: balance` en titulares; `pretty` en párrafos.

## Hero

Una sola pantalla, sin segunda sección asomando.

- Fondo: vídeo mudo en bucle **con `poster` obligatorio** (el póster garantiza imagen aunque el
  códec H.264 o el autoplay fallen) + degradado espresso que protege el texto.
- Contenido, de abajo arriba: nombre (`h1`), flecha de bajada, "Desarrollador Web", una línea de
  plataformas (`Microsoft 365 · SharePoint · SPFx · React · TypeScript`) y la acción
  **Ver proyectos** + enlace **Contacto**.
- El primer pantallazo siempre contiene un dato duro (plataformas) y una acción.

## Layout

- Base 8px; secciones `py-24` (96px) mínimo, y `min-h-screen` donde el contenido lo permita.
- Contenedor `max-w-5xl` centrado, `px-6`; nada a una sola banda de la pantalla.
- Breakpoints: 390 · 768 · 1024 · 1440. Una columna por debajo de 768.
- Carruseles solo en móvil y solo donde el contenido lo exija (proyectos); con botones reales,
  `aria-label`, y sin duplicar contenido accesible.
- Anclas: `scroll-margin-top: 4rem` para el header fijo.

## Elevation & Depth

Sin sombras duras. La profundidad viene del cambio de mundo y del borde de 3px. Sombra suave
(`0 6px 14px rgb(0 0 0 / .18)`) solo en elementos flotantes (hint de la flip card).

## Shapes

`{rounded.md}` para botones e inputs · `{rounded.lg}` para tarjetas · `{rounded.full}` para insignias,
números de capítulo y controles circulares. Sin esquinas mezcladas dentro del mismo componente.

## Motion

- Entrada del hero: una sola vez, `opacity` + `translateY(12px)`, 500ms, `ease-out`.
- Hover: tarjeta +2px, botón `translateY(-2px)` + sombra, enlaces con subrayado que se dibuja.
- Flip de tarjeta: 600ms `rotateY`, disparado por click/Enter/Espacio (es un `<button>`).
- Todo bajo `@media (prefers-reduced-motion: reduce)`: sin transiciones, sin marquee, vídeos pausados.
- Botón **Pausar animaciones** en el footer: pausa global vía `html[data-motion="paused"]` (WCAG 2.2.2).
- Prohibido: `transition: all`, parallax en texto, fade-in por sección, autoplay con sonido.

## Accessibility (no negociable)

- `lang="es"`; un `<h1>`; jerarquía sin saltos.
- Skip link visible al foco, primer tab stop.
- `:focus-visible` propio en **todos** los interactivos: `outline: 2px solid {colors.focus}; outline-offset: 2px`.
- Texto normal ≥ 4.5:1; UI y bordes ≥ 3:1.
- Formularios con `<label>` visible, `autocomplete`, errores inline y `aria-live`.
- Contenido oculto visualmente (`backface`, `opacity`) no debe quedar en el árbol accesible: usa `aria-hidden`/`inert`.

## Do's and Don'ts

### Do
- Alternar mundo espresso/cream con `CurvedSeparator` entre cada sección.
- Numerar capítulos 01–06 y mantener el badge circular.
- Usar CoasterSans para títulos de sección y Pilcrow para todo lo demás.
- Reservar el fresa para el badge de capítulo, el hint y uno o dos detalles por pantalla.

### Don't
- No poner texto cream pequeño sobre `{colors.accent}`.
- No añadir una tercera familia tipográfica ni un segundo acento.
- No usar sombras grandes, glassmorphism, gradientes ni shaders: no es una web técnica de producto.
- No duplicar secciones ni enlaces para efectos de marquee sin `inert`/`tabindex="-1"`.
- No introducir carruseles o tabs temporizados nuevos.

## Agent prompt guide

> Reutiliza los tokens de `src/styles/global.css` (`--color-*`, `--font-*`, radios y espaciado).
> Antes de añadir un color, comprueba el contraste con el token más cercano; si no llega a 4.5:1,
> usa `--color-accent-ink` o `--color-primary-muted`. Toda sección nueva: fondo de mundo alterno,
> `CurvedSeparator` previo, `SectionTitle` con número, y verificación en navegador a 1440/1024/768/390.
