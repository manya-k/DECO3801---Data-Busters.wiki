# Multiplayer System (Game Flow + API Integration)

## 1. Overview

The **Multiplayer System** enables multiple players to collaboratively experience the game’s narrative.  
It synchronizes player decisions, manages voting and turn flow, and coordinates tie-break mini-games when votes are split.

This system connects the **frontend (React)** and **backend (Django/FastAPI)** through a structured set of API endpoints exposed under `/multiplayer/`.

The multiplayer experience includes:
- Lobby creation and room joining  
- Session and storyline generation  
- Voting on narrative decisions  
- Handling ties via a mini-game  
- Displaying outcomes and continuing the story  

---

## 2. Backend Architecture

### Core Responsibilities
The backend acts as the **game orchestrator**, maintaining session state, turns, and player votes.  
It ensures all connected clients remain synchronized through consistent room and turn identifiers.

### Main Components
| Module | Responsibility |
|---------|----------------|
| `room_manager.py` | Handles room creation, joining, and leaving. Tracks active players and manages the lifecycle of each room. |
| `storyline.py` or `game_logic.py` | Manages narrative progression per turn. Generates questions, evaluates votes, and prepares the next scenario. |
| `views.py` | Exposes REST API endpoints for frontend communication (room management, voting, and scenario retrieval). |

### Backend State Structure
Each **room** maintains the following structure:
```json
{
  "room_code": "ABCD",
  "session_id": "uuid-123",
  "turn_id": 3,
  "players": ["Alice", "Bob"],
  "votes": { "Alice": "Option A", "Bob": "Pending" },
  "total_players": 2,
  "num_responses": 1
} 
```

## Backend Features

- Manages simultaneous requests safely using session and turn locks.  
- Prerenders storyline data for smooth frontend transitions.  
- Detects tie situations and initiates tie-break mini-games.  
- Provides ongoing room and vote state updates via `/state` and `/votes`.  

---

## 3. Frontend Architecture

### Core Files

| File | Role |
|------|------|
| `GameFlowApi.js` | Central API client for game flow (storylines, voting, tie-break mini-games). |
| `RoomManagementApi.js` | Handles creation, joining, and leaving of multiplayer rooms. |
| `GamePlayMulti.jsx` | Main gameplay screen managing turn flow, scenario/question transitions, and state synchronization. |
| `MultiplayerLobby.jsx` | Interface for entering names, creating rooms, and joining available rooms. |
| `App.jsx` | Sets up all routes and integrates session context and background audio systems. |

### Data Layer

- Uses a preconfigured Axios instance (`api.js`) that dynamically detects the environment (localhost or LAN).  
- React Query manages live polling and state synchronization with backend endpoints.  
- The global `SessionContext` provides a persistent `sessionId` across pages.  

---

## 4. End-to-End Game Flow

### **Lobby Entry**
- `MultiplayerLobby.jsx` fetches rooms using `listRooms()`.  
- Host creates a room → `createRoom(host)` sends `POST /create`.  
- Backend returns `{ session_id, room_code }`.  

### **Intro Screen**
- `BackgroundScreenMulti.jsx` introduces the story setting before gameplay starts.  

### **Scenario Generation**
- Host triggers `startPrerender(session_id, 2035)` to generate storyline data.  
- `GamePlayMulti.jsx` fetches first question with `getQuestion(sessionId, roomCode, turn_id, year)`.  

### **Voting Phase**
- Each player submits a choice via `submitChoice()`.  
- Backend aggregates votes, updates `/votes/{roomCode}/{turn_id}`, and checks for majority.  
- When all votes are in, backend either determines a winner or flags a tie.  

### **Tie-break Phase (if tie)**
- Backend sets `tie_mode = true`.  
- Frontend transitions to `mini-game-tiebreak` screen.  
- Players complete the mini-game and submit scores via `submitTiebreakScore()`.  

### **Winner Resolution**
- Backend resolves tie by highest score and updates the storyline accordingly.  
- Frontend displays `winner-display` screen before continuing the story.  

### **Next Turn**
- Year and `turn_id` increment.  
- Cycle repeats with a new `getQuestion()` call.  

---

## 5. API Interaction Summary

