# BasePage Wiki

This explains how to use the **BasePage** system. It gives every screen a **shared animated background** (`LetterGlitch`) and a wrapper for your content.

* Always shows an animated background (Letter Glitch).
* Keeps layout consistent across screens.
* Your content goes **on top** of the background.

---

## How to Use

Wrap your screen inside `<BasePage>`:

```jsx
<BasePage>
  <h1>My Screen</h1>
  <button>Click Me</button>
</BasePage>
```

This automatically adds the glitch background behind your content.

---

## How It Works

* **Background**: `<LetterGlitch>` (canvas animation).
* **Foreground**: `<div className="content">` where your UI goes.
* Background is `aria-hidden` so it’s ignored by screen readers.

---

## Changing Background Settings

`LetterGlitch` supports props (attributes):

```jsx
<LetterGlitch 
  glitchSpeed={80}          // Speed of glitch effect (lower = slower, 0 = fastest)
  glitchColors={["#fff", "#0f0", "#0ff"]} // Colors
  centerVignette={true}     // Dark circle fade in center
  outerVignette={true}      // Dark fade on edges
  smooth={true}             // Smooth color blending
/>
```

### Common changes:

* **Speed**

  * `glitchSpeed={0}` → fastest (heaviest).
  * `glitchSpeed={100}` → slower, lighter.

* **Colors**

  ```jsx
  glitchColors={["#ff0000", "#00ff00", "#0000ff"]}
  ```

* **Vignettes**

  * `centerVignette` → focus in the middle.
  * `outerVignette` → fade edges.

* **Smooth**

  * `true` = gradual color transitions.
  * `false` = sharp glitchy effect.

---

## Source:

Background effect comes from **ReactBits Letter Glitch**:
[https://www.reactbits.dev/backgrounds/letter-glitch](https://www.reactbits.dev/backgrounds/letter-glitch)

We use a **local copy** (`/Dynamic Background/LetterGlitch.jsx`) so it’s customizable.