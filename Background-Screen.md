# Background Screen (Interactive Intro)

The **Background Screen** introduces the narrative and sets the tone for gameplay using a cinematic text crawl inspired by sci-fi intros. It demonstrates how React, React Router, and CSS keyframes can be combined to create lightweight, immersive animations without video assets or external animation libraries.

---

## Tech Stack
- **React (Functional Components)** – Component structure, JSX layout, and hooks.
- **React Router (`useNavigate`)** – Programmatic navigation between screens.
- **CSS Modules** – Encapsulated styling for layout, typography, and animations.
- **Custom Keyframe Animations** – CSS-only transitions for crawl and fade effects.

---

## Key UI Components
- **BasePage** – Provides shared layout and background styling for consistency across screens.
- **Title (`h1.title`)** – Page heading styled with the Orbitron font to reinforce the techno-futuristic theme.
- **Crawl (`.crawl-container > .crawl-text`)**
  - Contains the narrative text.
  - Uses `perspective` and `rotateX` transforms to simulate depth.
  - Positioned absolutely and animated from bottom to top with `@keyframes`.
- **Buttons (`.button-container`)**
  - **Back (`btn-back`)** – Returns to the home route.
  - **Next (`btn-primary start-fade-in`)** – Main call-to-action that fades in after a delay.

---

## Animations
- **Crawl (`@keyframes crawl`)**
  - Animates the `.crawl-text` from `bottom: -100%` to `bottom: 100%`.
  - Runs linearly over ~20 seconds.
  - Combined with `perspective: 500px` and `rotateX(25deg)` for a 3D tilted effect.
- **Fade In (`@keyframes fadeIn`)**
  - Applied to the Next button with the `.start-fade-in` class.
  - Starts after an `11s` delay to align with the midpoint of the crawl.
  - Transitions opacity from 0 → 1 with a slight upward motion.

```css
@keyframes crawl {
  0%   { bottom: -100%; }
  100% { bottom: 100%; }
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

## Navigation

### Back Button
- Calls `navigate("/")` via `useNavigate`.  
- Allows players to exit the intro and return to the home screen.  

### Next Button
- Calls `navigate("/game-play")`.  
- Visibility controlled with delayed fade-in to guide pacing.  

### Programmatic Navigation
- Using React Router’s `useNavigate` ensures transitions are deterministic and decoupled from anchor tags.  

```jsx
const navigate = useNavigate();

<Button baseButton="btn-back" action={() => navigate("/")} title="Back" />
<Button baseButton="btn-primary start-fade-in" action={() => navigate("/game-play")} title="Next" />
```

## Features Used

### React
- Functional components for simplicity and reusability.  
- `useNavigate` hook from React Router for clean route transitions.  

### CSS
- `@keyframes` for motion (`crawl`, `fade`).  
- `perspective` and `transform: rotateX` for 3D depth.  
- `text-shadow` and neon colors for futuristic visual styling.  

### Accessibility
- Clear focus order with Back and Next.  
- Opportunity to add `prefers-reduced-motion` to disable crawl for motion-sensitive users. 