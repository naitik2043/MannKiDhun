# MannKiDhun

<p align="center">
  <strong>Music discovery for the mood, moment, and languages that make a song feel personal.</strong>
</p>

<p align="center">
  <a href="https://mannkidhun.onrender.com">Live demo</a> ·
  <a href="https://mannkidhun.onrender.com/community">Community playlists</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a> ·
  <a href="docs/SECURITY.md">Security</a> ·
  <a href="docs/PRODUCT_ROADMAP.md">Roadmap</a>
</p>

<p align="center">
  <a href="https://github.com/naitik2043/MannKiDhun/actions/workflows/ci.yml"><img src="https://github.com/naitik2043/MannKiDhun/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI workflow status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/naitik2043/MannKiDhun" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18">
  <img src="https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white" alt="Flask 3.1">
  <img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite 6">
</p>

MannKiDhun is an open-source music-discovery application built with **React, Vite, Flask, and SQLite**. It helps listeners find catalogue tracks through manual mood selection, natural-language requests, optional expression estimates, personal preferences, and shared playlists.

The listener stays in control: camera access is optional, a detected expression is only a suggestion that must be confirmed, and recommendations come from the available catalogue rather than generated track names or playback links.

## Product previews

<p align="center">
  <img src="preview/Discover.png" alt="Discover page with the optional mood check-in and music discovery experience" width="49%">
  <img src="preview/MusicAssistant.png" alt="Music Assistant with discovery controls and catalogue recommendations" width="49%">
</p>

<p align="center"><sub>Choose a starting vibe, then explore catalogue-backed suggestions with the Music Assistant.</sub></p>

## Highlights

| Experience | What it does |
| --- | --- |
| Mood discovery | Choose a mood manually or request an optional five-frame expression estimate. Confirm or replace an estimate before using it. |
| Match, Change, Explore | Find tracks for a selected mood, follow a three-stage mood journey, or browse without a mood constraint. Change is a catalogue heuristic, not a psychological model. |
| Music Assistant | Search the local catalogue with text or browser speech recognition. An optional OpenAI-compatible provider can extract structured intent; local rules are the fallback. |
| Context and discovery | Browse curated prompts by vibe, moment, or language. Optionally select a listening context or filter out artists in your play history. |
| Personalisation | Use declared preferences and listening history only through the available controls. Music DNA is a separate, opt-in private summary. |
| Listening and feedback | Save tracks, respond with Like or Not for me, build adaptive queues, and use the app-level YouTube player. |
| Playlists and community | Create playlists, publish selected playlists, and invite signed-in collaborators as viewers or editors. |
| Group listening | Open a six-hour, invite-only room to share playlist playback state and recent participant presence through polling. |
| Mood journal | Write private mood notes and review recent entries. Journal moods are entered by the listener. |

The starter catalogue includes Hindi, English, Punjabi, Bengali, Gujarati, Telugu, Tamil, Malayalam, and Marathi entries. Assistant language recognition can exceed the catalogue's current coverage; the application should not invent a track to fill a gap.

## How recommendations work

The Music Assistant extracts supported intent such as mood, genre, language, artist, and listening context. The recommendation engine filters and ranks existing catalogue records using their metadata and the options the listener selected. It returns catalogue-backed tracks with short explanations.

Context affinity is based on curated catalogue tags such as `calm`, `acoustic`, `driving`, and `energetic`. It is a transparent ranking heuristic; the application does not infer context from location, calendars, activity sensors, wearables, or audio analysis.

The optional structured-intent provider receives the current text request for parsing. It does not receive camera frames, session credentials, or saved listening history. Without a configured provider, the Assistant uses local rule-based parsing.

## Routes

| Route | Purpose |
| --- | --- |
| `/` | Public landing page |
| `/signup`, `/signin` | Account creation and sign-in |
| `/app`, `/mood-check` | Mood discovery and optional expression check-in |
| `/assistant` | Music discovery, adaptive sessions, playlists, and listening rooms |
| `/dashboard` | Personal preferences, history, Music DNA, and mood journal |
| `/profile` | Account and profile settings |
| `/community` | Public playlist directory |
| `/playlists/<id>` | Read-only page for a public playlist |

## Architecture

In production, Flask serves the built React application and handles JSON API requests. During development, Vite serves the frontend and proxies `/api` and `/predict` to Flask. SQLite stores accounts, catalogue records, preferences, activity, playlists, and playback state; profile uploads use the configured data directory.