| Endpoint | Method | Description | Frontend Function |
|-----------|---------|--------------|-------------------|
| `/rooms` | GET | Retrieve list of active rooms | `listRooms()` |
| `/create` | POST | Create a new multiplayer room | `createRoom(host)` |
| `/join` | POST | Join an existing room | `joinRoom(roomCode, playerName)` |
| `/leave` | GET | Leave a multiplayer room | `leaveRoom(roomCode, playerName)` |
| `/storyline/question/{session}/{room}/{turn}/{year}` | GET | Fetch question for the current turn | `getQuestion()` |
| `/storyline/choice/{session}/{turn}/{year}/{option}/{room}` | GET | Submit player’s selected option | `submitChoice()` |
| `/votes/{room}/{turn}` | GET | Retrieve live voting state | `getVotingInfo()` |
| `/mini-game/submit_tiebreak_score` | POST | Submit score for tie-break mini-game | `submitTiebreakScore()` |
| `/mini-game/tiebreak_status/{room}/{turn}` | GET | Check tie-break resolution | `getTiebreakStatus()` |

---

## 6. Session & Turn State Management

### **Session ID (`session_id`)**
Links players to a specific storyline and ensures backend consistency.

### **Turn ID (`turn_id`)**
Represents the current story decision round.

### **Year Progression**
Incremented after each turn (`2035 → 2040 → 2045`, etc.), driving storyline evolution.

### **Frontend State Synchronization**
- `React Query` polls `/votes` to detect when all players have submitted.  
- Local `screen` state in `GamePlayMulti` controls UI transitions.  
- `useSession()` ensures continuity of session context even across navigation.  

---

## 7. Tie-Break Mechanism

When multiple players select different options and no majority exists:

1. Backend flags the turn as `tie_mode = true`.  
2. Frontend sets `screen = "mini-game-tiebreak"`.  
3. Players complete the **Memory Mini-Game**.  
4. Each player’s score is sent via `submitTiebreakScore()`.  
5. Backend compares scores and selects a winner.  
6. Winner’s option becomes the official choice → backend advances story.  

If a player finishes early, they see a **“Waiting for Others”** screen until all players submit scores.  

---

## 8. Frontend State Machine (`GamePlayMulti.jsx`)

The multiplayer screen transitions are controlled by the `screen` state variable.

| State | Description |
|--------|--------------|
| `scenario` | Displays narrative + image fetched from backend. |
| `question` | Shows current question and options with staged reveal. |
| `loading` | Waiting for prerender or next scenario. |
| `mini-game-tiebreak` | Mini-game phase triggered by a tie. |
| `winner-display` | Shows winner of the tie-break mini-game. |
| `waiting-for-others` | Displays when player finished but others still playing. |
| `destroyed` | Room was closed or deleted on backend. |

### **Transition Triggers**
- `setScreen("loading")` → waits for backend data.  
- `setScreen("question")` → after `getQuestion()` resolves.  
- `setScreen("scenario")` → after `submitChoice()` response.  
- `setScreen("mini-game-tiebreak")` → if backend tie detected.  
- `setScreen("winner-display")` → after tie-break resolution.  

---

## 9. Adding New Features

### **To Extend Backend**
- Add new API routes in `views.py` (e.g., `/bonus-round/resolve`).  
- Update `game_logic.py` to track new state fields.  
- Ensure room objects serialize consistently with existing endpoints.  

### **To Extend Frontend**
- Add corresponding function in `GameFlowApi.js`.  
- Integrate with React Query in relevant screens.  
- Extend `screen` state flow for new gameplay types.  

## 10. Debugging & Common Issues

| Issue | Cause | Resolution |
|--------|--------|-------------|
| `room_destroyed` returned | Room deleted or backend restarted | Redirect players to Lobby. |
| Game stuck on “Waiting for Others” | Backend hasn’t updated vote/tie-break count | Verify `/votes` and `/tiebreak_status` endpoints return correct counts. |
| Scenario not loading | Missing prerender or stale turn ID | Trigger `startPrerender()` again. |
| React Query refetch loop | `enabled` flag not conditional | Ensure polling only occurs when `screen` and `loadingState` are valid. |
| Voiceover not syncing | `SpeechSynthesis` overlap | `cancelTTS()` ensures old narration stops before new playback. |

---

## 11. Summary

The Multiplayer System forms the backbone of cooperative gameplay, combining:

- **Backend orchestration** (sessions, turns, votes, tie-breaks)  
- **Frontend synchronization** (React Query + state machine)  
- **Player experience flow** from lobby → story → decisions → outcomes  

### **Design Principles**
- APIs are consistent and reusable.  
- Game stages are decoupled from backend logic.  
- Adding new multiplayer modes only requires minimal adjustments on both ends.  

---


