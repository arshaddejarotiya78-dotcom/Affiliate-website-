---
name: "Buy with Me Amazing Deals"
description: "Fresh, high-trust deal-curation design system pairing mint-tinted surfaces, forest teal actions, and crisp crimson discount badges."
---

## Overview

**Buy with Me Amazing Deals** is an Indian affiliate deals aggregator designed for fast, transparent shopping across Amazon and Flipkart. The visual language balances energetic deal discovery with calm editorial clarity—using soft mint-tinted surfaces, deep forest teal primary actions, and crisp crimson discount highlights to build immediate shopper trust without noisy coupon-wall clutter.

## Colors

The palette pairs a calm, mint-tinted neutral ground with a confident **Forest Teal** primary for direct store redirects and a sharp **Deal Crimson** tertiary accent reserved for verified discount percentages and limited-time price drops. Store badges for Amazon and Flipkart use distinct, high-contrast brand pills so shoppers immediately recognize where each "Buy" button leads.

```yaml
colors:
  amazon-badge: "#FF9900"
  on-amazon-badge: "#171D1C"
  flipkart-badge: "#1D5FD6"
  on-flipkart-badge: "#FFFFFF"
  success: "#00685F"
  on-success: "#FFFFFF"
  light:
    primary: "#00685F"
    on-primary: "#FFFFFF"
    primary-container: "#008378"
    on-primary-container: "#F4FFFC"
    secondary: "#3F6560"
    on-secondary: "#FFFFFF"
    secondary-container: "#C2EBE3"
    on-secondary-container: "#456B66"
    tertiary: "#BB0112"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#E02928"
    on-tertiary-container: "#FFFBFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F5FAF8"
    on-background: "#171D1C"
    surface: "#F5FAF8"
    surface-dim: "#D6DBD9"
    surface-bright: "#F5FAF8"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F0F5F2"
    surface-container: "#EAEFED"
    surface-container-high: "#E4E9E7"
    surface-container-highest: "#DEE4E1"
    on-surface: "#171D1C"
    surface-variant: "#D8E5E2"
    on-surface-variant: "#3D4947"
    outline: "#6D7A77"
    outline-variant: "#BCC9C6"
    inverse-surface: "#2C3130"
    inverse-on-surface: "#EDF2F0"
    inverse-primary: "#6BD8CB"
  dark:
    primary: "#6BD8CB"
    on-primary: "#003732"
    primary-container: "#29A195"
    on-primary-container: "#00211D"
    secondary: "#A6CFC8"
    on-secondary: "#0E3632"
    secondary-container: "#274D48"
    on-secondary-container: "#95BDB6"
    tertiary: "#FFB4AB"
    on-tertiary: "#690005"
    tertiary-container: "#FF544A"
    on-tertiary-container: "#430002"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0F1413"
    on-background: "#DEE4E1"
    surface: "#0F1413"
    surface-dim: "#0F1413"
    surface-bright: "#353A39"
    surface-container-lowest: "#0A0F0E"
    surface-container-low: "#171D1C"
    surface-container: "#1B2120"
    surface-container-high: "#262B2A"
    surface-container-highest: "#303635"
    on-surface: "#DEE4E1"
    surface-variant: "#3D4947"
    on-surface-variant: "#BCC9C6"
    outline: "#879391"
    outline-variant: "#3D4947"
    inverse-surface: "#DEE4E1"
    inverse-on-surface: "#2C3130"
    inverse-primary: "#006A61"
```

## Typography

**Outfit** drives geometric, high-impact deal headlines and product titles. **Hanken Grotesk** handles scannable descriptions, store labels, and navigation. **Spline Sans Mono** renders prices, MRP strikethroughs, and discount percentages with crisp tabular alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Outfit"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 50px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Outfit"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Outfit"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Outfit"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Hanken Grotesk"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Hanken Grotesk"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Hanken Grotesk"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Hanken Grotesk"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Hanken Grotesk"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-price:
    fontFamily: "Spline Sans Mono"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.3px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a 1280px max-width centered container with a 3-column verified deal grid and 24px gutters. Mobile (390px) collapses to a fluid 1-column stack with 16px page margins and horizontally scrollable category filter pills. A strict 4px/8px spacing rhythm separates internal card padding from section gaps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on tonal surface layering (`surface` -> `surface-container-lowest` for deal cards -> `surface-container-low` for subtle spotlights) paired with soft 1px `outline-variant` hairlines rather than heavy drop shadows. Interactive product cards lift subtly on hover via border contrast and gentle tonal shift.

## Shapes

Cards use a soft `16px` (`lg`) corner radius with nested product image frames stepped down to `12px` (`md`). Action buttons and filter chips use full pill rounding (`9999px`) to make primary "Buy on Amazon" and "Buy on Flipkart" actions unmistakable.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are snappy and functional—hovering a deal card or clicking a category pill settles within `150ms` using `ease-out`, with zero decorative looping animations.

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

- **Tone:** Friendly, straightforward, and trustworthy—never hype-driven or spammy.
- **Action Labels:** Direct verb + store destination (`Buy on Amazon`, `Buy on Flipkart`, `Grab Deal on Amazon`).
- **Numbers & Currency:** Always format Indian Rupee prices with `₹` and Indian comma grouping (`₹1,499`, `₹24,990`), paired with verified percentage-off badges (`42% OFF`).
- **Transparency:** Include a clean, unobtrusive affiliate disclosure in the footer noting that purchases via links may earn a commission at no extra cost to the shopper.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
