# Tech Stack

## Overview
**30B: Navigating the Future of Memory** is an offline, multiplayer, interactive story game that blends **education**, **speculative fiction**, **neuroscience**, and **ethics**.  

We designed the tech stack with three key priorities:  

1. **Offline-first & Local AI** – ensuring immersive play without internet dependence  
2. **Dynamic Storytelling & Branching** – powered by year-by-year generative events  
3. **Interactive Art & Multi-user Support** – blending narrative with evolving visuals/audio  

---

## Core Components

### 1. Local LLM — Ollama + Llama 3.1
**Purpose:** Generates the branching narrative events and dialogue in real-time.  

**Justification:**
- Runs entirely on local hardware → **offline play & full data control**
- Easy integration via **HTTP API** for Node/React back-end
- Supports **Llama 3.1**, which offers strong performance for reasoning and creative writing
- Cross-platform support (**Windows, macOS, Linux**)

---

### 2. Retrieval-Augmented Generation (RAG) — Open WebUI
**Purpose:** Grounds narrative events in **real-world neuroscience & ethics research**, not just pure fiction.  

**Justification:**
- Open-source, lightweight, and runs locally
- Easily connects to Ollama for hybrid local inference
- Supports **structured document ingestion** (our curated knowledge base)
- Allows future UI expansion for interactive research exploration

---

### 3. Frontend — HTML + CSS + JavaScript (**React + Next.js + Three.js**)
**Purpose:** Delivers the interactive, evolving visual & auditory experience.  

**Justification:**
- **React**: Efficient component-driven architecture → easy to manage branching story states  
- **Next.js**: Optimized build + offline static export for fully local deployment  
- **Three.js**: Interactive 3D scenes, procedural visuals, and immersive world-building  
- **CSS**: Tailored styling for tone shifts as the narrative evolves  

---

### 4. Local Hosting
**Purpose:** Ensures no internet is needed for gameplay; all assets and AI models stay local.  

**Justification:**
- `next export` for static site generation  
- Local server with `http-server` or built-in Node hosting  
- Player devices connect over **local network** for multiplayer sessions  

---

## ⚖ Justification: Why This Stack Over Others?

| **Alternative**                     | **Justification** |
|--------------------------------------|-------------------|
| **Cloud AI** (OpenAI, Anthropic, etc.) | Requires constant internet, possible privacy concerns, costs scale with usage |
| **Unity/Unreal**                     | Overkill for our lightweight 2D/3D narrative; steeper learning curve for multi-user web |
| **Non-RAG storytelling**             | Would result in purely fictional content with less educational grounding |
| **Proprietary multiplayer backends** | Licensing, server costs, internet dependency |
