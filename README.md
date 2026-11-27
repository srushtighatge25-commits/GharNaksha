<div align="center">

# 🏠 GharNaksha

**Describe your plot. Get explained floor-plan concepts, a walkable 3D home, and a voice-controlled smart-home VR tour.**

*Ghar* (घर) = home · *Naksha* (नक्शा) = plan / blueprint

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/three.js-3D%20%2F%20WebXR-000000?logo=threedotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-optional-8E75B2?logo=googlegemini&logoColor=white)

![The three architectural styles rendered in 3D](docs/images/styles.jpg)

</div>

---

## Table of contents

- [What it does](#what-it-does)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [API overview](#api-overview)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Documentation](#documentation)
- [Honest limitations](#honest-limitations)

## What it does

GharNaksha is a full-stack home-design platform built around Indian residential planning.

| | Feature |
|---|---|
| 📐 | **Brief → floor plans.** Enter plot size, road side, setbacks, floors (Ground / G+1 / G+2), rooms, parking, terrace, balcony and garden. The planner returns several explained layout concepts. |
| ✅ | **Strict compliance.** The brief is a contract: floor count, room counts, bathroom sizes, kitchen size, chajjas, frontage and parking are enforced and reported in a requirement ledger. If a brief is impossible you get a precise conflict report, never a silently altered plan. |
| 🧭 | **Vastu & climate aware.** Optional Vastu modes and climate-driven choices (ventilation, window sizing, orientation). |
| 🏛️ | **Three architectural styles.** *Modern Minimalistic*, *Traditional Indian* and *Maharashtrian Wada*. A style only "dresses" a plan; it never moves a wall or room. |
| 🧊 | **3D digital twin.** Every plan becomes a 3D house in the browser (stairs, roofs, terrace, balconies, windows, furniture, plot, road). Export as `.glb`. |
| 🖼️ | **Upload a 2D plan → 3D.** Read a floor-plan image (Gemini, optional and consent-gated), review and correct the draft, then build the 3D model. Nothing is invented that is not in the drawing. |
| 🥽 | **VR walk-through (WebXR).** Walk the house on a Meta Quest browser or with keyboard + mouse; teleport, climb stairs, sit on sofas and beds. |
| 💡 | **Smart-home simulation.** Room lights, five-speed ceiling fans, wall switches, a control panel and a simulated energy meter. |
| 🎙️ | **Hands-free voice control.** "Turn on the kitchen lights", "Set the living room fan speed to 4". |
| 💾 | **Accounts & projects.** Sign up, save, reopen, restyle, rename, export and delete projects. |

## Screenshots

### Generated 2D floor plans

Ground floor and first floor of a generated **35 × 50 ft, G+1** home, road on the north side (output of the project's SVG floor-plan renderer).

![Ground and first floor plans](docs/images/floorplans-2d.png)

### Three styles, one structure

The same validated plan can be dressed as **Modern Minimalistic**, **Traditional Indian** or **Maharashtrian Wada**. Walls, rooms, doors, windows and stairs stay identical; materials, roofs, furniture and entrance details change.

![Modern, Traditional and Wada styles](docs/images/styles.jpg)

### Interiors, courtyard and upload-to-3D

![Wada interior, courtyard and floor-plan to 3D](docs/images/interiors.jpg)

### Smart-home VR walk-through (desktop mode)

The walk-through page with the **Smart House** panel: per-room lights, fan speed controls, a master switch, typed or spoken commands and a simulated power read-out.

| Lights off | Lights on, fan at speed 3 |
|---|---|
| ![Living room with lights off](docs/images/vr-lights-off.jpg) | ![Living room with lights and fan on](docs/images/vr-lights-on-fan.jpg) |

![Looking up at the ceiling fan](docs/images/vr-fan-closeup.jpg)

> These VR images are desktop captures (headless Chromium, software GL), not captures from a headset.

## How it works

```mermaid
flowchart LR
    A[Plot + requirements<br/>or free-text brief] --> B[Spec<br/>frozen contract]
    B --> C[Architect engine<br/>layout · circulation · Vastu · climate]
    C --> D{Validate<br/>+ repair}
    D -- fails --> E[422 conflict report<br/>or closest alternative]
    D -- ok --> F[Plan concepts<br/>with requirement ledger]
    F --> G[3D digital twin<br/>three.js]
    U[2D plan image] --> R[Gemini reading<br/>untrusted] --> V[User review<br/>+ validation] --> G
    G --> H[.glb export]
    G --> I[VR walk-through<br/>WebXR]
    I --> J[Smart House<br/>lights · fans · voice]
```

Two ways in, one 3D pipeline: a requirements brief goes through the architect engine, or an uploaded floor plan goes through a reviewed, validated draft. Both end in the same deterministic 3D builder. Full details are in [`docs/ENGINEERING_NOTES.md`](docs/ENGINEERING_NOTES.md).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, Uvicorn, Pydantic, SQLAlchemy (SQLite by default), JWT auth (PyJWT, bcrypt) |
| Planning engine | Pure-Python rule engine: `backend/planner/architect/` (spec, sizing, layout, circulation, doors, facade, feasibility, verify) |
| Frontend | React 18, TypeScript, Vite |
| 3D / VR | three.js, glTF export, WebXR (Meta Quest browser) |
| AI (optional) | Google Gemini for floor-plan reading and free-text briefs; a rule-based parser is used without a key |
| Legacy UI | Streamlit prototype in `frontend/app.py` |
| Optional | Unity package for Meta Quest in `unity-smart-house/` (legacy, not needed for WebXR) |

## Quick start

**Prerequisites:** Python 3.12+, Node.js 20+.

```bash
git clone https://github.com/<your-username>/GharNaksha.git
cd GharNaksha

# 1. Configuration (optional – defaults work for local development)
cp .env.example .env

# 2. Backend  →  http://127.0.0.1:8000  (interactive docs at /docs)
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
uvicorn backend.main:app --port 8000

# 3. Frontend (new terminal)  →  http://localhost:5173
cd frontend-react
npm install
npm run dev
```

Open <http://localhost:5173>, sign up, then choose **Create a design**, **Upload a floor plan** or **VR walk-through**.

> `python run_server.py` is an equivalent way to start the API on port 8000.

### Meta Quest 2 (WebXR)

The Quest browser needs HTTPS:

```bash
cd frontend-react
npm run quest:cert && npm run quest
```

Open the printed URL in the Quest browser, sign in, pick a saved house in **VR walk-through**, then **Enter VR**. See [`docs/QUEST2_WEBXR_SETUP.md`](docs/QUEST2_WEBXR_SETUP.md) and [`docs/QUEST2_WEBXR_CONTROLS.md`](docs/QUEST2_WEBXR_CONTROLS.md).

## Configuration

All variables are optional and are never logged or sent to the browser. Put them in `.env` (see [`.env.example`](.env.example)).

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Signs login tokens. **Set a long random value in any real deployment.** |
| `DATABASE_URL` | Default: SQLite file under `backend/data/`. |
| `CORS_ORIGINS` | Allowed browser origins. |
| `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) | Enables Gemini for floor-plan reading and the free-text brief. Without it everything still works; plan upload falls back to manual entry. |
| `GEMINI_PLAN_MODEL` / `GEMINI_MODEL` | Model names (configuration, not code). |
| `PLAN_UPLOAD_MAX_MB` | Upload size limit (default 10). |
| `PLAN_IMPORT_PER_HOUR` | Gemini plan readings per user per hour (default 8). |
| `MAX_PROJECTS_PER_USER` | Saved-project cap per account (default 100). |

## API overview

Run the backend and open `/docs` for the full interactive reference.

| Endpoint | Purpose |
|---|---|
| `POST /auth/signup`, `POST /auth/login`, `GET /auth/me` | Accounts |
| `GET/POST /projects`, `GET/PUT/DELETE /projects/{id}` | Saved projects (owner only) |
| `POST /generate` | Generate plan concepts from a brief (`422` with a conflict report if infeasible) |
| `POST /feasibility`, `POST /diagnose`, `POST /adjustments` | Constraint analysis and proposed adjustments |
| `POST /parse-brief`, `POST /critique` | Free-text brief reading, plan critique |
| `GET /plan-import/status`, `POST /plan-import/analyze\|scale\|check\|build` | Upload-a-plan pipeline |
| `GET /health` | Health check |

Example:

```bash
curl -X POST http://127.0.0.1:8000/generate -H "Content-Type: application/json" -d '{
  "plot_width": 35, "plot_length": 50, "road_side": "North",
  "building_type": "G+1", "number_of_plans": 2,
  "architectural_style": "Modern Minimalistic",
  "rooms": [{"room_type":"living_room"},{"room_type":"kitchen"},
            {"room_type":"master_bedroom"},{"room_type":"bedroom"},
            {"room_type":"bathroom"},{"room_type":"bathroom"}]
}'
```

(Generation can take several seconds while the planner searches for valid layouts.)

## Project structure

```
GharNaksha/
├── backend/
│   ├── main.py              # FastAPI app and routes
│   ├── planner/             # rule engines; architect/ = main planning engine
│   ├── planimport/          # floor-plan image → draft (Gemini reading, validation, build)
│   ├── routers/             # auth, projects, plan import
│   ├── renderer/            # SVG floor-plan renderer
│   └── ai/                  # requirement parsing
├── frontend-react/          # React + Vite + three.js web app
│   ├── src/components/      # 2D plan, 3D twin builders (walls, roofs, stairs, furniture)
│   ├── src/vr/              # WebXR engine, teleport, seats, smart house, voice
│   ├── src/pages/           # landing, dashboard, create, upload, projects, VR
│   └── dev/                 # fixtures and dev checks
├── styles/                  # architectural style definitions
├── knowledge/               # Vastu, climate and style knowledge data
├── tests/                   # backend and browser test suites
├── docs/                    # guides, reports and images
├── unity-smart-house/       # optional Unity package (legacy)
└── frontend/app.py          # legacy Streamlit prototype
```

## Testing

```bash
pip install -r requirements-dev.txt
python -m pytest tests -q            # full backend suite
cd frontend-react && npx tsc --noEmit && npm run build
```

The render and end-to-end tests drive a local Vite server with Playwright (`playwright install chromium` first); without a browser they are skipped. CI runs the type-check, the production build and a fast backend subset on every push (`.github/workflows/ci.yml`). The test inventory is described in [`docs/ENGINEERING_NOTES.md`](docs/ENGINEERING_NOTES.md#tests).

## Documentation

| Topic | File |
|---|---|
| Design deep-dive: compliance, feasibility, envelope, styles | [`docs/ENGINEERING_NOTES.md`](docs/ENGINEERING_NOTES.md) |
| Quest 2 setup, controls, compatibility | [`QUEST2_WEBXR_SETUP`](docs/QUEST2_WEBXR_SETUP.md) · [`CONTROLS`](docs/QUEST2_WEBXR_CONTROLS.md) · [`COMPATIBILITY`](docs/QUEST2_WEBXR_COMPATIBILITY.md) |
| Hands-free voice control | [`docs/HANDS_FREE_VOICE.md`](docs/HANDS_FREE_VOICE.md) |
| Smart-home controls in VR | [`docs/SMART_HOME_VR_CONTROLS.md`](docs/SMART_HOME_VR_CONTROLS.md) |
| VR customization & QR sharing | [`VR_CUSTOMIZATION`](docs/VR_CUSTOMIZATION.md) · [`QR workflow`](docs/QR_AND_CLOUDFLARE_WORKFLOW.md) |
| VR audits and test reports | [`REQUIREMENTS_AUDIT`](docs/VR_REQUIREMENTS_AUDIT.md) · [`TEST_REPORT`](docs/VR_TEST_REPORT.md) · [`ACCESSIBILITY`](docs/VR_ACCESSIBILITY_REPORT.md) |
| Unity package (legacy) | [`unity-smart-house/README.md`](unity-smart-house/README.md) |

## Honest limitations

- **Not tested on a real headset.** VR was verified in desktop Chromium and a mocked WebXR session. Whether the Meta Quest Browser exposes continuous speech recognition inside an immersive session is unverified; see [`docs/HANDS_FREE_VOICE.md`](docs/HANDS_FREE_VOICE.md).
- **Gemini plan reading** was tested against a mocked client with the real request/response shapes, not the live service. Without a key, plan upload uses manual entry.
- **Some tight briefs are reported as conflicts** (or "inconclusive") instead of being squeezed, for example small plots with many rooms plus a car. Use a bigger plot, fewer rooms, or the closest-alternative option.
- **Courtyards (chowk)** are only built when a plan already contains a courtyard room (for example an uploaded plan); the generator does not create them.
- **Concept designs only.** Outputs are not a substitute for a licensed architect, structural design or local building approvals.
- The Unity package has never been run inside Unity.
