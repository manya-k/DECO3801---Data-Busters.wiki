<p>This document explains how the <strong>screen system</strong> works, how different screens are structured and routed, and how to <strong>add or modify screens</strong> in the project.<br>
It is intended for contributors extending or debugging the UI.</p>
<hr>
<h2>1. Overview</h2>
<p>The project uses <strong>React</strong> with <strong>React Router v6</strong> to implement a <strong>multi-screen architecture</strong>.<br>
Each "screen" is a standalone React component representing a full interactive view of the app — such as:</p>
<ul>
<li>
<p>Main Menu (<code inline="">MainGameScreen</code>)</p>
</li>
<li>
<p>Story/Background screen (<code inline="">BackgroundScreen</code>)</p>
</li>
<li>
<p>Gameplay (<code inline="">GamePlay</code>, <code inline="">GamePlayMulti</code>)</p>
</li>
<li>
<p>Gallery, Feedback, or Multiplayer lobby screens</p>
</li>
</ul>
<p>All screens are rendered dynamically through routes defined in <strong><code inline="">App.jsx</code></strong>, wrapped in shared layout and context providers to maintain:</p>
<ul>
<li>
<p>Consistent background and top bar (<code inline="">BasePage</code>)</p>
</li>
<li>
<p>Global audio control (<code inline="">AudioProvider</code>)</p>
</li>
<li>
<p>Persistent session state (<code inline="">SessionProvider</code>)</p>
</li>
<li>
<p>Idle timeout handling (<code inline="">IdleHomeReset</code>)</p>
</li>
</ul>
<hr>
<h2>2. Folder Structure</h2>
<p>Below is the <strong>core file layout</strong> for UI screens and supporting systems:</p>
<pre><code>📦src
 ┣ 📂assets                 # Images, background, and audio files
 ┣ 📂audio                  # Centralized audio logic
 ┃ ┗ 📜AudioProvider.jsx
 ┣ 📂components             # Shared UI components (buttons, toolbars, etc.)
 ┃ ┣ 📂TopBar
 ┃ ┃ ┗ 📜GlobalToolbar.jsx
 ┃ ┣ 📜IdleHomeReset.jsx
 ┃ ┣ 📜Screensaver.jsx
 ┃ ┗ 📜useIdle.js
 ┣ 📂screens                # Main screens of the app (each = one route)
 ┃ ┣ 📜BasePage.jsx         # Universal layout wrapper
 ┃ ┣ 📜MainGameScreen.jsx
 ┃ ┣ 📜BackgroundScreen.jsx
 ┃ ┣ 📜BackgroundScreenMulti.jsx
 ┃ ┣ 📜GamePlay.jsx
 ┃ ┣ 📜GamePlayMulti.jsx
 ┃ ┣ 📜MultiPlayerLobby.jsx
 ┃ ┣ 📜GalleryScreen.jsx
 ┃ ┣ 📜HostScreen.jsx
 ┃ ┗ 📜HowToScreen.jsx
 ┣ 📂styles                 # Centralized styling
 ┃ ┣ 📜BasePage.css
 ┃ ┣ 📜GlobalToolbar.css
 ┃ ┣ 📜tokens.css
 ┃ ┗ 📜(per-screen CSS files)
 ┣ 📜App.jsx                # Entry point for all screens
 ┗ 📜main.jsx               # React root render entry
</code></pre>
<hr>
<h2>3. How Screens Work</h2>
<h3>3.1 Global Wrappers</h3>
<p>All routes are wrapped in shared providers defined in <strong><code inline="">App.jsx</code></strong>:</p>
<pre><code class="language-jsx">&lt;Router&gt;
  &lt;AudioProvider routeAudioMap={routeAudioMap} crossfadeMs={1000} initialVolume={0.38}&gt;
    &lt;BackgroundWrapper&gt; {/* BasePage.jsx */}
      &lt;SessionProvider&gt;
        &lt;IdleHomeReset idleMs={600000} /&gt;
        &lt;Routes&gt;
          {/* Screens go here */}
        &lt;/Routes&gt;
      &lt;/SessionProvider&gt;
    &lt;/BackgroundWrapper&gt;
  &lt;/AudioProvider&gt;
&lt;/Router&gt;
</code></pre>
<p>Each wrapper provides:</p>

Wrapper | Responsibility
-- | --
AudioProvider | Manages global music playback, crossfading, and route-based tracks.
BackgroundWrapper (BasePage) | Provides full-screen background image and top-right toolbar for all screens.
SessionProvider | Tracks gameplay session state for single or multiplayer.
IdleHomeReset | Returns the user to the home screen ("/") after inactivity.


