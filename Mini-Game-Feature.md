# Mini-Game System (Memory Challenge)

## 1. Overview
The **Memory Mini-Game** is a standalone and multiplayer-integrated feature that challenges players to match emoji cards in as few moves as possible.  
It serves two key roles:

1. **Single-Player Mode** – Accessed from the main menu.
2. **Multiplayer Tie-Break Mode** – Triggered automatically when a voting tie occurs.

Gameplay rewards quick thinking and memory recall, with scoring influencing story progression or leaderboards.

---

## 2. Backend Architecture (`minigame.py`)

### Purpose
Handles **single-player mini-game scores** in a lightweight, in-memory structure.  
This keeps the feature fast and stateless without needing a database.

### Key Components
| Component | Role |
|------------|------|
| `SINGLE_PLAYER_SCORES` | In-memory dictionary of `{ player_name: score }`. |
| `submit_score_single()` | Records and validates a player’s score. |
| `get_scores()` | Returns all scores currently stored. |

### Code Flow
```python
def submit_score_single(player_name: str, score: int):
    if not player_name or score is None:
        return {"error": "Missing player_name or score"}

    SINGLE_PLAYER_SCORES[player_name] = score
    return {"status": "success", "player_name": player_name, "score": score}
```
returns a json : 
```json
{
  "status": "success",
  "player_name": "Alice",
  "score": 92
}
```
## 3. Frontend Architecture

### React Components

| File | Purpose |
|------|----------|
| **MiniGameIntro.jsx** | Name entry screen before the game starts. |
| **MiniGame.jsx** | Core gameplay (emoji grid, card flipping logic). |
| **MiniGameResult.jsx** | Displays score and submits it to backend. |

Each stage uses React Router navigation with shared styling via **MemoryMiniGame.css**.

---

## 4. Gameplay Flow

### Step 1 – Player Setup (`MiniGameIntro.jsx`)
- User enters their name and starts the game.
- React Router passes `{ playerName }` to the play screen:
  ```js
  navigate("/mini-game/play", { state: { playerName } });
  ```

### Step 2 – Game Logic (MiniGame.jsx)
- Initializes a 4×4 emoji grid using 8 emoji pairs.
- Tracks flipped and matched cards with React state hooks.
- The player earns a higher score for fewer moves.
Scoring Formula:
  ```js
  submitMemoryScore(playerName, score);

  ```
Completion Behavior:
If onFinish is defined → multiplayer tie-break mode.
Otherwise → navigates to /mini-game/result for single-player flow.


### Step 3 – Results Screen (MiniGameResult.jsx)
Reads { playerName, score } from router state.
Submits the score via:

   ```js
   submitMemoryScore(playerName, score);
   ```
Displays submission feedback (“Submitted!” or error message).
Returns player to the main menu.


## 5. API Endpoints (Single Player)

| Endpoint | Method | Description | Frontend Function |
|-----------|---------|-------------|-------------------|
| `/mini-game/submit_score` | **POST** | Submit memory game score | `submitMemoryScore()` |
| `/mini-game/scores` | **GET** | Retrieve all recorded scores | `getMemoryScores()` |

---

## 6. Scoring System

| Metric | Description |
|---------|-------------|
| **Base Score** | 100 points (perfect completion) |
| **Penalty** | -2 points per move |
| **Minimum** | 0 points |

**Example:**

If a player takes 20 moves →  
`100 - 20 * 2 = 60`

---

## 7. Multiplayer Tie-Break Integration

The same frontend game (`MiniGame.jsx`) doubles as a **multiplayer tie-breaker** when called from `GamePlayMulti.jsx`.

### Flow
1. `VotingSession.compute_final_vote()` detects a tie.  
2. Backend sets `tie_mode = true`.  
3. Frontend switches to `screen = "mini-game-tiebreak"`.  
4. Each tied player completes the memory mini-game.  
5. On completion:
   ```js
   submitTiebreakScore(playerName, roomCode, turnId, score);
   ```
6. Backend’s resolve_tiebreak_winner() compares all scores.
7. Highest scorer wins; their option continues the story.


## 8. CSS & Flip Animation System (`MemoryMiniGame.css`)

The mini-game’s interactive card flip effect is handled entirely in **CSS** using 3D transforms and smooth transitions.

---

### Core Structure

Each card consists of:

```jsx
<div class="card">
  <div class="card-inner">
    <div class="card-front">?</div>
    <div class="card-back">🍎</div>
  </div>
</div>
```

### 🧩 Key Styles

| Selector | Purpose |
|-----------|----------|
| `.card-inner` | Wraps the two faces of the card and handles the flip rotation. |
| `.card.flipped .card-inner` | Rotates 180° on the Y-axis to reveal the back. |
| `.card-front` | Hidden face shown before flipping (displays "?"). |
| `.card-back` | Visible face after flipping, containing the emoji. |
| `.emoji-grid` | Responsive 4×4 grid layout centered on screen. |

---

### Animation Details

```css
.card-inner {
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.card.flipped .card-inner {
  transform: rotateY(180deg);
}

.card-front,
.card-back {
  backface-visibility: hidden;
}
```


- The `.flipped` class is toggled dynamically via **React** on click.  
- CSS transitions create a **smooth 3D flip** with glowing effects.  
- `backface-visibility` ensures the front face disappears during rotation.  
- Responsive media queries adjust grid and font sizes for smaller screens.  

---

### Visual Style

- **Neon-glow borders and shadows** create a cyber aesthetic.  
- **Orbitron font** gives a futuristic, digital tone.  
- **Semi-transparent backgrounds** maintain immersion with the main app.  
- **Adaptive hover effects** provide feedback without breaking flip logic.  

---

## 9. UI & UX Highlights

- Immersive feedback: glowing highlights on hover.  
- Smooth flipping: hardware-accelerated 3D transforms.  
- Mobile-ready: auto-adjusting grid and font sizes.  
- Unified theme: consistent style with the core gameplay UI.  

---

## 10. Future Enhancements

| Feature | Description |
|----------|--------------|
| Persistent leaderboard | Store scores in a database for long-term ranking. |
| Dynamic difficulty | Vary card count or grid size based on level. |
| Timed scoring | Use countdowns for speed-based scoring. |
| Visual themes | Sci-fi, fantasy, and seasonal emoji sets. |
| Team play | Two-player cooperative mode. |

---

## 11. Summary

| Aspect | Description |
|---------|--------------|
| **Backend** | Stateless score handler (`minigame.py`). |
| **Frontend** | Three React components + CSS animation system. |
| **Integration** | Reusable in both single and multiplayer contexts. |
| **Design** | Neon, responsive, and animation-driven UI. |

---
