# replit.md — Attribution Workbench (Replit Agent build spec, single file)

> **Purpose:** Build a full‑stack web app on **Replit** to ingest raw events from **Segment**, process/enrich them in (near) real time with campaign data (uploaded via CSV or pulled via API), compute **cost per interaction/acquisition**, and write that enrichment back onto the stored events. This file is the single source of truth for the Replit **Agent**. Save as `replit.md` at repo root.

---

## Project Overview

* **Project name:** `Attribution Workbench`
* **One‑sentence goal:** "Ingest Segment events → join with campaign & spend data → compute costs → expose a GUI for uploads, mappings, and enrichment runs."
* **Agent mode:** `Default Agent` (use **General Agent** only if needed; if used, explicitly configure `.replit` run commands and verify health.)
* **Theme (optional):** `Slate` (make theme switchable in the UI)

## Architecture (simple, Replit‑friendly)

* **Single runtime:** **Node 20** using **Next.js 14 (App Router)** for both UI and API routes → fewer moving parts on Replit.
* **Database:** **SQLite** in dev (file `dev.db`); can swap to Postgres later. Migrations via **Prisma**.
* **Validation:** **zod** for request/response schemas.
* **Styling/UI:** **Tailwind** + **shadcn/ui** for fast, consistent admin GUI.
* **Ingestion path:** Segment → **Webhook destination** (or Segment Function) → `POST /api/ingest/segment`.
* **Processing:** Sync write of raw events; **queued/enqueued enrichment** via API‑triggered job; on upload, offer immediate re‑enrichment of the affected scope.

> We choose Next.js to minimize multi‑process complexity on Replit. Everything runs under one `npm run dev/start` with a single port.

## Tech Stack (pin; Agent must lock exact versions in package.json)

* `next@^14`, `react@^18`, `react-dom@^18`
* `typescript@^5`, `ts-node@^10`
* `prisma@^5`, `@prisma/client@^5`, `sqlite3@^5`
* `zod@^3`, `date-fns@^3`
* `tailwindcss@^3`, `postcss@^8`, `autoprefixer@^10`, `@radix-ui/react-*`, `class-variance-authority`
* (optional) `csv-parse@^5` for robust CSV parsing
* **Rule:** No `latest`. Resolve the **exact** versions on install, write them to `package.json`, and record them in `README` under **Locked Versions**.

## Replit configuration

* **Bind & Port:** Always listen on `0.0.0.0` and honor `$PORT`; fallback `3000`.
* **Secrets:** Use **Replit Secrets** only. Provide `.env.example` (no real values).
* **Run:** One command (dev & prod) via `.replit`.
* **Checkpoints:** After each milestone (Scaffold → Health → DB → Ingest → Uploads → Enrichment → UI), create a **named checkpoint**. If anything breaks, **rollback** and fix, then continue.

### `.replit` (required)

```ini
entrypoint = "README.md"
run = "npm run dev"
[env]
PORT = "3000"
```

### NPM scripts (required)

```json
{
  "scripts": {
    "dev": "next dev -p ${PORT:-3000}",
    "build": "next build",
    "start": "next start -p ${PORT:-3000}",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev --name init",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "test": "node -e \"console.log('add tests'); process.exit(0)\""
  }
}
```

## Required file/folder structure (scaffold exactly)

```
/ (root)
  replit.md
  .replit
  README.md
  .env.example
  prisma/
    schema.prisma
  app/
    layout.tsx
    page.tsx                 # dashboard: ingestion health, latest events, run status
    api/
      health/route.ts        # GET { status: "ok" }
      ingest/segment/route.ts# POST Segment webhook
      uploads/csv/route.ts   # POST CSV upload (multipart)
      mappings/route.ts      # POST/PUT join rules & column mappings
      enrich/run/route.ts    # POST trigger enrichment job
      enrich/test/route.ts   # POST dry‑run enrichment on a sample event
      events/route.ts        # GET paginated events (raw or enriched)
    (admin)/uploads/page.tsx # CSV upload GUI + mapping wizard
    (admin)/mappings/page.tsx# Define join rules & priorities
    (admin)/enrich/page.tsx  # Run jobs; view job history
  lib/
    db.ts                    # Prisma client
    csv.ts                   # CSV parsing helpers
    match.ts                 # join/matching logic
    cost.ts                  # cost per event/CPA calculations
    validate.ts              # zod schemas
  styles/
    globals.css
```

