The **Global Toolbar** is a top-right floating control bar for **audio**, **theme**, and **accessibility** features.
It’s styled by `GlobalToolbar.css` and uses logic from `theme.js`, `AudioProvider`, and `useTTS`.

### 1) Features

* **Audio**

  * Mute / Unmute
  * Play & Pause
  * Volume slider (0–1, step 0.01)
* **Theme**

  * Toggle **light / dark**
  * Respects system preference (`prefers-color-scheme`) when no explicit theme is set
  * Persists choice in `localStorage`
* **Accessibility**

  * **Text Size** controls (A− / Reset / A+) with safe bounds (keeps UI stable)
  * **TTS (Text-to-Speech)** auto-ducks background audio and can be toggled or driven by audio state.

---

## 2) Structure (minimal JSX)

```jsx
<div className="gtb" role="toolbar" aria-label="Global toolbar">
  {/* Audio */}
  <div className="gtb-group" aria-label="Audio">
    <button className="gtb-btn" aria-label="Mute/Unmute">{/* icon */}</button>
    <div className="gtb-seg">
      <button className="gtb-btn" aria-label="Play">{/* icon */}</button>
      <button className="gtb-btn" aria-label="Pause">{/* icon */}</button>
    </div>
    <label className="gtb-slider-label" aria-label="Volume">
      <input className="gtb-slider" type="range" min="0" max="1" step="0.01" />
    </label>
  </div>

  {/* Appearance */}
  <div className="gtb-group" aria-label="Appearance">
    <div className="gtb-textsize" aria-label="Text size">
      <button className="gtb-btn">A−</button>
      <button className="gtb-btn">{/* A↔ icon */}</button>
      <button className="gtb-btn">A+</button>
    </div>
    <button className="gtb-btn" aria-label="Toggle theme">{/* sun/moon */}</button>
  </div>
</div>
```

Each group (`.gtb-group`) contains consistently styled controls using tokens (`--gtb-bg`, `--gtb-fg`, `--gtb-hover`, …).

---

## 3) Theme Logic (in `theme.js`)

* **Effective theme** = explicit `data-theme` or system preference.
* `toggleTheme()` → flips `light`/`dark`, updates `<html>` + `localStorage`.
* `cycleTheme()` → rotates `dark → light → auto`.
* `onSystemThemeChange(cb)` → notifies when OS theme changes (used in **auto** mode).

**Usage**

```js
// Flip theme and update local state
const next = toggleTheme(); // 'light' | 'dark'
setEffectiveTheme(next);
```

**Applied on root**

```html
<html data-theme="dark">
```

---

## 4) Styling (key bits)

```css
.gtb {
  position: fixed; top: 12px; right: 12px;
  display: inline-flex; gap: var(--gtb-gap);
  background: var(--gtb-bg); color: var(--gtb-fg);
  backdrop-filter: blur(6px);
}

.gtb-btn { border: 0; background: transparent; border-radius: var(--gtb-btn-radius); }
.gtb-btn:hover { background: var(--gtb-hover); }
```

Tokens live in `tokens.css`:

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

Per-page override:

```css
.page-intro { --gtb-bg: rgba(255,0,100,.3); }
```

---

## 5) Text Resizing — How it Works

### a) Tokens (safe clamped zoom)

```css
/* tokens.css (or global tokens) */
:root {
  --text-zoom: 1;        /* live value set by JS */
  --text-zoom-min: 0.85; /* lower bound */
  --text-zoom-max: 1.35; /* upper bound (keeps UI stable) */
  --text-zoom-capped: clamp(var(--text-zoom-min), var(--text-zoom), var(--text-zoom-max));
}

html { font-size: calc(16px * var(--text-zoom-capped)); }
```

> All rem-based typography scales automatically. UI stays readable due to clamp.

### b) Toolbar logic

