# **🔥 Flamma**

**Agentic Performance Marketing Infrastructure for Apps & Gaming**

**Case ONE - Unleash the Influence Inside Your Gameplay.**
*Effortlessly turn raw gameplay footage into viral reels and premium trailers at scale.*

---

## **📖 Why Flamma Exists**

### **The Untapped Viral Fuel**

Gaming is full of dopamine hits: the impossible clutch, the hilarious glitch, the MVP moments.

* **To Studios:** This is **Raw Gold**—the most authentic, persuasive advertising material available.

### **The Problem**

**Nobody has the patience for raw, silent footage.** To get those likes and comments, you need to edit, narrate, and sync the music. But editing is a **grind**, so most great moments just fade away.

### **The Solution — The Resonance Engine**

**Meet Flamma.** Flamma is an easy-to-use **Resonance Engine** that understands the gameplay. It knows why a fail was funny or why that kill was epic. It fills the silence with AI commentary, amplifies the vibe with effects, and turns "boring files" into "stories that resonate."

---

## **⚡ Core Value Proposition**

Flamma bridges the gap between **Playing** and **Producing** through an Agent-Native OS. Besides studios who wanna do performance marketing at scale, creators and gamers can also try this product out.

| For Creators & Gamers ⚡ | For Game Studios 🏭 |
| :---- | :---- |
| **"Turn MVP moments into viral hits."** | **"Generate high-performing ads at scale."** |
| ✨ **Zero Editing Grind:** AI Agent finds highlights automatically. | 🚀 **Infinite Scale:** Turn 1 demo into 50+ unique ad variants. |
| 🎙️ **AI Commentary:** Auto-roasts, hype voiceovers, and reactions. | 🌍 **Global Reach:** Auto-localize & resize for TikTok, Shorts, Reels. |
| 🔥 **Social Ready:** Instant export optimized for engagement. | 📈 **UA Engine:** Optimized for ROAS & CPI performance. |

---

## **🛠️ Use Cases**

### **Case 1: The "Instant Share" (B2C)**

**Scenario:** A gamer discovers an interesting gameplay moment, but the raw video is silent and long.

* **Input:** Raw gameplay footage + Prompt: "Turn this into a funny video."
* **Agent Action:** Identifies the humor, applies a "High Energy" template, and adds a "dramatic" voiceover.
* **Output:** A 15s vertical video ready for TikTok/Instagram Stories.

https://github.com/user-attachments/assets/3c1db47f-e4c0-45ad-9955-faa6ab7d885f

### **Case 2: The "UA Scale Machine" (B2B)**

**Scenario:** A mobile game studio needs to lower CPI and needs thousands of fresh creatives for weekly campaigns.

* **Input:** 5 minutes of beta gameplay.
* **Agent Action:** Extracts assets and turns them into addicting gameplay ads for maximum installs/clicks.
* **Output:** 50+ unique UGC-style video ads, auto-formatted for TikTok Ads Manager and diverse performance marketing channels.

https://github.com/user-attachments/assets/f84cad84-093a-4ad1-93d8-eb4eeb119edd

### **Case 3: The "Cinematic Launch" (B2B)**

**Scenario:** A studio is launching a new game and needs a premium trailer for YouTube / App Store.

* **Input:** High-res gameplay footage + Prompt: "Cinematic, Story-driven."
* **Agent Action:** Filters out UI elements, selects scenic/action shots, applies cinematic color grading, and syncs to an orchestral score.
* **Output:** A premium 16:9 trailer suitable for YouTube pre-roll and App Store preview.

https://github.com/user-attachments/assets/415f809f-9bec-4602-95cf-77d1fe9b2a97

https://github.com/user-attachments/assets/a0a0658a-71dd-45bd-a9fe-3cd7a640d7db

---

## **🏗️ Technical Architecture**

Flamma is built as an **Agent-Native Application** with a multi-agent orchestration layer.

