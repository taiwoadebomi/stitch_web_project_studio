---
name: Forge Logic
colors:
surface: '#131313'
surface-dim: '#131313'
surface-bright: '#393939'
surface-container-lowest: '#0e0e0e'
surface-container-low: '#1b1b1c'
surface-container: '#202020'
surface-container-high: '#2a2a2a'
surface-container-highest: '#353535'
on-surface: '#e5e2e1'
on-surface-variant: '#c0c7d3'
inverse-surface: '#e5e2e1'
inverse-on-surface: '#303030'
outline: '#8a919d'
outline-variant: '#404751'
surface-tint: '#9fcaff'
primary: '#9fcaff'
on-primary: '#003258'
primary-container: '#007acc'
on-primary-container: '#ffffff'
inverse-primary: '#0061a4'
secondary: '#61dac1'
on-secondary: '#00382e'
secondary-container: '#13a38b'
on-secondary-container: '#003028'
tertiary: '#fab79d'
on-tertiary: '#4e2513'
tertiary-container: '#a06952'
on-tertiary-container: '#ffffff'
error: '#ffb4ab'
on-error: '#690005'
error-container: '#93000a'
on-error-container: '#ffdad6'
primary-fixed: '#d1e4ff'
primary-fixed-dim: '#9fcaff'
on-primary-fixed: '#001d36'
on-primary-fixed-variant: '#00497d'
secondary-fixed: '#80f7dc'
secondary-fixed-dim: '#61dac1'
on-secondary-fixed: '#00201a'
on-secondary-fixed-variant: '#005144'
tertiary-fixed: '#ffdbcd'
tertiary-fixed-dim: '#fab79d'
on-tertiary-fixed: '#341103'
on-tertiary-fixed-variant: '#693b27'
background: '#131313'
on-background: '#e5e2e1'
surface-variant: '#353535'
typography:
ui-header:
fontFamily: Inter
fontSize: 13px
fontWeight: '600'
lineHeight: 16px
letterSpacing: 0.02em
ui-body:
fontFamily: Inter
fontSize: 12px
fontWeight: '400'
lineHeight: 18px
ui-label:
fontFamily: Inter
fontSize: 11px
fontWeight: '500'
lineHeight: 14px
code-main:
fontFamily: JetBrains Mono
fontSize: 14px
fontWeight: '400'
lineHeight: 21px
code-sm:
fontFamily: JetBrains Mono
fontSize: 12px
fontWeight: '400'
lineHeight: 18px
ui-header-mobile:
fontFamily: Inter
fontSize: 14px
fontWeight: '600'
lineHeight: 20px
rounded:
sm: 0.125rem
DEFAULT: 0.25rem
md: 0.375rem
lg: 0.5rem
xl: 0.75rem
full: 9999px
spacing:
unit: 4px
sidebar-width: 260px
activity-bar-width: 48px
gutter: 8px
container-padding: 12px
item-gap: 4px
---

## Brand & Style

The design system is engineered for high-performance development environments where clarity, focus, and information density are paramount. The brand personality is **Technical, Precise, and Robust**, evoking the feeling of a well-calibrated machine. It targets software engineers and data scientists who require a tool that recedes into the background to let the work take center stage.

The aesthetic follows a **Modern Corporate/Minimalist** hybrid with a focus on **Tonal Layering**. It prioritizes functional clarity over decorative flair, utilizing a strict grid, subtle borders, and a subdued palette to reduce cognitive load during long coding sessions. The emotional response is one of "Deep Flow"—organized, reliable, and authoritative.

## Colors

The palette is anchored in a deep charcoal and slate spectrum to minimize eye strain.

- **Primary (#007ACC):** Reserved for active states, primary actions, and focus indicators.
- **Surface Tiers:** Use `#1E1E1E` for the primary editor area, `#252526` for sidebars (Activity Bar/Side Bar), and `#2D2D2D` for floating panels or status bars.
- **Borders:** Crucial for structure. Use `#333333` for most layout divisions and `#454545` to highlight active tabs or focused inputs.
- **Syntax Highlighting:** Muted but distinct. Keywords are blue, strings are soft orange, and functions are pale yellow to ensure quick scanning without excessive vibrance.

## Typography

This design system uses a dual-font approach. **Inter** handles all UI chrome (menus, buttons, sidebars) to provide a modern, legible sans-serif experience. **JetBrains Mono** is utilized for all code-related content and technical labels, providing the necessary character distinction (like `0` vs `O`) essential for debugging.

Typography is intentionally small to facilitate high information density. Standard UI text is set at `12px`, while code is set slightly larger at `14px` for optimal readability. All labels use a "sentence case" format, except for specific technical constants.

## Layout & Spacing

The layout follows a **Fixed Grid** model typical of professional IDEs. The screen is divided into clear functional zones:
- **Activity Bar:** Far left (48px), containing global navigation icons.
- **Side Bar:** Left (variable, default 260px), containing explorer trees or search results.
- **Editor Area:** Central, fluid space that expands to fill the remaining width.
- **Panel:** Bottom area for terminals or output logs.

Spacing is based on a strict **4px grid**. Elements should be packed tightly but separated by distinct 1px borders rather than whitespace to maximize the visible data on screen. Use `8px` (2 units) for standard gutters between major UI blocks.

## Elevation & Depth

In this design system, depth is communicated through **Tonal Layering** and **Low-Contrast Outlines** rather than shadows.

1. **Base Level:** The code editor (Darkest - `#1E1E1E`).
2. **Elevated Levels:** Sidebars and Panels are slightly lighter (`#252526`), creating a natural hierarchy.
3. **Floating Elements:** Context menus and tooltips use the lightest surface (`#2D2D2D`) and a subtle 1px border (`#454545`).
4. **Interaction:** Never use large drop shadows. For floating windows, a very tight, 4px blur shadow with 50% opacity is acceptable to separate the element from the background, but the 1px border remains the primary separator.

## Shapes

The design system uses **Soft (Level 1)** roundedness to maintain a professional, structured appearance.
- **Buttons and Inputs:** 4px (`0.25rem`) corner radius.
- **Tabs:** Top corners are 4px, bottom corners are 0px to "anchor" them to the editor window.
- **Selection Highlights:** 2px radius for a sharper, more precise look.
- **Full Circles:** Only used for status indicators (e.g., online/offline, unsaved changes).

## Components

### Buttons
- **Primary:** Background `#007ACC`, text white. Square-ish with 4px radius.
- **Ghost (Default):** No background, subtle border on hover. Used for toolbar icons.

### Inputs & Selects
- Background should be darker than the container it sits in. Border `#333333`.
- On focus: Border becomes `#007ACC` with no outer glow.

### Tabs
- **Active:** Background matches the editor (`#1E1E1E`), with a 2px top-border of `#007ACC`.
- **Inactive:** Darker background (`#2D2D2D`) with no accent border.

### Tree Views (File Explorer)
- Row height: 22px.
- Hover state: Background `#2A2D2E`.
- Selection state: Background `#37373D` with a left-edge accent line (2px width, `#007ACC`).

### Status Bar
- Fixed to the bottom. Background `#007ACC` for high-visibility alerts or `#1E1E1E` for standard state. Text/Icons are always 11px.

### Terminal
- Background is identical to the editor. Typography must be `code-sm` (JetBrains Mono).