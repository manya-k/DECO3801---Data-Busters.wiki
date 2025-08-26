# BasePage Wiki

This document explains how the **BasePage system** works, which provides the **shared 3D animated background** and layout wrapper for all screens.

---

## 1. Purpose

The `BasePage` component:

* Renders a **3D animated background sphere** using **React Three Fiber (`@react-three/fiber`)** and **drei** utilities.
* Ensures **consistent layout and styling** for all screens.
* Allows developers to place UI content *on top of the 3D scene* without interfering with background rendering.

All screens in `/screens` are wrapped in `<BasePage>...</BasePage>`.

---

## 2. How It Works

### 2.1 Auto-Rotating Sphere

```jsx
function AutoRotateSphere() {
  const groupRef = useRef();
  const texture = useTexture(highRes);

  useFrame(() => {
    if (groupRef.current) groupRef.current.rotation.y += 0.0008;
  });

  return (
    <group ref={groupRef}>
      <Sphere args={[50, 64, 64]} scale={[-1, 1, 1]}>
        <meshBasicMaterial map={texture} side={2} />
      </Sphere>
    </group>
  );
}
```

* Creates a **large sphere** with an **inverted texture** (so the camera is inside).
* Slowly rotates around the Y-axis (`rotation.y`).
* Uses the high-resolution image `background.jpg` as a texture.

This creates a moving panoramic background effect.

---

### 2.2 BasePage Layout

```jsx
export default function BasePage({ children }) {
  return (
    <div className="screen">
      <Canvas ...>  {/* 3D background rendering */}
        <ambientLight intensity={0.5} />
        <AutoRotateSphere />
        <OrbitControls enableZoom={false} enablePan={false} ... />
      </Canvas>

      <div style={{ position: "relative", zIndex: 1 }}>
        {children}   {/* UI content goes here */}
      </div>
    </div>
  );
}
```

* **Canvas**: Creates a WebGL rendering area for the background.
* **OrbitControls**: Allows smooth camera movement but disables zoom/pan for a fixed experience.
* **Children**: Every screen’s content is rendered *above the background* using a higher z-index.

---

## 3. Using BasePage

To use `BasePage`, simply wrap your screen JSX inside it:

```jsx
<BasePage>
  <h1 className="title">My New Screen</h1>
  <Button action={() => navigate("/")} title="Back" />
</BasePage>
```

This ensures:

* The **3D animated background** always renders behind your content.
* Your UI content remains **interactive**.
* Styling is consistent across screens.

---

## 4. Extending BasePage

If you want to modify `BasePage`:

* Change the **background texture** in `AutoRotateSphere`.
* Adjust **rotation speed** in `useFrame`.
* Add more **3D objects** to the scene for variety.
* Modify **OrbitControls** to allow/disable rotation or damping.
