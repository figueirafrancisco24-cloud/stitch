---
name: "Senda Fintech System"
description: "Sistema de diseño para Senda (Validador de Portafolio): estética fintech moderna con modo oscuro en azul marino neutro plano, modo claro limpio, acentos esmeralda/azul y microinteracciones fluidas."
---

## Overview

Senda es una plataforma de análisis y validación de portafolios diseñada para transmitir claridad, precisión y agilidad. Su lenguaje visual combina superficies planas y neutras —azul marino profundo en modo oscuro y blanco/gris frío en modo claro— con acentos en verde esmeralda y azul eléctrico propios de la marca, evitando fondos recargados.

El sistema adopta una estructura de tarjetas modulares tipo bento, navegación superior por píldoras segmentadas, un flujo de autenticación dividido con panel diagonal animado y microinteracciones fluidas que dan respuesta inmediata al usuario.

## Colors

La paleta conserva el fondo plano azul marino neutro (`#0D1320`) en modo oscuro y gris frío limpio (`#F4F6FA`) en modo claro, pero sustituye el verde neón intenso por un dúo más sereno e institucional inspirado en la referencia: **cian oceánico** (`#8ED5FF` / `#38BDF8`) como acento primario y **teal suave** (`#44E2CD` / `#2DD4BF`) como acento secundario de crecimiento, con contraste WCAG AA verificado en ambos modos.

- **Primary / Ocean Cyan:** Acciones primarias, botones principales, estado activo de navegación e indicadores clave.
- **Secondary / Calm Teal:** Métricas positivas, variaciones al alza y líneas de tendencia principal.
- **Neutral Surfaces:** Fondos planos sin ruido ni degradados invasivos; la jerarquía se construye mediante pasos tonales entre contenedores y bordes sutiles.

```yaml
colors:
  brand-emerald: "#2DD4BF"
  brand-blue: "#38BDF8"
  warning: "#FFB547"
  on-warning: "#2A1800"
  light:
    primary: "#00668A"
    on-primary: "#FFFFFF"
    primary-container: "#38BDF8"
    on-primary-container: "#004965"
    secondary: "#006B5F"
    on-secondary: "#FFFFFF"
    secondary-container: "#62FAE3"
    on-secondary-container: "#007165"
    tertiary: "#855300"
    on-tertiary: "#FFFFFF"
    error: "#B91A24"
    on-error: "#FFFFFF"
    error-container: "#FFDAD7"
    on-error-container: "#930013"
    background: "#F4F6FA"
    on-background: "#161B29"
    surface: "#F4F6FA"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#EDF0F7"
    surface-container: "#E4E9F2"
    surface-container-high: "#DAE1EE"
    on-surface: "#161B29"
    on-surface-variant: "#4A5568"
    outline: "#6C7A89"
    outline-variant: "#CBD5E1"
  dark:
    primary: "#8ED5FF"
    on-primary: "#00354A"
    primary-container: "#38BDF8"
    on-primary-container: "#004965"
    secondary: "#44E2CD"
    on-secondary: "#003731"
    secondary-container: "#03C6B2"
    on-secondary-container: "#004D44"
    tertiary: "#FFC176"
    on-tertiary: "#472A00"
    error: "#FFB3AD"
    on-error: "#68000A"
    error-container: "#930013"
    on-error-container: "#FFDAD7"
    background: "#0D1320"
    on-background: "#DDE2F5"
    surface: "#0D1320"
    surface-container-lowest: "#080E1B"
    surface-container-low: "#131A29"
    surface-container: "#182032"
    surface-container-high: "#202A40"
    on-surface: "#E7ECF2"
    on-surface-variant: "#94A3B8"
    outline: "#64748B"
    outline-variant: "#232E45"
```

## Typography

Tríada tipográfica geométrica y técnica alineada con la estética del video de referencia: **Red Hat Display** para titulares con carácter limpio y moderno, **Instrument Sans** para lectura de interfaz y etiquetas, y **Red Hat Mono** con `tabular-nums` para precios, porcentajes, tickers y métricas financieras.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Display"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Red Hat Display"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Red Hat Display"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-lg:
    fontFamily: "Red Hat Mono"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.5px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

El dashboard utiliza un contenedor centrado de ancho máximo `1320px` con cuadrícula asimétrica tipo bento (`12` columnas en escritorio, colapsando a `1` columna en móvil) y barra de navegación superior fija. La escala espacial sigue múltiplos de `4px` y `8px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 28px
  page-margin: 24px
```

## Elevation & Depth

Superficies planas con fondo neutro uniforme (sin texturas, manchas radiales ni desenfoques pesados). La profundidad se expresa mediante escalones tonales entre `surface`, `surface-container-low` y `surface-container`, combinados con bordes de `1px` en `outline-variant` y sombras suaves en tarjetas flotantes o modales.

## Shapes

Bordes redondeados consistentes: `14px–18px` para tarjetas principales, `10px` para inputs y botones de acción, y `9999px` para píldoras de navegación, badges y selectores de filtro.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 14px
  lg: 18px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Las animaciones son protagonistas en la experiencia:
- **Panel de autenticación deslizante:** transición suave de `450ms` con curva desacelerada al alternar entre Iniciar sesión y Crear cuenta.
- **Entrada escalonada:** tarjetas del dashboard entran con desplazamiento vertical sutil (`translateY`) y opacidad escalonada.
- **Feedback táctil:** elevación ligera en hover (`translateY(-2px)`), cambio de borde y brillo sutil en botones y filas interactivas.
- **Gráficos y barras:** trazado progresivo de líneas y llenado animado de barras de consenso/pesos al cargar o cambiar de pestaña.
- Respeta `prefers-reduced-motion` y anima únicamente `transform`, `opacity` y color.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  panel-slide:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

Tono profesional, directo y en español. Títulos en formato oración (*sentence case*), etiquetas de acción con verbos concretos (`Iniciar sesión`, `Crear cuenta`, `Crear portafolio`), cifras financieras siempre alineadas en fuente monoespaciada y advertencia regulatoria clara y visible.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
