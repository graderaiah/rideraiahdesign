---
name: RIDERaiah
colors:
  surface: '#00170f'
  surface-dim: '#00170f'
  surface-bright: '#004231'
  surface-container-lowest: '#00120b'
  surface-container-low: '#002117'
  surface-container: '#00251a'
  surface-container-high: '#003123'
  surface-container-highest: '#003d2d'
  on-surface: '#b0f0d6'
  on-surface-variant: '#bbcabf'
  inverse-surface: '#b0f0d6'
  inverse-on-surface: '#003829'
  outline: '#86948a'
  outline-variant: '#3c4a42'
  surface-tint: '#4edea3'
  primary: '#4edea3'
  on-primary: '#003824'
  primary-container: '#10b981'
  on-primary-container: '#00422b'
  inverse-primary: '#006c49'
  secondary: '#a8cfbc'
  on-secondary: '#113729'
  secondary-container: '#294e3f'
  on-secondary-container: '#96beab'
  tertiary: '#68dba9'
  on-tertiary: '#003825'
  tertiary-container: '#3eb686'
  on-tertiary-container: '#00422c'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#6ffbbe'
  primary-fixed-dim: '#4edea3'
  on-primary-fixed: '#002113'
  on-primary-fixed-variant: '#005236'
  secondary-fixed: '#c3ecd7'
  secondary-fixed-dim: '#a8cfbc'
  on-secondary-fixed: '#002115'
  on-secondary-fixed-variant: '#294e3f'
  tertiary-fixed: '#85f8c4'
  tertiary-fixed-dim: '#68dba9'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#005137'
  background: '#00170f'
  on-background: '#b0f0d6'
  surface-variant: '#003d2d'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  title-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  status-number:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin: 20px
---

## Brand & Style
The design system is engineered for high-performance communication in high-velocity environments. It targets motorcyclists and extreme sports enthusiasts who require immediate, glanceable information while operating vehicles. 

The aesthetic is **Modern High-Tech**, blending a deep, immersive dark mode with precision-engineered accents. It utilizes a **Glassmorphic-Industrial** hybrid style: surfaces feel like smoked visor glass, while interactions are defined by vibrant, "active-phosphor" glows that mimic head-up displays (HUD). The emotional response should be one of reliability, technical edge, and focus.

## Colors
The palette is a "Family of Green," optimized for dark-environment legibility and reduced eye strain.
- **Primary (#10B981):** A vibrant Emerald used for active states, primary actions, and "Connected" statuses.
- **Background (#022C22):** An ultra-deep forest green that provides better contrast than pure black for outdoor glare.
- **Surface (#064E3B):** Used for cards and containers to create subtle depth.
- **Secondary/Mint (#D1FAE5):** Reserved for low-emphasis interactive elements and secondary text to maintain a monochromatic, high-tech feel.
- **Accent Glows:** Primary colors should be applied with 20-40% opacity shadows to simulate light emission.

## Typography
The typography system prioritizes "glanceability." 
- **Headlines:** Use **Montserrat** for its geometric, bold character. It provides an authoritative, technical look for speeds and channel names.
- **Body & Controls:** Use **Inter** for its exceptional readability at small sizes and high-contrast settings.
- **Scale:** Sizes are slightly oversized compared to standard mobile apps to account for device vibration and arm's-length viewing on bike mounts.

## Layout & Spacing
This design system uses a **Fluid Grid** model optimized for thumb-reach and gloved interactions.
- **Safe Zones:** 20px horizontal margins ensure content is not clipped by rugged phone cases.
- **Touch Targets:** Minimum height for any interactive element is 56px to accommodate riders wearing gloves.
- **Vertical Rhythm:** A strict 4px baseline grid ensures alignment of status indicators and text.
- **Mobile-First:** Layouts stack vertically with a focus on "one-tap" access to intercom toggles.

## Elevation & Depth
Depth is conveyed through **Tonal Layering** and **Active Glows** rather than traditional shadows.
- **Level 0 (Background):** Deepest green (#022C22).
- **Level 1 (Cards):** Surface green (#064E3B) with a subtle 1px border of #10B981 at 10% opacity.
- **Level 2 (Active Elements):** Primary emerald with a 15px outer glow (shadowBlur) of the same color at 30% opacity.
- **Backdrop Blurs:** High-priority overlays (like volume mixers) use a 20px blur on a semi-transparent surface to maintain context of the road map or rider list behind them.

## Shapes
The design system utilizes **Rounded-2XL (1rem/16px)** as the standard for all containers and buttons. 
- **Progress Bars & Sliders:** Use pill-shapes (full rounded) to denote fluid motion and volume levels.
- **Status Indicators:** Small circular dots with a pulse animation for active voice channels.
- **Icons:** Use 2px stroke weight with rounded caps to match the typography's soft-geometric nature.

## Components
- **Primary Action Button:** Full-width, #10B981 background, black text (Inter Bold). Apply a 20% glow of the primary color.
- **Rider Card:** Surface color (#064E3B) with a 2xl radius. Displays rider name, signal strength (icon), and a "Mute" toggle.
- **Intercom PTT (Push-To-Talk):** A large, circular central button with a pulsing emerald ring when the mic is hot.
- **Status Chips:** Small, high-contrast badges (e.g., "GPS FIXED" in mint text on a dark green base).
- **Input Fields:** Darker than the surface color, 2px emerald border only when focused.
- **Voice Visualizer:** A thin wave-form at the bottom of the active call screen using the primary emerald color to indicate audio input.