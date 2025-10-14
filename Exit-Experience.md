

## ExitExperience Component

### **File Location**

`src/components/ExitExperience/ExitExperience.jsx`

---

### **Overview**

The `ExitExperience` component handles the process of leaving an experience — both in single-player and multiplayer modes. It displays a confirmation popup when the user clicks the "Exit Experience" button and manages the navigation or API call needed to leave the room.

---

### **Key Responsibilities**

* Displays a confirmation popup before exiting.
* Handles both single-player and multiplayer exit logic.
* Calls the backend API to leave multiplayer rooms.
* Redirects the user back to the home screen after exit.

---

### **Core Functionalities**

#### **1. Exit Confirmation Popup**

* When the user clicks **Exit Experience**, a popup appears asking for confirmation.
* If the user confirms, the appropriate exit logic is executed.
* If the user cancels, the popup closes and no action is taken.

#### **2. Single-Player Exit**

* If `code == "-1"` and `player == "single-player"`, no backend call is made.
* The user is redirected directly to the home screen (`/`).

#### **3. Multiplayer Exit**

* Calls `leaveRoom(code, player)` from the backend API.
* If successful, the user is redirected home.
* If the room no longer exists (`!res.room_exists`), the user is also redirected home.
* Logs errors or failure reasons to the console if leaving was unsuccessful.

---

### **Hooks Used**

* `useState()` → manages the visibility of the confirmation popup.
* `useNavigate()` → redirects the user after exiting.

---

### **API Used**

* **`leaveRoom(code, player)`** → Handles backend logic for removing a player from a room or destroying it if the host leaves.

---

### **UI Components Integrated**

* `Button` → Used to trigger the exit confirmation popup.
* `RoomDestroyedPopup` → Imported for room destruction display logic (not directly rendered in this component).

---

### **User Flow**

1. User clicks **Exit Experience** → popup appears.
2. User selects **Yes, Exit** →

   * If single-player → navigates home.
   * If multiplayer → calls `leaveRoom()` and then navigates home.
3. User selects **No, Stay** → popup closes; user remains in experience.

---

### **Navigation**

* **Redirects to:** `/` (home screen)
* **Triggered by:** Exit confirmation or destroyed room event.

---

### **Error Handling**

* Logs failed exit attempts in the console.
* Ensures redirection to the home screen even if the backend room no longer exists.

---

### **Styling**

* Uses `ExitExperience.css` for button and popup styling.
* The exit button is pinned to the top-right corner of the screen.

---

### **Example Lifecycle**

1. User clicks the **Exit** button.
2. Popup asks for confirmation.
3. User confirms → `exitRoom()` executes.
4. Depending on mode:

   * Single-player → immediate navigation home.
   * Multiplayer → backend call then navigation home.
5. If cancelled, popup closes and the experience continues.

---
