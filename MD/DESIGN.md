---
name: Blueprint Portfolio
colors:
  surface: '#fdf7f9'
  surface-dim: '#f0dfe4'
  surface-bright: '#fffbfc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf1f4'
  surface-container: '#f7e8ed'
  surface-container-high: '#f2dfe6'
  surface-container-highest: '#ecd5de'
  on-surface: '#2a121a'
  on-surface-variant: '#5b3a45'
  inverse-surface: '#362029'
  inverse-on-surface: '#fdf7f9'
  outline: '#9a7a85'
  outline-variant: '#e6cdd5'
  surface-tint: '#f7b8cb'
  primary: '#f7b8cb'
  on-primary: '#3a0f1f'
  primary-container: '#e59db4'
  on-primary-container: '#2a0a16'
  accent: '#b02a5b'
  inverse-primary: '#b02a5b'
  secondary: '#7a5560'
  on-secondary: '#ffffff'
  secondary-container: '#fbe0e8'
  on-secondary-container: '#5e3a45'
  tertiary: '#6a5058'
  on-tertiary: '#ffffff'
  tertiary-container: '#8a6a74'
  on-tertiary-container: '#ffe4ec'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e4'
  primary-fixed-dim: '#f7b8cb'
  on-primary-fixed: '#3d0a1e'
  on-primary-fixed-variant: '#8e1e48'
  secondary-fixed: '#fbe0e8'
  secondary-fixed-dim: '#f2c6d4'
  on-secondary-fixed: '#2a121a'
  on-secondary-fixed-variant: '#5e3a45'
  tertiary-fixed: '#f3dfe5'
  tertiary-fixed-dim: '#dcc0c9'
  on-tertiary-fixed: '#241319'
  on-tertiary-fixed-variant: '#544049'
  background: '#fdf7f9'
  on-background: '#2a121a'
  surface-variant: '#ecd5de'
typography:
  display-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 96px
    fontWeight: '800'
    lineHeight: 100px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  stats-number:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-x: 64px
  margin-x-mobile: 20px
  section-gap: 120px
  grid-unit: 40px
---

## Brand & Style
The design system embodies a **Modern Professional** aesthetic tailored for high-fidelity digital product design. It balances the precision of an architectural blueprint with the approachability of a contemporary SaaS product.

The visual narrative is defined by:
- **Structure & Precision:** A pervasive grid background suggests a methodical, systematic approach to design.
- **Dynamic Professionalism:** High-contrast typography and a soft rose accent create a warm yet trustworthy atmosphere.
- **Layered Clarity:** Use of large-scale background text ("ETHAN", "DESIGNER") adds depth and environmental storytelling without cluttering the functional UI layers.
- **Human-Centricity:** Large, high-quality photography and rounded UI elements soften the technical grid, making the professional expertise feel accessible.

## Colors
The palette is rooted in a "Soft Blush" theme, using a rose accent against a warm, rose-tinted canvas.

- **Primary (Blush Pink):** Used for filled actions and accents. Dark plum text keeps the soft pink readable.
- **Accent (Rose):** Used for text, icons, and borders that sit directly on light surfaces.
- **Secondary (Blush Tint):** Used for subtle background gradients, hover states, and light containers to maintain a soft, airy feel.
- **Tertiary (Ink Plum):** Reserved for primary headings and body text to ensure maximum legibility and a grounded feel.
- **Neutral/Surface:** A range of warm rose-tinted whites and light pinks used for card backgrounds and the technical grid lines.
- **Accents:** Occasional use of light rose-to-white gradients to create depth in the "hero" and "footer" sections.

## Typography
The system utilizes **Plus Jakarta Sans** exclusively to achieve a modern, geometric, yet friendly appearance. 

- **Display Text:** Large-scale headings use heavy weights and tight letter spacing to create a "bold" and confident presence.
- **Hierarchical Contrast:** "Sub-labels" (like "About Me" or "Service") use a medium weight with increased letter spacing and uppercase styling to act as section anchors.
- **Numerical Emphasis:** Stats and numbers are treated as visual elements, using the largest weights to showcase achievements effectively.
- **Readability:** Body copy is kept at a comfortable 18px for long-form content, ensuring the portfolio is as readable as it is visual.

## Layout & Spacing
The layout follows a **Fixed-Width Centered Grid** for desktop and a **Fluid Single-Column** for mobile.

- **The Blueprint Grid:** A background decorative grid is set to 40px units. Design elements often align their edges to these grid lines to reinforce the "designer" persona.
- **Section Breathing Room:** A generous 120px vertical gap is maintained between major sections to prevent visual fatigue and allow the large typography to shine.
- **Grid System:** A 12-column system is used for content organization. Cards in the "Services" section typically span 6 columns on desktop (2x2 grid) and 12 columns on mobile.
- **Margins:** Desktop layouts utilize a wide 64px horizontal margin to maintain a premium, high-end editorial feel.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Subtle Shadows** rather than heavy skeuomorphism.

- **Cards:** Use a solid white background against the light-grey grid, paired with a very soft, diffused low-opacity shadow (e.g., `0px 4px 20px rgba(0,0,0,0.04)`).
- **Glass Effects:** Subtle backdrop blurs are applied to the navigation bar when scrolling to maintain context while keeping the "clean" aesthetic.
- **Layered Text:** Large, semi-transparent background typography (10% opacity) sits behind foreground elements, creating a 3D environment within a 2D space.
- **Interactive Depth:** Buttons utilize a slight "lift" effect (increase in shadow spread) on hover to indicate tactility.

## Shapes
The shape language is **Softly Rounded**, balancing the rigid 90-degree angles of the background grid.

- **Standard Containers:** Content cards and service blocks use a `1rem` (16px) corner radius.
- **Interactive Elements:** Buttons and pills use a fully rounded "pill" shape to distinguish them from structural content.
- **Media:** Images and profile photos should follow the `1rem` radius to maintain a consistent visual rhythm with the card containers.
- **Icons:** Circular containers are used for social links to provide a distinct "touch target" look.

## Components

### Buttons
- **Primary:** Pill-shaped, soft pink background, dark plum text, and a right-pointing arrow icon for "CTA" clarity.
- **Outline:** Pill-shaped, thin rose border, rose text. Used for secondary actions.
- **Icon Buttons:** Circular white backgrounds with centered icons, used for social media links.

### Cards (Service/Portfolio)
- White background with `rounded-lg` corners.
- Features a subtle 1px border (`#E5E7EB`) and a soft shadow.
- Top-aligned numerical indicators (e.g., "01", "02") in a light grey font to establish sequence.

### Testimonials
- Uses a large-scale quotation mark in the accent rose as a decorative anchor.
- High-contrast between the quote (Body LG) and the attribution (Body MD Bold).

### Input Fields
- Clean, 1px bordered boxes with `rounded-md` corners.
- Focused state should use the accent rose for the border and a subtle rose glow.

### Stats Block
- Horizontally aligned on desktop, vertically stacked on mobile.
- Features a large bold number followed by a smaller, grey-tinted label.
