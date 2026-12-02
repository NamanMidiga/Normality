# Normality

Anonymous, hyper-local, real-time group chat within ~100 meters, featuring **Nearby Chat** rooms, **Spectate** mode, and **Discussion** rooms driven by dynamically synthesized worldwide movie and meme trends.

---

## Features

- **Hyper-Local 100m Proximity Rooms**: Uses browser geolocation quantized into ~100-meter grid cells (`latKey:lonKey`). Joining searches adjacent cells within 100 meters for an active room so nearby users aren't split across grid boundaries.
- **Three Modes**:
  - **Join Discussion**: Enter a local discussion room (`<roomKey>|discussion`) with a pinned debate prompt.
  - **Join Chat**: Enter an open local chat room with nearby users.
  - **Spectate**: Read-only access to any room. Supports URL location overrides (`?lat=<lat>&lon=<lon>` or `?room=<latKey>:<lonKey>`) to explore rooms remotely.
- **Dynamic Pinned Discussion Topics**:
  - Rotates every **5 minutes** per discussion room.
  - Pulls daily trending movies from **TMDB**, top daily memes from **Reddit** (`r/memes`), optional **Instagram Graph API** hashtag captions, and curated English/Indian cinema and meme prompts.
  - **Real-Time Sentiment Rotation**: If more than **60%** of active (non-spectator) participants express negative sentiment toward the current prompt, the server immediately rotates to a topic from a different category (`indian`, `english`, `meme`, `other`).
- **Anonymous Identity & Username Generator**:
  - No accounts or sign-ups required. Each browser generates a persistent `deviceId` stored in `localStorage` (`normality_device_id`).
  - Generates randomized usernames and includes a **Shuffle** button powered by trending movie/meme tokens from `/trends/handles`.
- **Moderation & Escalating Bans**:
  - Filters profanity across English (`leo-profanity`, excluding `'shit'`) as well as Hindi and Telugu lexicons.
  - First offense issues a private warning; repeat offenses trigger escalating in-memory device bans (`1 day` → `5 days` → `10 days` → `30 days`).
- **Mobile-First UI & Voice Dictation**:
  - Built for mobile and desktop viewports (`100dvh`), virtual-keyboard offset adjustment via `visualViewport`, and an auto-resizing message composer (`Ctrl`/`Cmd + Enter` to send).
  - Includes browser-based **Speech-to-Text** dictation via the Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`).

---

## Tech Stack

- **Frontend**: React 19, Vite 7
- **Backend**: Node.js (20+), Express 5, `ws` (WebSockets)
- **Moderation & Utilities**: `leo-profanity`, `uuid`, `cors`
- **Testing**: Jest 30, Babel (`@babel/preset-env`)
- **Deployment**: Render Blueprint (`render.yaml`), Docker (`Dockerfile`)

---

## Project Structure

```text
.
├── index.html               # HTML entry point with mobile viewport config
├── package.json             # Scripts and dependencies (normality-4.0)
├── vite.config.js           # Vite dev server (port 5175) & proxy to backend
├── babel.config.json        # Babel config for Jest ESM transforms
├── render.yaml              # Render Blueprint deployment spec
├── Dockerfile               # Multi-stage production container build
├── src/
│   ├── main.jsx             # React root mount
│   ├── global.css           # Global resets and mobile viewport/input styles
│   └── ui/
│       └── App.jsx          # Home/Chat UI, WebSocket client, STT, geolocation
├── server/
│   ├── index.js             # Express HTTP server, WebSocket server, rooms, moderation
│   ├── trends.js            # TMDB, Reddit, Instagram & curated topic synthesizer
│   └── locationUtils.js     # Grid key and meter-distance helper utilities
└── test/
    └── location.test.js     # Jest unit tests for location grid keys
```

---

## Getting Started

### Prerequisites

- **Node.js 20+** and **npm**

### Install Dependencies

```bash
npm install
```

### Development Mode

Run the backend and Vite frontend dev server in separate terminals:

```bash
# Terminal 1: Backend (Express + WebSocket on http://localhost:4322)
npm run dev

