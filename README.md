# Scrib (MSEUF English Festival Practice Tool)

Real-time multiplayer Boggle-style word puzzle game built as a practice tool for the **Manuel S. Enverga University Foundation (MSEUF) English Festival**, pairing a **React 19 + TypeScript + Vite** frontend with a **Django 6 + Django Channels + Daphne** WebSocket backend.

## MSEUF English Festival Rules

- **Format:** 4 participants compete synchronously on a shared 4x4 grid of 16 standard letter cubes for **3 minutes** per round.
- **Word Tracing:** Contiguous paths through adjacent cubes (horizontally, vertically, or diagonally) without reusing the same cube within a word.
- **Scoring:** 3–4 letters = 1 pt, 5 = 2 pts, 6 = 3 pts, 7 = 5 pts, 8+ = 11 pts.

## Implemented Features

- **Multiplayer Rooms & Live Sync:** Create or join room codes (`POST /api/room/create/`, `POST /api/room/join/`), synchronized round timer, and live score updates over WebSockets (`/ws/game/<room_code>/`).
- **Dictionary & Board Validation (`backend/game/logic.py`):** Loads the `twl06.txt` word list into a `VALID_WORDS` set and prefix `TRIE`, validates traces via DFS, and returns descriptive invalid-word errors.
- **Post-Game Boggle Solver & Missed Words:** `solve_board` computes all remaining valid words on the 4x4 grid using Trie-backed DFS at round end and displays missed words sorted by points.
- **UI & Mobile Improvements:** Persisted light/dark theme (`localStorage`), back-to-main-menu navigation, and mobile layout placing the word input above the grid to prevent on-screen keyboard overlap.

## Architecture & Directory Layout

```text
Scrib/
├── .env.example                # Shared reference for frontend & backend env vars
├── build.sh                    # Render root build helper (runs backend install + migrate)
├── render.yaml                 # Render web service config (daphne ASGI)
├── backend/
│   ├── requirements.txt        # Django 6.1, DRF 3.18, Channels 4.1, Daphne 4.1.2, Whitenoise
│   ├── manage.py
│   ├── config/                 # Django settings, ASGI/WSGI, root URLs
│   └── game/                   # Models, REST views, Channels GameConsumer, logic.py, twl06.txt
└── frontend/
    ├── package.json            # React 19, TypeScript, Vite 8, Tailwind CSS v4, axios, lucide-react
    ├── vercel.json             # SPA rewrite rules for Vercel
    └── src/                    # App.tsx, useWebSocketLite.ts, types.ts
```

## Prerequisites & Local Setup

- **Backend:** Python `3.10+` (Render uses `3.10.12` in `render.yaml`)
- **Frontend:** Node.js (LTS recommended) and `npm`

### 1. Environment Variables

See `.env.example`:
- **Frontend (`frontend/.env`):** `VITE_API_URL` (defaults in `App.tsx` to `http://127.0.0.1:8001/api/`; `.env.example` also shows `http://127.0.0.1:8005/api` — match the port you pass to `daphne`).
- **Backend:**
  - `DJANGO_SECRET_KEY` — Required when `RENDER` is set; falls back to a dev-only key locally.
  - `CORS_ALLOWED_ORIGINS` — Comma-separated allowed origins (defaults to `https://scrib-ni-roosc.vercel.app,http://localhost:5173,http://127.0.0.1:5173`).
  - `CORS_ALLOW_ALL_ORIGINS` — Optional boolean (`False` by default).
  - `DATABASE_URL` — Optional PostgreSQL URL (defaults to `backend/db.sqlite3`).
  - `RENDER_EXTERNAL_HOSTNAME` — Added to `ALLOWED_HOSTS` when deployed on Render.

### 2. Backend (`backend/`)

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
daphne -p 8001 config.asgi:application
```

REST endpoints: `POST /api/room/create/`, `POST /api/room/join/`, `GET /api/health/`. WebSocket: `ws://127.0.0.1:8001/ws/game/<room_code>/`.

### 3. Frontend (`frontend/`)

```bash
cd frontend
npm install
npm run dev                     # http://localhost:5173
```

Other frontend scripts: `npm run build` (`tsc -b && vite build`), `npm run lint`, `npm run preview`. Backend tests: `python manage.py test` in `backend/`.

## Operational & Deployment Notes

- `CHANNEL_LAYERS` uses `channels.layers.InMemoryChannelLayer` (no Redis server required for single-instance Render deployments).
- Render deploys via `render.yaml` (`daphne -b 0.0.0.0 -p $PORT config.asgi:application`); Vercel serves the SPA via `frontend/vercel.json`.

## License

Licensed under the [MIT License](LICENSE).