```js
// constants
const TEXT_ZOOM_KEY = "textZoom";
const ZMIN = 0.85, ZMAX = 1.35, ZSTEP = 0.05, ZDEFAULT = 1;

// read + clamp
const initialZoom = (() => {
  const saved = parseFloat(localStorage.getItem(TEXT_ZOOM_KEY) || String(ZDEFAULT));
  return Number.isFinite(saved) ? Math.min(ZMAX, Math.max(ZMIN, saved)) : ZDEFAULT;
})();

// apply + persist
function applyZoom(z) {
  const clamped = Math.min(ZMAX, Math.max(ZMIN, z));
  document.documentElement.style.setProperty("--text-zoom", String(clamped));
  localStorage.setItem(TEXT_ZOOM_KEY, String(clamped));
}
```

### c) Toolbar handlers

```js
// init once (e.g., in useEffect)
applyZoom(initialZoom);

// buttons
onSmaller = () => applyZoom(initialZoom - ZSTEP);
onReset   = () => applyZoom(ZDEFAULT);
onLarger  = () => applyZoom(initialZoom + ZSTEP);
```

> That’s all: the slider isn’t required for text size. Rem-based CSS takes care of the rest.

---

## 6) TTS from Toolbar — How it’s Used

**Hook**: `useTTS(defaultEnabled = true, duckLevel = 0.25)`

* Preloads voices to avoid first-speak lag.
* **Ducks** background music while speaking via `AudioProvider`.
* Respects app volume/mute.
* API: `{ speak(text), cancel(), enabled, setEnabled, isSpeaking, supported }`

### a) Typical wiring (no extra buttons)

Your earlier requirement: **“if audio is playing, narration is on; if paused, narration is off.”**

```jsx
import useTTS from "../hooks/useTTS";
import { useBgm } from "../../audio/AudioProvider";

export default function GlobalToolbar() {
  const { isMuted, volume, play, pause, setVolume, isPlaying } = useBgm(); // isPlaying provided by AudioProvider
  const { speak, cancel, setEnabled, enabled } = useTTS(true);

  // Keep TTS enabled only while music is playing (and not muted)
  useEffect(() => {
    const on = isPlaying && !isMuted;
    setEnabled(on);
    if (!on) cancel(); // stop narration if user pauses/mutes
  }, [isPlaying, isMuted, setEnabled, cancel]);

  // Example: announce when user hits Play
  const onPlay = () => {
    play();
    // short, non-intrusive line (queued after playback begins)
    speak("Narration enabled.");
  };

  // ...render toolbar (Play uses onPlay; Pause calls pause(), which disables TTS via effect)
}
```

> Replace the sample `speak("Narration enabled.")` with your actual narration triggers (e.g., current scene text, caption stream, or a queued narration manager).

### b) What the hook does (key lines)

```js
// inside useTTS
utter.volume = isMuted ? 0 : Math.max(0.1, Math.min(1, volume)); // map to app volume
utter.onstart = () => setIsSpeaking(true);
utter.onend   = () => { setIsSpeaking(false); setDucking(false); };
```

> While TTS speaks, background music is **ducked**; it restores on end/error/cancel.

---

## 7) Summary (API)

* **Theme**

  * `getEffectiveTheme()` → `'light' | 'dark'`
  * `getAttrTheme()` → `'light' | 'dark' | null` (explicit attr or none)
  * `toggleTheme()` → flips and returns the next theme
  * `onSystemThemeChange(cb)` → subscribe to OS changes (useful in auto mode)

* **Audio (`AudioProvider`)**

  * `isPlaying`, `isMuted`, `volume`
  * `play()`, `pause()`, `mute()`, `unmute()`, `setVolume(v)`
  * `setDucking(on, level?)` (used by TTS internally)

* **TTS (`useTTS`)**

  * `speak(text)`, `cancel()`
  * `enabled`, `setEnabled(bool)`, `isSpeaking`, `supported`

---

## 8) Quick Customize

* **Add a control**: place it in a `.gtb-group` and use `.gtb-btn`.
* **Change icons**: swap inline SVGs (Lucide paths or custom).
* **Theme colors**: edit tokens in `tokens.css`.
* **Per-page style**: override tokens in a page-wrapper.