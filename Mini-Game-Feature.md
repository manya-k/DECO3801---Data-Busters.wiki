# 🧩 Mini-Game System (Memory Challenge)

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
