# Design System Specification: High-End Portfolio Editorial

## 1. Overview & Creative North Star
**Creative North Star: The Architectural Monolith**

This design system moves away from the "template" look of standard developer portfolios. Instead of a grid of cards, we treat the UI as a digital exhibition space. Inspired by the precision of Linear and the fluid elegance of Stripe, the "Architectural Monolith" focuses on intentional asymmetry, massive typographic contrast, and deep tonal layering. 

We avoid the "boxy" look by using breathable white space as a structural element rather than a passive gap. The goal is to make a mid-level Android developer's work feel like a premium engineering product, emphasizing "code as craft."

---

## 2. Colors & Surface Philosophy
The palette is rooted in a deep indigo foundation, moving beyond flat blacks into a sophisticated, "ink-pool" dark mode and a crisp, gallery-white light mode.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning. Boundaries must be defined solely through background color shifts. To separate the Hero from the Project Grid, transition from `surface` to `surface-container-low`. 

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the following tiers to create depth without shadows:
*   **Base:** `surface` (#0b1326) - The foundation.
*   **Deep Nesting:** `surface-container-lowest` (#060e20) - Used for inset code blocks or "sunken" areas.
*   **Elevated Nesting:** `surface-container-high` (#222a3d) - Used for interactive elements sitting atop the base.

### The "Glass & Gradient" Rule
For floating navigation or high-impact CTAs, use Glassmorphism. 
*   **Formula:** `surface_variant` at 60% opacity + `backdrop-filter: blur(12px)`.
*   **Signature Texture:** Apply a subtle linear gradient to main CTAs (from `primary` to `primary_container`) at a 135-degree angle. This provides a "metallic" sheen that feels engineered, not just colored.

---

## 3. Typography: Editorial Authority
We utilize a dual-font strategy to balance technical precision with high-end editorial aesthetics.

*   **Display & Headline (Manrope):** Chosen for its geometric soul. Use `display-lg` (3.5rem) for hero statements with tight letter-spacing (-0.04em) to create an authoritative, "Stripe-like" impact.
*   **Body & Labels (Inter):** The workhorse. Inter provides the technical legibility required for Android documentation and project descriptions. 
*   **The Hierarchy Rule:** Never use two font sizes that are adjacent in the scale (e.g., don't put `title-md` next to `title-sm`). Jump tiers to create "Visual Tension." A `display-sm` headline followed by `body-md` text creates a sophisticated, unbalanced elegance.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are banned in their standard form. We achieve "lift" through the following principles:

### The Layering Principle
Instead of a shadow, place a `surface-container-high` card on a `surface` background. The slight shift in indigo hue provides a more natural, sophisticated separation than a grey shadow ever could.

### Ambient Shadows
If an element must "float" (like a Modal or Tooltip):
*   **Blur:** 40px - 64px.
*   **Opacity:** 4% - 8%.
*   **Tint:** Use a tinted shadow (`#060e20` at 10% opacity) rather than pure black.

### The "Ghost Border" Fallback
If accessibility requires a border, use the **Ghost Border**: 
*   Token: `outline_variant`.
*   Opacity: 15%. 
*   *Note: This should feel like a suggestion of a line, not a container.*

---

## 5. Components

### Buttons: The Precision Triggers
*   **Primary:** `primary` background with `on_primary` text. No border. `rounded-md` (0.375rem). Use the Signature Texture gradient on hover.
*   **Secondary:** `surface-container-highest` background. No border. This should feel like it's carved out of the surface.
*   **Tertiary:** Text-only using `primary` color. Underline on hover with a 2px offset.

### Cards: Content Blocks
*   **Construction:** No borders. No shadows. Use `surface-container-low` for the card body. 
*   **Spacing:** Use `spacing-6` (2rem) for internal padding to enforce the "Modern Minimalist" look.
*   **Interaction:** On hover, shift the background to `surface-container-high` and slightly translate the card -4px Y-axis.

### Chips: Metadata Tags
*   **Android Tech Tags:** Use `secondary_container` with `on_secondary_container` text. 
*   **Shape:** `rounded-full` for a distinct contrast against the mostly angular UI.

### Input Fields: Minimalist Forms
*   **State:** Flat background using `surface-container-highest`.
*   **Focus:** No glow. Instead, change the "Ghost Border" from 15% opacity to 100% `primary` color.

---

## 6. Do's and Don'ts

### Do
*   **Do** use extreme white space. If you think there’s enough space, add 20% more.
*   **Do** use `display-lg` for project titles to make them feel like "Titles," not just labels.
*   **Do** use `tertiary` (warm orange/sand) sparingly for "Status" or "Live" indicators to break the cool blue monotone.

### Don't
*   **Don't** use 1px dividers. Use vertical spacing (`spacing-12` or `16`) to separate thoughts.
*   **Don't** use pure black (#000) or pure grey. Every "neutral" must be tinted with the deep indigo of the `background` token.
*   **Don't** center-align long-form body text. Keep it left-aligned for an editorial, "developer-doc" feel.

---

## 7. Spacing & Rhythm
The spacing scale is non-linear to prevent "standard" layouts.
*   **Micro-interactions:** Use `spacing-0.5` to `spacing-2`.
*   **Structural Gaps:** Use `spacing-16` (5.5rem) and `spacing-20` (7rem). Large gaps are the hallmark of a premium, custom-designed portfolio; they signal that the content is important enough to stand alone.