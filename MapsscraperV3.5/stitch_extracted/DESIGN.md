# Design System Strategy: The Editorial Guardian

## 1. Overview & Creative North Star
Insurance is often perceived as a dense, overwhelming utility. This design system seeks to transform that perception through a Creative North Star titled **"The Editorial Guardian."** 

We are moving away from the "generic corporate portal" and toward a high-end, editorial experience that feels like a premium lifestyle publication. We achieve this through "breathable" layouts, intentional asymmetry—where images and text blocks intentionally overlap—and a hierarchy that prioritizes clarity over density. By leveraging a sophisticated Spanish-language typographic scale, we emphasize trust and protection through a lens of modern luxury and accessibility.

---

## 2. Colors: Tonal Architecture
Our palette uses deep oceanic blues and crisp surfaces to establish an immediate sense of institutional stability.

### The "No-Line" Rule
To maintain a high-end aesthetic, **1px solid borders are strictly prohibited for sectioning.** The interface must never look like a series of boxes. Instead, boundaries are defined by:
- **Background Shifts:** Moving from `surface` (#f7f9fb) to `surface_container_low` (#f2f4f6).
- **Tonal Transitions:** Using subtle background color blocks to separate content logically.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper. 
- Use `surface_container_lowest` (#ffffff) for primary cards to make them "pop" against a `surface_container` (#eceef0) background. 
- Nesting should follow a logical elevation: the most actionable content resides on the highest (brightest) surface.

### The "Glass & Gradient" Rule
For floating elements like "Get a Quote" sticky bars or mobile navigation, use **Glassmorphism**:
- Background: `surface` at 80% opacity.
- Backdrop-blur: `12px` to `20px`.
- This ensures the UI feels integrated and ethereal, rather than static.

### Signature Textures
Apply a subtle linear gradient to primary CTAs and Hero backgrounds:
- **Primary CTA:** From `primary` (#002c6a) to `primary_container` (#1f4385) at a 135-degree angle. This adds a "silk" finish that flat hex codes cannot replicate.

---

## 3. Typography: The Voice of Authority
We utilize a dual-typeface system to balance modern precision with editorial warmth.

*   **Display & Headlines (Manrope):** Chosen for its geometric clarity and professional weight. Manrope’s wide apertures ensure that Spanish characters (like ñ, á, é) remain legible and elegant even at large scales.
*   **Body & Labels (Inter):** A workhorse for readability. Inter provides the "utility" required for dense insurance policy details while maintaining a clean, neutral tone.

**Editorial Scaling:**
- Use `display-lg` (3.5rem) for hero statements to create a "magazine cover" feel.
- Pair `headline-sm` (1.5rem) with generous `body-lg` (1rem) line heights (1.6+) to ensure the Spanish text—which typically runs 20% longer than English—has room to breathe without feeling cramped.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are often a crutch for poor layout. In this system, we use **Tonal Layering**.

- **The Layering Principle:** Place a `surface_container_lowest` card on a `surface_container_low` background. The difference in hex value creates a "soft lift" that is felt rather than seen.
- **Ambient Shadows:** When a true float is required (e.g., a modal or floating action button), use a "Sunken Shadow":
    - Blur: `32px` to `48px`.
    - Opacity: 4-6% of `on_surface`.
    - Spread: `-4px` to keep the shadow tucked under the element.
- **The "Ghost Border" Fallback:** If a container requires a boundary (e.g., input fields), use the `outline_variant` token at **15% opacity**. Never use a 100% opaque border.

---

## 5. Components: Refined Interaction

### Buttons
- **Primary:** `primary` background with `on_primary` text. Use `xl` (0.75rem) roundedness. No borders.
- **Secondary:** `surface_container_highest` background with `primary` text. This feels more integrated than an outlined button.
- **Tertiary:** Text-only with an underline that appears on hover, utilizing the `secondary` (#00677d) color for accent.

### Cards & Lists
- **Rule:** Forbid divider lines.
- **Execution:** Separate list items using 16px to 24px of vertical white space. For cards, use a slight background color shift (`surface_container_low`) to define the hit area.
- **Imagery:** Cards should feature high-quality photography of professionals or families with a subtle `2px` inner glow in `surface_container_lowest` to "frame" the image.

### Input Fields
- **Default State:** `surface_container_low` background with a "Ghost Border" (15% `outline_variant`). 
- **Focus State:** 2px solid `primary_container` bottom-border only. This keeps the form feeling "open" and editorial.

### Service Chips
- Use `secondary_fixed` (#b2ebff) for background and `on_secondary_fixed` (#001f27) for text. These provide a "medical/clean" professional pop against the deeper blues.

---

## 6. Do's and Don'ts

### Do
- **Do use intentional asymmetry.** Let a portrait of a family overlap the edge of a background container by 40px.
- **Do embrace white space.** If a section feels "almost finished," add 24px more padding.
- **Do prioritize Spanish legibility.** Ensure all line-heights are set to at least 1.5 to accommodate diacritics.
- **Do use high-contrast type.** Pair a `display-sm` headline with a `label-md` uppercase sub-header for a sophisticated hierarchy.

### Don't
- **Don't use 1px black or grey borders.** It makes the brand look like a template.
- **Don't use "Pure" black (#000000) for text.** Use `on_surface` (#191c1e) to reduce eye strain and maintain a premium feel.
- **Don't use standard drop shadows.** If the element doesn't look elevated through color alone, re-evaluate the surface hierarchy.
- **Don't clutter.** Avoid putting more than three key value propositions in a single horizontal row. Use a vertical list or a staggered grid instead.