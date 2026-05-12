---
name: Nexora
colors:
  surface: '#f8f9fb'
  surface-dim: '#d9dadc'
  surface-bright: '#f8f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f6'
  surface-container: '#edeef0'
  surface-container-high: '#e7e8ea'
  surface-container-highest: '#e1e2e4'
  on-surface: '#191c1e'
  on-surface-variant: '#434654'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f3'
  outline: '#737685'
  outline-variant: '#c3c6d6'
  surface-tint: '#0c56d0'
  primary: '#003d9b'
  on-primary: '#ffffff'
  primary-container: '#0052cc'
  on-primary-container: '#c4d2ff'
  inverse-primary: '#b2c5ff'
  secondary: '#285ab9'
  on-secondary: '#ffffff'
  secondary-container: '#709bfe'
  on-secondary-container: '#003179'
  tertiary: '#7b2600'
  on-tertiary: '#ffffff'
  tertiary-container: '#a33500'
  on-tertiary-container: '#ffc6b2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b2c5ff'
  on-primary-fixed: '#001848'
  on-primary-fixed-variant: '#0040a2'
  secondary-fixed: '#d9e2ff'
  secondary-fixed-dim: '#b1c6ff'
  on-secondary-fixed: '#001946'
  on-secondary-fixed-variant: '#00419d'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#ffb59b'
  on-tertiary-fixed: '#380d00'
  on-tertiary-fixed-variant: '#812800'
  background: '#f8f9fb'
  on-background: '#191c1e'
  surface-variant: '#e1e2e4'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 60px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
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
  unit: 4px
  container-max-width: 1440px
  gutter: 24px
  margin-desktop: 32px
  margin-tablet: 24px
  margin-mobile: 16px
---

## Brand & Style

This design system is built on a **Modern Corporate** aesthetic, prioritizing clarity, efficiency, and trust. It targets sales professionals and growth teams who require a high-performance workspace that feels sophisticated yet lightweight. 

The visual narrative centers on "Precision Intelligence"—using ample whitespace to reduce cognitive load and leveraging vibrant blue accents to guide the user's eye toward key conversion actions. The style is strictly light-mode, utilizing a layered approach where information lives on distinct elevations to create a sense of organized depth. Every interaction should feel snappy and intentional, avoiding unnecessary decorative flourishes in favor of functional minimalism.

## Colors

The palette is anchored by a deep **Primary Blue (#0052CC)**, representing reliability and intelligence. A darker **Secondary Blue (#0747A6)** is reserved for hover states and high-contrast navigation elements.

- **Backgrounds:** Use pure white (#FFFFFF) for the primary canvas. Use the Neutral shade (#F4F5F7) for subtle section grouping and sidebar backgrounds.
- **Typography:** Text uses a scale of deep navy-greys rather than pure black to maintain a premium SaaS feel while ensuring WCAG AA accessibility.
- **Accents:** Semantic colors (Success, Warning, Error) are used sparingly for status indicators and data visualizations, keeping the overall interface clean and blue-dominant.

## Typography

The design system exclusively utilizes **Inter**, a typeface designed for user interfaces. The hierarchy is established through weight and color rather than excessive size shifts.

- **Hierarchy:** Use `headline-md` for page titles and `body-md` for standard dashboard data. 
- **Readability:** For data-heavy tables, prefer `body-sm` to maximize information density without sacrificing legibility.
- **Labels:** Use `label-md` with subtle letter spacing for section headers in sidebars and form categories to create a clear architectural distinction.
- **Mobile:** Downscale `display-lg` to `headline-lg` on mobile devices to prevent text overflow.

## Layout & Spacing

The design system employs a **12-column fluid grid** for desktop and a **4-column fluid grid** for mobile. The spacing rhythm is based on a 4px baseline unit.

- **Desktop:** A fixed-width sidebar (260px) sits to the left, with the main content area expanding to fill the remainder of the viewport up to 1440px. 
- **Padding:** Use 24px (6 units) for standard card padding and 32px (8 units) for page-level margins.
- **Reflow:** On tablet, the sidebar collapses into an icon-only rail or a hamburger menu. On mobile, the navigation transitions to a bottom bar for thumb-friendly reachability.

## Elevation & Depth

This system uses **Ambient Shadows** to define the z-axis. Surfaces are tiered to indicate hierarchy and interactivity:

1.  **Level 0 (Flat):** The main background (#FFFFFF).
2.  **Level 1 (Subtle):** Sidebar and secondary containers. Use a 1px border (#EBECF0) instead of a shadow.
3.  **Level 2 (Raised):** Standard dashboard cards. Shadow: `0 2px 8px rgba(0, 0, 0, 0.05)`.
4.  **Level 3 (Overlay):** Modals, dropdowns, and tooltips. Shadow: `0 8px 24px rgba(0, 0, 0, 0.12)`.

Transitions between levels should be handled with a 200ms ease-in-out duration. Avoid heavy blurs; keep shadows crisp and tight to maintain the professional, lightweight vibe.

## Shapes

The shape language is defined by **Rounded (8px-12px)** corners, which soften the professional aesthetic and make the platform feel modern and accessible.

- **Small Components (Buttons, Inputs):** Use 8px (rounded-md) for a precise, clickable look.
- **Large Components (Cards, Modals):** Use 12px (rounded-lg) to create a soft frame for content.
- **Indicators (Avatars, Status Badges):** Use full-circle (pill) rounding for quick visual identification.

## Components

- **Buttons:** Primary buttons use the #0052CC background with white text. Secondary buttons use a transparent background with a 1px #DFE1E6 border. Hover states should darken the background color by 10%.
- **Input Fields:** Professional styling with a 1px border (#DFE1E6). On focus, the border changes to #0052CC with a 2px soft blue outer glow (halo).
- **Cards:** White background, 12px corner radius, and Level 2 elevation. Cards should contain a distinct header area with a light grey bottom border.
- **Chips/Badges:** Used for lead status (e.g., "New", "Contacted"). High-saturation background at 10% opacity with 100% opacity text in the same color.
- **Sidebar:** A clean, vertical navigation system using #F4F5F7. Active links should be indicated by a 4px vertical "pill" on the left edge and a subtle text color shift to the primary blue.
- **Data Tables:** Borderless rows with 1px horizontal dividers (#EBECF0). Use zebra striping on hover to help users track information across wide screens.