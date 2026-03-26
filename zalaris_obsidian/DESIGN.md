# Design System Strategy: The Architectural Curator

## 1. Overview & Creative North Star
This design system is built upon the concept of **"The Architectural Curator."** In the high-end apparel space, we must move beyond the "grid of products" and toward a digital experience that feels like a private gallery showing. This system rejects the cluttered, high-intensity patterns of traditional e-commerce in favor of enterprise-grade composure.

The "Architectural Curator" relies on **Intentional Asymmetry** and **Tonal Depth**. By breaking the rigid expectations of a standard 12-column grid—using overlapping containers and varying vertical rhythms—we create a sense of bespoke craftsmanship. The interface does not just "display" apparel; it "presents" it within a structured, sophisticated environment that breathes through expansive white space and high-contrast editorial typography.

---

## 2. Colors & Surface Philosophy
The palette is rooted in deep navy (`primary: #545e76`) and charcoal (`on_background: #2b3437`), contrasted against a spectrum of architectural whites and cool grays.

### The "No-Line" Rule
Standard UI relies on 1px borders to separate content. In this system, **visible 1px solid borders are prohibited for sectioning.** Boundaries must be defined through background color shifts. For example, a product detail section using `surface_container_low` should sit directly against a `surface` background. The shift in hex value is the border.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine cotton paper. Use the surface-container tiers to create depth:
*   **Base Layer:** `surface` (#f8f9fa) for the main page body.
*   **Secondary Content:** `surface_container` (#eaeff1) for sidebars or secondary modules.
*   **Elevated Elements:** `surface_container_lowest` (#ffffff) for primary product cards to make them "pop" against the slightly darker background.

### The "Glass & Gradient" Rule
To avoid a flat, "out-of-the-box" look, use **Glassmorphism** for floating elements like navigation bars or quick-cart overlays.
*   **Effect:** Apply `surface` at 80% opacity with a `20px` backdrop-blur.
*   **Signature Textures:** For primary CTAs, apply a subtle linear gradient from `primary` (#545e76) to `primary_dim` (#48526a) at a 135-degree angle. This adds a "weighted" feel to buttons that flat color cannot replicate.

---

## 3. Typography: Editorial Authority
We utilize a dual-font strategy to balance modern enterprise efficiency with high-fashion editorial flare.

*   **Display & Headlines (Manrope):** Chosen for its geometric precision and modern "tech-tailored" feel. 
    *   *Usage:* Use `display-lg` (3.5rem) with `-0.02em` letter spacing for hero sections to create an authoritative, "magazine-cover" impact.
*   **Body & Labels (Inter):** The industry standard for readability. 
    *   *Usage:* `body-md` (0.875rem) should be used for all product descriptions. For luxury appeal, increase the line-height to `1.6` to allow the text to "breathe."
*   **Hierarchy:** Always pair a `headline-sm` in Manrope with a `label-md` in Inter (All Caps, +0.1em spacing) for category headers to create a sophisticated, curated contrast.

---

## 4. Elevation & Depth
Hierarchy is achieved through **Tonal Layering** rather than structural lines.

*   **The Layering Principle:** Depth is "stacked." Place a `surface_container_lowest` card on a `surface_container_low` section. The subtle contrast (white on light gray) creates a soft, natural lift.
*   **Ambient Shadows:** If an element must float (e.g., a modal), use an ultra-diffused shadow: `box-shadow: 0 20px 40px rgba(43, 52, 55, 0.06)`. The shadow color is derived from `on_surface`, not pure black, ensuring it feels like natural ambient light.
*   **The "Ghost Border" Fallback:** If a divider is functionally required, use `outline_variant` at **15% opacity**. It should be felt, not seen.

---

## 5. Signature Components

### Buttons
*   **Primary:** `primary` background, `on_primary` text. Use `rounded-md` (0.375rem). The transition should be a `200ms ease-out` on the background-color.
*   **Secondary:** `surface_container_highest` background. This creates a "tonal" button that feels integrated into the layout rather than an afterthought.

### Product Cards
*   **Constraint:** No borders. No heavy shadows.
*   **Styling:** Use `surface_container_lowest` (#ffffff). Separation is achieved through `spacing-6` (2rem) of gutter. On hover, the card should scale slightly (1.02x) and the shadow opacity should increase by only 2%.

### Input Fields
*   **Style:** Minimalist. Only a bottom-aligned `outline_variant` (at 40% opacity). When focused, the line transitions to `primary` (#545e76) with a `2px` thickness. 
*   **Error State:** Use `error` (#9f403d) text, but do not outline the whole box in red—keep it sophisticated with a small error icon and text.

### The "Curator" Navigation
*   **Layout:** Use an asymmetrical layout where the logo is centered, but menu items are clustered to the left, and "Account/Cart" are to the right using `spacing-12` (4rem) between groups.
*   **Interaction:** Use a `primary` color underline that expands from the center on hover.

---

## 6. Do’s and Don’ts

### Do
*   **Use Asymmetry:** Place a large editorial image offset against a `surface_container` block to break the "standard" template feel.
*   **Embrace Whitespace:** If you think there is enough space, add `spacing-4` (1.4rem) more. Space is the ultimate luxury.
*   **Tone-on-Tone:** Use `on_surface_variant` for secondary text to maintain a low-friction visual hierarchy.

### Don't
*   **Don't use 100% Black:** Always use `on_background` (#2b3437) for text to keep the "enterprise-grade" softness.
*   **Don't use Dividers:** Never use a `<hr>` or solid line to separate items in a list. Use `spacing-3` (1rem) or subtle background shifts.
*   **Don't Over-Animate:** Transitions should be "smooth" and "weighty" (300ms+), not "snappy" or "bouncy." We are building a luxury brand, not a social media app.

---

## 7. Spacing & Rhythm
The system uses a custom scale to ensure a non-linear, organic feel. 
*   **Hero Padding:** Use `spacing-24` (8.5rem) for top/bottom padding to give the brand room to exist.
*   **Component Gap:** Use `spacing-5` (1.7rem) for a standard "breathable" gap between related items.