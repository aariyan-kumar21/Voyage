<div align="center">

<img src="voyage-logo-white.png" alt="Voyage logo" width="120" />

# Voyage

### Your day, actually in sync with itself.

A unified productivity dashboard where tasks, habits, notes, focus time, a calendar and an AI goal coach live together, and every number on screen is **earned from what you actually did**.

[**Live demo**](https://voyagetracker.vercel.app/) · [Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [API reference](#api-reference)

![Vanilla JS](https://img.shields.io/badge/Frontend-Vanilla%20JS-f7df1e?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Backend-Vercel%20Serverless-000?logo=vercel)
![MongoDB](https://img.shields.io/badge/Database-MongoDB%20Atlas-47A248?logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Gemini%20%2B%20Groq-8e75b2?logo=googlegemini&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

<img src="docs/screenshots/dashboard.png" alt="Voyage dashboard" width="100%" />

</div>

---

## Table of contents

- [The problem](#the-problem)
- [What makes Voyage different](#what-makes-voyage-different)
- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [How it works](#how-it-works)
- [Security](#security)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [API reference](#api-reference)
- [Deployment](#deployment)
- [Design decisions and trade-offs](#design-decisions-and-trade-offs)
- [Roadmap](#roadmap)
- [License](#license)

---

## The problem

Modern productivity setups are fragmented by default: a to-do app for tasks, a habit tracker for consistency, a notes app for thoughts, a timer for focus, a calendar for events. None of them talk to each other, and none of them know what you accomplished today without you telling each one, separately, every time.

The irony is that apps built to reduce friction end up creating an administrative burden of their own. Voyage closes that gap.

## What makes Voyage different

| | Typical trackers | Blank-canvas workspaces | **Voyage** |
|---|---|---|---|
| Ready on day one | Yes, but single purpose | No, you build every page | **Yes, one connected dashboard** |
| Streaks and percentages | Manually maintained, easy to inflate | Manually maintained | **Computed live from real activity** |
| Goal planning | A text box | A template | **An AI coach that interviews you, then builds a sequenced roadmap** |
| Surfaces | One app per job | Many pages | **One surface** |

- **Built, not blank.** The dashboard, tracker and planner exist from the first login. No templates to configure.
- **Earned, not typed.** Your streak is calculated from completed to-dos and habit check-ins. There is no field to inflate.
- **A coach, not a text box.** The planner asks about your experience, timeframe and constraints, then returns an ordered, checkable roadmap that respects them.

## Features

| Module | What it does |
|---|---|
| **Dashboard** | Today's tasks with a live completion ring, habit quick-list, upcoming events, quick notes and a day streak, all on one screen. |
| **To-Do** | Date-scoped tasks with animated spring checkboxes and per-day history. |
| **Habit Tracker** | A monthly grid, per-day totals and a monthly progress chart. Rolls over automatically each month. |
| **Notes** | Notion-style editor with slash commands, tags, covers, icons and project folders. Sanitised with DOMPurify. |
| **Focus Timer** | Countdown timer and Pomodoro mode with a flip-clock display and a draggable mini timer. |
| **AI Roadmap** | Conversational goal planner that produces milestone roadmaps with a progress bar and per-milestone check-offs. |
| **Calendar** | Mini calendar plus an event list with upcoming and past sections. |
| **Global search** | One search box across notes, tasks and roadmaps. |
| **Cloud sync** | Debounced background sync to MongoDB, with a local-first UI that never blocks on the network. |
| **Accounts** | Email and password sign-up with bcrypt hashing and httpOnly cookie sessions. |

## Screenshots

<table>
  <tr>
    <td width="50%"><b>AI roadmap and planner</b><br/><img src="docs/screenshots/roadmap.png" alt="AI roadmap" /></td>
    <td width="50%"><b>Habit tracker and monthly progress</b><br/><img src="docs/screenshots/habits.png" alt="Habit tracker" /></td>
  </tr>
  <tr>
    <td width="50%"><b>To-Do</b><br/><img src="docs/screenshots/todo.png" alt="To-Do" /></td>
    <td width="50%"><b>Notes and projects</b><br/><img src="docs/screenshots/notes.png" alt="Notes" /></td>
  </tr>
  <tr>
    <td width="50%"><b>Focus timer</b><br/><img src="docs/screenshots/timer.png" alt="Focus timer" /></td>
    <td width="50%"><b>Calendar</b><br/><img src="docs/screenshots/calendar.png" alt="Calendar" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Sign in</b><br/><img src="docs/screenshots/login.png" alt="Sign in" width="50%" /></td>
  </tr>
</table>

> Screenshots use demo data.

## Architecture

Voyage is a **static, framework-free frontend** served by Vercel, backed by a handful of **serverless functions** that own authentication, persistence and AI access. Secrets (database URI, AI keys, signing secret) never reach the browser.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#0d1117", "primaryColor": "#2d333b", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6e7681", "lineColor": "#c9d1d9", "secondaryColor": "#30363d", "tertiaryColor": "#161b22", "textColor": "#ffffff", "mainBkg": "#2d333b", "clusterBkg": "#161b22", "clusterBorder": "#484f58", "edgeLabelBackground": "#0d1117", "actorBkg": "#2d333b", "actorBorder": "#6e7681", "actorTextColor": "#ffffff", "actorLineColor": "#6e7681", "signalColor": "#c9d1d9", "signalTextColor": "#ffffff", "labelBoxBkgColor": "#2d333b", "labelBoxBorderColor": "#6e7681", "labelTextColor": "#ffffff", "noteBkgColor": "#30363d", "noteTextColor": "#ffffff", "noteBorderColor": "#6e7681", "sequenceNumberColor": "#0d1117", "activationBkgColor": "#30363d"}}}%%
flowchart LR
    subgraph Browser["Browser (Vanilla JS SPA)"]
        UI["index.html + app.js + styles.css"]
        LS[("localStorage<br/>per-user namespace")]
        UI <--> LS
    end

    subgraph Vercel["Vercel Serverless Functions (api/)"]
        AUTH["auth/signup · login · me · logout"]
        DATA["user/data"]
        CHAT["chat"]
        LIB["_lib/auth.js · _lib/ratelimit.js"]
        AUTH --- LIB
        DATA --- LIB
        CHAT --- LIB
    end

    subgraph External["External services"]
        MONGO[("MongoDB Atlas<br/>db: voyage")]
        GEM["Google Gemini"]
        GROQ["Groq (Llama)"]
    end

    UI -- "httpOnly cookie" --> AUTH
    UI -- "debounced sync" --> DATA
    UI -- "goal conversation" --> CHAT
    AUTH --> MONGO
    DATA --> MONGO
    CHAT -- "primary" --> GEM
    CHAT -- "fallback" --> GROQ
```

### Design principles

1. **Local-first.** Every action writes to `localStorage` immediately and renders instantly. Cloud sync is a background concern, so the UI never waits on the network.
2. **Server-owned secrets.** The browser never talks to Gemini, Groq or MongoDB directly. The `chat` function is the only door to the AI providers.
3. **Identity comes from the token, never the request.** The server derives the user from the signed session cookie and ignores any `userId` sent by the client.
4. **Degrade, don't fail.** AI providers fall back in order, and if all are down the app falls back to an on-device planner so the roadmap feature still works.

## How it works

### Authentication

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#0d1117", "primaryColor": "#2d333b", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6e7681", "lineColor": "#c9d1d9", "secondaryColor": "#30363d", "tertiaryColor": "#161b22", "textColor": "#ffffff", "mainBkg": "#2d333b", "clusterBkg": "#161b22", "clusterBorder": "#484f58", "edgeLabelBackground": "#0d1117", "actorBkg": "#2d333b", "actorBorder": "#6e7681", "actorTextColor": "#ffffff", "actorLineColor": "#6e7681", "signalColor": "#c9d1d9", "signalTextColor": "#ffffff", "labelBoxBkgColor": "#2d333b", "labelBoxBorderColor": "#6e7681", "labelTextColor": "#ffffff", "noteBkgColor": "#30363d", "noteTextColor": "#ffffff", "noteBorderColor": "#6e7681", "sequenceNumberColor": "#0d1117", "activationBkgColor": "#30363d"}}}%%
sequenceDiagram
    autonumber
    participant B as Browser
    participant L as /api/auth/login
    participant R as Rate limiter
    participant M as MongoDB

    B->>L: POST email + password
    L->>R: check login:IP (10 per 15 min)
    R-->>L: allowed
    L->>M: find user by email
    L->>L: bcrypt.compare (runs even if user is missing)
    L->>L: sign HS256 JWT (30 day expiry)
    L-->>B: 200 + Set-Cookie voyage_token (HttpOnly, Secure, SameSite=Lax)
    Note over B: Later: GET /api/auth/me restores the session on page load
```

- Passwords are hashed with **bcrypt**.
- Sessions are **HS256-signed JWTs** built with Node's built-in `crypto` (no JWT library), verified with `timingSafeEqual`.
- The token lives in an **httpOnly, Secure, SameSite=Lax cookie**, so page scripts cannot read it.
- Login runs a dummy bcrypt comparison when the email is unknown, which evens out response time and prevents user enumeration.

### Local-first data sync

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#0d1117", "primaryColor": "#2d333b", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6e7681", "lineColor": "#c9d1d9", "secondaryColor": "#30363d", "tertiaryColor": "#161b22", "textColor": "#ffffff", "mainBkg": "#2d333b", "clusterBkg": "#161b22", "clusterBorder": "#484f58", "edgeLabelBackground": "#0d1117", "actorBkg": "#2d333b", "actorBorder": "#6e7681", "actorTextColor": "#ffffff", "actorLineColor": "#6e7681", "signalColor": "#c9d1d9", "signalTextColor": "#ffffff", "labelBoxBkgColor": "#2d333b", "labelBoxBorderColor": "#6e7681", "labelTextColor": "#ffffff", "noteBkgColor": "#30363d", "noteTextColor": "#ffffff", "noteBorderColor": "#6e7681", "sequenceNumberColor": "#0d1117", "activationBkgColor": "#30363d"}}}%%
sequenceDiagram
    autonumber
    participant UI as UI
    participant LS as localStorage
    participant API as /api/user/data
    participant DB as MongoDB

    UI->>LS: save(key, value)
    UI->>UI: render immediately
    UI->>UI: debounce 1.5 s, show "Syncing..."
    UI->>LS: collect all voyage_user_{id}:* keys
    UI->>API: POST { data }
    API->>API: verify cookie, whitelist and validate fields
    API->>DB: $set data on authenticated user only
    API-->>UI: 200, show "Saved"
    Note over UI,DB: On login, GET /api/user/data hydrates localStorage, then views re-render
```

Each user's data is namespaced in the browser as `voyage_user_<id>:<key>`, so two accounts on one device never see each other's data. On the server, the payload is **whitelisted**: only known collections (`todos`, `notes`, `projects`, `events`, `goals`, `roadmaps`), numeric `streak`, `habitGrid`, `todoHistory`, `calendarMonthKey` and `roadmap_checks_*` keys are stored, and everything else is dropped. Payloads are capped at **5 MB**.

### AI goal planner

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#0d1117", "primaryColor": "#2d333b", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6e7681", "lineColor": "#c9d1d9", "secondaryColor": "#30363d", "tertiaryColor": "#161b22", "textColor": "#ffffff", "mainBkg": "#2d333b", "clusterBkg": "#161b22", "clusterBorder": "#484f58", "edgeLabelBackground": "#0d1117", "actorBkg": "#2d333b", "actorBorder": "#6e7681", "actorTextColor": "#ffffff", "actorLineColor": "#6e7681", "signalColor": "#c9d1d9", "signalTextColor": "#ffffff", "labelBoxBkgColor": "#2d333b", "labelBoxBorderColor": "#6e7681", "labelTextColor": "#ffffff", "noteBkgColor": "#30363d", "noteTextColor": "#ffffff", "noteBorderColor": "#6e7681", "sequenceNumberColor": "#0d1117", "activationBkgColor": "#30363d"}}}%%
flowchart TD
    A["User describes a goal"] --> B["POST /api/chat<br/>messages + system prompt + JSON schema"]
    B --> C{"Rate limit<br/>20 / min"}
    C -- exceeded --> X["429"]
    C -- ok --> D["Gemini models, in order"]
    D -- "all fail" --> E["Groq models, in order"]
    D -- "text returned" --> F["Structured JSON reply"]
    E -- "text returned" --> F
    E -- "all fail" --> G["502 to client"]
    G --> H["On-device fallback planner"]
    F --> I{"roadmapReady?"}
    H --> I
    I -- no --> J["Ask 1 to 2 follow-up questions"]
    J --> A
    I -- yes --> K["sanitizeRoadmap()"]
    K --> L["Save roadmap, render timeline,<br/>track milestone check-offs"]
```

The planner behaves like a coach, not a generator:

- **Interview first.** The system prompt asks 1 to 2 focused questions at a time (experience, timeframe, constraints) before it proposes anything.
- **Structured output.** Responses are constrained to a JSON schema (`reply`, `roadmapReady`, `roadmap { goalTitle, summary, milestones[] }`), so the UI renders them without brittle text parsing.
- **Rules baked into the prompt.** Extract the real subject instead of echoing the user's sentence, make milestone durations add up to the stated timeframe, skip beginner material for experienced users, and never bundle two topics into one milestone.
- **Client-side cleanup.** `sanitizeRoadmap()` strips conversational phrasing and duplicate words from titles before saving.
- **Provider fallback.** Gemini models are tried in order, then Groq (Llama 3.3 70B, then Llama 3.1 8B instant). If everything fails, the client generates a roadmap with a built-in rule-based planner.

### Streaks are computed, not stored

A day counts as active if it has at least one completed to-do **or** one habit check-in. The streak is the run of consecutive active days ending today. Today gets a grace period, so an unfinished day does not zero out yesterday's streak.

## Security

| Concern | How it is handled |
|---|---|
| Password storage | bcrypt hashes only. Plain text is never stored. |
| Session theft (XSS) | Token in an **httpOnly** cookie, unreadable from JavaScript. |
| CSRF | `SameSite=Lax` and `Secure` cookie attributes. |
| Token forgery and tampering | HS256 signature, constant-time comparison, 30-day expiry. |
| User enumeration | Dummy bcrypt comparison on unknown emails and a generic error message. |
| Brute force and abuse | Sliding-window rate limits: login 10 per 15 min per IP, sign-up 10 per hour per IP, chat 20 per minute per user or IP. Standard `X-RateLimit-*` and `Retry-After` headers. |
| Cross-user data access | User ID is taken from the verified token only. Client-supplied IDs are ignored. |
| Mass assignment and bloat | Strict field whitelist and type validation on writes, 5 MB payload cap. |
| Rich-text injection | Notes are sanitised with DOMPurify, and all dynamic text is HTML-escaped. |
| Secret exposure | AI keys, database URI and signing secret live only in server environment variables. |
| Database | Atlas connection uses the MongoDB Stable API with `strict` mode. |

The rate limiter keeps an in-memory window per function instance. It has optional MongoDB-backed counters for cross-instance accuracy, but no endpoint enables them yet, so limits are per warm instance.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla JavaScript, HTML, CSS. No framework and no build step. |
| Visuals | WebGL "Molten Metal" shader background via [OGL](https://github.com/oframe/ogl), Flatpickr date picker, DOMPurify |
| Typography | Sora, Space Grotesk, Inter, JetBrains Mono |
| Backend | Vercel Serverless Functions (Node.js, ES modules) |
| Database | MongoDB Atlas (`mongodb` driver 7) |
| Auth | Custom HS256 JWT on `crypto`, `bcryptjs`, httpOnly cookies |
| AI | Google Gemini (primary), Groq Llama (fallback) |
| Hosting | Vercel |

## Project structure

```text
Voyage/
├── index.html            # App shell: auth overlay, sidebar dock, all views
├── app.js                # State, auth flow, sync, views, planner, timer, search
├── styles.css            # Design system and all view styles
├── MoltenMetal.js        # WebGL shader background (OGL)
├── api/
│   ├── _lib/
│   │   ├── auth.js       # JWT sign/verify, cookie builders, token extraction
│   │   └── ratelimit.js  # Sliding-window rate limiter and response headers
│   ├── auth/
│   │   ├── signup.js     # Create account
│   │   ├── login.js      # Verify credentials, set session cookie
│   │   ├── me.js         # Restore session from cookie
│   │   └── logout.js     # Clear session cookie
│   ├── user/
│   │   └── data.js       # GET / POST the user's synced data
│   └── chat.js           # AI proxy with Gemini → Groq fallback
├── docs/screenshots/     # README images
├── vercel.json           # /api rewrites
├── .env.example          # Environment variable template
└── package.json
```

## Getting started

### Prerequisites

- Node.js 22 or later
- A free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- At least one AI key: [Gemini](https://aistudio.google.com/) and/or [Groq](https://console.groq.com/)
- The [Vercel CLI](https://vercel.com/docs/cli) (`npm i -g vercel`)

### Run locally

```bash
git clone https://github.com/aariyan-kumar21/Voyage.git
cd Voyage
npm install
cp .env.example .env.local   # then fill in your values
vercel dev
```

Open the URL that `vercel dev` prints. It serves the static frontend and the `api/` functions together, so sign-up, sync and the AI planner all work locally.

> Without any AI key the planner still works, because it falls back to the built-in on-device planner.

## Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `MONGODB_URI` | Yes | MongoDB Atlas connection string. Stores accounts and synced data. |
| `JWT_SECRET` | Yes | Long random string used to sign session tokens. `AUTH_SECRET` is accepted as an alias. |
| `GEMINI_API_KEY` | One AI key | Primary AI provider. |
| `GROQ_API_KEY` | One AI key | Fallback AI provider. |

Generate a strong signing secret with:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Never commit `.env.local`. It is already in `.gitignore`.

## API reference

All routes live under `/api`. Authenticated routes read the `voyage_token` cookie (a `Bearer` header is accepted as a fallback).

| Method | Route | Auth | Description | Limits |
|---|---|---|---|---|
| `POST` | `/api/auth/signup` | No | Create an account and start a session. Body: `{ name, email, password }` | 10 per hour per IP |
| `POST` | `/api/auth/login` | No | Verify credentials and start a session. Body: `{ email, password }` | 10 per 15 min per IP |
| `GET` | `/api/auth/me` | Cookie | Return the current user, used to restore a session | none |
| `POST` | `/api/auth/logout` | Cookie | Clear the session cookie | none |
| `GET` | `/api/user/data` | Yes | Load the user's synced data | 5 MB payload cap on writes |
| `POST` | `/api/user/data` | Yes | Validate, whitelist and save `{ data }` | 5 MB |
| `POST` | `/api/chat` | Optional | AI proxy. Body: `{ messages, systemInstruction?, responseSchema? }` | 20 per minute per user or IP |

**Example: chat request**

```json
{
  "messages": [{ "role": "user", "text": "I want to learn full-stack development in 8 weeks" }],
  "systemInstruction": "You are an expert domain coach...",
  "responseSchema": { "type": "object", "properties": { "reply": { "type": "string" } } }
}
```

```json
{ "text": "{\"reply\":\"...\",\"roadmapReady\":false,\"roadmap\":null}", "provider": "gemini", "model": "gemini-2.0-flash" }
```

Common errors: `400` invalid body, `401` missing or invalid token, `413` payload too large, `429` rate limited, `502` all AI providers unavailable.

## Deployment

1. Push the repository to GitHub and import it in [Vercel](https://vercel.com/new).
2. Add the environment variables above under **Project Settings → Environment Variables**.
3. Deploy. Vercel serves the static files and turns each file in `api/` into a serverless function. `vercel.json` rewrites `/api/*` to those functions.
4. In Atlas, allow Vercel's outbound traffic under **Network Access** (the simplest option is `0.0.0.0/0` with a strong database password and least-privilege user).

## Design decisions and trade-offs

- **No framework.** The app is a single static bundle with zero build step. That keeps cold starts and deploys trivial, at the cost of a large `app.js` that would benefit from being split into modules.
- **Local-first sync with last-write-wins.** Each sync replaces the user's stored document. It is simple and fast, but two devices editing at the same time can overwrite each other. Per-collection merging is the natural next step.
- **Custom JWT instead of a library.** It uses only Node's `crypto`, so there are no dependencies to audit, but it also means refresh and revocation are not built in. The 30-day expiry is the only invalidation today.
- **One document per user.** All of a user's data is stored under `users.data`, so reads and writes are single round trips. A very large account would eventually want collections split out.
- **Provider fallback over a single model.** A chain of Gemini then Groq then an on-device planner keeps the goal feature working through quota limits and outages.

## Roadmap

- [ ] Split `app.js` into ES modules
- [ ] Conflict-aware sync across devices
- [ ] Session revocation and refresh tokens
- [ ] Automated tests for the API and the streak logic
- [ ] Reminders and notifications
- [ ] Export and import of user data

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Aariyan Kumar.
