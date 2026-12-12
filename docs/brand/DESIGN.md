---
name: "Ingeniería Editorial — Martín Puebla"
description: "Architectural design system in Navy Ink, Chalk White, Denim Blue, and Neon Orange for an advanced analytics, mining, and ML engineering portfolio."
---

## Overview

**Ingeniería Editorial** translates the quantitative rigor of an Industrial Civil Engineering, Machine Learning, and Mining profile into a clean, legible, ornament-free grid. The interface prioritizes typographic hierarchy, verifiable metrics, and modular case-study structure over decorative effects.

- **Personality:** Precise, technical, understated, and grounded in operational evidence.
- **Audience:** Data/ML technical leads, mining and industrial analytics managers, and consulting partners.
- **Style:** Architectural minimalism with visible grid lines, crisp `1px` dividers, high contrast over pure white and Chalk White (`#F1F5F9`), Navy Ink (`#1E293B`) typography, and Neon Orange (`#F97316`) reserved strictly for key indicators and primary actions.

## Colors

The palette adopts the Brand Book tokens: **Navy Ink** (`#1E293B`) as primary ink, **Chalk White** (`#F1F5F9`) for soft containers, **Denim Blue** (`#64748B`) for borders and technical support, and **Neon Orange** (`#F97316`, with accessible variant `#C45600` on light surfaces) as editorial accent.

- **Primary (`#1E293B` — Navy Ink):** Main ink for primary actions, heavy headings, and active states.
- **Secondary / Accent (`#C45600` / `#F97316` — Neon Orange):** Technical orange used sparingly for pillar markers, highlighted metrics, and action links.
- **Surface & Containers:** Pure white (`#FFFFFF`) and Chalk White (`#F1F5F9`) with Denim Blue borders (`#CBD5E1` / `#64748B`) to separate blocks without heavy drop shadows.

```yaml
colors:
  accent: "#F97316"
  chart-1: "#1E293B"
  chart-2: "#3B4D6B"
  chart-3: "#64748B"
  chart-4: "#C45600"
  chart-5: "#F97316"
  light:
    primary: "#1E293B"
    on-primary: "#FFFFFF"
    primary-container: "#0F172A"
    on-primary-container: "#F1F5F9"
    secondary: "#9D4300"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEDE6"
    on-secondary-container: "#552100"
    background: "#FFFFFF"
    on-background: "#1E293B"
    surface: "#F8FAFC"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F5F9"
    surface-container: "#E2E8F0"
    surface-container-high: "#CBD5E1"
    on-surface: "#1E293B"
    on-surface-variant: "#475569"
    outline: "#64748B"
    outline-variant: "#CBD5E1"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
  dark:
    primary: "#BCC7DE"
    on-primary: "#263143"
    primary-container: "#1E293B"
    on-primary-container: "#F1F5F9"
    secondary: "#FFB690"
    on-secondary: "#552100"
    secondary-container: "#EC6A06"
    on-secondary-container: "#421800"
    background: "#031427"
    on-background: "#D3E4FE"
    surface: "#031427"
    surface-container-lowest: "#000F21"
    surface-container-low: "#0B1C30"
    surface-container: "#102034"
    surface-container-high: "#1B2B3F"
    on-surface: "#D3E4FE"
    on-surface-variant: "#C5C6CD"
    outline: "#8F9097"
    outline-variant: "#45474C"
    error: "#FFB4AB"
    on-error: "#690005"
```

## Typography

Three-font system balancing technical authority, readability, and numerical alignment:

- **Display / Headline (`Fira Sans`):** Geometric humanist sans-serif for name, value proposition, and section titles.
- **Body / UI (`Inter`):** Clean grotesque sans-serif for executive summaries, experience descriptions, and navigation.
- **Mono (`Fira Code`):** Technical monospace for metrics (`PR-AUC`, `R²`, `ROI`), code snippets, tabular figures, and stack tags.

```yaml
typography:
  display-lg:
    fontFamily: "Fira Sans"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Fira Sans"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Fira Sans"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Fira Sans"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Fira Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Fira Code"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Fira Code"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-metric:
    fontFamily: "Fira Code"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.3px
```

## Layout & Spacing

