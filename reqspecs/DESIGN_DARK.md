---
name: Technical Precision
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#5a403c'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#8e706b'
  outline-variant: '#e3beb8'
  surface-tint: '#b52619'
  primary: '#610000'
  on-primary: '#ffffff'
  primary-container: '#8b0000'
  on-primary-container: '#ff907f'
  inverse-primary: '#ffb4a8'
  secondary: '#5e5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2e2e2'
  on-secondary-container: '#646464'
  tertiary: '#2b2c2c'
  on-tertiary: '#ffffff'
  tertiary-container: '#424242'
  on-tertiary-container: '#afaeae'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#920703'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c6'
  on-secondary-fixed: '#1b1b1b'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#e3e2e2'
  tertiary-fixed-dim: '#c7c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#464747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  headline-xl:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  sidebar-width: 260px
  container-max: 1440px
  gutter: 24px
---

## Brand & Style
The design system is engineered for high-stakes software engineering environments, prioritizing clarity, authority, and technical rigor. The brand personality is uncompromising and professional, evoking the precision of a terminal interface balanced with the structure of modern enterprise software.

The visual direction follows a **High-Contrast / Modern** aesthetic. It utilizes deep blacks and stark whites to establish a clear hierarchy, with a saturated dark red used strategically as a functional "alert" or "active" state. The interface minimizes decorative flourishes in favor of information density and logical flow, ensuring that project managers and engineers can navigate complex data sets without visual fatigue.

## Colors
The palette is built on extreme tonal shifts to drive focus. 
- **Primary (#8B0000):** Reserved for primary actions, critical status indicators, and active navigational highlights.
- **Secondary (#000000):** Used for structural elements like the sidebar and top-level headers to ground the interface.
- **Tertiary (#808080):** Applied to secondary text, borders, and inactive states to provide a neutral middle ground.
- **Neutral (#FFFFFF):** The main workspace utilizes a clean, high-visibility neutral white to ensure text legibility and focus on content. 
- **Contrast Rules:** Components on black surfaces must use white text. Components on white surfaces must use black or dark red text.

## Typography
This design system uses **Geist** for its primary structural and body copy, chosen for its technical, developer-friendly geometry and exceptional legibility in dense layouts. **JetBrains Mono** is utilized for labels, metadata, and status indicators to reinforce the software engineering context.

Typography follows a strict hierarchy:
- Headlines use tight tracking and bold weights to anchor page sections.
- Body text prioritizes a comfortable line height for reading technical documentation.
- Monospaced labels are used for system-generated data, timestamps, and commit IDs.

## Layout & Spacing
The layout utilizes a **Fixed Grid** model for the main content area to maintain predictability in data visualization. 
- **Sidebar:** A fixed-width left navigation menu (260px) provides a consistent anchor.
- **Main Canvas:** A 12-column grid with 24px gutters. On desktop, the content is centered with a max-width of 1440px.
- **Rhythm:** A 4px baseline grid governs all internal component spacing to ensure mathematical alignment.
- **Mobile:** The sidebar collapses into a bottom-sheet or hamburger overlay, and margins reduce to 16px.

## Elevation & Depth
In alignment with the high-contrast professional style, this design system avoids soft ambient shadows. Instead, it uses **Bold Borders** and **Tonal Layers** to define depth.
- **Level 0 (Base):** Neutral white background (#FFFFFF).
- **Level 1 (Cards/Panels):** Defined by a 1px solid border (#E0E0E0 or #000000 for high emphasis).
- **Level 2 (Dropdowns/Modals):** A stark 4px black hard shadow (non-diffused) is used to indicate elements "floating" above the base layer, creating a "brutalist-lite" technical feel.
- **Dividers:** Use 1px #808080 for subtle separation and #000000 for primary section breaks.

## Shapes
The shape language is **Softened Precision**. To maintain a balance between technical structure and modern UI affordances, all UI elements—including buttons, input fields, and cards—utilize a subtle 4px (0.25rem) corner radius. This maintains the integrity of the grid while offering a more refined, professional aesthetic compared to purely sharp edges.

## Components
### Left Navigation Menu
- **Background:** #000000 (Secondary).
- **Text:** White, Geist 14px.
- **Active State:** #8B0000 (Primary) left-border (4px) with a subtle #FFFFFF10 background highlight.

### Top Bar & Breadcrumbs
- **Height:** 64px, White background, 1px bottom border (#000000).
- **Breadcrumbs:** JetBrains Mono 12px, uppercase. Current page is bold Black; parent links are Gray.

### KPI Cards
- **Border:** 2px solid #000000.
- **Corner Radius:** 4px.
- **Structure:** Label (top-left, JetBrains Mono), Large Value (center, Geist Bold), Trend Indicator (bottom-right).
- **Critical State:** If a KPI hits a threshold, the border changes to 2px #8B0000.

### List Items (Events/News)
- **Container:** 1px solid #E0E0E0 bottom border only.
- **News Item:** Date in JetBrains Mono 11px (Gray), Headline in Geist 14px (Black).
- **Interactions:** Hover state changes the background to a very light gray (#F5F5F5) and the headline text to #8B0000.

### Buttons
- **Primary:** Black background, White text, 4px radius, 1px solid #000000.
- **Destructive:** Dark Red background, White text, 4px radius.
- **Ghost:** No background, 1px solid #000000, Black text, 4px radius.

### Input Fields
- **Default:** 1px solid #808080, 4px softened corners.
- **Focus:** 2px solid #000000.
- **Label:** JetBrains Mono, 12px, positioned above the field.