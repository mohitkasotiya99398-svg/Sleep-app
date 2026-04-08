# Design System Specification: The Obsidian Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Celestial Curator"**

This design system is not a utility; it is an atmosphere. It rejects the "flatness" of modern SaaS templates in favor of a high-end, editorial experience that feels like a physical gallery viewed at midnight. We move beyond standard UI by embracing **Atmospheric Depth**—using light, blur, and tonal layering rather than lines and boxes.

The system breaks the "template" look through:
*   **Intentional Asymmetry:** Hero elements and typography should utilize generous, "unbalanced" white space to draw the eye.
*   **The Glow Principle:** Elements do not just exist; they radiate. Light is used as a functional tool to indicate hierarchy and interactivity.
*   **Breathing Cadence:** Every transition must feel organic, mimicking a slow, rhythmic inhale and exhale.

---

## 2. Colors & Surface Philosophy

### The "No-Line" Rule
**Prohibition:** 1px solid borders are strictly forbidden for sectioning or containment. 
**Execution:** Boundaries must be defined solely through background shifts. A `surface-container-low` section sitting on a `surface` background provides all the definition a sophisticated eye needs.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked, semi-transparent sheets. 
- **Base Layer:** `surface` (#10131c)
- **Recessed Areas:** `surface-container-lowest` (#0a0e16)
- **Elevated Content:** `surface-container-high` (#262a33)

### The "Glass & Gradient" Rule
To achieve a "signature" feel, floating elements (modals, navigation bars) must use **Glassmorphism**. 
- **Recipe:** `surface-variant` at 60% opacity + `backdrop-blur: 20px`.
- **Signature Texture:** Primary CTAs should not be flat. Use a linear gradient from `primary` (#c0c9ff) to `primary_container` (#9facf4) at a 135° angle to provide a subtle "inner glow."

---

## 3. Typography: The Editorial Voice

We pair the intellectual elegance of a serif with the hyper-modern clarity of a geometric sans-serif.

| Role | Token | Font Family | Size | Character |
| :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | Noto Serif | 3.5rem | Spacious, light weight, -0.02em tracking. |
| **Headline** | `headline-md` | Noto Serif | 1.75rem | Authoritative, elegant. |
| **Title** | `title-lg` | Manrope | 1.375rem | Bold, functional, semi-bold weight. |
| **Body** | `body-lg` | Manrope | 1rem | Highly readable, 1.6 line-height. |
| **Label** | `label-md` | Manrope | 0.75rem | All-caps with 0.1em tracking for metadata. |

**Editorial Note:** Use `display-lg` for impactful, short phrases. The contrast between the serif’s curves and the deep obsidian background creates the "premium" feel.

---

## 4. Elevation & Depth

### The Layering Principle
Depth is achieved by stacking `surface-container` tiers. 
- **Example:** Place a `surface-container-lowest` card on a `surface-container-low` section. This creates a "submerged" effect that is softer and more modern than a drop shadow.

### Ambient Shadows
Where shadows are required (e.g., a floating Action Button), use **Ambient Light** logic:
- **Color:** Use a tinted version of `on-surface` (#e0e2ee) at 5% opacity.
- **Blur:** 40px to 60px. 
- **Offset:** 12px Y-axis. Shadows should feel like a soft glow hitting a surface, not a harsh silhouette.

### The "Ghost Border" Fallback
If accessibility requires a container edge, use a **Ghost Border**: 
- Token: `outline-variant` (#454650) at **15% opacity**. It should be felt, not seen.

---

## 5. Components & Primitive Styling

### Buttons (High-Touch)
- **Primary:** Gradient (`primary` to `primary_container`). Border radius: `full`. Text: `on-primary-fixed`. 
- **Secondary:** Transparent background with a `ghost-border`. On hover, apply a soft `primary` outer glow (5px blur).
- **Mobile Consideration:** Minimum height of 56px for all primary actions to ensure single-handed ease of use.

### Cards & Lists
- **Rule:** Forbid divider lines. 
- **Styling:** Use `surface-container-low` backgrounds. Separate items using `24px` of vertical white space. 
- **Interaction:** On tap/hover, the card should scale to 102% using a "breathing" transition (0.4s ease-in-out).

### Input Fields
- **Background:** `surface-container-highest` at 40% opacity.
- **Active State:** Border-bottom 2px using `primary` color. The rest of the container remains borderless.
- **Micro-copy:** `label-sm` in `on-surface-variant` should "float" 8px above the input.

### Glass Navigation Bar
- **Position:** Bottom-docked for mobile.
- **Effect:** `surface` at 70% opacity + `backdrop-blur: 32px`. 
- **Indicator:** Use a small, glowing dot of `primary` light under the active icon rather than a solid highlight.

---

## 6. Motion: The Breathing UI

Animations must never be "snappy" or aggressive. They should mimic the expansion of a lung.

*   **Page Transitions:** 600ms Fade + 10px Vertical Slide.
*   **Scale Transitions:** When opening a card, use `scale(0.98)` to `scale(1.0)` with a `cubic-bezier(0.4, 0, 0.2, 1)` curve.
*   **The Pulsing Glow:** For empty states or loading, use a subtle opacity pulse on `primary_container` (100% to 60% opacity over 3 seconds).

---

## 7. Do's and Don'ts

### Do
*   **Do** use extreme white space. If you think it’s too much, add 16px more.
*   **Do** use `Noto Serif` for numbers and dates to add a "journalistic" quality.
*   **Do** use `primary` (#c0c9ff) as a light source (glows) rather than a solid fill where possible.

### Don't
*   **Don't** use pure black (#000000). Always use the obsidian `surface` (#10131c).
*   **Don't** use 100% opaque borders. They break the "Celestial" atmosphere.
*   **Don't** use standard "blue" for links. Use `primary` and an underline with 20% opacity.