## Environment variables (.env.example)

```
DATABASE_URL="file:./dev.db"
SEGMENT_SIGNING_SECRET="<optional: for webhook signature verification>"
CSV_MAX_MB="25"
```

## Data model (Prisma)

```prisma
// prisma/schema.prisma
 datasource db { provider = "sqlite"; url = env("DATABASE_URL") }
 generator client { provider = "prisma-client-js" }

 model EventRaw {
   id           String   @id @default(cuid())
   receivedAt   DateTime @default(now())
   eventName    String
   userId       String?  // Segment userId
   anonymousId  String?  // Segment anonymousId
   source       String   // e.g., 'segment'
   ts           DateTime // original event time
   properties   Json
   context      Json
   enriched     EventEnriched?
   idx          Int?     @unique // optional: ingestion order
 }

 model EventEnriched {
   id           String   @id @default(cuid())
   rawId        String   @unique
   raw          EventRaw @relation(fields: [rawId], references: [id])
   campaignId   String?
   joinKey      String?  // key used to match (e.g., utm_campaign)
   costPerEvent Decimal? // computed attribution cost per event
   attributes   Json     // merged fields from campaign/spend
   enrichedAt   DateTime @default(now())
 }

 model CampaignKey {
   id         String   @id @default(cuid())
   key        String   @unique // e.g., utm_campaign or custom code
   source     String?  // meta: platform/source
   medium     String?  // meta: medium
   name       String?  // human label
   metadata   Json?
   createdAt  DateTime @default(now())
 }

 model SpendEntry {
   id         String   @id @default(cuid())
   campaignId String
   date       DateTime
   cost       Decimal   // total spend for the day/campaign
   clicks     Int?
   impressions Int?
   metadata   Json?
   @@index([campaignId, date])
 }

 model JoinRule {
   id         String   @id @default(cuid())
   priority   Int      // lower = evaluated earlier
   fieldPath  String   // JSONPath-like, e.g., $.properties.utm_campaign
   matchType  String   // 'exact' | 'regex'
   target     String   // 'CampaignKey.key'
   enabled    Boolean  @default(true)
   createdAt  DateTime @default(now())
 }

 model JobRun {
   id         String   @id @default(cuid())
   kind       String   // 'enrich' | 'recompute-costs'
   params     Json
   status     String   // 'queued' | 'running' | 'done' | 'error'
   startedAt  DateTime? 
   finishedAt DateTime?
   message    String?
   createdAt  DateTime @default(now())
 }
```

## API contracts (zod‑described)

* **GET `/api/health` →** `{ status: "ok" }`
* **POST `/api/ingest/segment`**

  * Accepts **Segment** webhook payload (Batch or Single). Validate essential fields.
  * If `SEGMENT_SIGNING_SECRET` is set, verify signature header.
  * Store into `EventRaw` and return `{ accepted: <n> }`.
* **POST `/api/uploads/csv`** (multipart)

  * Body: file + `type` (`campaign_keys` | `spend_entries`) + optional mapping hints
  * Response: preview (first N rows), inferred columns, next actions: **Confirm import**.
* **POST `/api/mappings`**

  * Define/overwrite **JoinRule\[]** and column mappings for CSV types.
* **POST `/api/enrich/run`**

  * Body: scope `{ since?: ISO, until?: ISO, reprocess?: boolean }`
  * Action: enqueue **JobRun** to enrich all matching `EventRaw` → `EventEnriched` using active rules & current cost table.
