# Design System Strategy: The Sovereign Quantitative

## 1. Overview & Creative North Star
**The Creative North Star: "The Obsidian Ledger"**

This design system is built to reflect the precision of high-frequency trading and the quiet confidence of elite wealth management. We are moving away from the "FinTech Startup" look—characterized by playful rounded corners and vibrant flat colors—and toward a "Sovereign" aesthetic. The goal is to create a digital environment that feels like a private trading floor at midnight: silent, high-performance, and immensely valuable.

To break the "template" look, we utilize **Asymmetric Weighting**. This means hero layouts should favor heavy left-aligned typography balanced by ethereal, floating 3D glass elements on the right. We avoid rigid grids in favor of wide, expansive margins and overlapping components that suggest a multi-layered depth of information.

---

## 2. Colors: Tonal Depth & The Emerald Pulse

The color palette is rooted in `surface` (#0e0e0f), a deep obsidian that serves as our "infinite" backdrop. 

### The "No-Line" Rule
Standard UI relies on borders to separate content. This design system prohibits it. Boundaries must be defined strictly through:
- **Background Shifts:** Use `surface-container-low` (#131314) for large section blocks and `surface-container-high` (#201f21) for interactive components.
- **Tonal Transitions:** Contrast is achieved by placing a `surface-bright` (#2c2c2d) element against the `surface-dim` (#0e0e0f) background.

### The "Glass & Gradient" Rule
To inject "soul" into the dark interface, use **Electric Emerald** (`primary` - #3fff8b) sparingly. 
- **Signature CTAs:** Should utilize a linear gradient from `primary` (#3fff8b) to `primary-container` (#13ea79) at a 135-degree angle.
- **Glassmorphism:** Floating cards (e.g., performance metrics) must use `surface-container-highest` at 60% opacity with a `backdrop-filter: blur(20px)`. This creates a "frosted obsidian" effect that allows background motion cues to bleed through.

---

## 3. Typography: Editorial Authority

We pair the intellectual heritage of a serif with the clinical precision of a modern sans-serif.

*   **Display & Headlines (Newsreader):** This serif choice conveys "Prestige." Use `display-lg` for hero statements. Tighten letter-spacing by -2% to give it a sharp, editorial "New York Times" edge.
*   **Body (Inter):** This represents "Intelligence." It should be used for all functional data.
*   **Labels (Manrope):** Use `label-md` for all technical data points, tickers, and micro-copy. Manrope’s geometric nature suggests a high-performance, calculated environment.

**Hierarchy Note:** Use `on-surface-variant` (#adaaab) for secondary body text to ensure the eye is immediately drawn to the high-contrast `on-surface` (#ffffff) headlines.

---

## 4. Elevation & Depth: The Layering Principle

We achieve 3D depth through **Tonal Layering** rather than traditional drop shadows.

*   **The Stacking Rule:** 
    1.  **Base:** `surface` (#0e0e0f)
    2.  **Section:** `surface-container-low` (#131314)
    3.  **Component:** `surface-container-highest` (#262627)
*   **Ambient Shadows:** For floating elements, use a "glow" shadow rather than a dark one. Use `surface-tint` (#3fff8b) at 5% opacity with a 40px blur to simulate the emerald glow of a trading terminal.
*   **The Ghost Border:** Where separation is mission-critical (e.g., input fields), use `outline-variant` (#484849) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** Gradient of `primary` to `primary-container`. `rounded-sm` (0.125rem) for a sharp, aggressive professional look. No shadows.
*   **Secondary:** `surface-container-highest` background with an `on-surface` label. 
*   **Tertiary:** Text-only in `primary-fixed`, using a 1px `primary` underline that expands on hover.

### Cards & Data Modules
*   **Strict Rule:** Forbid divider lines. Use `surface-container-low` for the card body and `surface-container-high` for the header area of the card.
*   **Spacing:** Increase vertical padding to `2rem` (32px) to allow the data to "breathe," signaling luxury and lack of clutter.

### Input Fields
*   **Style:** Minimalist. Only a bottom "Ghost Border." When focused, the border transitions to 100% `primary` opacity with a subtle emerald outer glow.

### Signature Component: The Performance Ticker
A custom horizontal scrolling component using `surface-container-lowest` (#000000) background, displaying real-time or historical trade data using `label-sm` in `tertiary` (#57bcff) for a "Bloomberg Terminal" feel.

---

## 6. Do’s and Don’ts

### Do:
*   **Use Intentional Asymmetry:** Align text to the left and leave large areas of "obsidian" empty space to the right to suggest scale.
*   **Embrace High Contrast:** Keep text pure white (#ffffff) against the dark surfaces to ensure maximum readability and "pop."
*   **Smooth Motion:** All transitions must use `cubic-bezier(0.2, 0, 0, 1)` (Power4.out) for a heavy, premium feel.

### Don’t:
*   **Don't use 100% Opaque Borders:** This shatters the "glass and stone" illusion. Use background shifts instead.
*   **Don't use Rounded Corners > 8px:** We are building for an elite trader, not a social app. Keep corners `sm` (2px) or `md` (6px).
*   **Don't Overuse Emerald:** If everything is `primary`, nothing is important. Use it only for success states, CTAs, and active data pulses.