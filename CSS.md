The project uses **`tokens.css`** as the foundation for all visual design.
Every color, font, size, motion, and shadow is defined as a **CSS variable**, so changing a single token updates the entire interface.

This system ensures **visual consistency**, **easy theming**, and **scalable customization** across all screens.

---

## **1. Folder & File Structure**

All styling files are located under:

```
frontend/src/styles/
```

### **Structure Overview**

| File                         | Purpose                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **`tokens.css`**             | Core global design tokens (colors, fonts, spacing, shadows, motion). Central reference for all other styles. |
| **`BasePage.css`**           | Styles for the base screen layout (background image, content container, layering).                           |
| **`Button.css`**             | Shared styles and gradients for all buttons (`.btn-primary`, `.btn-secondary`, `.btn-back`, `.choice-btn`).  |
| **`GlobalToolbar.css`**      | Defines layout and icon colors for the top-right global toolbar (audio, theme toggle, text size).            |
| **`GamePlay.css`**           | Screen-specific layout and animation styles for the gameplay flow (scenario/question).                       |
| **`Gallery.css`**            | Grid and animation tokens for the end-gallery / results reflection view.                                     |
| **`FeedbackScreen.css`**     | Styles for the feedback input interface.                                                                     |
| **`LoadingScreen.css`**      | Spinner animations and fun fact transitions.                                                                 |
| **`MultiPlayerLobby.css`**   | Layout and join/host visuals for multiplayer mode.                                                           |
| **`RoomDestroyedPopup.css`** | Popup dialog styling for disconnection or room error alerts.                                                 |
| **`VotingDisplay.css`**      | UI for multiplayer choice-voting reveal.                                                                     |

All these files **inherit** or **reference** variables from `tokens.css`.

---

## **2. Structure of `tokens.css`**

`tokens.css` is divided into logical sections:

* **Global Tokens** → shared foundation (colors, fonts, spacing, shadows, transitions)
* **Component Tokens** → for reusable UI parts (buttons, toolbar, overlays)
* **Background Tokens** → glitch palette, vignette gradients, and overlay glass effects
* **Theme Overrides** → `[data-theme="light"]` / `[data-theme="dark"]`
* **Media Queries** → for system-level dark mode and reduced motion preferences

---

## **3. How Variables Work**

Tokens are defined in `:root` and referenced using `var(--token-name)`.

```css
:root {
  --color-text: #ffffff;
  --font-display: 'Orbitron', sans-serif;
  --fs-title: 4rem;
}

.title {
  font-family: var(--font-display);
  font-size: var(--fs-title);
  color: var(--color-text);
}
```

Changing `--color-text` in `tokens.css` once updates the entire UI instantly.

---

## **4. Light & Dark Theme System**

Themes are applied via a `data-theme` attribute on the `<html>` element:

```html
<html data-theme="light">...</html>
<html data-theme="dark">...</html>
```

Each theme overrides only necessary variables:

```css
:root[data-theme="light"] {
  --bg-canvas: #f6f9fc;
  --glitch-1: #e9eff6;
  --glitch-2: #cfd9e8;
  --glitch-3: #aabbd3;
}

:root[data-theme="dark"] {
  --bg-canvas: #000000;
  --glitch-1: #2b4539;
  --glitch-2: #61dca3;
  --glitch-3: #61b3dc;
}
```

Theme switching is handled dynamically by **`/src/theme/theme.js`**,
which syncs the **system theme** or **user toggle** from the toolbar.

---

## **5. Component Tokens**

Each major UI component has its own variable group inside `tokens.css`.

### **Buttons**

```css
:root {
  --btn-primary-grad-start: #1e40af;
  --btn-primary-grad-end: #3b82f6;
  --btn-primary-text: #ffffff;
}

.btn-primary {
  background: linear-gradient(145deg, var(--btn-primary-grad-start), var(--btn-primary-grad-end));
  color: var(--btn-primary-text);
}
```

### **Toolbar**

```css
:root {
  --gtb-bg: rgba(18,20,28,0.55);
  --gtb-fg: #ffffff;
}

.gtb {
  background: var(--gtb-bg);
  color: var(--gtb-fg);
}
```

> **Note:** Toolbar icons use [Lucide Icons](https://lucide.dev/icons/).

---

## **6. Background & Motion Tokens**

Used for animated screens and base layout effects.

```css
:root {
  --bg-glitch-1: #61dca3;
  --bg-glitch-2: #7b00ff;
  --bg-vignette-inner: rgba(0,0,0,0.4);
  --bg-vignette-outer: rgba(0,0,0,0.7);
  --ease-standard: cubic-bezier(0.4, 0, 0.2, 1);
  --dur-fade: 1.2s;
}
```

These tokens control:

* **LetterGlitch** background palette
* Transition timing (`fade-in`, `crawl`, etc.)
* Overlay transparency and glow shadows

---

## **7. Customizing per Page**

For **global design changes** → edit `tokens.css`.
For **per-screen overrides**, redefine tokens inside a scoped wrapper:

```css
.page-gallery {
  --color-accent: #ff4081;
  --bg-canvas: #111827;
}
```

Each page can redefine a subset of variables without breaking shared styling.

---

## **8. Design System Summary**

| Category       | Example Tokens                                  | Purpose                           |
| -------------- | ----------------------------------------------- | --------------------------------- |
| **Colors**     | `--color-accent`, `--color-text`, `--bg-canvas` | Palette + readability             |
| **Typography** | `--font-display`, `--fs-title`, `--fs-body`     | Text hierarchy                    |
| **Motion**     | `--dur-fade`, `--ease-standard`                 | Animation consistency             |
| **Shadows**    | `--shadow-subtle`, `--shadow-strong`            | Depth and glow                    |
| **Layout**     | `--space-sm`, `--space-lg`, `--radius-md`       | Spacing and shape                 |
| **Components** | `--btn-primary-*`, `--gtb-*`                    | Button, toolbar, overlay behavior |

---

## **9. Quick Reference**

Every screen-level file imports `tokens.css` first:

```css
@import url('/src/styles/tokens.css');
```

This ensures all design variables remain **consistent** and **updatable in one place**.

---

### **Summary**

`tokens.css` is the **design root** — every color, font, animation, and accent in the interface is powered by these tokens.
Editing one file updates the entire UI while maintaining **accessibility**, **readability**, and **thematic consistency**.