* **POST `/api/enrich/test`**

  * Body: `{ sampleEvent: EventRaw, rules?: JoinRule[] }`
  * Response: `{ matchedCampaignId?, joinKey?, attributes, costPerEvent? }`
* **GET `/api/events`**

  * Query: `q`, `page`, `pageSize`, `onlyEnriched`
  * Response: paginated events (join with `EventEnriched` when requested)

## Matching & enrichment logic (lib/match.ts, lib/cost.ts)

* **Join order:** Sort `JoinRule` by `priority`. For each rule, extract `fieldPath` (JSONPath‑like) from the event, compare against `CampaignKey.key` via `exact` or `regex`. First match wins.
* **Attributes merge:** When matched, merge `CampaignKey.metadata` (+ source/medium/name) into `attributes`.
* **Cost per event:**

  * Compute **per campaign/day**: `SpendEntry.cost / count(AttributedEvents)` for the same campaign and date window.
  * Window default: event local day; configurable in request.
  * If `count=0`, set `costPerEvent=null` and record a warning in `JobRun.message`.
* **Write‑back:** Insert/Upsert into `EventEnriched` with `rawId`, `campaignId`, `joinKey`, `attributes`, `costPerEvent`.

## Admin GUI (App Router pages)

* **/ (Dashboard):** health, latest events, pending jobs, CTA to upload CSV or run enrichment.
* **/uploads:** CSV upload → preview → mapping picker → import summary.
* **/mappings:** CRUD for `JoinRule` with drag‑to‑reorder (priority) + test panel (paste an event JSON).
* **/enrich:** Run jobs, view history (`JobRun` list), drill into logs/messages.
* **/events:** Table with toggle Raw/Enriched; filters by eventName, campaignId, date.

## Security & quality gates

* Verify Segment signatures if secret provided; otherwise clearly warn in README.
* Strict **zod** validation on every POST.
* Central error handler → JSON problem details; never crash on bad input.
* Add basic rate limiting on ingest route to avoid accidental loops.
* A11y (labels, focus states, semantic HTML); responsive layout.

## README (Agent must generate)

* **Setup:** `npm i` → `npm run prisma:generate` → `npm run prisma:migrate`
* **Run:** `npm run dev` (dev), `npm run build && npm run start` (prod)
* **Segment wiring:** Create a **Webhook Destination** (or Function) pointing at `/api/ingest/segment`; set optional signing secret.
* **CSV import:** Go to `/uploads`, preview & confirm. Supported types: `campaign_keys`, `spend_entries`.
* **Enrichment:** Trigger at `/enrich` or via `POST /api/enrich/run`.
* **Locked Versions:** List the exact dependency versions resolved on first install.

## Verification checklist (must pass before completion)

* App runs via **Run** button; binds to `$PORT`.
* `/api/health` → `{ "status": "ok" }`; `/` renders dashboard.
* Prisma migrations applied; SQLite file `dev.db` created.
* CSV upload preview works; importing creates `CampaignKey`/`SpendEntry` rows.
* Enrichment job populates `EventEnriched` and displays counts.
* `lint` & `typecheck` clean; tests pass (placeholder OK initially).

## Troubleshooting rules

* Dependency conflict → downgrade to last compatible version; record in README.
* If `$PORT` missing, default to 3000 but still honor `$PORT` when present.
* For huge CSVs, implement chunked parsing and stream to DB; otherwise cap size via `CSV_MAX_MB`.

---

## Copy‑paste starter prompt (use in Agent chat)

```
Use the spec in **replit.md** to build **Attribution Workbench**.
Before coding, print a plan and the exact file tree; wait for my "Approve plan & start".
Create .replit, lock exact dependency versions, and generate README with run/test/troubleshooting.
Create Prisma schema/migrations, all API routes, and admin pages as defined. Implement zod validation and error handling.
Add checkpoints after Scaffold, Health, DB, Ingest, Uploads, Enrichment, and UI.
If any step fails, rollback and fix before continuing.
Finish with the verification checklist in replit.md.
```
