# **Memory of the Future – Installation & Run Guide**

This page explains how to set up, install, and run the **Memory of the Future** simulator on both **macOS** and **Windows**.


## **1. Prerequisites**

Before installing, make sure you have these tools:

| Tool               | Version           | macOS Install                           | Windows Install                               |
| -------------------| ----------------- | --------------------------------------- | --------------------------------------------- |
| **Node.js + npm**         | v18+ recommended  | `brew install node` or [Download](https://nodejs.org/en/download) | [Download](https://nodejs.org/en/download)    |
| **Python**                | 3.10+             | [Download](https://www.python.org/downloads/)                     | [Download](https://www.python.org/downloads/) |
| **pip**                   | Comes with Python | `pip3 --version`                                                  | `pip --version`                               |
| **Git**                   | Latest            | `brew install git` or [Download](https://git-scm.com/)            | [Download](https://git-scm.com/)              |


## **2. Clone the Repository**

```bash
git clone https://github.com/manya-k/DECO3801---Data-Busters.git
cd memory-of-the-future
```


## **3. Frontend Setup (React + Three.js)**

1. Navigate to the frontend folder:

   ```bash
   cd frontend
   ```
2. Install dependencies:

   ```bash
   npm install
   ```
3. If Vite is not installed locally:

   ```bash
   npm install vite --save-dev
   ```


## **4. Backend Setup (Python)**
TBA.

## **5. Running the Application**

### **Start the Backend**

TBA

### **Start the Frontend**

From the `frontend` folder:

```bash
npm run dev
```

Frontend runs on: **`http://localhost:5173`**

---

## **6. Project Structure**

```
memory-of-the-future/
│
├── frontend/           # React + Three.js code
│   ├── src/            # Components, pages, scenes
│   ├── package.json    # Frontend dependencies
│
├── backend/            # Python Flask API
│   ├── app.py          # Main backend script
│   ├── requirements.txt
│
└── README.md           # Project overview
```

---

## **7. Troubleshooting**

| Issue                           | Fix                                                              |
| ------------------------------- | ---------------------------------------------------------------- |
| `vite: command not found`       | Run `npm install vite --save-dev`                                |
| `ModuleNotFoundError` in Python | Install missing package: `pip install <package>`                 |
| Port already in use             | Change port in `vite.config.js` (frontend) or `app.py` (backend) |

---

## **8. Stopping the Application**

* **macOS / Linux** – Press `CTRL + C` in terminal
* **Windows** – Press `CTRL + C` in Command Prompt / PowerShell

