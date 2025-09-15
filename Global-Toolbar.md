# Global Toolbar

The **Global Toolbar** is a top-right floating control bar for **audio, theme, and accessibility** features.
It is styled by `GlobalToolbar.css` and wired with logic from `theme.js` and `AudioProvider`.

---

## 1. Features

* **Audio Controls**

  * Mute / Unmute toggle
  * Play & Pause buttons
  * Volume slider (`0–1` with `0.01` steps)

* **Theme Controls**

  * Toggle between **light** and **dark** mode
  * Respects system preference (`prefers-color-scheme`) when no explicit theme is set
  * Stores theme choice in `localStorage`

* **Accessibility / Future Controls**

  * Placeholder for text size adjustments (TBD)

---

## 2. Structure

```jsx
<div className="gtb" role="toolbar">
  {/* Audio Group */}
  <div className="gtb-group">
    <button>Mute/Unmute</button>
    <button>Play</button>
    <button>Pause</button>
    <input type="range" className="gtb-slider" />
  </div>

  {/* Appearance Group */}
  <div className="gtb-group">
    <button disabled>Text Size</button>
    <button onClick={toggleTheme}>Light/Dark</button>
  </div>
</div>
```

Each group (`.gtb-group`) contains buttons styled consistently with tokens (`--gtb-bg`, `--gtb-fg`, `--gtb-hover`, etc.).

---

## 3. Theme Logic

Handled in **`theme.js`**:

* **Effective Theme** = explicit `data-theme` or system preference.
* **toggleTheme()** → flips light/dark, updates DOM + `localStorage`.
* **cycleTheme()** → rotates through dark → light → auto.
* **onSystemThemeChange(cb)** → subscribes to OS theme changes when in auto mode.

```js
// Flip theme immediately
const next = toggleTheme(); // 'light' or 'dark'
setEffectiveTheme(next);
```

Applied by setting the attribute on `<html>`:

```html
<html data-theme="dark">
```

---

## 4. Styling

* Toolbar is styled in `GlobalToolbar.css` using tokens:

  * **Background** → `--gtb-bg` (glass blur)
  * **Text/Icons** → `--gtb-fg`, `--gtb-fg-muted`
  * **Buttons** → hover background (`--gtb-hover`) + radius/spacing tokens
  * **Slider** → track (`--gtb-track`) + thumb glow (`--gtb-thumb-glow`)

Example:

```css
.gtb {
  position: fixed;
  top: 12px; right: 12px;
  display: inline-flex;
  gap: var(--gtb-gap);
  background: var(--gtb-bg);
  color: var(--gtb-fg);
  backdrop-filter: blur(6px);
}
.gtb-btn {
  border: none;
  background: transparent;
  border-radius: var(--gtb-btn-radius);
}
```

---

## 5. How to Modify

* **Add a new control** → put it inside a `.gtb-group` with class `.gtb-btn`.
* **Change icons** → replace SVG with another Lucide (or custom) icon.
* **Customize theme colors** → edit tokens in `tokens.css`:

```css
:root[data-theme="light"] {
  --gtb-bg: rgba(245,248,255,.6);
  --gtb-fg: #0f172a;
}
:root[data-theme="dark"] {
  --gtb-bg: rgba(12,14,20,.62);
  --gtb-fg: #ffffff;
}
```

* **Per-page override** → redefine tokens in a wrapper:

```css
.page-intro {
  --gtb-bg: rgba(255,0,100,.3); /* pink glow only on intro page */
}
```