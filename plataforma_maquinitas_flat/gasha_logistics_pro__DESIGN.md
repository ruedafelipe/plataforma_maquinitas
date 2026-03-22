# Design System Strategy: Operational Play

## 1. Overview & Creative North Star
The logistics of gaming hardware require a unique intersection of high-stakes utility and brand-driven joy. This design system is built on the Creative North Star of **"The Playful Professional."** 

We are moving away from the cold, industrial rigidity of traditional logistics software. Instead, we embrace a "Tactile Dashboard" philosophy. The experience should feel as intentional and robust as a Stripe dashboard but as responsive and satisfying as a high-end mobile game. By using generous roundedness (up to `3rem` for specific containers) and high-contrast, outdoor-ready surfaces, we ensure that operators in the field have a tool that is both ultra-reliable and visually engaging. We break the "template" look through tonal depth—replacing 1px lines with layered elevations—and utilizing "Plus Jakarta Sans" to give headlines a modern, tech-forward editorial personality.

---

## 2. Colors & Surface Logic
Our palette is derived from the core blue and pink brand identity, optimized for clarity under direct sunlight.

### The "No-Line" Rule
**Explicit Instruction:** Traditional 1px solid borders are prohibited for sectioning. Boundaries must be defined strictly through background color shifts. For example, a `surface-container-low` component sits on a `background` canvas. This creates a modern, high-end "flat-depth" that feels more premium than boxed-in grids.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of acrylic layers:
*   **Canvas:** `background` (#f5f6ff)
*   **Primary Sectioning:** `surface-container-low` (#edf0ff)
*   **Interactive Cards:** `surface-container-lowest` (#ffffff)
*   **Elevated Overlays:** `surface-bright` with 12px Backdrop Blur.

### The "Glass & Gradient" Rule
To inject "visual soul," major Action Areas (CTAs) and Status Hero sections should utilize subtle gradients. Transition from `primary` (#005ea2) to `primary_container` (#69afff) at a 135° angle. This adds a liquid-like quality that flat hex codes cannot achieve.

---

## 3. Typography: Editorial Utility
We pair **Plus Jakarta Sans** (Display/Headlines) with **Inter** (Body/UI) to balance personality with extreme legibility.

*   **Display (Plus Jakarta Sans):** Used for large numeric readouts (inventory counts, earnings). It conveys the "gaming" heritage through its wide, geometric curves.
*   **Body (Inter):** Used for all logistical data. High x-height ensures readability for operators on the move.
*   **Tonal Hierarchy:** Use `on_surface_variant` (#495b80) for secondary labels to create a clear "Information vs. Value" distinction without losing contrast.

---

## 4. Elevation & Depth
Depth is achieved via **Tonal Layering** rather than structural scaffolding.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` background. The slight delta in brightness creates a soft, natural lift.
*   **Ambient Shadows:** For floating elements (Modals, Bottom Sheets), use a "tinted ambient shadow." Instead of grey, use `on_surface` (#1b2e51) at 6% opacity with a 32px blur and 16px Y-offset.
*   **The "Ghost Border" Fallback:** If a container requires further definition (e.g., a white card on a white background), use the `outline_variant` (#9badd7) at **15% opacity**. Never use 100% opaque borders.
*   **Glassmorphism:** Use `surface_container_lowest` at 80% opacity with a `20px` backdrop blur for navigation bars to allow the vibrant primary/secondary accents of the content to bleed through.

---

## 5. Components

### Large Touch-Target Inputs
*   **Numeric Steppers:** Use `headline-lg` for the value. Plus and minus buttons must be a minimum of 64x64px to accommodate gloved or moving hands.
*   **Large Inputs:** Background `surface-container-highest`, roundedness `DEFAULT` (1rem).

### Checklist Items (Haptic-Look)
*   Forbid dividers. Separate items with `spacing-2` (0.7rem) of vertical space.
*   On check, the item background should transition to `primary-container` (#69afff) with a scale-down animation (0.98x) to mimic a physical button press.

### Status Badges (The High-Contrast Pillar)
*   **Pending:** `tertiary_container` (#ffd709) text on `on_tertiary_fixed_variant`.
*   **In Progress:** `primary_container` (#69afff) text on `on_primary_fixed_variant`.
*   **Completed:** High-saturation `secondary_container` (#ffc1cf) for a "reward" feel.

### Progress Cards
*   Base: `surface-container-lowest`. 
*   Progress Track: `surface-container-highest`.
*   Indicator: Linear gradient from `primary` to `inverse_primary`.
*   **Rounding:** The progress bar ends must use `roundedness-full` for a friendly, pill-like aesthetic.

---

## 6. Do's and Don'ts

### Do
*   **DO** use `spacing-10` to `spacing-16` for page margins to give the UI an "editorial" breathing room.
*   **DO** use `rounded-xl` (3rem) for large image containers or main dashboard hero sections.
*   **DO** use haptic-inspired feedback: subtle scale transforms on every pressable card.

### Don't
*   **DON'T** use 1px dividers to separate list items. Use white space or tonal background shifts.
*   **DON'T** use pure black (#000000) for text. Always use `on_surface` (#1b2e51) to maintain the sophisticated blue-tinted professional look.
*   **DON'T** use sharp corners. Even "square" elements must have at least `rounded-sm` (0.5rem) to maintain the brand’s friendly gaming DNA.