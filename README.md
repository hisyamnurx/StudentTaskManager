# Student Task Manager

A web-based academic task management application built for the Cloud and Distributed Computing (*Komputasi Awan dan Terdistribusi*) course project.

## Technology Stack

- **Frontend:** HTML, custom CSS, vanilla JavaScript (Fetch API, ES Modules) served from `public/`
- **Backend:** Python Flask (REST API returning JSON over HTTP, serverless-compatible entrypoint in `app.py`)
- **Storage:** In-memory Python lists and dictionaries (no persistent database; data resets on server restart or serverless cold start)

## Project Structure

```text
StudentTaskManager/
├── app.py                  # root Vercel Flask entrypoint & local runner
├── vercel.json             # Vercel function settings and HTTP response headers
├── .env.example            # environment variable template (SECRET_KEY, ALLOWED_ORIGINS)
├── backend/
│   ├── __init__.py
│   ├── app.py              # flask application factory, CORS allowlist, page/static routing
│   ├── auth.py             # register, login (email/nim), logout, password hashing, signed tokens
│   ├── data.py             # fictitious demo seed data and in-memory store
│   ├── validators.py       # server-side validation and deadline classification
│   └── routes/
│       ├── __init__.py
│       ├── dashboard.py    # live statistics, completion rate, upcoming deadlines
│       ├── tasks.py        # task crud, search, filter, sort, assignment
│       ├── courses.py      # course crud, search, sks filter, delete protection
│       └── students.py     # student crud, search, delete protection
├── public/
│   ├── assets/
│   │   └── members/        # optimized group member photos
│   ├── css/
│   │   └── styles.css      # custom high-fidelity design system stylesheet
│   ├── js/
│   │   ├── api.js          # http fetch wrapper, token/cookie handling, formatters
│   │   ├── layout.js       # shared navbar, sidebar active state, sign out, alerts
│   │   ├── auth.js         # login and register handlers
│   │   ├── dashboard.js    # dashboard stats and upcoming deadlines renderer
│   │   ├── tasks.js        # task list, search/filter/sort, and crud form
│   │   ├── courses.js      # course list, search/filter, and crud form
│   │   ├── students.js     # student list, search, and crud form
│   │   └── team.js         # dual-mode public/authenticated team profile initializer
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── tasks.html
│   ├── courses.html
│   ├── students.html
│   └── team.html           # public Assalam 5G group profile page
├── tests/
│   └── test_api.py         # end-to-end http api, signed token, and restart tests
├── requirements.txt
├── .gitignore
└── README.md
```

## Features

- **Authentication:** Register (with password hashing), Login via Email or NIM, Logout, HMAC-signed session tokens (`itsdangerous.URLSafeTimedSerializer`) delivered via `HttpOnly` cookie and Bearer token, plus protected routes/APIs.
- **Dashboard:** Dynamic KPI counters (Total Tasks, To Do, In Progress, Completed, Overdue), Completion Rate progress bar, Upcoming Deadlines table, and entity summaries.
- **Tasks:** Full CRUD, search by title, filter by student, course, status, and priority, sort by deadline (nearest/latest), Task Assignment with backend relation checks, and Overdue / Due Today indicators.
- **Courses:** Full CRUD, search by code or name, filter by SKS, linked task count, and delete protection while linked to active tasks.
- **Students:** Full CRUD, search by NIM, name, or email, assigned task count, and delete protection while assigned to active tasks.
- **Team Profile:** Responsive Assalam 5G group profile page accessible publicly without login and integrated with the app sidebar when signed in.

## How to Run Locally

1. Open a terminal in the project root (`StudentTaskManager`).
2. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
4. Start the Flask server:
   ```powershell
   python app.py
   ```
5. Open your browser at:
   `http://127.0.0.1:5000`

### Public Demo Accounts (In-Memory Seed)

Password for all seeded demo accounts: **`demo12345`**

| Name | NIM | Demo Email |
| :--- | :--- | :--- |
| Demo Student | `220101000` | `demo@student.example.ac.id` |
| Nadia Rahman | `220101001` | `nadia.rahman@student.example.ac.id` |

*(You can sign in with either **Email** or **NIM**, or create a new account from `/register.html`.)*

## Running Automated HTTP Tests

```powershell
.\.venv\Scripts\python.exe tests/test_api.py
```

## Vercel Hobby Deployment & `stm.eclyzer.com` Setup

1. **Environment Variables (Vercel Project Settings → Environment Variables):**
   - `SECRET_KEY` (**required** in production): set to a cryptographically random value (`python -c "import secrets; print(secrets.token_hex(32))"`). The app intentionally fails closed with `RuntimeError` if `SECRET_KEY` is omitted in production/Vercel (`VERCEL=1`).
   - `ALLOWED_ORIGINS` (optional): comma-separated origins; defaults already include `https://stm.eclyzer.com`.
2. **Vercel Project Layout:**
   - Vercel automatically serves static HTML/CSS/JS/images in `public/` from the Edge CDN and routes Flask endpoints (`/api/*`, `/`, `/team`, etc.) through root `app.py`.
3. **Custom Domain (`stm.eclyzer.com`):**
   - Add `stm.eclyzer.com` in **Vercel → Settings → Domains**.
   - Create a **`CNAME`** DNS record on `eclyzer.com` with host/name `stm` pointing to the CNAME target provided by Vercel (typically `cname.vercel-dns.com` or project-specific target). Disable CDN proxy (DNS-only) during initial SSL verification if using Cloudflare.

### Serverless & In-Memory Limitations

- **In-Memory Data Reset:** `tasks`, `courses`, `students`, and newly registered `accounts` live in Python memory (`backend/data.py`) for academic prototyping. On Vercel serverless functions, cold starts or concurrent function instances reset or isolate in-memory edits back to the initial seed state.
- **Stateless Session Token & Logout Scope:** Because session tokens are HMAC-signed with `SECRET_KEY` (`max_age` 12 hours), active logins survive serverless cold starts without logging users out unexpectedly. Calling `POST /api/auth/logout` clears the browser's `stm_session` cookie / `sessionStorage` token and records the token `jti` in the current worker's in-memory `revoked_tokens` set; however, without an external store, a manually copied Bearer token could still be accepted by another or newly cold-started serverless worker until its 12-hour `max_age` expires.

## Packaging Source Code ZIP

Exclude `.venv/`, `__pycache__/`, `.git/`, `.vercel/`, and `.env` when zipping source files for submission. Only include `app.py`, `vercel.json`, `.env.example`, `requirements.txt`, `README.md`, `.gitignore`, `backend/`, `public/`, and `tests/`.
