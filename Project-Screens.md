This document explains how the **screen system** works in this project, the **folder structure** for related files, and how to create or edit screens.
It is intended for contributors who want to understand and extend the UI.

## 1. Overview

The project uses **React** with **React Router** to implement a **multi-screen structure**.
Each "screen" is a standalone React component responsible for rendering one part of the application (e.g., main menu, game, how-to-play instructions).

Screens are navigated using **routes** (`react-router-dom`), making it easy to add new ones or change existing ones without affecting other parts of the project.

## 2. Folder Structure

```
📦src
 ┣ 📂assets                      # Images, sounds, and other static assets
 ┃ ┣ 📜.DS_Store                 
 ┃ ┣ 📜background.jpg            # Background Image
 ┃ ┗ 📜react.svg                 
 ┣ 📂components
 ┃ ┣ 📂BasePage
 ┃ ┃ ┣ 📜BasePage.css            # Basic page setup
 ┃ ┃ ┗ 📜BasePage.jsx   
 ┃ ┗ 📂Button
 ┃ ┃ ┣ 📜Button.css              # Buttons Setup
 ┃ ┃ ┗ 📜Button.jsx
 ┣ 📂screens
 ┃ ┣ 📜BackgroundScreen.css
 ┃ ┣ 📜BackgroundScreen.jsx      # Story/gameplay screen
 ┃ ┣ 📜HowToScreen.css
 ┃ ┣ 📜HowToScreen.jsx           # Instructions/help screen
 ┃ ┗ 📜MainGameScreen.jsx        
 ┣ 📜.DS_Store
 ┣ 📜App.jsx                     # Main routing setup for all screens
 ┗ 📜main.jsx

```


src/
├── App.jsx               
├── screens/                  
│   ├── MainGameScreen.jsx   # Main menu / landing screen
│   ├── StoryScreen.jsx      # Story/gameplay screen
│   └── HowToPlayScreen.jsx  # Instructions/help screen
├── assets/                  # Images, sounds, and other static assets
│   └── background.jpg

## 3. How Screens Work

### 3.1 Routing

The **`App.jsx`** file defines which URL paths correspond to which screens:

```jsx
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import MainGameScreen from "./screens/MainGameScreen.jsx";
import StoryScreen from "./screens/StoryScreen.jsx";
import HowToPlayScreen from "./screens/HowToPlayScreen.jsx";

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<MainGameScreen />} />
        <Route path="/story" element={<StoryScreen />} />
        <Route path="/how-to-play" element={<HowToPlayScreen />} />
      </Routes>
    </Router>
  );
}

export default App;
```

**Key Points:**

* `/` → Main menu screen
* `/story` → Story/game screen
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