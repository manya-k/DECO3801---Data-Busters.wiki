This document explains how the **screen system** works in this project, the **folder structure** for related files, and how to create or edit screens.
It is intended for contributors who want to understand and extend the UI.

## 1. Overview

The project uses **React** with **React Router** to implement a **multi-screen structure**.
Each "screen" is a standalone React component responsible for rendering one part of the application (e.g., main menu, game, how-to-play instructions).

Screens are navigated using **routes** (`react-router-dom`), making it easy to add new ones or change existing ones without affecting other parts of the project.

## 2. Folder Structure

```
📦src
 ┣ 📂assets                       d
 ┃ ┣ 📜.DS_Store
 ┃ ┣ 📜Heaven_DavidFesliyan.mp3
 ┃ ┣ 📜background.jpg
 ┃ ┗ 📜react.svg
 ┣ 📂audio
 ┃ ┗ 📜AudioProvider.jsx
 ┣ 📂components
 ┃ ┣ 📂BasePage
 ┃ ┃ ┣ 📜BasePage.css
 ┃ ┃ ┗ 📜BasePage.jsx
 ┃ ┣ 📂Button
 ┃ ┃ ┣ 📜Button.css
 ┃ ┃ ┗ 📜Button.jsx
 ┃ ┣ 📂Dynamic Background
 ┃ ┃ ┗ 📜LetterGlitch.jsx
 ┃ ┗ 📜.DS_Store
 ┣ 📂screens
 ┃ ┣ 📜BackgroundScreen.css
 ┃ ┣ 📜BackgroundScreen.jsx
 ┃ ┣ 📜GamePlay.css
 ┃ ┣ 📜GamePlay.jsx
 ┃ ┣ 📜HowToScreen.jsx
 ┃ ┗ 📜MainGameScreen.jsx
 ┣ 📜.DS_Store
 ┣ 📜App.jsx
 ┗ 📜main.jsx
```

## 3. How Screens Work

### 3.1 Routing

The **`App.jsx`** file defines which URL paths correspond to which screens:

```jsx
import React from "react";
import {BrowserRouter as Router, Routes, Route } from "react-router-dom";
import MainGameScreen from "./screens/MainGameScreen.jsx";
import BackgroundScreen from "./screens/BackgroundScreen.jsx";
import HowToScreen from "./screens/HowToScreen.jsx";
import '@fontsource/kanit/400.css';
import '@fontsource/kanit/500.css';


function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<MainGameScreen />} />
        <Route path="/story" element={<BackgroundScreen />} />
        <Route path="/how-to-play" element={<HowToScreen/>} />
      </Routes>
    </Router>
  );
}

export default App;
```

**Key Points:**

* `/` → Main menu screen
* `/story` → Story/Background screen
* `/how-to-play` → How-to-play instructions
* Adding a new screen means adding a new `Route` here.

### 3.2 Navigation Between Screens

Navigation is handled using the **`useNavigate`** hook from `react-router-dom`.

Example from `MainGameScreen.jsx`:

```jsx
const navigate = useNavigate();

<button onClick={() => navigate("/story")}>Start</button>
<button onClick={() => navigate("/how-to-play")}>How to Play</button>
```

This allows programmatic navigation without reloading the page.

### 3.3 Screen Components

Each screen:

* Is a **React functional component** stored in `/screens`
* Handles its own **layout, styling, and logic**
* Can import images, fonts, and CSS as needed

Example: **MainGameScreen**

```jsx
<div className="main-screen" style={{ backgroundImage: `url(${backgroundImg})` }}>
  <h1 className="title">Future of Memory</h1>
  <div className="button-group">
    <button onClick={() => navigate("/story")}>Start</button>
    <button onClick={() => navigate("/how-to-play")}>How to Play</button>
  </div>
</div>
```


# Buttons Design

### Primary Button (.btn-primary)
- **Purpose:** Used for major actions (e.g., start game, confirm decision).
- **Visual Style:**
  - Blue futuristic gradient 
  - Bold, uppercase Orbitron font
  - Slight hover scale-up 
  - Creates a *high-tech holographic* effect

### Secondary Button (.btn-secondary)
- **Purpose:** Used for secondary or supportive actions.
- **Visual Style:**
  - Shares base design with primary button for consistency
  - Slightly muted hover effect (blue-gray tones)
  - Feels less dominant but still futuristic

### Back Button (.btn-back)
- **Purpose:** Quick navigation, always visible at top-left corner.
- **Visual Style:**
  - Compact design with smaller padding and font size
  - Neutral gray-black gradient
  - Softer glow/shadow for less emphasis
  - Fixed positioning (`top: 1.5rem; left: 1.5rem;`) with high z-index
  - Hover effect slightly brightens + lifts

### Common Design Elements
- **Font:** All buttons use the Orbitron font for a futuristic, tech-driven feel.
- **Text:** Uppercase with letter spacing for readability and uniformity.
- **Transitions:** Smooth `0.3s ease` animations on hover for modern polish.
- **Shadows/Glows:** Each button uses layered shadows to simulate neon lighting.