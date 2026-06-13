---
name: Merchant Core
colors:
  surface: '#f8f9ff'
  surface-dim: '#d1dbec'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eef4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dfe9fa'
  surface-container-highest: '#d9e3f4'
  on-surface: '#121c28'
  on-surface-variant: '#444653'
  inverse-surface: '#27313e'
  inverse-on-surface: '#eaf1ff'
  outline: '#757684'
  outline-variant: '#c4c5d5'
  surface-tint: '#3755c3'
  primary: '#00288e'
  on-primary: '#ffffff'
  primary-container: '#1e40af'
  on-primary-container: '#a8b8ff'
  inverse-primary: '#b8c4ff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#323536'
  on-tertiary: '#ffffff'
  tertiary-container: '#494b4c'
  on-tertiary-container: '#b9bbbc'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b8c4ff'
  on-primary-fixed: '#001453'
  on-primary-fixed-variant: '#173bab'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#f8f9ff'
  on-background: '#121c28'
  surface-variant: '#d9e3f4'
typography:
  h1:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: '0'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  button:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style

The brand identity focuses on reliability, growth, and clarity. This design system is tailored for local business owners who require a tool that feels like a dependable partner rather than a complex piece of software. The emotional goal is to reduce cognitive load and provide a sense of "being in control" of one's business.

The visual style is **Corporate / Modern**, characterized by a highly organized structure, intentional use of whitespace, and a balanced composition. It avoids unnecessary flourishes, prioritizing functional clarity and high legibility to ensure that even users with limited technical experience can navigate the system intuitively.

## Colors

The palette is anchored by a deep **Professional Blue** (Primary) to evoke stability and trust. This is complemented by a vibrant **Success Green** (Secondary), reserved specifically for positive financial indicators, completed sales, and growth metrics. 

The background utilizes a very light grey to define different functional areas without the harshness of pure white. Text is rendered in a dark slate grey rather than pure black to maintain a softer, more professional reading experience.

## Typography

This design system utilizes **Inter** for its exceptional legibility and systematic feel. The type hierarchy is strictly defined to help users distinguish between navigation, data entry, and analytical insights at a glance.

- **Headlines:** Bold and tight-set for clear section identification.
- **Body:** Open line-heights (1.5) to ensure readability during long periods of inventory management.
- **Labels:** Small, uppercase labels are used for table headers and secondary metadata to create a clear visual distinction from primary data.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a maximum container width of 1280px to prevent lines of data from becoming too long on wide monitors. It uses an 8px spacing scale to maintain mathematical harmony between elements.

- **Margins:** Use 24px (lg) or 32px (xl) for page gutters to give the UI a premium, breathable feel.
- **Tables:** Rows should have generous vertical padding (16px) to improve scanability.
- **Density:** Use a "comfortable" density by default, with a "compact" toggle for high-volume inventory screens.

## Elevation & Depth

This design system uses **Tonal Layers** combined with very soft **Ambient Shadows** to define the z-axis. 

- **Level 0 (Background):** Light grey (#F9FAFB) creates the canvas.
- **Level 1 (Cards/Tables):** Pure white surfaces with a subtle 1px border (#E5E7EB) and a faint shadow (0px 1px 3px rgba(0,0,0,0.05)).
- **Level 2 (Popovers/Dropdowns):** Pure white with a more pronounced shadow (0px 10px 15px rgba(0,0,0,0.1)) to signify interaction.

Depth is used sparingly to keep the interface feeling flat, modern, and fast.

## Shapes

The design system adopts a **Rounded** (0.5rem) shape language. This softens the "industrial" feel of management software, making the product more approachable and modern.

- **Standard Elements:** 8px (0.5rem) radius for buttons, input fields, and small cards.
- **Large Containers:** 16px (1rem) radius for main dashboard widgets and modal windows.
- **Tags/Status:** Fully rounded (pill) shapes are used for status badges (e.g., "Paid", "Pending") to differentiate them from interactive buttons.

## Components

### Buttons
- **Primary:** Solid blue with white text. High contrast for "Add Product" or "Save."
- **Secondary:** White background with blue border. Used for "Cancel" or "Edit."
- **Success:** Solid green. Used exclusively for "Complete Sale" or "Print Receipt."

### Data Tables
- Header rows must have a subtle grey background with uppercase labels.
- Last column for "Actions" should use icon-only buttons to reduce visual clutter.
- Hover states on rows are mandatory to help the user track information horizontally.

### Metric Cards
- Large H2 typography for the primary value.
- Small sparkline or percentage indicator in the top right corner.
- Consistent padding (24px) on all sides.

### Form Fields
- Labels are always positioned above the input.
- Focus states use a 2px blue ring for accessibility.
- Placeholder text must be significantly lighter than the input value.

### Additional Components
- **Empty State Illustrators:** Simple, monochromatic icons used when no data is present to guide the user toward their first action.
- **Status Pills:** Color-coded (Green for Success, Red for Alert, Yellow for Warning) with low-opacity backgrounds and high-contrast text.