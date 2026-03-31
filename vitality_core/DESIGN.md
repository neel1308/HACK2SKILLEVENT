# Design System Specification: The Vitality Editorial

## 1. Overview & Creative North Star
**Creative North Star: The Clinical Atelier**
This design system rejects the cluttered, "gamified" aesthetic typical of health trackers in favor of a high-end editorial approach. We treat data with the same reverence as a luxury health magazine. The "Clinical Atelier" combines the precision of medical data with the sophisticated breathing room of an architectural portfolio.

To break the "template" look, we move away from rigid, boxed grids. We utilize **intentional asymmetry**, where large-scale high-contrast typography acts as a structural element, and **tonal layering** replaces traditional borders. The result is a digital experience that feels curated, professional, and calm—essential for an application focused on long-term health and nutrition.

---

## 2. Color & Surface Philosophy
The palette is rooted in botanical deep greens (`primary: #005147`) and clinical teals (`tertiary: #004f5a`), balanced by a sophisticated neutral foundation.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to section content. Boundaries must be defined through background color shifts. 
*   *Example:* A recipe search module (`surface-container-low`) should sit directly on the `background (#f7faf8)` without a stroke. Use vertical rhythm and color transitions to define the start and end of a section.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. We use the Material surface tiers to create "nested depth":
*   **Base Layer:** `surface (#f7faf8)` for the main canvas.
*   **Secondary Layer:** `surface-container-low (#f1f4f2)` for large layout blocks (e.g., a dashboard sidebar).
*   **Action Layer:** `surface-container-highest (#e0e3e1)` for interactive elements that need to pop against the base.

### The "Glass & Gradient" Rule
To elevate CTAs beyond standard flat buttons:
*   **Signature Gradients:** Use a subtle linear transition from `primary (#005147)` to `primary-container (#006b5e)` at a 135-degree angle for primary action buttons.
*   **Glassmorphism:** For floating modals or "quick-add" recipe overlays, use `surface-container-lowest (#ffffff)` at 85% opacity with a `20px` backdrop-blur. This ensures the health data underneath remains visible but softened.

---

## 3. Typography
We use a dual-font strategy to balance editorial authority with functional readability.

*   **Display & Headlines (Manrope):** Chosen for its geometric modernism. Use `display-lg (3.5rem)` for daily caloric totals or "Big Wins." The tight tracking and high contrast of Manrope convey a sense of premium precision.
*   **Body & Labels (Inter):** The workhorse for nutritional data and recipe instructions. Inter’s high x-height ensures WCAG compliance even at `body-sm (0.75rem)`.
*   **Hierarchy Note:** Use `on-surface-variant (#3e4946)` for "Meta Data" (e.g., timestamps, unit measurements) to create a clear visual distinction from the primary `on-surface (#181c1b)` content.

---

## 4. Elevation & Depth
Depth in this system is "felt, not seen." We avoid heavy drop shadows that clutter the "Clinical Atelier" aesthetic.

*   **The Layering Principle:** Place a `surface-container-lowest (#ffffff)` card on a `surface-container-low (#f1f4f2)` section. This 2-step jump in the neutral scale creates a natural lift that feels organic.
*   **Ambient Shadows:** If a card must float (e.g., a draggable meal-prep item), use an extra-diffused shadow: `box-shadow: 0 12px 40px rgba(24, 28, 27, 0.06);`. Note the use of a tinted shadow color (`on-surface`) rather than pure black.
*   **The "Ghost Border" Fallback:** If a container requires more definition for accessibility, use `outline-variant (#bec9c5)` at **20% opacity**. This creates a "whisper" of a boundary.

---

## 5. Components

### Cards & Stats (The Core Module)
*   **Styling:** No borders. Use `surface-container-lowest` backgrounds. 
*   **Layout:** Use `spacing-6 (1.5rem)` internal padding. Stat numbers should use `headline-lg` in `primary`.
*   **Data Viz:** Graphs should utilize `tertiary (#004f5a)` for "Goal" lines and `primary (#005147)` for "Actual" data. Avoid "Traffic Light" colors (Red/Yellow/Green) unless indicating a critical error; use tonal shifts of Teal and Green to indicate progress.

### Search Bars (Recipe Discovery)
*   **Styling:** Use `surface-container-high` with a `full` (pill-shaped) corner radius. 
*   **Interaction:** On focus, the background should shift to `surface-container-lowest` with a "Ghost Border" of `primary` at 20%.

### Buttons
*   **Primary:** Signature gradient (Primary to Primary-Container), `xl (0.75rem)` rounded corners.
*   **Secondary:** `surface-outline` with `on-surface` text. No fill.
*   **Tertiary:** Text-only with an underline that appears only on hover, using `tertiary-fixed-dim`.

### Input Fields
*   **Logic:** Minimalist under-line style or subtle "filled" container (`surface-container-low`). 
*   **Errors:** Use `error (#ba1a1a)` only for the label and a `2px` bottom border. Do not wrap the whole input in red; it breaks the atelier aesthetic.

### Additional Application Components
*   **Macro-Toggles:** Segmented controls using `surface-container-high` backgrounds to switch between "Daily," "Weekly," and "Monthly" views.
*   **Nutrient Progress Rings:** Use thin `2px` strokes for the track (`outline-variant`) and a `4px` stroke for the progress (`primary`).

---

## 6. Do’s and Don’ts

### Do:
*   **Use White Space as a Tool:** Use `spacing-10 (2.5rem)` or `spacing-12 (3rem)` between major sections to let the data breathe.
*   **Color-Code Subtly:** Use `tertiary` for "Supplements," `primary` for "Whole Foods," and `secondary` for "Hydration."
*   **Maintain Contrast:** Ensure all text on surface tiers maintains a 4.5:1 ratio (AA) or 7:1 (AAA) for display headlines.

### Don't:
*   **Don't use 100% Black:** Always use `on-background (#181c1b)` for text to keep the look high-end and soft.
*   **Don't use Dividers:** Never use a horizontal rule (`<hr>`) to separate list items. Use `spacing-4` gaps or subtle background alternating (`surface` to `surface-container-low`).
*   **Don't Over-Round:** Keep structural cards at `lg (0.5rem)` or `xl (0.75rem)`. Only use `full` (pill) for buttons and chips to signify interactivity.