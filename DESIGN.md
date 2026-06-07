---
name: Monolith Security
colors:
  surface: '#141313'
  surface-dim: '#141313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353434'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b4b4'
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
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#141313'
  on-background: '#e5e2e1'
  surface-variant: '#353434'
typography:
  hero-title:
    fontFamily: Readex Pro
    fontSize: 80px
    fontWeight: '700'
    lineHeight: '0.95'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Readex Pro
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Readex Pro
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Readex Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Readex Pro
    fontSize: 16px
    fontWeight: '300'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-sm:
    fontFamily: Readex Pro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  section-gap: 120px
  unit: 8px
---

## Brand & Style
The design system is anchored in a philosophy of **Secure Minimalism**. It targets enterprise CTOs and security engineers who value precision, clarity, and uncompromising stability. The aesthetic is high-end and technical, evoking a sense of "digital vault" through deep blacks and stark white typography.

The visual direction avoids unnecessary decorative elements, opting instead for structural integrity and high-contrast layouts. It blends **Modern Corporate** efficiency with **Minimalist** restraint, ensuring that data density never compromises the user's feeling of control and safety.

## Colors
This design system utilizes a restricted, high-impact palette to emphasize security and focus. 

- **Primary Background:** Absolute black (#000000) serves as the canvas, reducing eye strain and creating a premium "infinite depth" feel.
- **Primary Text:** Pure white (#ffffff) ensures maximum legibility and a sharp, modern edge.
- **Accents:** Neutral-900 (#171717) is used for container backgrounds, borders, and subtle UI separations to provide depth without breaking the dark aesthetic.
- **Functional White:** Used sparingly for primary actions and critical highlights to draw immediate attention against the dark void.

## Typography
The typography is centered on **Readex Pro**, a geometric sans-serif that balances technical precision with high readability. 

The `hero-title` is the hallmark of the design system, utilizing an aggressive negative letter-spacing and a compressed line-height to create a "block-like" impact for marketing and key landing sections. 

Body text should maintain a lighter weight (300-400) to ensure the interface feels airy and sophisticated. For data-heavy views, staggered typography scales are used to create a clear hierarchy between metrics and descriptions.

## Layout & Spacing
The layout follows a **Fixed Grid** model for desktop to maintain a controlled, editorial feel. A 12-column grid is used with generous 24px gutters.

Large "section-gaps" (120px+) are encouraged between content blocks to emphasize the minimalist aesthetic. Elements should often be staggered—aligning some content to the left 4 columns and others to the right 6 columns—to create a dynamic, modern rhythm that feels more premium than standard centered stacks.

On mobile, the system collapses to a single column with 16px side margins, maintaining the staggered intent through varied vertical spacing.

## Elevation & Depth
This design system eschews traditional shadows in favor of **Low-contrast outlines** and **Tonal layering**. 

Depth is achieved by placing Neutral-900 surfaces on top of the Absolute Black background. To separate floating elements (like navbars or cards), a subtle 1px border of Neutral-900 or a very faint white stroke (10% opacity) is applied. 

For the most elevated components, a backdrop blur (frosted glass) effect can be applied to the Neutral-900 surface to maintain a sense of translucency and modern hardware design.

## Shapes
The shape language is strictly **Pill-shaped (Level 3)**. This provides a friendly but high-tech counterpoint to the sharp, high-contrast typography. 

All primary buttons, search bars, and navigation containers should utilize the `rounded-full` utility. This organic roundness suggests a polished, finished product—akin to modern hardware devices. Larger containers like cards should use a 2rem (32px) radius to maintain consistency with the pill-shaped theme without becoming fully circular.

## Components
- **Floating Navbar:** A pill-shaped container positioned at the top of the viewport. It should use a Neutral-900 background with a 1px border and a backdrop blur.
- **Buttons:** Fully rounded (`rounded-full`). The primary button is White with Black text. The secondary button is an outline (White 1px stroke) or Solid Neutral-900.
- **Input Fields:** Pill-shaped with a 1px Neutral-900 border. On focus, the border transitions to White.
- **Chips/Badges:** Small, fully rounded capsules used for status indicators (e.g., "Secure", "Encrypted"). Use uppercase `label-sm` typography.
- **Cards:** Use a Neutral-900 background with `rounded-xl` (1.5rem/24px) corners. No shadow; separation is achieved via the background color difference against the #000 canvas.
- **Data Tables:** Borderless design, using thin Neutral-900 horizontal dividers only.