Desktop uses a **centered 12-column fixed grid** with a `1200px` max-width and `32px` side margins. Base spacing scale is `8px` (with a `4px` half-step), strictly separating internal card padding (`24px`–`32px`) from vertical section rhythm (`64px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

**Flat and architectural:** visual hierarchy relies on crisp `1px` dividers (`outline-variant` `#CBD5E1`), subtle tonal shifts between `surface-container-lowest` (`#FFFFFF`) and `surface-container-low` (`#F1F5F9`), and generous whitespace. Avoid soft drop shadows and `backdrop-blur` effects.

## Shapes

Strict engineering geometry: sharp (`0px`) or minimal (`2px`) corner radii on containers, cards, buttons, and technical tags to reinforce a technical blueprint aesthetic.

```yaml
rounded:
  none: 0px
  DEFAULT: 2px
  sm: 2px
  md: 4px
  full: 9999px
```

## Motion & Micro-interaction

Crisp, fast transitions (`100ms`–`200ms`) limited to color, opacity, and subtle `transform` shifts. No continuous animations or decorative loops.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy (Portfolio Copy in Spanish)

- **Tone:** Direct, quantitative, and professional in Spanish. Pair technical claims with business context or verifiable metrics (`0.70 PR-AUC`, `89.5% precisión`, `R² = 0.95`, `+228% ROI`).
- **Casing:** Sentence case for headings and buttons; short technical tags in `Fira Code`.
- **Actions:** Outcome-oriented verbs (`Ver caso de estudio`, `Explorar arquitectura`, `Descargar CV`, `Contactar por correo`).
- **Numerals:** Strict `tabular-nums` on all metrics, dates, and years.

## Data Visualization & ML Plotting Guidelines

Visual rules for Python plots (`matplotlib`, `seaborn`, `plotly`, `shap`), GitHub READMEs, and portfolio figures. Color must encode analytical intent rather than decorative defaults.

### 1. Color Scales by Analytical Intent

- **Categorical & Multi-Series (Neutral Comparison):** Use the cool navy-to-slate ramp (`#1E293B` → `#3B4D6B` → `#64748B` → `#94A3B8`) when comparing series or categories on equal footing without singling out a winner.
- **Semantic Spotlight (Selective Emphasis):** Apply `#F97316` (Neon Orange) or `#C45600` (Burnt Orange) **only when the chart's narrative requires highlighting** a specific target category, proposed model, anomaly, threshold breach, or alert against a muted baseline (`#64748B` or `#CBD5E1`). Do not force an orange highlight on purely descriptive charts.
- **Sequential (Density Heatmaps, Confusion Matrices):** Continuous gradient from Chalk White (`#F1F5F9`) through Denim Blue (`#64748B`) to Navy Ink (`#1E293B`).
- **Diverging (Correlation Matrices `-1` to `+1`, SHAP, Residuals):** Low/negative extreme: **Navy Ink** (`#1E293B`) → Neutral center (`0.0`): **Chalk White** (`#F1F5F9`) → High/positive extreme: **Neon Orange** (`#F97316`).

### 2. Chart-Specific Adaptation Guidelines

- **Bar Charts & Feature Importance:** Sharp corners (`0px`–`2px`). Use uniform `#1E293B` for standard rankings/distributions; apply `#F97316` only to call out a specific target feature, cutoff threshold, or proposed model. Place direct value labels in `Fira Code` when bar count ≤ 12.
- **Time-Series & Forecasting:** Historical/observed series in solid `#1E293B` (`1.5px`–`2px`); benchmark/baseline models in `#64748B` (solid or dashed); proposed forecast or alert regime in `#F97316`; confidence intervals (e.g., P10–P90) in `#CBD5E1` at `35%` opacity.
- **Scatterplots & Spatial / Seismic Analysis:** Default observations in `#1E293B` (`alpha: 0.65–0.75`, thin `#FFFFFF` edge); reserve `#F97316` with increased marker size exclusively for critical events (e.g., *rockburst* occurrences, outliers, or Pareto-optimal frontier points).
- **Heatmaps & Correlation Matrices:** `1px` `#FFFFFF` cell borders, diverging scale centered at `0.00`, and `Fira Code` (`tabular-nums`) annotations ensuring ≥ 4.5:1 contrast.
- **SHAP & Explainability (Beeswarm / Waterfall):** High feature value / positive impact in `#F97316`; low feature value / negative impact in `#1E293B`; base expectation `E[f(x)]` in `#64748B` dashed line.
- **Data Engineering DAGs & Pipelines:** Nodes in Chalk White (`#F1F5F9`) with `1px` `#CBD5E1` border; standard edges in `#1E293B`; critical path, bottleneck, or quality-gate nodes in `#F97316`.
- **Tables & KPIs:** Headers on `#F1F5F9` in uppercase `12px` `Fira Code`; right-aligned `tabular-nums` figures; horizontal `#CBD5E1` dividers only (no vertical rules).

### 3. Plot Typography & Visual Hygiene

- **Chart Titles & Subtitles:** `Fira Sans` (`16px`–`20px`, `fontWeight: 600`, `#1E293B`), using subtitles in `#475569` (`Inter`, `12px`–`13px`) for units, sample size (`n`), or evaluation split.
- **Axes, Ticks, Legends & Annotations:** `Fira Code` (`10px`–`12px`, `#475569`).
- **Canvas & Grids:** `#FFFFFF` or `#F8FAFC` background; remove top and right spines; subtle dashed horizontal gridlines in `#E2E8F0`. Export static figures at `300 DPI` without drop shadows or 3D effects.

## Components

Component implementations live as individual HTML sticker sheet files in `components/`. Each file contains the canonical, styled HTML components with `<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-secondary`, `button-primary-disabled`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-filter-selected`, `chip-input`, `chip-with-icon`
- **Data Viz** → `@components/data-viz.html` — `data-viz-default`
- **Project Card** → `@components/project-card.html` — `project-card-default`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`