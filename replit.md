# replit.md — Attribution Workbench (Replit Agent build spec, single file)

> **Purpose:** Build a full‑stack web app on **Replit** to ingest raw events from **Segment**, process/enrich them in (near) real time with campaign data (uploaded via CSV or pulled via API), compute **cost per interaction/acquisition**, and write that enrichment back onto the stored events. This file is the single source of truth for the Replit **Agent**. Save as `replit.md` at repo root.

---

\$1

## Start from a Replit Template (recommended)

1. **Create App → Choose a Template**: On Home, click **Create App**, open **Choose a Template**, search for **Next.js** (or **Express.js**), set a Title, keep **Private**, then **Create App**. Templates bootstrap config but leave core logic to you. citeturn0view0
2. **Use Assistant to edit files**: Open **Assistant** and ask for focused changes (e.g., create API routes, update endpoints). You can mention files with `@filename`. Accept or preview diffs. citeturn0view0
3. **Manage Workflows**: From the **Run** dropdown, choose **Manage Workflows** to see/customize the dev workflow. For an Express-only backend, ask Assistant to add **nodemon** and update the workflow to auto‑restart. citeturn0view0
4. **Add dependencies**: Either ask Assistant (it will propose code & install steps) or use the **Dependencies** tool/UI. Prefer pinned versions. citeturn0view0

**Template choice for this project**

* **Next.js Template (recommended):** Single runtime (UI + API routes) → simpler on Replit; ideal for admin dashboards and webhooks.
* **Express.js Template:** Good if you want a pure API first; you can add a separate frontend later.

> After the Template is created, continue with the stack, DB models, routes, and GUI defined below. If the Template already includes a workflow, keep it; `.replit` is only needed if the workflow is missing or you prefer explicit control.

\$2(simple, Replit‑friendly)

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
      stream/sse/route.ts    # GET Server‑Sent Events (initial realtime)
      ws/route.ts            # (later) WebSocket endpoint
    (admin)/uploads/page.tsx # CSV upload GUI + mapping wizard
    (admin)/mappings/page.tsx# Define join rules & priorities
    (admin)/enrich/page.tsx  # Run jobs; view job history
    (admin)/events/page.tsx  # Event browser
  lib/
    db.ts                    # Prisma client
    csv.ts                   # CSV parsing helpers
    match.ts                 # join/matching logic
    cost.ts                  # cost per event/CPA calculations
    validate.ts              # zod schemas
    realtime.ts              # SSE pub/sub; later WS upgrade
    adapters/
      facebook.ts            # (later) FB Ads spend importer
      google_ads.ts          # (later) Google Ads spend importer
  styles/
    globals.css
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

# DB (dev)

DATABASE\_URL="file:./dev.db"

# For production/Postgres (later)

POSTGRES\_URL=""

# Segment

SEGMENT\_SIGNING\_SECRET="\<optional: for webhook signature verification>"

# CSV limits

CSV\_MAX\_MB="25"

# External APIs (later)

FB\_ACCESS\_TOKEN=""
FB\_AD\_ACCOUNT\_ID=""
GOOGLE\_ADS\_DEVELOPER\_TOKEN=""
GOOGLE\_ADS\_CLIENT\_ID=""
GOOGLE\_ADS\_CLIENT\_SECRET=""
GOOGLE\_ADS\_REFRESH\_TOKEN=""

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

## Later roadmap (aligns with your Agent plan)

### 1) PostgreSQL migration for production scaling

* **When:** After initial SQLite prototype stabilizes.
* **Steps:**

  1. Provision a Postgres instance; put URL in `POSTGRES_URL` secret.
  2. Update Prisma `datasource db` to point at `env("POSTGRES_URL")` and run `prisma migrate diff` → `migrate deploy`.
  3. Ensure `Decimal` fields specify precision/scale (e.g., `@db.Decimal(12,4)`) for `SpendEntry.cost` and `EventEnriched.costPerEvent`.
  4. Swap `DATABASE_URL` usage in Replit Secrets during deploy; keep SQLite for local dev.
* **Acceptance:** App boots on Postgres; migrations run clean; dashboard + enrichment operate unchanged.

### 2) Real‑time processing with WebSocket updates

* **Initial (now):** Use **SSE** at `GET /api/stream/sse` to push ingest/enrichment progress and job status.
* **Later:** Add `app/api/ws/route.ts` using `ws` and a small in‑process pub/sub (backed by DB `JobRun` polling). Keep SSE as a fallback.
* **Acceptance:** Dashboard receives live updates for new events and job progress without reload.

### 3) Advanced attribution models (multi‑touch, decay)

* **Schema additions (later):** `AttributionModel`, `AttributionRun`, `Touchpoint`, `AttributionResult`.
* **Logic:** Support first‑touch, last‑touch, position‑based (40/20/40), time‑decay; compute per model and persist results with `modelId`.
* **GUI:** Model selector on `/enrich` and results overlay in `/events`.
* **Acceptance:** For a chosen model, job produces results; UI can toggle between models per event.

### 4) External API integrations (Facebook Ads, Google Ads)

* **Adapters:** Implement `lib/adapters/facebook.ts` and `lib/adapters/google_ads.ts` to fetch daily spend → upsert into `SpendEntry`.
* **Config:** Store tokens/IDs in Replit Secrets (see env vars above).
* **Scheduling:** Add a simple `/api/import/spend?source=facebook|google` route callable from the UI; later, a cron.
* **Acceptance:** After running an import, new spend rows appear and affect cost per event on re‑enrichment.

---

## Copy‑paste starter prompt (use in Agent chat)

```
Use the spec in **replit.md** to build **Attribution Workbench**.
Before coding, print a plan and the exact file tree; wait for my "Approve plan & start".
Create Template‑based app (Next.js), lock exact dependency versions, and generate README with run/test/troubleshooting.
Create Prisma schema/migrations, all API routes, and admin pages as defined. Implement zod validation and error handling.
Add checkpoints after Scaffold, Health, DB, Ingest, Uploads, Enrichment, and UI.
If any step fails, rollback and fix before continuing.
Also include the Later roadmap sections as TODO stubs (files/folders/env), but only implement the SSE stream now.
Finish with the verification checklist in replit.md.
```
