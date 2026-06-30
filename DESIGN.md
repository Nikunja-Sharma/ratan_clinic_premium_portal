---
name: Ratan Health Systems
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
  on-surface-variant: '#434655'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#005e6e'
  on-tertiary: '#ffffff'
  tertiary-container: '#00788c'
  on-tertiary-container: '#d7f6ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#acedff'
  tertiary-fixed-dim: '#4cd7f6'
  on-tertiary-fixed: '#001f26'
  on-tertiary-fixed-variant: '#004e5c'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Manrope
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Manrope
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 80px
---

## Brand & Style
The design system is rooted in a philosophy of "Empathetic Precision." It balances the clinical authority required by a premium healthcare provider with a warm, human-centric interface. The target audience includes discerning patients seeking high-end medical care and practitioners who require efficient, focused tools.

The visual style is **Minimalist-Modern with Tactile Depth**. It draws inspiration from high-end consumer technology—blending expansive whitespace, precise typography, and subtle glassmorphic layers. The emotional response should be one of immediate calm, absolute trust, and clarity. Every interaction must feel intentional, avoiding clutter to reduce cognitive load during health-related decision-making.

## Colors
The palette is engineered for clinical clarity and premium aesthetics. The **Primary Medical Blue** is slightly deepened from standard hex codes to ensure high accessibility and a more "established" feel. **Emerald** is reserved strictly for health-positive indicators, success states, and recovery metrics. **Soft Cyan** acts as a secondary accent for interactive decorative elements or instructional highlights.

The background strategy utilizes "Zonal Whites." Pure `#FFFFFF` is used for primary cards and content surfaces to suggest cleanliness, while `#F8FAFC` and `#F1F5F9` create structural separation without the need for heavy borders.

## Typography
This design system utilizes a dual-font strategy. **Manrope** is used for headings to provide a modern, geometric, yet friendly personality. **Inter** is utilized for all body copy and UI labels due to its exceptional legibility in data-heavy clinical contexts.

Headings should be set with tighter letter spacing to maintain a "confident" look. Body text uses generous line-height (1.5x minimum) to ensure medical information is easy to scan and digest.

## Layout & Spacing
The layout follows a strict **8px grid system**. Luxury is communicated through "generous breathing room"—whitespace is treated as a functional element to prevent the UI from feeling "crowded" or stressful.

A **12-column fluid grid** is used for desktop (max-width 1440px), transitioning to a **4-column grid** for mobile. Vertical rhythm is maintained by using multiples of 8px for all padding and margins. Container padding should never drop below 24px on desktop to maintain the premium feel.

## Elevation & Depth
Depth is created using **Ambient Shadows** rather than lines. Shadows should be multi-layered: a sharp, low-opacity "stroke" shadow to define the edge, and a very large, soft, diffused "ambient" shadow to lift the element.

- **Level 1 (Cards/Inputs):** 0px 4px 20px rgba(0, 0, 0, 0.03)
- **Level 2 (Dropdowns/Modals):** 0px 10px 40px rgba(0, 0, 0, 0.08)
- **Level 3 (System Overlays):** 0px 20px 60px rgba(0, 0, 0, 0.12)

Use backdrop blurs (20px) on navigation bars and modal overlays to maintain a sense of context and "glass-like" premium quality.

## Shapes
The shape language is characterized by "Large-Scale Softness." While the system is categorized as `Rounded` (Level 2), it utilizes specific overrides for high-impact elements. 

- **Cards:** 20px radius provides a soft, approachable container for health data.
- **Buttons/Inputs:** 16px radius creates a modern, squircle-like appearance that feels comfortable to touch.
- **Media/Images:** 24px radius is applied to patient photos and facility imagery to evoke a "high-end gallery" aesthetic.

## Components
### Buttons
Buttons use a semi-bold Inter weight. Primary buttons are solid Medical Blue with white text. Secondary buttons use a subtle ghost style with a `#F1F5F9` background and Primary Blue text.

### Inputs
Fields use a 16px radius and a 1px border in `#E2E8F0`. On focus, the border transitions to Primary Blue with a 4px soft glow (shadow). Labels are always positioned above the field in `label-md` style.

### Cards
All cards must have a white background and the Level 1 shadow. Padding inside cards is a standard 24px or 32px. No borders should be used on cards; elevation alone defines the boundary.

### Charts & Data
Use the Primary Blue for main data lines and the Secondary Emerald for target ranges or positive trends. Use rounded caps on all line charts and bar graphs to match the shape language of the UI.

### Motion
Transitions use a `cubic-bezier(0.4, 0, 0.2, 1)` timing function. Elements should "float" into place with a subtle 10px Y-axis offset and an opacity fade over 300ms.