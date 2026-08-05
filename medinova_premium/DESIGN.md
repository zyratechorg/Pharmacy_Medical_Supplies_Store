---
name: MediNova Premium
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#42474f'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#727780'
  outline-variant: '#c2c7d1'
  surface-tint: '#2d6197'
  primary: '#00355f'
  on-primary: '#ffffff'
  primary-container: '#0f4c81'
  on-primary-container: '#8ebdf9'
  inverse-primary: '#a0c9ff'
  secondary: '#006c47'
  on-secondary: '#ffffff'
  secondary-container: '#82f9be'
  on-secondary-container: '#00734c'
  tertiary: '#631b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#892900'
  on-tertiary-container: '#ffa385'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4ff'
  primary-fixed-dim: '#a0c9ff'
  on-primary-fixed: '#001c37'
  on-primary-fixed-variant: '#07497d'
  secondary-fixed: '#82f9be'
  secondary-fixed-dim: '#65dca4'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005235'
  tertiary-fixed: '#ffdbd0'
  tertiary-fixed-dim: '#ffb59d'
  on-tertiary-fixed: '#390c00'
  on-tertiary-fixed-variant: '#832600'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Poppins
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Poppins
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Poppins
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Poppins
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.5'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  glass-padding: 24px
  section-gap: 80px
---

## Brand & Style
The design system for MediNova Pharmacy embodies a "Precision Care" philosophy. It balances the clinical authority required for healthcare with a high-end, hospitality-inspired luxury aesthetic. 

The visual direction is **Modern Minimalist with Glassmorphic accents**. This approach utilizes heavy whitespace and a refined color palette to reduce cognitive load for patients, while employing translucent layers and soft blurs to create a sense of depth and technical sophistication. The emotional response should be one of calm, security, and effortless efficiency.

## Colors
The palette is rooted in "Classic Blue" (Primary) to establish trust and stability. The secondary green evokes health and vitality, while the accent orange is used sparingly for critical calls to action or notifications.

In Light Mode, the system uses a high-tint "Ice Blue" background to feel cleaner than pure white. Glassmorphic elements should utilize the `card_light` color at 70% opacity with a background blur. In Dark Mode, depth is achieved through layering `card_dark` over the `background_dark` base.

## Typography
The typography strategy pairs the geometric clarity of **Poppins** for headings with the high legibility of **Inter** for functional text. 

- Use **Display** styles for hero sections and health stats.
- Use **Headline** styles for page sections.
- **Inter** should be used for all instructional text, dosages, and form labels to ensure maximum accessibility and clarity. 
- Tighten letter spacing on larger headings to maintain a "premium" editorial feel.

## Layout & Spacing
The design system employs a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 

Luxury is communicated through generous "breathable" margins. Avoid cramped data displays. Use a base-8 spacing scale for all internal element padding. Glass containers should always have a minimum of 24px internal padding to maintain the "floating" aesthetic. For mobile, reduce section gaps but maintain the 16px safe area margin to ensure touch targets are reachable and content is not crowded.

## Elevation & Depth
This design system uses a multi-layered elevation model:

1.  **Base Layer:** The light/dark background color.
2.  **Surface Layer:** Standard cards with a very soft, diffused shadow (Blur: 30px, Y: 10px, Color: Primary at 5% opacity).
3.  **Glass Layer:** Translucent surfaces with a `backdrop-filter: blur(12px)`. These are used for navigation bars, floating action panels, and modal overlays.
4.  **Floating Layer:** High-elevation elements like dropdowns or active modals use a more pronounced shadow with a thin 1px border (`#FFFFFF` at 20% opacity) to simulate the edge of a glass pane.

## Shapes
The shape language is "Organic Geometric." We use a **Rounded (0.5rem base)** logic, but elevate key containers to **Large (1rem)** or **Extra Large (1.5rem)** for a softer, more modern medical feel.

- **Buttons:** Fully rounded (pill-shaped) for primary actions.
- **Cards:** 1.5rem (`rounded-xl`) corner radius.
- **Input Fields:** 0.75rem (`rounded-lg`) corner radius.
- **Chips/Badges:** Pill-shaped.

## Components

### Buttons
- **Primary:** Solid Primary color, pill-shaped, white text. Soft shadow on hover.
- **Secondary:** Transparent with a 2px Primary border.
- **Glass Action:** Translucent white background (20% opacity) with blur, used over high-contrast imagery.

### Cards
- Standard cards use the `card_light` or `card_dark` background with a subtle border-top (2px) in the primary color to denote premium status. 
- Use `rounded-xl` for all medication and pharmacy cards.

### Input Fields
- Inputs should be minimalist with a background color slightly darker/lighter than the page background. 
- Focus state: 2px Primary border and a soft glow shadow.

### Glass Navigation
- The top navigation bar must use the glassmorphic style (70% opacity + 12px blur) to allow the content to scroll underneath beautifully.

### Status Indicators
- Use small, circular dots or subtle pill-shaped chips. The color should be high-vibrancy (from the status variables) but set against a 10% opacity background of the same color for a "glow" effect.