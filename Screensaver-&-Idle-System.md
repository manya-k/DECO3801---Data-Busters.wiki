This document explains how the **screensaver system** works, how it connects to the **idle detection hook**, and how to integrate or modify it in the project.

The system ensures that when the user is **inactive for a certain time**, a **screensaver** appears (for exhibition/public installations).
It also includes a separate utility (`IdleHomeReset`) that automatically returns the user to the **home screen ("/")** after extended inactivity.

---

## 1. Overview

### Components Involved

| Component               | Purpose                                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------------------- |
| **`Screensaver.jsx`**   | Displays an animated idle overlay (rotating text rings, logo, hints). Appears after inactivity. |
| **`useIdle.js`**        | A custom React hook that detects user inactivity (mouse, touch, keyboard, etc.).                |
| **`IdleHomeReset.jsx`** | A lightweight global utility that automatically returns to `/` when idle for too long.          |

These three pieces together form a **modular idle management system**:

* `useIdle` handles detection
* `Screensaver` handles visuals and transitions
* `IdleHomeReset` handles global route reset

---

## 2. File Structure

```
📦src
 ┣ 📂components
 ┃ ┣ 📜useIdle.js            # custom hook for detecting inactivity
 ┃ ┣ 📜Screensaver.jsx       # animated idle screen overlay
 ┃ ┗ 📜IdleHomeReset.jsx     # redirects user to home on inactivity
 ┣ 📂styles
 ┃ ┗ 📜tokens.css            # contains shared color and animation tokens
 ┗ 📜App.jsx                 # where IdleHomeReset is registered globally
```

---

## 3. `useIdle` Hook

`useIdle` detects when the user has been **inactive** for a given duration (`idleMs`) and triggers callbacks accordingly.

### Usage Example

```jsx
import useIdle from "../components/useIdle";

function MyComponent() {
  const isIdle = useIdle({
    idleMs: 60000,             // 1 minute
    onIdle: () => console.log("User is idle"),
    onActive: () => console.log("User is active again"),
  });

  return <p>{isIdle ? "Idle..." : "Active"}</p>;
}
```

### Features

* Tracks pointer, touch, keyboard, and scroll activity
* Supports **tab visibility detection**
* Calls `onIdle` when user is inactive
* Calls `onActive` when user resumes activity
* Returns current idle state (`true` / `false`)

### Typical Use Cases

* Auto-dismissing popups
* Triggering screensavers
* Resetting UI state or navigation on inactivity

---

## 4. `Screensaver.jsx`

The **Screensaver** component uses `useIdle` internally to **display an animated idle overlay**.
When the user interacts again, it smoothly **fades out** using Framer Motion animations.

### Example Usage

```jsx
import Screensaver from "../components/Screensaver";

function App() {
  return (
    <Screensaver
      idleMs={600000}  // 10 minutes before appearing
      onDismiss={() => console.log("User resumed interaction")}
      onShow={() => console.log("Screensaver activated")}
      title="30B"
      subtitle="Speculative Futures of Memory"
    />
  );
}
```

### Properties

| Prop            | Type       | Default                                                                | Description                                         |
| --------------- | ---------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| **idleMs**      | `number`   | `600000` (10 min)                                                      | Time of inactivity before screensaver shows         |
| **initialShow** | `boolean`  | `true`                                                                 | Show screensaver immediately on first load          |
| **onDismiss**   | `function` | —                                                                      | Called when the user interacts (click, keypress)    |
| **onShow**      | `function` | —                                                                      | Called when the screensaver appears due to idleness |
| **title**       | `string`   | `"30B"`                                                                | Central logo text                                   |
| **subtitle**    | `string`   | `"Speculative Futures of Memory"`                                      | Subtitle below logo                                 |
| **hint**        | `string`   | `"Tap anywhere to begin"`                                              | Hint text below subtitle                            |
| **tagline**     | `string`   | `"• NAVIGATING THE FUTURE • ETHICS • IDENTITY • SPECULATION • TECH •"` | Text repeated around circular halos                 |

---

## 5. How It Works

### 5.1 Structure

The `Screensaver` uses **Framer Motion** for animations and **SVG** for circular text rings.

**Layers:**

1. **SVG Halo** — Two rotating text rings:

   * Outer ring: clockwise text around the logo
   * Inner ring: counterclockwise text for variation
2. **Center Section** — Title, subtitle, and hint text
3. **Motion Container** — Handles fade-in/fade-out transitions

**Accessibility:**

* The entire screensaver acts as a **dialog (`role="dialog"`)**
* Dismissible via mouse/touch or keys (**Enter**, **Space**, **Escape**)
* `aria-modal="true"` ensures focus isolation while active

---

### 5.2 Dynamic Tagline Wrapping

The circular text rings automatically **calculate how many copies** of the tagline are needed to fill the path.

This is done with `useLayoutEffect()`:

```js
const fit = (pathEl, base) => {
  const L = pathEl.getTotalLength();
  const n = Math.ceil(L / (base.length * 6.5));
  return ((base + "   ").repeat(n)).trim();
};
```

This ensures clean wrapping regardless of tagline length or font scaling.

---

### 5.3 Interactions

| User Action                  | Behavior                  |
| ---------------------------- | ------------------------- |
| **Idle** for `idleMs`        | Screensaver fades in      |
| **Click / Touch / Keypress** | Screensaver fades out     |
| **Escape / Enter / Space**   | Also dismiss screensaver  |
| **Idle again later**         | Reactivates automatically |

---

### 5.4 Example Integration

You can mount it at a global level (e.g., in `App.jsx` or `MainGameScreen.jsx`):

```jsx
<Screensaver
  idleMs={600000}
  title="30B"
  subtitle="Speculative Futures of Memory"
  onDismiss={() => console.log("Dismissed")}
  onShow={() => console.log("Activated")}
  hint="Tap anywhere to begin"
/>
```

---

## 6. `IdleHomeReset.jsx`

This component runs in the background and **redirects the user back to the home route (`"/"`)** after prolonged inactivity.

It’s meant for **public installations or museum use**, where users may leave the app idle.

### Example Usage

```jsx
import IdleHomeReset from "../components/IdleHomeReset";

function App() {
  return (
    <>
      <IdleHomeReset idleMs={900000} /> {/* 15 minutes */}
      <Routes>…</Routes>
    </>
  );
}
```

### How It Works

* Tracks the **last visited route** (`pathname`)
* If the user is **idle** for longer than `idleMs`

  * Automatically calls `navigate("/")`
  * Uses `{ replace: true }` to avoid history clutter
* Does not render anything to the DOM (pure behavioral utility)

---

## 7. Common Configurations

| Goal                                  | Recommended Setup                             |
| ------------------------------------- | --------------------------------------------- |
| Show screensaver after 5 min          | `<Screensaver idleMs={300000} />`             |
| Return to home after 10 min           | `<IdleHomeReset idleMs={600000} />`           |
| Disable screensaver initially         | `<Screensaver initialShow={false} />`         |
| Run both (recommended for kiosk mode) | Use **both components together** in `App.jsx` |

---

## 8. Tips for Customization

* **Change visuals:** Edit `Screensaver.jsx` (text rings, colors, or logo)
* **Modify timing:** Adjust `idleMs` in property or globally via a constant
* **Handle callbacks:** Use `onShow` / `onDismiss` to integrate with audio or TTS layers
* **Pause background audio:** In `onShow`, you can duck music volume via `useBgm` if needed
* **Accessibility:** Ensure `aria-label` remains descriptive if logo text changes