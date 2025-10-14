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


###Step 3 – Results Screen (MiniGameResult.jsx)
Reads { playerName, score } from router state.
Submits the score via:

   ```js
   submitMemoryScore(playerName, score);
   ```
Displays submission feedback (“Submitted!” or error message).
Returns player to the main menu.