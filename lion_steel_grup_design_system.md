---
name: "Lion Steel Grup — Architectural Steel & Construction"
description: "Dark-mode industrial corporate design system pairing deep charcoal steel surfaces with warm brushed-gold accents and geometric Jost typography."
---

## Overview

Lion Steel Grup is a multidisciplinary construction and engineering group specializing in industrial steel factories, structural steelwork, turnkey construction, architectural landscaping, and custom pool engineering. The interface conveys structural permanence, engineering precision, and B2B trustworthiness without brochure-style clutter.

- **Brand Personality:** Authoritative, architectural, dependable, precision-engineered.
- **Target Audience:** Industrial investors, factory owners, commercial developers, and residential/estate clients seeking turnkey execution.
- **Design Style:** Dark-mode Corporate / Architectural Modern — deep charcoal-slate surfaces, generous negative space, crisp hairline dividers, and restrained brushed-gold accents reserved for primary actions and key metrics.

## Colors

The palette is anchored in deep industrial charcoal surfaces paired with warm brushed gold (`primary`) for primary calls to action and key trust metrics, supported by cool steel-blue (`tertiary`) for secondary engineering indicators.

```yaml
colors:
  primary: "#F0BF5C"
  on-primary: "#261900"
  primary-container: "#C89B3C"
  on-primary-container: "#1F1400"
  secondary: "#DEC394"
  on-secondary: "#3E2E0C"
  secondary-container: "#3B3120"
  on-secondary-container: "#F5DEB3"
  tertiary: "#A9C7FF"
  on-tertiary: "#003063"
  error: "#FFB4AB"
  on-error: "#690005"
  background: "#111317"
  on-background: "#ECEAE4"
  surface: "#111317"
  surface-dim: "#0C0E11"
  surface-bright: "#2B2F37"
  surface-container-lowest: "#0C0E11"
  surface-container-low: "#181B20"
  surface-container: "#1F2329"
  surface-container-high: "#272C33"
  surface-container-highest: "#313740"
  on-surface: "#ECEAE4"
  on-surface-variant: "#B8B5AD"
  outline: "#8C887E"
  outline-variant: "#343942"
  scrim: "#000000"
```

## Typography

**Jost** brings geometric architectural authority to display headings and section titles, while **Instrument Sans** ensures crisp legibility across technical specs, service descriptions, and navigation. **Spline Sans Mono** is used for project metrics, area figures (m²), and reference codes.

```yaml
typography:
  display-lg:
    fontFamily: "Jost"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 64px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Jost"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Jost"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Jost"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Jost"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Jost"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.25px
```

## Layout & Spacing

Desktop layouts use a 12-column centered container (`max-w-7xl`, 1280px) with 24px gutters and generous vertical section rhythm (64px–80px) so industrial imagery, project cards, and metrics breathe without brochure-like crowding. Mobile collapses multi-column grids to single-column stacks with 16px page margins.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping (`surface` → `surface-container-low` → `surface-container`) combined with crisp 1px `outline-variant` borders. No heavy drop shadows or frosted glass blurs are used; structural clarity comes from clean contrast and subtle border separation.

## Shapes

Architectural, disciplined corners: sharp 4px radii for buttons, inputs, and technical tags, and 8px radii for project and service cards. Pill shapes (`full`) are reserved strictly for filter chips and status indicators.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and mechanical—interactive hover states respond in 120ms with `ease-out`, while tab or filter transitions settle in 220ms. Only `transform`, `opacity`, and color properties animate; `prefers-reduced-motion` is respected.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Confident, engineering-focused, concrete, and Turkish-first. Avoid vague superlatives ("en iyi, eşsiz"); lead with measurable capacity (m², yıl, tamamlanan proje, anahtar teslim süreç).
- **Capitalisation:** Sentence case for body copy and descriptions; clean title case or restrained uppercase for short navigation links and category eyebrows.
- **Action Labels:** Verb-led and outcome-specific ("Projeleri İncele", "Teklif Al", "Hemen Ara").
- **Numbers & Units:** Tabular figures for all project counts, areas (`14.500 m²`), and years (`2024`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
