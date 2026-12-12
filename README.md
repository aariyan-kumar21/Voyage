<div align="center">

<img src="voyage-logo-white.png" alt="Voyage logo" width="120" />

# Voyage

### Your day, actually in sync with itself.

A unified productivity dashboard where tasks, habits, notes, focus time, a calendar and an AI goal coach live together, and every number on screen is **earned from what you actually did**.

[**Live demo**](https://voyagetracker.vercel.app/) · [Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [API](#api)

![Vanilla JS](https://img.shields.io/badge/Frontend-Vanilla%20JS-f7df1e?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Backend-Vercel%20Serverless-000?logo=vercel)
![MongoDB](https://img.shields.io/badge/Database-MongoDB%20Atlas-47A248?logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Gemini%20%2B%20Groq-8e75b2?logo=googlegemini&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

<img src="docs/screenshots/dashboard.png" alt="Voyage dashboard" width="100%" />

</div>

---

## Why Voyage

Productivity setups are fragmented: one app for tasks, another for habits, notes, timers and events, and none of them know what you actually did today. Blank-canvas tools go the other way and make you build everything yourself.

Voyage takes a third path:

- **Built, not blank.** The dashboard, tracker and planner exist from the first login.
- **Earned, not typed.** Streaks and progress are computed from real to-do completions and habit check-ins. There is no field to inflate.
- **A coach, not a text box.** The AI planner interviews you about experience, timeframe and constraints, then builds a sequenced, checkable roadmap.

## Features

**Dashboard** · **To-Do** · **Habit Tracker** (monthly grid and progress chart) · **Notes** (slash commands, tags, project folders) · **Focus Timer** (countdown and Pomodoro) · **Calendar** · **AI Roadmap** · **Global search** · **Cloud sync** · **Secure accounts**

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/roadmap.png" alt="AI roadmap" /><br/><sub><b>AI roadmap</b></sub></td>
    <td width="33%"><img src="docs/screenshots/habits.png" alt="Habit tracker" /><br/><sub><b>Habit tracker</b></sub></td>
    <td width="33%"><img src="docs/screenshots/notes.png" alt="Notes" /><br/><sub><b>Notes</b></sub></td>
  </tr>
</table>

<sub>Screenshots use demo data. More views (to-do, timer, calendar, sign-in) are in [`docs/screenshots`](docs/screenshots).</sub>

## Architecture

A static, framework-free frontend plus a few serverless functions that own auth, persistence and AI access. Secrets never reach the browser.

```mermaid
flowchart LR
    subgraph Browser["Browser (Vanilla JS)"]
        UI["index.html + app.js"]
        LS[("localStorage<br/>per-user namespace")]
        UI <--> LS
    end
    subgraph Vercel["Vercel Serverless (api/)"]
        AUTH["auth/*"]
        DATA["user/data"]
        CHAT["chat"]
    end
    UI -- "httpOnly cookie" --> AUTH
    UI -- "debounced sync" --> DATA
    UI -- "goal chat" --> CHAT
    AUTH --> MONGO[("MongoDB Atlas")]
    DATA --> MONGO
    CHAT -- "primary" --> GEM["Gemini"]
    CHAT -- "fallback" --> GROQ["Groq (Llama)"]
```

**How the key parts work**

- **Local-first.** Every action saves to `localStorage` and renders instantly. A background sync (debounced 1.5 s) pushes one whitelisted document to MongoDB. On login, the cloud copy hydrates the browser.
- **Auth.** bcrypt password hashes and a custom HS256 JWT (built on Node's `crypto`) stored in an **httpOnly, Secure, SameSite=Lax** cookie, valid for 30 days.
- **AI planner.** The browser sends the conversation to `/api/chat` with a JSON schema. The function tries Gemini models, then Groq (Llama 3.3 / 3.1), and if both fail the app uses a built-in on-device planner. The prompt makes the coach ask questions first, respect the stated timeframe and skip beginner material for experienced users.
- **Computed streaks.** A day is active if it has a completed to-do or a habit check-in. The streak is the run of active days ending today, with a grace period for the current day.

**Security:** the user ID comes only from the verified token, writes are field-whitelisted and capped at 5 MB, rate limits apply (login 10 per 15 min, sign-up 10 per hour, chat 20 per minute), unknown emails still run a bcrypt comparison to prevent user enumeration, and notes are sanitised with DOMPurify.

## Tech stack

Vanilla JavaScript, HTML and CSS (no framework, no build step) · WebGL background via OGL · Vercel Serverless Functions (Node.js) · MongoDB Atlas · `bcryptjs` · Google Gemini and Groq

## Project structure

```text
Voyage/
├── index.html · app.js · styles.css · MoltenMetal.js   # frontend
├── api/
│   ├── _lib/        # auth.js (JWT, cookies), ratelimit.js
│   ├── auth/        # signup, login, me, logout
│   ├── user/data.js # load and save synced data
│   └── chat.js      # AI proxy with fallback
├── docs/screenshots/
└── vercel.json · .env.example · package.json
```

## Getting started

Requires Node.js 22+, a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster, one AI key ([Gemini](https://aistudio.google.com/) or [Groq](https://console.groq.com/)) and the [Vercel CLI](https://vercel.com/docs/cli).

```bash
git clone https://github.com/aariyan-kumar21/Voyage.git
cd Voyage
npm install
cp .env.example .env.local   # fill in your values
vercel dev
```

| Variable | Required | Purpose |
|---|---|---|
| `MONGODB_URI` | Yes | Atlas connection string |
| `JWT_SECRET` | Yes | Long random string for signing sessions |
| `GEMINI_API_KEY` / `GROQ_API_KEY` | One of them | AI providers. Without a key the on-device planner still works. |

## API

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/signup` · `/api/auth/login` | No | Create account or sign in, sets the session cookie |
| `GET` | `/api/auth/me` | Cookie | Restore the session |
| `POST` | `/api/auth/logout` | Cookie | Clear the session |
| `GET` `POST` | `/api/user/data` | Yes | Load or save the user's synced data |
| `POST` | `/api/chat` | Optional | AI proxy: `{ messages, systemInstruction?, responseSchema? }` |

## Deploy

Import the repo in [Vercel](https://vercel.com/new), add the environment variables above, and deploy. Allow Vercel's traffic in Atlas under **Network Access**.

## License

[MIT](LICENSE) © 2026 Aariyan Kumar
