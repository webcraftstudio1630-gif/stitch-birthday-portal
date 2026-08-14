---
name: Aristotle Festive
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#5b3f46'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#8f6f76'
  outline-variant: '#e3bdc5'
  surface-tint: '#bb005a'
  primary: '#b60058'
  on-primary: '#ffffff'
  primary-container: '#e11170'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb1c4'
  secondary: '#005db8'
  on-secondary: '#ffffff'
  secondary-container: '#4c96fe'
  on-secondary-container: '#002e60'
  tertiary: '#705d00'
  on-tertiary: '#ffffff'
  tertiary-container: '#caa800'
  on-tertiary-container: '#4c3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e0'
  primary-fixed-dim: '#ffb1c4'
  on-primary-fixed: '#3f001a'
  on-primary-fixed-variant: '#8f0044'
  secondary-fixed: '#d6e3ff'
  secondary-fixed-dim: '#a9c7ff'
  on-secondary-fixed: '#001b3e'
  on-secondary-fixed-variant: '#00468c'
  tertiary-fixed: '#ffe173'
  tertiary-fixed-dim: '#e8c426'
  on-tertiary-fixed: '#221b00'
  on-tertiary-fixed-variant: '#554500'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Epilogue
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-sm:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '700'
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
  label-bold:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 80px
---

## Brand & Style

The brand personality is exuberant, commemorative, and deeply personal. It bridges the gap between digital efficiency and the warmth of a physical greeting card. The target audience includes individuals celebrating milestones and friends curating shared memories.

The design style is **Modern Festive**, a hybrid of high-contrast editorial layouts and soft, tactile elements. It utilizes generous whitespace to allow colorful photography and heartfelt messages to breathe, while employing bold, celebratory accents to drive engagement. The emotional response is one of joy, nostalgia, and belonging.

## Colors

The palette is anchored by "Celebration Pink" (#FF3385), a vibrant, high-energy hue used for primary actions and highlights. "Memory Blue" (#4D96FF) serves as a secondary accent for interactive secondary elements, while "Sparkle Yellow" (#FFD93D) is reserved for decorative flourishes and achievement states.

Backgrounds should remain primarily white or very light off-white to maintain a clean, modern aesthetic. Text is set in a deep charcoal neutral to ensure high legibility without the harshness of pure black.

## Typography

Typography plays a dual role: the **Epilogue** headlines act as a decorative element, providing a bold, geometric, and authoritative celebratory feel. These should be used for names, ages, and section headers.

**Be Vietnam Pro** is used for all functional and narrative text. It offers a contemporary, friendly warmth that keeps long-form birthday messages readable and approachable. Use `label-bold` for meta-information like dates or categories to provide a clear structural contrast.

## Layout & Spacing

The layout follows a **fluid grid** model with significant vertical breathing room to emulate a high-end magazine. Content is organized into distinct "chapters" or sections.

- **Desktop:** 12-column grid with 24px gutters. Use wide margins (64px) to center the focus on the content.
- **Mobile:** 4-column grid with 20px margins. 
- **Rhythm:** Use an 8px base unit. Sections should be separated by large gaps (80px) to signify a transition in the "story" of the celebration.

## Elevation & Depth

This design system uses **Tonal Layers** combined with **Ambient Shadows** to create a sense of physical paper and cards resting on a surface.

1.  **Base Layer:** Solid white or light cream.
2.  **Card Layer:** Pure white background with a very soft, diffused shadow (Blur: 20px, Y: 10px, Opacity: 5% Neutral).
3.  **Interactive Layer:** Primary buttons should feature a subtle "glow" shadow using a low-opacity version of the primary color to make them appear slightly illuminated.
4.  **Dividers:** Instead of harsh lines, use wide, subtle tonal bands or thin (1px) lines in a light gray with a 50% opacity.

## Shapes

The shape language is consistently **Rounded** (Role 2) to maintain a soft, welcoming feel. 

- **Buttons:** Fully rounded (pill-shaped) to encourage clicking and feel "bouncy" and festive.
- **Cards:** 1rem (16px) corner radius. This provides a clear container for memories and photos without feeling overly clinical.
- **Media:** Photos and videos should mirror the card radius (16px) or use a "super-ellipse" for a more premium, modern appearance.

## Components

### Buttons
Primary buttons are pill-shaped, using the Primary Color with white text. On hover, they should scale slightly (1.05x) to provide tactile feedback. Secondary buttons use a transparent background with a 2px Primary Color border.

### Memory Cards
Designed to hold photos or text-based memories. These feature a white background, 16px corner radius, and the ambient shadow described in Elevation. Header text within cards should use `headline-sm`.

### Section Dividers
Dividers are not just lines; they are "Breaks." Use a combination of a thin 1px line and a centered "Sparkle" icon or a small `label-bold` tag to denote the next part of the celebration.

### Interactive Chips
Use for categories (e.g., "Family," "College Years"). These should have a light tint of the Primary or Secondary color and be fully rounded.

### Input Fields
Soft, light-gray fills with 8px corner radius. On focus, the border should transition to the Primary Color with a subtle glow.