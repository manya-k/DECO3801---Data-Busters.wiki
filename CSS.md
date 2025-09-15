# 🎛️ CSS & Theming Guide

The project uses **`tokens.css`** as the foundation for all design choices.
Everything (colors, fonts, sizes, shadows, motion) is stored as **CSS variables** so you can change one place and update the whole UI.

---

## 1. Structure of `tokens.css`

* **Global tokens** → colors, fonts, spacing, motion, shadows.
* **Component tokens** → button styles, toolbar tokens, choice cards.
* **Background tokens** → glitch palette & vignette gradients.
* **Theme overrides** → `[data-theme="light"]` / `[data-theme="dark"]` update variables per mode.
* **Media queries** → handle system dark mode and reduced motion.

---

## 2. How Variables Work

CSS variables are declared in `:root` and consumed everywhere with `var(--token-name)`.
For example:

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

Change `--color-text` once in `tokens.css` → all text across pages updates.

---

## 3. Light & Dark Mode

Themes are applied with a `data-theme` attribute on `<html>`:

```html
<html data-theme="light">...</html>
<html data-theme="dark">...</html>
```

Each theme overrides only what’s different:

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

---

## 4. Component Tokens

Each major UI part has its own token group. For example:

**Buttons**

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

**Toolbar**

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

#### Note: The SVG for Icons in Toolbar are Sourced from [here](https://lucide.dev/icons/)

---

## 5. Modifying Pages

For **global changes** → edit `tokens.css`.
For **per-page overrides**, redefine tokens inside a page wrapper:

```css
.page-about {
  --bg-canvas: #111827; /* custom background for About page */
  --color-accent: #ff4081; /* page-specific accent */
}
```