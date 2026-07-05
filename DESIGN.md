---
name: Clinical Wellness Portfolio System
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#3d4947'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#6d7a77'
  outline-variant: '#bdc9c6'
  surface-tint: '#006a63'
  primary: '#006a63'
  on-primary: '#ffffff'
  primary-container: '#4db6ac'
  on-primary-container: '#00433f'
  inverse-primary: '#71d7cd'
  secondary: '#546067'
  on-secondary: '#ffffff'
  secondary-container: '#d7e4ec'
  on-secondary-container: '#5a666d'
  tertiary: '#516161'
  on-tertiary: '#ffffff'
  tertiary-container: '#98a9a8'
  on-tertiary-container: '#2e3e3e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#8ef4e9'
  primary-fixed-dim: '#71d7cd'
  on-primary-fixed: '#00201d'
  on-primary-fixed-variant: '#00504a'
  secondary-fixed: '#d7e4ec'
  secondary-fixed-dim: '#bbc8d0'
  on-secondary-fixed: '#111d23'
  on-secondary-fixed-variant: '#3c494f'
  tertiary-fixed: '#d4e6e5'
  tertiary-fixed-dim: '#b8cac9'
  on-tertiary-fixed: '#0e1e1e'
  on-tertiary-fixed-variant: '#3a4a49'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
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
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style

The brand personality is a harmonious blend of **medical authority** and **natural serenity**. It targets individuals seeking professional, evidence-based holistic health solutions. The emotional response should be one of immediate relief, trust, and clarity.

The design style is **Minimalist-Modern**. It leverages generous whitespace to reduce cognitive load, reflecting the clarity of mind found in Yoga. The aesthetic is "Clinical yet Welcoming," avoiding the coldness of traditional hospitals by using organic accents and soft depth, while maintaining the precision of a high-end medical practice.

## Colors

The palette is anchored in **soft neutrals** to create a quiet backdrop. 
- **Primary Teal (#4DB6AC):** Used for key actions and medical signifiers, representing vitality and nature.
- **Deep Slate (#263238):** Provides the necessary high contrast for typography, ensuring accessibility and a sense of grounded professionalism.
- **Mint Tint (#E0F2F1):** Utilized for subtle background washes or secondary button states to maintain a soft visual rhythm.
- **Surface Neutrals:** A range of off-whites and light grays are used to differentiate content sections without the harshness of pure black-on-white.

## Typography

This design system uses a dual-font strategy to balance character and utility. 
- **Headlines (Montserrat):** Geometric and confident. The high x-height and open apertures ensure readability while conveying modern medical focus.
- **Body & UI (Inter):** A systematic sans-serif designed for screen legibility. It provides a clean, clinical feel that doesn't distract from the message.

Large display type should be used sparingly to draw attention to core value propositions, while body text maintains a generous line height (1.6) to facilitate effortless reading of medical articles or service descriptions.

## Layout & Spacing

The layout follows a **Fixed Grid** model for the main content to ensure a structured, trustworthy presentation.
- **Grid:** A 12-column system with a 1200px maximum width.
- **Rhythm:** An 8px base unit governs all spatial relationships. 
- **Margins:** Desktop views should utilize 80px (xl) vertical spacing between major sections to emphasize the "Minimalist" aesthetic.
- **Mobile:** Breakpoints at 768px (Tablet) and 480px (Mobile). On mobile, the 12-column grid collapses to 1 column with 16px side margins.

## Elevation & Depth

To maintain a calm and "flat-plus" aesthetic, elevation is used selectively.
- **Low-Contrast Outlines:** Most containers use a 1px border (#E0E0E0) rather than heavy shadows.
- **Ambient Shadows:** Only used for interactive elements like cards or floating menus. Shadows should be highly diffused: `box-shadow: 0 4px 20px rgba(38, 50, 56, 0.05)`.
- **Surface Tiers:** Use the neutral background (#F8F9FA) for the page body and pure white (#FFFFFF) for cards and navigation to create a natural, layered hierarchy without visual noise.

## Shapes

The design system employs **Rounded (Level 2)** geometry. 
- **Standard Radius (0.5rem):** Applied to buttons, input fields, and small UI components. This softens the clinical edge, making the interface feel more approachable.
- **Large Radius (1rem):** Applied to content cards and modal containers to create a distinct, modern "containment" feel.
- **Pills:** Used exclusively for tags or chips (e.g., "Yoga," "Nutrition") to distinguish them from actionable buttons.

## Components

### Buttons
- **Primary:** Solid Teal (#4DB6AC) with white text. Bold weight. High-contrast.
- **Secondary:** Transparent with a 1px teal border. Subtle hover state with a 5% teal background tint.

### Cards
Cards are the primary vehicle for "Projects" or "Services." They feature white backgrounds, a 1px subtle border, and a soft ambient shadow on hover. Padding is generous (minimum 32px).

### Navigation
The navigation is **sticky** with a backdrop blur (glassmorphism) of 10px to maintain a sense of space while keeping controls accessible. The active state is indicated by a subtle teal underline or 2px left-border for mobile menus.

### Input Fields
Inputs should be clean, using a light gray border that transitions to teal on focus. Labels are consistently placed above the field in the `label-md` style for maximum clarity in medical forms.

### Chips/Tags
Small, pill-shaped elements with a light tertiary background (#E0F2F1) used to categorize different health practices or blog topics.