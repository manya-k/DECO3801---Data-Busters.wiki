# Tech Stack

## Overview
**30B: Navigating the Future of Memory** is an offline, multiplayer, interactive story game that blends **education**, **speculative fiction**, **neuroscience**, and **ethics**.  

We designed the tech stack with three key priorities:  

1. **Offline-first & Local AI** – ensuring immersive play without internet dependence  
2. **Dynamic Storytelling & Branching** – powered by year-by-year generative events  
3. **Interactive Art & Multi-user Support** – blending narrative with evolving visuals/audio  

---

## Core Components

### 1. Local LLM — Ollama + Llama 3.1 + ComfyUI (SD1.5 + LCM-LoRA)

`_For the Machine performance issues, consider to use Mistral-7B / Phi-3-mini（Ollama）instead of Llama 3.1 _`

**Purpose:** Generates the branching narrative events and dialogue in real-time. ComfyUI is used for the picture generation. 

**Justification:**
- Runs entirely on local hardware → **offline play & full data control**
- Easy integration via **HTTP API** for Node/React back-end
- Supports **Llama 3.1**, which offers strong performance for reasoning and creative writing
- Cross-platform support (**Windows, macOS, Linux**)

---

### 2. Retrieval - Augmented Generation (RAG) — Open WebUI + Node.js
**Purpose:** Grounds narrative events in **real-world neuroscience & ethics research**, not just pure fiction.  

**Justification:**
- Open-source, lightweight, and runs locally
- Easily connects to Ollama for hybrid local inference
- Supports **structured document ingestion** (our curated knowledge base)
- Allows future UI expansion for interactive research exploration
- Node.js Verify/normalize output to fixed JSON schema

---

### 3. Frontend — HTML + CSS + JavaScript (**React + Next.js + Three.js + Tone.js + Tailwind + Zustand**). 

 
_`I think we can use Vite/Express instead of Next.js, since it works batter with the Ollama and Open WebUI. The Independent light backend of Vite is enough and easier to deploy. And if we need 3D effect, use the React-Three-Fiber + drei might be easier than the original Three.js.`_


**Purpose:** Delivers the interactive, evolving visual & auditory experience.  

**Justification:**
- **React**: Efficient component-driven architecture → easy to manage branching story states  
- **Next.js**: Optimized build + offline static export for fully local deployment  
- **`Vite/Express`**: Optimized build + Easily offline static export + Fully local deployment + Light backend support (LLM inter)
- **Three.js**: Interactive 3D scenes, procedural visuals, and immersive world-building
- **`React-Three-Fiber + drei`**: React-Three-Fiber + drei simplifies Three.js with reusable React components
- **Tone.js**: Tailored styling for tone shifts as the narrative evolves  
- **Tailwind CSS**: Utility-first styling +  Lightweight offline bundle
- **Zustand**: Minimal global state for React + Re-render only where needed; simple API

---

### 4. Local Hosting
**Purpose:** Ensures no internet is needed for gameplay; all assets and AI models stay local.  

**Justification:**
- Local server with `http-server` or built-in Node hosting / Ollama Host server port

---

### 5. Multiplayer – REST API
**Purpose:** Enable turn-based multiplayer interactions and state synchronization between the client front end and server back end using RESTful endpoints.
** Justification: **
 - Uses standard HTTP-based REST APIs to handle client–server communication for fetching and posting game data.
 - Clients poll the server periodically to update game state instead of relying on real-time socket connections.
 - Simpler to implement and maintain, with clear request–response semantics.
 - Better suited for this project since real-time updates were not required for turn-based gameplay.
 - Easier to debug, scale, and integrate with existing backend infrastructure and tools.
---

## Justification: Why This Stack Over Others?

| **Alternative**                     | **Justification** |
|--------------------------------------|-------------------|
| **Cloud AI** (OpenAI, Anthropic, etc.) | Requires constant internet, possible privacy concerns, costs scale with usage |
| **Unity/Unreal**                     | Overkill for our lightweight 2D/3D narrative; steeper learning curve for multi-user web |
| **Non-RAG storytelling**             | Would result in purely fictional content with less educational grounding |
| **Proprietary multiplayer backends** | Licensing, server costs, internet dependency |

## MVP Implementation Flow Chart
<img width="2833" height="1411" alt="image" src="https://github.com/user-attachments/assets/26e68f7c-3f3b-444b-bb04-09dd43c283da" />

