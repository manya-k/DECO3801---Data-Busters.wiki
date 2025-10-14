##RoomManager Component

### **File Location**

`src/pages/multiplayer/RoomManager.jsx`

---

### **Overview**

The `RoomManager` component manages the creation, joining, and overall control of multiplayer rooms within the experience.
It serves as the **central hub** for coordinating players, managing API interactions, and navigating between different multiplayer states (e.g., waiting room, active session, destroyed room).

---

### **Key Responsibilities**

* Handles room creation and joining via backend API calls.
* Manages player state and synchronization between frontend and backend.
* Handles cleanup actions when players leave or when a room is destroyed.
* Displays appropriate UI feedback (e.g., waiting screens, error messages).
* Redirects players to the correct screen depending on room status.

---

### **Core Functionalities**

#### **1. Room Creation**

* Uses the backend endpoint to create a new multiplayer room.
* Stores the generated `roomCode` and sets the player as `host`.
* Waits for other players to join before starting the session.

#### **2. Join Existing Room**

* Accepts a room code input from the player.
* Verifies if the room exists and is open for joining.
* If successful, transitions the user into the waiting state.

#### **3. Player Management**

* Tracks active players in the room (e.g., host and guest).
* Listens for updates from the backend (such as player leaving or room destruction).
* Handles host disconnection gracefully.

#### **4. Room Exit / Destruction**

* Integrates with the `ExitExperience` component.
* If the host leaves, triggers room destruction for all connected players.
* Redirects all players to the home screen or displays the `RoomDestroyedPopup`.

---

### **Main Hooks Used**

* `useState()` → to manage room status, players, and loading state.
* `useEffect()` → to handle lifecycle events such as fetching initial room data or cleanup when unmounting.
* `useNavigate()` → to redirect users after join/leave events.
* `useQuery()` or similar (if used) → to synchronize with backend states.

---

### **Key API Integrations**

* **`createRoom()`** – Creates a new multiplayer room.
* **`joinRoom(code, player)`** – Adds a player to an existing room.
* **`leaveRoom(code, player)`** – Removes a player or destroys the room if the host leaves.
* **`getRoomInfo(code)`** – Fetches the latest room details for display or validation.

---

### **Error Handling**

* Displays error messages when:

  * Room creation or joining fails.
  * The room no longer exists.
  * Network requests fail.
* Automatically navigates to `/` when the room is invalid or destroyed.

---

### **UI Components Integrated**

* `ExitExperience` → Displays the exit confirmation and handles room leaving.
* `RoomDestroyedPopup` → Shown when the host leaves or the room is deleted.
* `Button` → Used for navigation and action triggers.

---

### **Navigation Flow**

1. **Player joins or creates room** → redirected to **Waiting Room**
2. **When all players are ready** → start experience
3. **If host leaves** → show **RoomDestroyedPopup**
4. **If guest leaves** → host remains in waiting room or session
5. **If any fatal error occurs** → redirect to **Home (`/`)**

---

### **Example Lifecycle**

1. User clicks **“Create Room”** → backend returns a new room code.
2. User becomes **Host** → waiting for others to join.
3. Another player joins using **Join Room** → room updates player list.
4. Game starts → players navigate to gameplay.
5. Host clicks **“Exit Experience”** → triggers `leaveRoom()` and room destruction.
6. Guest sees **RoomDestroyedPopup** → redirected to home.