```mermaid
flowchart LR
    Browser["React application<br/>Camera · Web Speech · Player"] -->|"Same-origin JSON API<br/>session cookie"| Flask["Flask API<br/>sessions · validation · routes"]
    Flask --> Assistant["Music Assistant<br/>local rules or optional intent provider"]
    Assistant --> Engine["Recommendation engine<br/>catalogue filtering and ranking"]
    Engine <--> SQLite[("SQLite")]
    Flask --> Model["Optional expression pipeline<br/>frame validation · MediaPipe / OpenCV<br/>Keras inference"]
    Browser --> YouTube["YouTube IFrame player"]
    Flask --> Uploads["Profile uploads"]
```

For request lifecycles and data boundaries, see [System architecture](docs/ARCHITECTURE.md), [Application workflows](docs/WORKFLOWS.md), and [API interaction diagrams](docs/API_INTERACTION.md).

### Main implementation areas

| Path | Responsibility |
| --- | --- |
| `app.py` | Flask routes, authentication, request safeguards, and health check |
| `recommendation_engine.py` | Catalogue, recommendation ranking, feedback, playlists, and playback data |
| `music_assistant.py` | Local intent parsing and optional structured-intent provider |
| `database_migrations.py` | Versioned SQLite migrations |
| `database_ops.py` | Database verification, backup, and restore utilities |
| `model_loader.py`, `frame_validation.py`, `prediction_aggregation.py` | Model integrity checks, frame validation, and expression-score aggregation |
| `frontend/src/` | React pages, hooks, player, camera, and speech experiences |
| `tests/` | Python and frontend automated tests |
| `docs/` | API, architecture, security, deployment, database, catalogue, and product documentation |

## Getting started

### Requirements

- Python 3.11
- Node.js 22 (the CI workflow uses Node.js 22)
- npm
- A modern browser; camera access requires `localhost` or HTTPS

### 1. Clone the repository

```bash
git clone https://github.com/naitik2043/MannKiDhun.git
cd MannKiDhun
```

### 2. Install dependencies

**Windows PowerShell**

```powershell
$pythonEnv = Join-Path $env:LOCALAPPDATA "mannkidhun-venv"
py -3.11 -m venv $pythonEnv
& "$pythonEnv\Scripts\python.exe" -m pip install --upgrade pip
& "$pythonEnv\Scripts\python.exe" -m pip install -r requirements.txt
npm ci
```

**macOS or Linux**

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
npm ci
```

### 3. Start the Flask backend

Run from the repository root. Flask serves the built frontend on port `5001` by default.

**Windows PowerShell**

```powershell
$pythonEnv = Join-Path $env:LOCALAPPDATA "mannkidhun-venv"
$env:MANNKIDHUN_ALLOWED_ORIGINS = "http://127.0.0.1:5173,http://localhost:5173"
& "$pythonEnv\Scripts\python.exe" app.py
```

**macOS or Linux**

```bash
export MANNKIDHUN_ALLOWED_ORIGINS="http://127.0.0.1:5173,http://localhost:5173"
python app.py
```

### 4. Start the frontend

Open a second terminal in the repository root:

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://127.0.0.1:5173`, then create an account. Vite proxies API and expression requests to Flask at `http://127.0.0.1:5001`.

## Configuration

Use [.env.example](.env.example) as a reference. The application does **not** load `.env` automatically; configure values in the shell or hosting environment.

| Variable | Purpose |
| --- | --- |
| `MANNKIDHUN_SECRET_KEY` | Stable, private Flask session-signing secret. Set this in production. |
| `MANNKIDHUN_COOKIE_SECURE` | Set to `1` when served over HTTPS to enable Secure session cookies. |
| `MANNKIDHUN_ALLOWED_ORIGINS` | Additional browser origins allowed for API mutations; used for local Vite development. |
| `MANNKIDHUN_DATA_DIR` | Directory for the SQLite database and profile uploads; defaults to `instance/`. |
| `AI_ASSISTANT_API_KEY` | Optional provider key. Leave unset to use local intent rules. |
| `AI_ASSISTANT_API_URL` | Optional HTTPS endpoint for an OpenAI-compatible chat-completions API. |
| `AI_ASSISTANT_MODEL` | Model identifier sent to the configured provider. |

Never commit secrets, provider credentials, local databases, backups containing user data, or profile uploads.

## Quality checks

Run from the repository root.

```bash
npm run build
npm test
```

Run backend tests with the project's Python environment:

```bash
python -m unittest discover -s tests
```

GitHub Actions runs the frontend build and both test suites on pushes and pull requests. The separate CodeQL workflow performs static analysis. Passing CI does not verify that a Render deployment completed or that the live application works end to end.