```
Orchestrator (Settings-based routing)
    │
    ├── Directors (Workflow planning — NO tools)
    │   ├── Gaming Video Director
    │   ├── Gaming Image Director
    │   ├── Enterprise Video Director
    │   ├── Enterprise Video Enhance Director
    │   ├── Quick Edit Director
    │   └── Brand Analysis Director
    │
    ├── Specialists (Task execution WITH tools)
    │   ├── Generation Agent (Veo / Imagen)
    │   ├── Editor Agent (trim, merge, transitions)
    │   ├── Copy Agent (captions, CTAs)
    │   ├── Audio Agent (TTS, voiceover, mixing)
    │   ├── Vision Agent (frame analysis, scene detection)
    │   ├── Graphics Agent (overlays, subtitles, effects)
    │   └── Reviewer Agent (quality checking)
    │
    └── MCP Servers (Tools)
        ├── VideoOpsServer (FFmpeg: 28+ editing skills)
        ├── VertexGenerateServer (Veo video generation)
        ├── ImagenMCPServer (Imagen image generation)
        ├── AudioServer (ElevenLabs TTS)
        ├── GraphicsServer (subtitles, overlays, VFX)
        └── BrandMCPServer (brand profile management)
```

### **Tech Stack**

* **Frontend:** Next.js 14 + React 18 + TypeScript + Tailwind CSS (Cybernetic/Glassmorphism UI).
  * *Key Layout:* 4-Column workspace (Context → Canvas → Playbook → Copilot).
  * *Visuals:* Real-time Agent thought process visualization (HUD).
* **Backend:** Python (FastAPI) + PostgreSQL + SQLAlchemy Async.
* **Video Processing:** FFmpeg (system-level) via MCP Tool Server (28+ video editing skills).
* **AI Stack:**
  * **Orchestration:** Claude AI Agent SDK with **MCP (Model Context Protocol)**.
  * **Vision:** Claude Vision + Gemini 2.0 Flash (frame analysis, highlight detection).
  * **Video Generation:** Google Veo (cinematic transformation, game-to-film conversion).
  * **Image Generation:** Google Imagen 3 (brand-consistent artwork).
  * **Audio:** ElevenLabs TTS (AI voiceovers with style control).

---

## **🚀 Getting Started**

### Prerequisites

* Docker + Docker Compose
* API Keys: Anthropic (Claude), Google Cloud / Vertex AI (Gemini, Veo, Imagen), ElevenLabs (TTS)

### Quick Start (Docker Compose — Recommended)

```bash
# Clone the repo
git clone https://github.com/dramaad/AIValleyHackathon.git
cd AIValleyHackathon

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys:
# ANTHROPIC_API_KEY=sk-ant-...
# VERTEX_PROJECT_ID=your-gcp-project-id
# VERTEX_LOCATION=us-central1
# ELEVENLABS_API_KEY=sk_...

# Authenticate with Google Cloud (for Gemini/Vertex AI)
gcloud auth application-default login

# Start all services
docker-compose up -d

# Access the app:
# Frontend: http://localhost:3001
# Backend API: http://localhost:8001
```

### Local Development

**Backend:**
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

---

## **📁 Project Structure**

```
├── backend/
│   ├── main.py                  # FastAPI routes & core logic
│   ├── config.py                # Configuration & constants
│   ├── database.py              # SQLAlchemy models
│   ├── claude_agent/
│   │   ├── orchestrator.py      # Agent routing & orchestration
│   │   └── agents/
│   │       ├── directors/       # Workflow planners (9 directors)
│   │       └── specialists/     # Task executors (16 specialists)
│   ├── mcp_servers/             # MCP tool servers (8 servers)
│   ├── services/                # Auth, storage, integrations
│   └── Dockerfile
├── frontend/
│   ├── app/                     # Next.js pages & routing
│   ├── components/              # 24+ React components
│   ├── lib/                     # API client & auth context
│   └── Dockerfile
├── docker-compose.yml           # Dev environment
└── data/                        # Sample gameplay footage
```

---

**Don't let your content stay raw.** Give it a voice. Ignite it with a story. **Flamma.** Don't just Play. *Direct.*
