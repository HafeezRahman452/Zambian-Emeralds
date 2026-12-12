---
name: "Zambial Emeralds"
description: "Editorial fine jewelry and certified loose gemstone design system pairing high-contrast Garalde serif typography with gallery-white surfaces, deep emerald ink, and antique gold accents."
---

## Overview

Zambial Emeralds is a luxury certified loose gemstone and bespoke fine jewelry storefront. Its visual language combines the quiet editorial restraint of a high-jewelry maison (generous ivory whitespace, crisp 1px hairlines, high-contrast serif headlines) with the precision of a gemological catalog (tabular carat weights, millimeter dimensions, multi-range search filters, and structured mega-menu navigation).

- **Brand Personality:** Discerning, authentic, unhurried, and transparent.
- **Target Audience:** Collectors, bespoke engagement ring buyers, and fine jewelry designers seeking certified natural gemstones.
- **Design Style:** Editorial Minimalism paired with Precision Gemological Catalog clarity. Light mode is the primary storefront polarity; deep obsidian sections are reserved for editorial hero storytelling.

## Colors

The palette pairs a deep **Emerald Forest** primary (`#00271E` / `#143D33`) with warm **Antique Gold** secondary accents (`#765A28`) against gallery-grade **Alabaster Ivory** surfaces (`#FAF9FD` and `#FFFFFF`). Text uses deep charcoal (`#1A1B1E`) for effortless readability.

```yaml
colors:
  accent: "#9B7B46"
  light:
    primary: "#00271E"
    on-primary: "#FFFFFF"
    primary-container: "#143D33"
    on-primary-container: "#7FA89B"
    secondary: "#765A28"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFD799"
    on-secondary-container: "#795C2A"
    tertiary: "#391711"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#522C25"
    on-tertiary-container: "#C89288"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF9FD"
    on-background: "#1A1B1E"
    surface: "#FAF9FD"
    surface-dim: "#DBD9DD"
    surface-bright: "#FAF9FD"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F3F7"
    surface-container: "#EFEDF1"
    surface-container-high: "#E9E7EB"
    surface-container-highest: "#E3E2E6"
    on-surface: "#1A1B1E"
    surface-variant: "#DCE4E0"
    on-surface-variant: "#414845"
    outline: "#717975"
    outline-variant: "#C0C8C4"
    inverse-surface: "#2F3033"
    inverse-on-surface: "#F2F0F4"
    inverse-primary: "#A5CFC1"
  dark:
    primary: "#A5CFC1"
    on-primary: "#0C372D"
    primary-container: "#143D33"
    on-primary-container: "#7FA89B"
    secondary: "#E7C185"
    on-secondary: "#432C00"
    secondary-container: "#5C4212"
    on-secondary-container: "#D4B075"
    tertiary: "#F3B9AE"
    on-tertiary: "#4B261F"
    tertiary-container: "#522C25"
    on-tertiary-container: "#C89288"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121316"
    on-background: "#E3E2E6"
    surface: "#121316"
    surface-dim: "#121316"
    surface-bright: "#38393C"
    surface-container-lowest: "#0D0E11"
    surface-container-low: "#1A1B1E"
    surface-container: "#1F1F23"
    surface-container-high: "#292A2D"
    surface-container-highest: "#343538"
    on-surface: "#E3E2E6"
    surface-variant: "#414845"
    on-surface-variant: "#C0C8C4"
    outline: "#8B928F"
    outline-variant: "#414845"
    inverse-surface: "#E3E2E6"
    inverse-on-surface: "#2F3033"
    inverse-primary: "#3E665A"
```

## Typography

**Cormorant** brings Old Style Garalde elegance and sculpted contrast to hero statements and section headings. **Lato** handles all navigation, filter controls, and body copy with crisp clarity. **Red Hat Mono** formats carat weights, millimeter dimensions, SKU codes, and certificate numbers in aligned tabular numerals.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 62px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Cormorant"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Cormorant"
    fontSize: 42px
    fontWeight: 500
    lineHeight: 48px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Cormorant"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Cormorant"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cormorant"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Lato"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Lato"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Lato"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.8px
  label-md:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.6px
  label-sm:
    fontFamily: "Lato"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.5px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a **Fixed-Max-Width 12-Column Grid** (`max-w-7xl`, 1280px–1360px container) with `24px` gutters and generous `48px`–`64px` vertical section rhythm. Mobile collapses to a single column with `16px` page margins.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 56px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface stepping** (`surface-container-lowest` `#FFFFFF` cards resting on `surface` `#FAF9FD` or `surface-container-low` `#F4F3F7`) and **1px hairline borders** (`outline-variant` `#C0C8C4` at subtle opacity) rather than heavy drop shadows. Elevated mega-menus and popovers use a crisp `1px` border paired with a soft ambient shadow.

## Shapes

Corners are architectural and restrained: sharp-to-micro-chamfered `2px`–`4px` radii on buttons, filter inputs, and gemstone cards evoke precision faceting, while pill badges (`9999px`) are reserved exclusively for color swatches and active filter chips.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are poised and tactile. Hover states on gemstone cards gently scale the stone image (`1.03`) inside its frame, while mega-dropdown menus reveal with a crisp vertical fade-in.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Knowledgeable, understated, and reassuring—never salesy or hyperbolic.
- **Capitalisation:** Title Case for navigation items and major editorial headlines; uppercase with tracked letter-spacing for micro-eyebrows (`NATURAL GEMSTONES`, `CERTIFIED AUTHENTIC`).
- **Terminology:** Always use "Loose Gemstones", "Carat Weight", "Origin", "Certification" (GIA / IGI / AGL / Gübelin), and "Bespoke Commission".
- **Numbers & Units:** Prices formatted as `$2,450` (tabular numerals), carats as `1.84 ct`, dimensions as `8.12 × 6.04 × 4.15 mm`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