## Privacy and responsible use

- **Camera access is optional.** The listener starts it explicitly; manual mood selection remains available.
- **Frames are temporary.** The expression check sends five frames to the API for analysis. The endpoint processes them in request memory and does not write them to disk.
- **An estimate is not a feeling measurement.** Scores are not calibrated probabilities, and the model has not been established as reliable through a labeled, subject-separated evaluation dataset. Confirm an estimate before using it; choose another mood at any time.
- **Personalisation has separate controls.** Music DNA is off until enabled. History-based ranking is request-specific. The optional new-artist filter is also off by default and uses prior play activity only to exclude artists.
- **Journal entries are manual and private.** Camera estimates and assistant conversations are not written to the journal.
- **Sharing is explicit.** Public playlists are read-only to visitors. Private collaboration requires a time-limited viewer or editor invitation.
- **Provider data is limited.** If configured, the intent provider receives the current text request, not camera frames, session credentials, or saved listening history.

Do not use facial-expression estimates for health, employment, education, or other consequential decisions. See [Security and privacy](docs/SECURITY.md) for safeguards and remaining hardening work.

## Deployment

The repository includes a [Render Blueprint](render.yaml) that builds the frontend, starts Flask through Gunicorn, and checks `/healthz`. It is configured for the **Free** web-service plan and automatic deploys from `main`.

> **Data durability:** Render's Free service has an ephemeral filesystem. SQLite data and profile uploads may be lost after restarts or redeploys. Treat the included deployment as a demo, not durable storage for user data.

For a persistent, single-instance SQLite deployment, use a plan with a persistent disk, mount it at `/var/data`, and set `MANNKIDHUN_DATA_DIR=/var/data`. Keep a stable `MANNKIDHUN_SECRET_KEY`, enable secure cookies behind HTTPS, and verify persistence with a controlled restart and a tested backup/restore procedure.

SQLite is intended for one application instance. A larger or multi-instance deployment needs a managed database, shared file storage, distributed rate limiting, monitoring, encrypted off-site backups, and restore drills. See [Deployment and operations](docs/DEPLOYMENT.md) and [Database operations](docs/DATABASE.md).

## Current limitations

- The catalogue is a curated starter dataset, not a complete or licensed streaming catalogue. Playback uses external YouTube embeds or links; MannKiDhun does not host or sublicense recordings.
- Context ranking uses curated tags, not audio-feature extraction or sensor data.
- Playback, embedding, and autoplay depend on YouTube and browser policies. Continuous playback cannot be guaranteed across refreshes or external navigation.
- Group listening shares playback state and presence through polling; it is not WebSocket-based or sample-accurate audio synchronisation.
- Speech input and read-aloud depend on browser speech APIs and vary by browser.
- Catalogue coverage differs by language. Intent recognition does not guarantee a matching catalogue track.
- Password-reset and verification email delivery are not configured, so normal email-based recovery is unavailable.
- Login and Assistant rate limits are process-local and are not shared across workers or hosts.
- Requests without both `Origin` and `Referer` are still allowed for trusted non-browser or legacy clients; browser mutation requests use origin and CSRF checks.
- Backups are manual; scheduled off-site retention and recurring restore drills are not configured.

## Documentation

| Guide | Contents |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Components, request lifecycle, data boundaries, and operating limits |
| [Application workflows](docs/WORKFLOWS.md) | Discovery, mood check-in, playlists, and group listening journeys |
| [API reference](docs/API_DOCUMENTATION.md) | Routes, payloads, and endpoint behaviour |
| [API interaction diagrams](docs/API_INTERACTION.md) | Authentication, request sequences, and endpoint groups |
| [Security and privacy](docs/SECURITY.md) | Safeguards, data handling, and production gaps |
| [Deployment and operations](docs/DEPLOYMENT.md) | Render setup, local development, configuration, and health checks |
| [Database operations](docs/DATABASE.md) | Schema, relationships, migrations, backups, and restore |
| [Catalogue sources](docs/CATALOGUE_SOURCES.md) | Selected track-source references and catalogue guidance |
| [Competitive analysis](docs/COMPETITIVE_ANALYSIS.md) | Product positioning and adjacent categories |
| [Upgrade status](docs/UPGRADE_STATUS.md) | Implementation status and boundaries |
| [Product roadmap](docs/PRODUCT_ROADMAP.md) | Shipped capabilities and planned work |

## License

MannKiDhun is distributed under the [MIT License](LICENSE).

Copyright (c) 2026 Naitik Gupta.

