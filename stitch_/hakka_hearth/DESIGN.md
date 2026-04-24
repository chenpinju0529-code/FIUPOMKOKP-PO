---
name: Hakka Hearth
colors:
  surface: '#fdf9f4'
  surface-dim: '#ddd9d5'
  surface-bright: '#fdf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ee'
  surface-container: '#f1ede8'
  surface-container-high: '#ebe8e3'
  surface-container-highest: '#e6e2dd'
  on-surface: '#1c1c19'
  on-surface-variant: '#59413e'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0eb'
  outline: '#8d706d'
  outline-variant: '#e1bebb'
  surface-tint: '#b22a28'
  primary: '#84010d'
  on-primary: '#ffffff'
  primary-container: '#a62121'
  on-primary-container: '#ffbbb4'
  inverse-primary: '#ffb3ac'
  secondary: '#934b00'
  on-secondary: '#ffffff'
  secondary-container: '#fd9844'
  on-secondary-container: '#6b3500'
  tertiary: '#33450d'
  on-tertiary: '#ffffff'
  tertiary-container: '#4a5d23'
  on-tertiary-container: '#bed58e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb3ac'
  on-primary-fixed: '#410003'
  on-primary-fixed-variant: '#900d14'
  secondary-fixed: '#ffdcc5'
  secondary-fixed-dim: '#ffb782'
  on-secondary-fixed: '#301400'
  on-secondary-fixed-variant: '#703800'
  tertiary-fixed: '#d4eca2'
  tertiary-fixed-dim: '#b8cf88'
  on-tertiary-fixed: '#141f00'
  on-tertiary-fixed-variant: '#3b4d14'
  background: '#fdf9f4'
  on-background: '#1c1c19'
  surface-variant: '#e6e2dd'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Be Vietnam Pro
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
  unit: 8px
  container-padding: 24px
  gutter: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is rooted in the "New Hakka Aesthetic"—a fusion of traditional Chupei heritage and contemporary urban living. It targets food enthusiasts and cultural explorers who seek authenticity without sacrificing modern convenience. The emotional response is one of **nostalgic warmth, hospitality, and tactile grounding.**

The visual style is **Tactile Minimalism**. It utilizes clean, expansive layouts to ensure the map and recommendations are the focus, while injecting "soul" through skeuomorphic textures. High-quality imagery of Hakka cuisine is paired with digital interpretations of traditional floral cloth (Tung blossom and peony motifs) and bamboo weaving patterns. The interface feels less like a software tool and more like a carefully curated cultural scrapbook.

## Colors

The palette is derived from the Hsinchu landscape and Hakka craftsmanship. 
- **Primary:** A deep "Cinnabar Red" representing the iconic Hakka floral cloth and festive vitality.
- **Secondary:** "Persimmon Orange," a nod to the local sun-dried persimmons of the region.
- **Tertiary:** "Bamboo Leaf Green," used for map markers and organic accents.
- **Neutral:** "Rice Paper White" (Background) and "Basalt Grey" (Text).

Use gradients sparingly, primarily to mimic the glazing of traditional pottery or the natural fading of weathered wood.

## Typography

This design system employs a sophisticated pairing of **Noto Serif** for editorial moments and **Be Vietnam Pro** for functional interface elements. 

Headlines should feel authoritative and literary, reminiscent of a high-end travel journal. Body text prioritizes legibility and warmth, with generous line heights to accommodate longer descriptions of culinary traditions. Labels use a slightly increased letter spacing and a medium-to-bold weight to maintain hierarchy against textured backgrounds.

## Layout & Spacing

The layout follows a **fixed-grid system** on larger screens to mimic the layout of a physical map or book, transitioning to a fluid model on mobile. A 12-column grid is used with generous 24px margins to allow the "Rice Paper" background to breathe.

Spacing follows an 8px base unit. Negative space is used intentionally around "feature cards" to evoke a sense of premium quality. Map elements should be inset within containers that use "Bamboo Accents" (thin vertical or horizontal lines) as dividers instead of standard digital borders.

## Elevation & Depth

This design system avoids heavy shadows in favor of **Tonal Layers and Tactile Textures**. 
- **Surface Level 0:** The base background with a subtle "paper grain" texture.
- **Surface Level 1:** Cards and containers with a faint 1px "Pottery Glaze" stroke (#E0D7C8) and no shadow.
- **Surface Level 2:** Active elements (like selected restaurant cards) utilize a soft, tinted shadow (Cinnabar Red at 5% opacity) to suggest they are "floating" slightly above the paper.
- **Overlays:** Modals use a backdrop blur to maintain context with the map while providing a clean surface for content.

## Shapes

The shape language is **Rounded**, reflecting the organic curves of hand-thrown pottery and rounded river stones common in Hsinchu’s topography. 

Standard components (buttons, inputs) use a 0.5rem radius. Featured culinary cards use a more pronounced 1.5rem (`rounded-xl`) corner to feel softer and more inviting. Floral pattern overlays should be masked into circular or organic "blob" shapes to avoid harsh geometric intersections.

## Components

- **Buttons:** Primary buttons are solid Cinnabar Red with white text. Secondary buttons use a "Bamboo" border (1px solid Green) with a transparent background.
- **Chips:** Category filters (e.g., "Leicha," "Wild Persimmon") use a light earthy fill with a darker earthy text, featuring a tiny icon representing the food item.
- **Cards:** Restaurant cards are the hero component. They feature a top-heavy image area, followed by a Noto Serif title. The bottom-right corner of the card features a faint, watermark-style Hakka floral pattern.
- **Inputs:** Search bars are pill-shaped with a subtle pottery-clay inner shadow to suggest depth.
- **Map Markers:** Custom markers designed to look like traditional ceramic tea cups, color-coded by food category.
- **Dividers:** Use a "Bamboo Weave" repeating SVG pattern for section breaks to reinforce the cultural narrative.
- **List Items:** Menu items use a classic justified layout with a dotted leader (....) connecting the dish name to the price, evoking a traditional diner feel.