# Terminal 2: Frontend (Vite on http://localhost:5175, proxies /ws, /health, /trends)
npm run client
```

Open `http://localhost:5175` in your browser.

### Production-Like Mode

Build the React bundle into `dist/` and serve both static assets and the WebSocket server from Express on a single port:

```bash
npm run client:build
npm start
```

The app will be available at `http://localhost:4322` (or the configured `PORT`).

### Running Tests

```bash
npm test
```

---

## Environment Variables

All environment variables are optional; without external keys, the server uses Reddit `r/memes` (when reachable) and its built-in curated prompts.

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `4322` | HTTP and WebSocket server port. |
| `TMDB_API_KEY` | `""` | Enables daily trending movie fetching from The Movie Database (TMDB). |
| `TRENDS_REFRESH_MS` | `86400000` (24h) | Interval in milliseconds to refresh trend sources (minimum enforced: `60000`). Example: `3600000` for hourly. |
| `IG_ACCESS_TOKEN` | `""` | Instagram Graph API access token (optional). |
| `IG_BUSINESS_USER_ID` | `""` | Instagram Business user ID required alongside `IG_ACCESS_TOKEN`. |
| `IG_HASHTAGS` | `movies,cinema,memes,viral,trending` | Comma-separated hashtags queried via Instagram Graph API (up to 5 used per refresh). |

---

## HTTP & WebSocket API

### HTTP Endpoints

- `GET /health` — Health check returning `{ "ok": true }`.
- `GET /trends/status` — Returns trend pool metadata: `{ lastRefreshAt, size, lastSources }`.
- `GET /trends/handles` — Returns `{ handles: [...] }` extracted from the current trend pool for username generation.

### WebSocket (`/ws`)

**Client → Server messages:**
- `{ "type": "hello", "username": "...", "spectate": false, "lat": 0, "lon": 0, "deviceId": "...", "discussion": false }`
- `{ "type": "chat", "text": "..." }` (capped at 500 characters; disallowed for spectators)
- `{ "type": "leave" }`

**Server → Client messages:**
- `{ "type": "joined", "roomKey": "...", "clientId": "..." }`
- `{ "type": "pinned", "text": "...", "ts": 0, "until": 0 }` (discussion rooms only)
- `{ "type": "chat", "id": "...", "from": "...", "text": "...", "ts": 0 }`
- `{ "type": "system", "text": "...", "ts": 0 }`
- `{ "type": "warning", "text": "...", "ts": 0 }`
- `{ "type": "banned", "until": 0 }`
- `{ "type": "error", "error": "..." }`

---

## Deployment

### Render (Blueprint)

`render.yaml` configures a free Node 20 web service with automatic builds and `/health` checks.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/NamanMidiga/Normality)

1. Push this repository to GitHub.
2. In the Render Dashboard, choose **New → Blueprint** and select the repository.
3. Confirm the Blueprint settings (`npm ci && npm run client:build` / `node server/index.js`).
4. Optionally add `TMDB_API_KEY`, `TRENDS_REFRESH_MS`, or Instagram Graph API variables in the Render environment settings.

### Docker

A multi-stage `Dockerfile` is included for container platforms (Fly.io, Railway, VPS, etc.):

```bash
docker build -t normality:latest .
docker run -p 4322:4322 -e PORT=4322 normality:latest
```

---

## Notes

- **In-Memory State**: Active rooms, pinned topic timers, and device ban records live in server memory and reset when the server restarts.
- **Geolocation on Mobile**: Browsers such as iOS Safari restrict `navigator.geolocation` over insecure `http://` origins (falling back to `0, 0`). Deploy behind HTTPS for full hyper-local GPS accuracy, or test remotely using **Spectate** mode with `?lat=...&lon=...` or `?room=latKey:lonKey`.
