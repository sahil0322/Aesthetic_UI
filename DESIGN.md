---
name: Obsidian Edge
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#ffb5a1'
  on-secondary: '#601400'
  secondary-container: '#ff5626'
  on-secondary-container: '#541000'
  tertiary: '#ffffff'
  on-tertiary: '#2f3131'
  tertiary-container: '#e2e2e2'
  on-tertiary-container: '#636565'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#ffdbd1'
  secondary-fixed-dim: '#ffb5a1'
  on-secondary-fixed: '#3b0900'
  on-secondary-fixed-variant: '#882000'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-xl:
    fontFamily: Hanken Grotesk
    fontSize: 84px
    fontWeight: '900'
    lineHeight: 90%
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 110%
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 110%
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 120%
  body-lg:
    fontFamily: JetBrains Mono
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 160%
  body-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 150%
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 100%
    letterSpacing: 0.1em
spacing:
  unit: 4px
  margin-desktop: 64px
  margin-mobile: 20px
  gutter: 16px
  section-gap: 128px
---

## Brand & Style

This design system is built on a foundation of **High-Contrast Brutalism**. It targets a trend-conscious, streetwear-oriented audience that values exclusivity, disruption, and industrial aesthetics. The visual language is raw and unapologetic, utilizing massive typography and a strict monochrome canvas to create an atmosphere of premium "underground" luxury.

The emotional response should be one of intensity and focus. By stripping away decorative fluff and relying on sharp geometry and stark contrasts, the UI recedes to let high-quality product photography command the viewer's full attention. It feels like a digital gallery for physical artifacts.

## Colors

The palette is strictly functional and high-contrast. The default mode is **Dark**, utilizing a true black (`#000000`) background to create infinite depth and allow imagery to pop. 

- **Primary White:** Used for all core text, primary buttons, and essential icons. It represents clarity and presence.
- **Accents:** A vivid, high-saturation "Signal Orange" or "Racing Red" is used sparingly for tactical information like "Sale" tags, limited-run indicators, or critical alerts.
- **Neutrals:** Subtle dark greys are reserved for secondary borders and background surfaces (like cards or inputs) to maintain hierarchy without breaking the dark aesthetic.

## Typography

The typography system creates a "technical vs. editorial" tension. 

**Hanken Grotesk** is the voice of the brand—loud, heavy, and compressed. Large headlines should use tight tracking and leading to create a dense block of text that feels like a physical object.

**JetBrains Mono** is used for body copy and metadata. This monospaced choice reinforces the "industrial/workwear" theme, suggesting precision and technical specifications. It ensures that even small text remains highly legible and distinct from the aggressive headlines.

## Layout & Spacing

This design system uses a **12-column fixed-grid** for desktop and a **4-column fluid grid** for mobile. 

The layout philosophy is defined by extreme breathing room between sections. Large "Section Gaps" (128px+) are used to separate different product drops or editorial stories, ensuring the user doesn't feel overwhelmed. 

Elements should align to the grid with zero padding inside image containers—images should feel like they are "cut" into the black background. Use asymmetrical layouts (e.g., text occupying 4 columns on the left, image occupying 6 columns on the right) to create a dynamic, editorial rhythm.

## Elevation & Depth

Depth is not achieved through shadows, but through **Tonal Layering and Sharp Outlines**. 

- **Level 0 (Base):** True Black background.
- **Level 1 (Surfaces):** Deep Charcoal (`#111111`) for secondary containers or hover states.
- **Borders:** Instead of shadows, use 1px solid white or light-grey borders to define edges. This creates a "blueprint" or "technical drawing" feel.
- **Overlays:** Simple high-contrast blocks (White background with Black text) are used for primary call-to-actions, appearing to "sit" directly on top of images without any blur or softening.

## Shapes

The shape language is strictly **Sharp (0px)**. 

Every element—from buttons and input fields to product images and notification toasts—must have 90-degree corners. This reinforces the brutalist aesthetic and the "unrefined" streetwear vibe. Any deviation into rounded corners would dilute the aggressive, structural nature of the design system.

## Components

### Buttons
- **Primary:** Solid White background, Black text (JetBrains Mono, Uppercase). 0px radius. Hover state: Invert (Black background, White border).
- **Secondary/Ghost:** 1px White border, White text, transparent background.

### Input Fields
- Underlined style or 1px border. Use monospaced font for input text and labels. Focus state: Border color changes to the accent color (Orange/Red).

### Cards (Product)
- No background padding. The image spans the full width of the card. Text metadata (Price, Title) sits below the image in a strict grid, using JetBrains Mono.

### Tags / Chips
- Small, rectangular blocks with a solid background (Primary or Accent) and tiny monospaced text. No rounded corners.

### Scrolling Marquee
- A signature component for this system. Use it for "Limited Edition" or "New Arrival" notices, featuring scrolling uppercase JetBrains Mono text across a 1px bordered strip.