<hr>
<h3>3.5 Screen Composition</h3>
<p>Each screen is a <strong>React functional component</strong> that:</p>
<ul>
<li>
<p>Imports its CSS from <code inline="">/src/styles</code></p>
</li>
<li>
<p>Can use hooks (<code inline="">useEffect</code>, <code inline="">useState</code>, etc.)</p>
</li>
<li>
<p>Uses reusable UI components (Button, Toolbar, etc.)</p>
</li>
<li>
<p>Renders under the layout provided by <code inline="">BasePage</code></p>
</li>
</ul>
<p><strong>Example: <code inline="">MainGameScreen.jsx</code></strong></p>
<pre><code class="language-jsx">import { useNavigate } from "react-router-dom";
import Button from "../components/Button/Button";
import "../styles/MainGameScreen.css";

export default function MainGameScreen() {
  const navigate = useNavigate();

  return (
    &lt;div className="main-screen"&gt;
      &lt;h1 className="title"&gt;Future of Memory&lt;/h1&gt;
      &lt;div className="button-group"&gt;
        &lt;Button title="Start" action={() =&gt; navigate("/story")} /&gt;
        &lt;Button title="How to Play" action={() =&gt; navigate("/how-to-play")} /&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<hr>
<h2>4. Styling and Themes</h2>
<p>All global styles are managed via <code inline="">/src/styles/tokens.css</code> and per-screen CSS files.<br>
Color palettes, fonts, and glow effects are unified for visual consistency.</p>
<ul>
<li>
<p><strong>Fonts:</strong> Orbitron (display), Kanit (body)</p>
</li>
<li>
<p><strong>Dark/Light themes:</strong> handled in <code inline="">/src/theme/theme.js</code></p>
</li>
<li>
<p><strong>Buttons, toolbar, screens:</strong> all share color and spacing tokens for uniform design.</p>
</li>
</ul>


### 4.1 Background Image & Figma Template

* **Background Source:**
  [Freepik – Minimalist Wave Line Background](https://www.freepik.com/free-vector/background-line-wave-design-minimalist_36611238.htm#fromView=search&page=2&position=5&uuid=80fd7456-a635-4d92-905a-df5b7a17091a&query=abstract+dynamic+wireframe)

* **Figma Prototype Template:**
  [DECO3801 DataBusters Wireframes](https://www.figma.com/proto/UbDXWcFIglT5tBWpP0RUJr/DECO3801-DataBusters-Wireframes?node-id=30-295&p=f&t=eLNuYNTnXHke6G9X-0&scaling=min-zoom&content-scaling=fixed&page-id=30%3A295&starting-point-node-id=30%3A688)



<hr>
<h2>5. Audio and Idle System</h2>
<h3>Audio</h3>
<p><code inline="">AudioProvider.jsx</code> dynamically changes background music based on the current route.</p>
<pre><code class="language-jsx">const routeAudioMap = {
  "/gallery*": [
    { src: mainTheme, loop: true, volume: 0.1 },
    { src: galleryTheme, loop: true, volume: 0.2 },
  ],
  "*": [{ src: mainTheme, loop: true }],
};
</code></pre>
<p>You can extend <code inline="">routeAudioMap</code> to customize music per screen.</p>
<h3>Idle Return</h3>
<p><code inline="">IdleHomeReset.jsx</code> tracks inactivity and automatically navigates back to <code inline="">/</code> after a set duration (<code inline="">idleMs</code>).</p>
<hr>
<h2>6. Summary: Adding or Editing Screens</h2>
<p><strong>To add a new screen:</strong></p>
<ol>
<li>
<p>Create <code inline="">YourNewScreen.jsx</code> in <code inline="">/src/screens/</code></p>
</li>
<li>
<p>Add route in <code inline="">App.jsx</code></p>
</li>
<li>
<p>Add CSS in <code inline="">/src/styles/YourNewScreen.css</code></p>
</li>
<li>
<p>Wrap UI with <code inline="">&lt;BasePage&gt;</code> if you want the shared background and toolbar</p>
</li>
<li>
<p>Add navigation via <code inline="">useNavigate()</code></p>
</li>
</ol>
<p><strong>To modify existing screen:</strong></p>
<ul>
<li>
<p>Locate its <code inline="">.jsx</code> in <code inline="">/src/screens/</code></p>
</li>
<li>
<p>Edit logic, text, or imported assets</p>
</li>
<li>
<p>Update styles in <code inline="">/src/styles/</code></p>
</li>
<li>
<p>If using audio or session state, ensure relevant hooks or providers are imported</p>
</li>
</ul>
<hr>
</body>
</html>