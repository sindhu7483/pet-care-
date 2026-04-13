# Design System Specification: The Curated Sanctuary

## 1. Overview & Creative North Star
This design system rejects the "utilitarian clinic" aesthetic common in pet care. Instead, we are building **"The Nurturing Atelier."** Our Creative North Star focuses on high-end editorial layouts where the warmth of companionship meets the precision of professional care. 

To break the "template" look, designers must embrace **intentional asymmetry**. Avoid rigid, centered grids; instead, use overlapping elements—such as a pet's portrait breaking the bounds of a container—and high-contrast typography scales. The goal is a digital experience that feels as soft as a home but as secure as a premium medical facility.

## 2. Colors & Surface Philosophy
The palette is a sophisticated interplay of deep aquatic teals (`primary`), organic foliage greens (`secondary`), and high-energy amber (`tertiary`).

### The "No-Line" Rule
**Explicit Instruction:** Prohibit the use of 1px solid borders for sectioning or containment. Boundaries must be defined solely through background color shifts. For example, a `surface-container-low` card should sit atop a `surface` background to create a boundary through tone, not lines.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the `surface-container` tiers to define importance:
*   **Background:** `surface` (#f3faff)
*   **Base Layer:** `surface-container-lowest` (#ffffff) for primary content blocks.
*   **De-emphasized Areas:** `surface-container-low` (#e6f6ff) for sidebars or secondary navigation.
*   **Interactive Elements:** `surface-container-high` or `highest` for modals and pop-overs.

### The "Glass & Gradient" Rule
To move beyond a flat, "out-of-the-box" feel:
*   **Glassmorphism:** For floating elements like navigation bars or quick-action overlays, use semi-transparent `surface` colors with a 20px-30px backdrop-blur.
*   **Signature Textures:** Apply subtle linear gradients (e.g., `primary` to `primary-container`) on main CTAs and hero backgrounds. This adds a "visual soul" and depth that flat hex codes cannot provide.

## 3. Typography
Our typography strategy balances the architectural strength of **Plus Jakarta Sans** with the approachable clarity of **Manrope**.

*   **Display & Headlines (Plus Jakarta Sans):** Use `display-lg` and `headline-lg` to create editorial impact. These should be set with tight letter-spacing (-2%) to feel modern and authoritative.
*   **Body & Titles (Manrope):** Use `body-lg` for all long-form content. The generous x-height of Manrope ensures legibility for pet owners in high-stress situations.
*   **Hierarchy as Identity:** Large, assertive headlines in `on-surface` (#003748) should be paired with significantly smaller, all-caps `label-md` tags to create a sophisticated, high-end rhythmic contrast.

## 4. Elevation & Depth
Depth is achieved through **Tonal Layering** rather than traditional structural shadows.

*   **The Layering Principle:** Stack `surface-container-lowest` cards on `surface-container-low` sections. This creates a soft, natural lift that feels integrated into the environment.
*   **Ambient Shadows:** If an element must "float" (e.g., a critical FAB), use a shadow with a 32px blur and 6% opacity. The shadow color must be a tinted version of `on-surface` (#003748), never a generic neutral grey.
*   **The "Ghost Border" Fallback:** If accessibility requires a border, use the `outline-variant` token at 15% opacity. Never use 100% opaque borders.
*   **Backdrop Blurs:** Use blurs on `surface-variant` containers to allow the "warmth" of pet photography to bleed through the UI, softening the edges of the application.

## 5. Components

### Buttons
*   **Primary:** Roundedness `full`. Use the `primary` to `primary-dim` gradient. High padding (12px 24px) to ensure a "squishy," touch-friendly feel.
*   **Secondary:** Roundedness `xl`. `surface-container-highest` background with `on-primary-container` text.
*   **Tertiary:** No background. Use `tertiary` text with an icon.

### Cards & Lists
*   **Forbid Dividers:** Do not use lines to separate list items. Use 16px of vertical white space or alternating tonal shifts between `surface-container-lowest` and `surface-container-low`.
*   **Pet Profile Cards:** Feature a high-quality image using `xl` (3rem) rounded corners on the top-left and bottom-right, keeping the other corners at `DEFAULT` (1rem) for an asymmetrical, custom look.

### Input Fields
*   **Styling:** Use `surface-container-low` as the field background. No bottom line. Use `xl` roundedness. 
*   **States:** On focus, transition the background to `surface-container-highest` and use a "Ghost Border" of `primary` at 20% opacity.

### Selection Elements
*   **Chips:** Always `full` roundedness. Use `secondary-container` for active states to bring in the "gentle green" energy.
*   **Checkboxes/Radios:** Large-scale (24dp) with `primary` fills. Use `md` (1.5rem) roundedness for checkboxes to keep them "friendly."

## 6. Do's and Don'ts

### Do:
*   **Embrace "Breathing Room":** Use the spacing scale generously. If you think there is enough margin, add 8px more.
*   **Use Subject-Driven Imagery:** Pets should be looking toward the content or the user, creating a psychological connection of "trust."
*   **Asymmetric Balance:** Balance a large `display-lg` headline on the left with a floating pet image that breaks the container on the right.

### Don't:
*   **Don't use 1px lines:** Ever. If you need a separator, use a 4px gap or a tonal shift.
*   **Don't use pure black:** Use `on-surface` (#003748) for text to maintain the "Warm Blue" professional tone.
*   **Don't use sharp corners:** Even for "utility" elements like tooltips, the minimum roundedness is `sm` (0.5rem).