# Global Toolbar

The **Global Toolbar** is a top-right floating control bar for **audio, theme, and accessibility** features.
It is styled by `GlobalToolbar.css` and wired with logic from `theme.js`, `AudioProvider`, and (for narration) `useTTS`.

---

## 1. Features

### Audio Controls

* Mute / Unmute
* Play & Pause
* Volume slider (`0–1`, step `0.01`)

### Theme Controls

* Toggle **light / dark**
* Respects OS preference (`prefers-color-scheme`) if no explicit theme
* Persists choice in `localStorage`

### Accessibility

* **Text Size**: A− / Reset / A+
  (persisted as `textZoom`, clamped between `0.85–1.35`)
* **Text-to-Speech (TTS)** via `useTTS` hook
  (ducks BGM, silent preload, persisted as `tts_enabled`)

---

## 2. Structure

### 2.1 Global Toolbar

```jsx
<div className="gtb" role="toolbar">
  {/* Audio */}
  <div className="gtb-group">
    <button onClick={onToggleMute}>Mute/Unmute</button>
    <button onClick={play}>Play</button>
    <button onClick={pause}>Pause</button>
    <input type="range" className="gtb-slider" />
  </div>

  {/* Appearance */}
  <div className="gtb-group">
    <div className="gtb-textsize">{/* A− / Reset / A+ */}</div>
    <button onClick={toggleTheme}>Light/Dark</button>
  </div>
</div>
```

### 2.2 How it works

* `useBgm()` → provides mute, volume, play, pause.
* `applyZoom()` → updates a CSS var (`--text-zoom`) and persists.
* `toggleTheme()` → flips theme, syncs with `<html data-theme="...">`.

---

## 3. Theme Logic

```js
// theme.js
const next = toggleTheme();  // 'light' or 'dark'
setEffectiveTheme(next);     // update React state
```

* **Effective Theme** = explicit `data-theme` OR system preference.
* `cycleTheme()` → dark → light → auto.
* `onSystemThemeChange(cb)` → listens for OS changes (when auto).

Applied via attribute:

```html
<html data-theme="dark">
```

---

## 4. Styling

### 4.1 Core tokens

```css
:root {
  --text-zoom: 1;  
  --text-zoom-min: 0.85;
  --text-zoom-max: 1.35;
  --text-zoom-capped: clamp(var(--text-zoom-min), var(--text-zoom), var(--text-zoom-max));
}
html { font-size: calc(16px * var(--text-zoom-capped)); }
```

### 4.2 Toolbar basics

```css
.gtb {
  position: fixed; top: 12px; right: 12px;
  display: inline-flex; gap: var(--gtb-gap);
  background: var(--gtb-bg); color: var(--gtb-fg);
  backdrop-filter: blur(6px);
}
.gtb-btn {
  border: none; background: transparent;
  border-radius: var(--gtb-btn-radius);
}
```

---

## 5. How to Modify

### 5.1 Add new control

Put inside a `.gtb-group` and style with `.gtb-btn`.

### 5.2 Change icons

Swap inline SVG → another Lucide or custom SVG.

### 5.3 Customize theme colors

```css
:root[data-theme="light"] { --gtb-bg: rgba(245,248,255,.6); --gtb-fg: #0f172a; }
:root[data-theme="dark"]  { --gtb-bg: rgba(12,14,20,.62);  --gtb-fg: #fff; }
```

### 5.4 Per-page overrides

```css
.page-intro { --gtb-bg: rgba(255,0,100,.3); }
```

### 5.5 Text zoom handler

```js
const applyZoom = (z) => {
  const clamped = Math.min(1.35, Math.max(0.85, z));
  document.documentElement.style.setProperty("--text-zoom", clamped);
  localStorage.setItem("textZoom", clamped);
};
```

### 5.6 TTS hook usage

```js
import useTTS from "../hooks/useTTS";
const { speak, cancel, supported } = useTTS(true, 0.25);

useEffect(() => {
  if (supported) speak("Welcome!");
  return cancel; // stop on unmount
}, []);
```

---