# replit.md — Web App Build Spec & Agent Instructions (single‑file template)

> **How to use:**
>
> 1. Fill in the `<placeholders>` below. 2) Save this file at the repo root as **`replit.md`**. 3) Open the Replit **Agent** and say: *“Use the spec in replit.md to build the app.”* (Optional: also paste the starter prompt at the end.)

---

## Project Overview

* **Project name:** `<your-app-name>`
* **One‑sentence goal:** `<what the app does for whom, outcome>`
* **Agent mode:** `<Default Agent | General Agent>`
* **Theme (optional):** `<ThemeName>` (make theme switchable in the UI)

## Tech Stack (pin exact versions)

* **Frontend:** `<Next.js@^14 | React+Vite@^5 | SvelteKit@…>`
* **Backend:** `<FastAPI@^0.115 | Express@^4>`
* **Database:** `SQLite in dev; Postgres optional`
* **ORM/Query:** `<SQLAlchemy@^2 | Prisma@^5 | Drizzle@…>`
* **Auth:** `<None | cookie sessions | JWT>`
* **Styling/UI:** `<Tailwind@^3 | shadcn/ui>`
* **Quality:** `<ESLint+Prettier+TypeScript | Ruff+mypy | Vitest/Jest | Pytest>`

> **Rule:** Do **not** use `latest`. Pin all deps in `package.json` / `requirements.txt` / `pyproject.toml`.

## Replit Configuration Requirements

* **Runtime:** `Node 20` **or** `Python 3.12`.
* **Bind & Port:** Listen on `0.0.0.0` and honor `$PORT`. Fallbacks: `3000` (Node), `8000` (Python).
* **Run config:** Create **`.replit`** with correct run commands (dev & prod). Verify the **Run** button starts the app.
* **Secrets:** Load from **Replit Secrets** only. Provide **`.env.example`** with variable names and sample values (no real secrets).
* **README:** Include exact run/test/lint/typecheck commands and troubleshooting tips.

### Example `.replit` (choose one stack and adjust)

```ini
# Node (monorepo: client + server)
entrypoint = "README.md"
run = "npm run start"
[env]
PORT = "3000"
```

```ini
# Python (FastAPI)
entrypoint = "README.md"
run = "uvicorn server.app:app --host 0.0.0.0 --port ${PORT:-8000}"
```

## Required File/Folder Structure (scaffold exactly)

```
/ (root)
  replit.md             # ← this file
  .replit               # run commands for Replit
  README.md             # commands + troubleshooting
  .env.example          # placeholder env vars only
  /client               # or /app if using Next.js
    index.html          # (Vite only)
    src/
      main.tsx|tsx
      App.tsx
      components/
      pages/
  /server
    app.(py|ts|js)
    routes/
    models/
    db.(ts|py)
    tests/
  package.json          # mono or split (client/server)
  requirements.txt|pyproject.toml (if Python)
```

## Features & Acceptance Criteria

1. **Core features:**

   * `<feature 1>`
   * `<feature 2>`
2. **Pages & routes (frontend):**

   * `/` – `<summary>`
   * `/account` – `<summary>`
3. **API endpoints (backend):**

   * `GET /api/health` → `{ "status": "ok" }`
   * `<METHOD> <ROUTE>` → `<request/response schema>`
4. **Data models:** `<ModelName(id, fields…)>`
5. **Validation:** `<zod | pydantic>` → on invalid input return **400** with errors.

## Developer Scripts (quality gates)

Add project scripts and keep them green:

* `dev` – run app locally (or client+server concurrently)
* `build` – production build
* `start` – production start, binding to `$PORT`
* `test` – run tests; fail on any error
* `lint` – lint check and fix
* `typecheck` – TypeScript/mypy strict mode

## Accessibility & Performance Baselines

* WCAG AA basics: labeled inputs, focus states, semantic HTML.
* Code‑split heavy routes; show loading and error UI.
* Centralized error handling; never crash on bad input.

## Agent Operating Rules (follow strictly)

1. **Plan first:** Print a clear high‑level plan and the exact file tree. **Pause for approval** with a prompt like “Approve plan & start”.
2. **Checkpoints:** After each milestone, create a **named checkpoint** (Scaffold, HealthCheck, Models, UI‑MVP, Tests, Polish). Show the cost each time.
3. **Rollback:** If run breaks or tests fail, **rollback to the previous checkpoint** and attempt a fix before continuing.
4. **Dynamic intelligence:** When complexity is high, enable **Extended Thinking** (architecture) and **High Power** (difficult integrations).
5. **General Agent (if selected):** Explicitly configure `.replit` run/deploy commands and verify with the health check.

## Verification Checklist (must be checked before completion)

* Run button works; app binds to `$PORT`.
* `/` renders the UI; `GET /api/health` returns `{ "status": "ok" }`.
* All tests pass in Replit.
* `lint` & `typecheck` clean (no warnings/errors).
* Secrets used only via Replit Secrets; `.env.example` documented.
* README includes exact commands and common fixes.

## Troubleshooting Rules

* On dependency conflicts, **downgrade** to the last known compatible version and note it in the README.
* If `$PORT` is undefined, use fallback but still honor `$PORT` when present.
* Avoid experimental flags/features that require non‑standard runtime options.

---

## Copy‑Paste Starter Prompt (for the Agent chat)

> Paste the block below into the Agent chat (optional but recommended):

```
Build **`<your-app-name>`**, a `<one‑sentence goal>`. **Use `<Default Agent | General Agent>`**.
Before coding, print a clear plan and the exact file tree, then wait for my “Approve plan & start”.

**Stack (pin versions):** <frontend>, <backend>, <DB+ORM>, <auth>, <styling>, <tests>, <lint/type>.
**Replit setup:** Create `.replit` with run commands; bind `0.0.0.0` and `$PORT` (fallback 3000 Node / 8000 Python). Use Replit Secrets; add `.env.example`. **Theme:** <ThemeName> and make it switchable.

**Scaffold** exactly this tree:
/ .replit, README.md, .env.example, replit.md
/client (or /app if Next.js) …
/server app.(py|ts|js), routes/, models/, db.(ts|py), tests/

**Endpoints:** `GET /api/health` → `{ "status": "ok" }`.
**Validation:** <zod | pydantic> → 400 on invalid.

**Quality gates:** scripts `dev/build/start/test/lint/typecheck`; smoke test after build; idempotent seed; centralized error handler; a11y basics.

**Checkpoints & cost:** After each major step, create a named checkpoint and show cost; if tests fail, **rollback** and fix before continuing.
**Dynamic intelligence:** If architecture/integrations are complex, use Extended Thinking and High Power.

Finish with a **verification checklist** confirming build/run, tests, lint/type, secrets, and README troubleshooting.
```

---

## Mini Example (filled)

* **Frontend:** React + Vite@^5, TypeScript, Tailwind@^3
* **Backend:** FastAPI@^0.115, pydantic@^2, uvicorn@^0.30
* **DB/ORM:** SQLite + SQLAlchemy@^2
* **Features:** “Projects” CRUD with validation and `/api/health` endpoint.
* **Run:**

  * Server: `uvicorn server.app:app --host 0.0.0.0 --port ${PORT:-8000}`
  * Client (if separate): `vite --port ${PORT:-5173}` or proxy from Vite → FastAPI
  * Monorepo scripts: `npm run dev` uses `concurrently` to run both
