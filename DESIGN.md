---
name: Kinetic Habitat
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
  on-surface-variant: '#504533'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#837560'
  outline-variant: '#d5c4ac'
  surface-tint: '#7c5800'
  primary: '#7c5800'
  on-primary: '#ffffff'
  primary-container: '#fdb813'
  on-primary-container: '#6b4b00'
  inverse-primary: '#ffbb1e'
  secondary: '#bb0023'
  on-secondary: '#ffffff'
  secondary-container: '#e02737'
  on-secondary-container: '#fffbff'
  tertiary: '#5f5e5e'
  on-tertiary: '#ffffff'
  tertiary-container: '#c6c3c3'
  on-tertiary-container: '#515050'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdea7'
  primary-fixed-dim: '#ffbb1e'
  on-primary-fixed: '#271900'
  on-primary-fixed-variant: '#5e4200'
  secondary-fixed: '#ffdad8'
  secondary-fixed-dim: '#ffb3b0'
  on-secondary-fixed: '#410006'
  on-secondary-fixed-variant: '#930019'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474646'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  hive-yellow: '#FDB813'
  impact-red: '#EF3340'
  ink-black: '#121212'
  canvas-white: '#FFFFFF'
  muted-gray: '#6C757D'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Plus Jakarta Sans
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
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-xs:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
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
  gutter: 24px
  margin-mobile: 16px
  container-max: 1200px
---

## Brand & Style

The design system is built on the pillars of "Vibrant Modernism." It balances the high-energy, national identity of its color palette with a clean, sophisticated architectural layout. The personality is professional yet accessible—avoiding the cold sterility of traditional corporate real estate in favor of an inviting, community-focused "hive" energy.

The aesthetic utilizes **Corporate Modern** structures as a foundation but injects **High-Contrast** elements to guide the user's eye toward key actions. It aims to evoke a sense of security and speed, ensuring users feel they are navigating a premium, high-tech marketplace that understands the local pulse.

## Colors

The palette is derived from the bold visual identity of the region, emphasizing warmth and urgency.

- **Primary (Hive Yellow):** Used for primary call-to-actions, progress indicators, and brand-defining accents. It symbolizes energy and optimism.
- **Secondary (Impact Red):** Reserved for high-priority alerts, "New" listing badges, and price drops. It should be used sparingly to maintain its psychological impact.
- **Tertiary (Ink Black):** Provides the structural grounding. Used for typography, borders, and dark-themed components to ensure a premium feel.
- **Neutral:** A range of soft grays and off-whites are used to create depth and separation without cluttering the visual field.

## Typography

This design system employs a dual-font strategy to balance character with utility. 

**Plus Jakarta Sans** is the display face. Its geometric yet friendly curves make property titles and marketing copy feel modern and high-end. **Inter** is the workhorse for UI elements and body text, chosen for its exceptional legibility at small sizes—crucial for property specifications and legal disclaimers.

Headlines should utilize tighter letter-spacing and heavier weights to command attention, while body text maintains generous line-heights to ensure readability during long browsing sessions.

## Layout & Spacing

The layout is governed by an **8px grid system**, ensuring mathematical harmony across all components. 

- **Desktop:** A 12-column fixed grid with a 1200px max-width container. Gutters are set to 24px to provide ample breathing room between listing cards.
- **Mobile:** A fluid 4-column grid with 16px side margins. 
- **Rhythm:** Vertical rhythm is strictly enforced in increments of 8px. Use `lg` (48px) spacing between major sections and `md` (24px) for internal component spacing.

Reflow rules: On tablet and mobile, property filters transition from a sidebar to a bottom-sheet or hidden drawer to prioritize the visual real estate for property imagery.

## Elevation & Depth

To maintain a "trustworthy" feel, the design system avoids trendy, overly-transparent effects in favor of **Tonal Layers** and **Ambient Shadows**.

- **Level 0 (Floor):** The main background (`#FFFFFF` or `#F8F9FA`).
- **Level 1 (Cards):** Subsurface components with a very soft, diffused shadow (15% opacity Ink Black, 12px blur, 4px Y-offset).
- **Level 2 (Navigation/Floating):** Higher elevation with a more pronounced shadow to indicate it sits above the content.
- **Level 3 (Modals):** Maximum depth with a dimmed backdrop overlay (40% opacity Ink Black) to focus user attention.

Depth is also communicated through "Surface Tiers"—using subtle gray fills for input fields to distinguish them from the white card background.

## Shapes

The shape language is "Professional-Soft." We use a **Rounded** (0.5rem / 8px) base to soften the industrial nature of real estate data.

- **Buttons & Inputs:** 8px radius for a modern, tactile feel.
- **Cards & Containers:** 16px radius (`rounded-lg`) to enclose property photos gracefully.
- **Avatars & Status Badges:** Fully circular (pill-shaped) to distinguish human elements and temporary states from structural UI.

Avoid sharp 0px corners, as they appear too aggressive for a consumer-facing platform.

## Components

### Buttons
- **Primary:** Hive Yellow background with Ink Black text. No border. High-contrast and impossible to miss.
- **Secondary:** Ink Black background with Canvas White text. Used for secondary actions like "Save Search."
- **Ghost:** Transparent background with an Ink Black border. Used for "View More" or less critical navigation.

### Cards
Property cards are the core of the experience. They must feature a 16px corner radius, a subtle Level 1 shadow, and a "Heart" icon overlay in the top right for favoriting. Use a secondary "Impact Red" badge for status markers like "SOLD" or "HOT DEAL."

### Input Fields
Inputs should be large (48px height minimum) with an 8px radius. Use a 2px Hive Yellow border on focus to provide clear visual feedback.

### Chips/Badges
Use small, pill-shaped chips for property tags (e.g., "3 Bed," "2 Bath"). These should use a light gray background with Ink Black text to avoid competing with the Primary CTA buttons.

### Navigation
The top navigation bar should be sticky, utilizing a Level 2 elevation when the user scrolls to maintain a clear sense of orientation.