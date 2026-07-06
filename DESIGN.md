---
name: Erganis
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbd9d9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#eae8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#303030'
  inverse-on-surface: '#f2f0f0'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#4e635a'
  on-secondary: '#ffffff'
  secondary-container: '#cee5da'
  on-secondary-container: '#52675e'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1c1b1a'
  on-tertiary-container: '#868382'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#d1e8dd'
  secondary-fixed-dim: '#b5ccc1'
  on-secondary-fixed: '#0b1f18'
  on-secondary-fixed-variant: '#374b43'
  tertiary-fixed: '#e6e2df'
  tertiary-fixed-dim: '#cac6c4'
  on-tertiary-fixed: '#1c1b1a'
  on-tertiary-fixed-variant: '#484645'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  display-lg:
    fontFamily: Lexend
    fontSize: 48px
    fontWeight: '300'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Lexend
    fontSize: 36px
    fontWeight: '300'
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Lexend
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Lexend
    fontSize: 24px
    fontWeight: '400'
    lineHeight: 32px
  body-lg:
    fontFamily: Lexend
    fontSize: 18px
    fontWeight: '300'
    lineHeight: 28px
  body-md:
    fontFamily: Lexend
    fontSize: 16px
    fontWeight: '300'
    lineHeight: 24px
  label-caps:
    fontFamily: Lexend
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
  button:
    fontFamily: Lexend
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system is built on a foundation of **Minimalist Editorial E-commerce**. It targets professionals seeking physical relief and improved work-life quality through curated ergonomic tools. The visual language emphasizes calmness, physical alignment, and premium restraint. 

The aesthetic draws from the "quiet luxury" of high-end wellness tech—blending the precision of performance hardware with the softness of a health-conscious lifestyle. It prioritizes high whitespace to reduce cognitive load, mirroring the physical relief the products provide. The emotional response is one of immediate professional trust and an aspirational sense of "ordered calm."

## Colors
The palette is centered on a "Paper & Stone" philosophy. The primary background is a warm, breathable off-white (#F9F7F2) that feels more organic and premium than stark white. 

- **Primary (Matte Black):** Used for critical branding, primary CTAs, and heavy structural elements. It provides the "anchor" for the lightweight design.
- **Secondary (Sage Green):** A soft, natural accent used sparingly for secondary actions, highlights, or "relief-oriented" messaging. 
- **Typography:** Headlines utilize the Matte Black for authority, while body text uses a slightly softened Dark Grey (#4A4A4A) to ensure long-form readability without the harsh contrast of pure black on cream.

## Typography
This design system utilizes **Lexend** exclusively. While originally designed for readability, its geometric clarity and open counters provide the modern, thin, and professional look required for an ergonomic brand.

- **Weight Strategy:** Use Light (300) for large displays and body text to evoke a sense of lightness and "air." Use Regular (400) for headlines and Medium (500) for functional labels and buttons.
- **Editorial Pace:** Large headlines should use negative letter-spacing to appear more like a high-end magazine. Secondary labels should use wide tracking (letter-spacing) and uppercase styling to provide a technical, "product-spec" feel without using jargon.

## Layout & Spacing
The layout follows a **Fluid Grid with Generous Margins**. It prioritizes a "Center-Stage" approach where products are surrounded by significant whitespace to emphasize their form.

- **Grid:** A 12-column grid on desktop with 24px gutters. Product galleries should utilize staggered heights or offset grids to maintain an editorial feel.
- **Rhythm:** Vertical spacing between sections (section-gap) is intentionally large (120px) to force a slower, more deliberate scrolling experience, reflecting a "calming" brand tone.
- **Mobile:** Transition to a 4-column grid with tight margins (20px) but maintain the vertical section gaps to preserve the minimalist hierarchy.

## Elevation & Depth
The design system avoids traditional shadows to maintain a flat, modern editorial look. Depth is conveyed through **Tonal Layering and Sharp Outlines**.

- **Surface Tiers:** Use subtle variations of the background color (e.g., a slightly darker beige or pure white) to define "containers" like cards or flyout menus.
- **Ghost Borders:** Elements like input fields or secondary cards use 1px solid borders in a very light neutral (e.g., 10% opacity of Matte Black) rather than shadows.
- **Interactions:** Upon hover, buttons may gain a slight "lift" through a solid offset border (Brutalist-lite) or a subtle color shift, but never a soft blur shadow.

## Shapes
The shape language is **Soft (0.25rem)**. This provides a "human-centric" feel—avoiding the clinical sharpness of 0px corners while staying more professional and "engineered" than high-radius pill shapes.

- **Small Components:** Checkboxes and small tags use the base 4px (0.25rem) radius.
- **Large Components:** Product cards and main image containers can scale to `rounded-lg` (8px) to soften the overall visual weight of high-resolution photography.
- **Icons:** Use thin-stroke (1.5px or 2px) linear icons with slightly rounded caps to match the typography.

## Components
- **Primary Buttons:** Solid Matte Black with white Lexend Medium text. Square or 4px rounded corners. No gradients.
- **Secondary Buttons:** Transparent background with a 1px Matte Black border (Ghost style). 
- **Product Cards:** No borders or shadows by default. Content is separated by whitespace. On hover, the image may subtly scale or a "Quick Add" button may appear in the accent Sage Green.
- **Input Fields:** Minimalist design with only a bottom border or a very faint 4px rounded perimeter. Labels should be small, all-caps, and positioned above the field.
- **Chips/Filters:** Use Sage Green for "active" states to signify health and selection, with Matte Black text.
- **Lists:** Clean, horizontal dividers (1px, low-opacity) with significant padding between items to ensure the "no jargon, clear info" focus.
- **Imagery:** Photography is the most critical component. All products must be shot on light, neutral backgrounds with natural, soft-directional lighting. Avoid lifestyle clutter; focus on "organized zen."