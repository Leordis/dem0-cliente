---
name: Artisanal Elegance
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#504444'
  inverse-surface: '#303030'
  inverse-on-surface: '#f2f0f0'
  outline: '#827474'
  outline-variant: '#d4c2c3'
  surface-tint: '#7c5357'
  primary: '#7c5357'
  on-primary: '#ffffff'
  primary-container: '#e8b4b8'
  on-primary-container: '#6b4448'
  inverse-primary: '#eeb9bd'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#605e5b'
  on-tertiary: '#ffffff'
  tertiary-container: '#c4c1bc'
  on-tertiary-container: '#504f4b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdadc'
  primary-fixed-dim: '#eeb9bd'
  on-primary-fixed: '#301216'
  on-primary-fixed-variant: '#623c40'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#e6e2dd'
  tertiary-fixed-dim: '#c9c6c1'
  on-tertiary-fixed: '#1c1c19'
  on-tertiary-fixed-variant: '#484743'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.3'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max-width: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  section-gap: 80px
---

## Brand & Style

The design system is centered on an aesthetic of refined femininity and artisanal craftsmanship. It targets a discerning audience—primarily women—celebrating significant life milestones such as weddings, anniversaries, and luxury events. The emotional response should be one of warmth, aspiration, and trust in professional excellence.

The visual style employs a blend of **Minimalism** and **Tactile** influences. By utilizing expansive whitespace (airy layout) and a sophisticated palette, the interface acts as a gallery frame for high-end cake photography. Subtle gold accents provide a sense of luxury, while soft edges and warm tones ensure the brand remains approachable and inviting. High-contrast typography and intentional alignment communicate the precision of a professional pastry chef.

## Colors

This design system utilizes a palette of soft pastels and metallic accents to evoke a high-end bakery atmosphere. 

*   **Primary (Soft Pink):** Used for key brand moments, active states, and soft decorative elements. It represents the "feminine" heart of the brand.
*   **Secondary (Artisanal Gold):** Reserved for high-value accents, call-to-action highlights, and borders. It signifies premium quality.
*   **Tertiary (Cream):** The primary surface color. It replaces pure white in most containers to create a warmer, more "baked goods" organic feel.
*   **Neutral (Slate Gray):** Extracted and refined from the brand profile to ensure legibility while remaining softer than pure black.

Backgrounds should primarily use the Tertiary Cream, while pure #FFFFFF is reserved for high-intensity image backgrounds or specific card surfaces to provide subtle depth.

## Typography

The typography strategy relies on a classic "Serif for Title, Sans for Body" pairing to balance tradition with modern clarity.

**Playfair Display** is the primary display face. Its high stroke contrast conveys luxury and editorial sophistication. It should be used for headings and short, evocative phrases.

**Plus Jakarta Sans** serves as the functional workhorse. Its soft, rounded terminals echo the friendly and inviting nature of the bakery while maintaining excellent readability for ingredient lists, descriptions, and ordering flows. 

Use wide letter-spacing for uppercase labels to enhance the "boutique" feel of the interface.

## Layout & Spacing

The layout philosophy centers on a **Fixed Grid** for desktop to ensure the content feels curated and intentional. A 12-column system is used with generous margins to create a "letterbox" effect that focuses the eye on the center of the screen.

Key principles:
*   **Generous Whitespace:** Utilize large section gaps (80px+) to prevent the interface from feeling cluttered, allowing the artisanal cake photography to breathe.
*   **Vertical Rhythm:** Based on an 8px base unit. All padding and margins should be multiples of 8.
*   **Mobile Adaptation:** Reflow to a single-column layout with 16px side margins. Typography scales down slightly to maintain hierarchy without overwhelming the smaller viewport.

## Elevation & Depth

To maintain an airy and light aesthetic, the design system avoids heavy shadows. Depth is communicated through **Tonal Layering** and **Ambient Shadows**:

*   **Layering:** Elements like cards or modals should use a subtle shift from the Cream background to a pure White surface.
*   **Shadows:** When necessary, use extremely diffused, low-opacity shadows (e.g., 4% - 8% opacity) with a slight warm tint (#E8B4B8) rather than pure gray. This keeps the shadows feeling "sunny" and soft.
*   **Interactivity:** Lifted states for buttons or cards should be indicated by a subtle expansion of the shadow or a delicate gold border-glow, rather than a dramatic change in z-index.

## Shapes

This design system adopts a **Rounded** shape language to reinforce the brand's friendly and welcoming persona. Sharp corners are avoided to ensure the UI feels as soft and inviting as the cakes themselves.

*   **Primary Containers:** Use the standard 0.5rem (8px) radius.
*   **Large Cards/Hero Images:** Use `rounded-xl` (1.5rem / 24px) to create a soft, frame-like appearance for photography.
*   **Buttons:** Fully rounded (pill-shaped) buttons are preferred for primary actions to distinguish them from content cards and input fields.

## Components

### Buttons
Primary buttons should use the Artisanal Gold background with white text, or the Soft Pink background for secondary actions. Use pill-shaped geometry. All buttons should have a subtle 0.5s transition on hover, shifting slightly in saturation.

### Input Fields
Inputs should feature a light cream background with a thin, 1px border in a muted version of the Soft Pink. Focus states are indicated by the border transitioning to Artisanal Gold.

### Cards
Photography-centric. Cards should have no visible border but use a very soft ambient shadow. Text within cards (cake names, prices) should be centered to maintain the formal, boutique aesthetic.

### Chips & Tags
Used for cake flavors or dietary labels (e.g., "Gluten-Free"). These should be low-contrast, using the Soft Pink background with the Neutral Slate text to avoid distracting from the main product imagery.

### Additional Components
*   **Image Gallery:** A masonry-style or strictly aligned grid with large gutters (24px+) to showcase custom cake details.
*   **Testimonial Slider:** Clean, centered serif text with a gold divider, emphasizing the emotional "milestone" aspect of the brand.