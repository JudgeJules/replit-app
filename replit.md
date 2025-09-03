# Attribution Workbench — Linked Events MVP (Replit Agent build spec, single file)

**Goal:** Build a full‑stack Replit app that mirrors Segment **Linked Events** style enrichment using a warehouse‑style **Data Graph**: ingest raw events (Segment or generic Track API), manage external **entities/sources** (API GET or CSV), define **linking rules** in a GUI, enrich events in (near) real time, compute cost per interaction/acquisition, and **send enriched events** to outbound APIs. Include **source/destination management**, **key management by secret refs**, **monitoring dashboards**, **SSE live logs**, and **audit logs**.

> This file is the *single source of truth* for the Replit Agent. Save as **`replit.md`** at repo root.

---

## \$1 — Start from a Replit Template (recommended)

1. **Create App → Choose Template**: Pick **Next.js** (Node 20, App Router). Name it, keep **Private**, Create.
2. **Use Assistant**: Ask for focused changes (create API routes, update endpoints). Mention files with `@filename`. Preview/accept diffs.
3. **Manage Workflows**: Use **Run → Manage Workflows**. For a single Next runtime, keep default. (Express‑only would require nodemon; we’re using Next for UI+API.)
4. **Dependencies**: Ask Assistant or use Dependencies UI. **Pin exact versions**; record final resolved versions under **README → Locked Versions**.

**Template choice for this project**

* **Next.js (recommended)**: Single runtime (UI + API) → simplest on Replit; ideal for admin dashboards, webhooks, and SSE.

After the template is created, implement the stack, DB models, routes, and GUI below. If the Template already includes a workflow, keep it; `.replit` is only needed if missing or if you prefer explicit control.

---

## \$2 — Stack (simple, Replit‑friendly)

* **Runtime:** Node 20, **Next.js 14 (App Router)**
* **DB:** SQLite (dev) via **Prisma** → easy swap to Postgres later
* **HTTP client:** native **undici** (`globalThis.fetch`) for outbound GET/POST
* **Validation:** **zod** for all requests/responses
* **JSONPath/JMES:** **jsonpath‑plus** for event/entity field extraction
* **CSV:** **csv‑parse** for robust streaming parses
* **Styling/UI:** Tailwind + shadcn/ui for fast admin GUI
* **Realtime:** **SSE** (Server‑Sent Events) for logs/ingest/enrich progress; WS later

**Pin; Agent must lock exact versions in `package.json`**

* `next@^14`, `react@^18`, `react-dom@^18`
* `typescript@^5`, `ts-node@^10`
* `prisma@^5`, `@prisma/client@^5`, `sqlite3@^5`
* `zod@^3`, `date-fns@^3`
* `jsonpath-plus@^10`, `csv-parse@^5`
* `tailwindcss@^3`, `postcss@^8`, `autoprefixer@^10`, `@radix-ui/react-*`, `class-variance-authority`

**Ingestion paths**

* Segment → Webhook destination (or Segment Function) → **POST `/api/ingest/segment`**
* Generic Track API → **POST `/api/ingest/track`** (Segment Track‑compatible shape)

**Processing model**

* Sync write of **EventRaw**; enqueue enrichment job that applies **LinkRules** against configured **Entities**
* On CSV/API import, offer **immediate re‑enrichment** for the affected entity/scope

---

## Replit configuration

* **Bind & Port:** Listen on `0.0.0.0`; honor `$PORT` (fallback 3000)
* **Secrets:** Use **Replit Secrets** only. App stores **secret *references*** (key names) in DB, not raw secret values
* **Run:** Single command via `.replit`
* **Checkpoints:** After each milestone (Scaffold → Health → DB → Ingest → Uploads → Entities/Sources → Linking → Enrichment → Outbound → UI), create a named checkpoint. If something breaks, rollback, fix, continue

**`.replit` (required)**

```
entrypoint = "README.md"
run = "npm run dev"
[env]
PORT = "3000"
```

**NPM scripts (required)**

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

---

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
    page.tsx                      # Dashboard: health, live logs, latest events, job status
    api/
      health/route.ts             # GET { status: "ok" }
      ingest/segment/route.ts     # POST Segment webhook (batch or single)
      ingest/track/route.ts       # POST generic Track API
      uploads/csv/route.ts        # POST CSV upload (multipart)
      entities/route.ts           # GET/POST Entities (list/create)
      entities/[id]/route.ts      # GET/PUT/DELETE Entity (toggle enrichment_enabled)
      sources/route.ts            # GET/POST Sources (list/create)
      sources/[id]/route.ts       # GET/PUT/DELETE Source
      sources/[id]/sync/route.ts  # POST trigger fetch (API GET) or reimport (CSV)
      destinations/route.ts       # GET/POST Destinations (list/create)
      destinations/[id]/route.ts  # GET/PUT/DELETE Destination
      outbound/dispatch/route.ts  # POST send enriched events to a destination
      links/rules/route.ts        # GET/POST/PUT LinkRule[] (define linking & selects)
      links/test/route.ts         # POST dry‑run linking on a sample event
      enrich/run/route.ts         # POST trigger enrichment job (scope/time/entity)
      enrich/test/route.ts        # POST dry‑run enrichment on a sample event
      events/route.ts             # GET paginated events (raw or enriched)
      stream/sse/route.ts         # GET SSE (live logs, counts)
    (admin)/uploads/page.tsx      # CSV upload GUI + mapping wizard
    (admin)/entities/page.tsx     # CRUD Entities (name, primaryKey, schema preview)
    (admin)/sources/page.tsx      # CRUD Sources (API/CSV), secret refs, test, sync now
    (admin)/links/page.tsx        # Define LinkRules; drag to reorder; test panel
    (admin)/enrich/page.tsx       # Run jobs; view JobRun history
    (admin)/destinations/page.tsx # CRUD Destinations; test send
    (admin)/events/page.tsx       # Event browser; raw/enriched toggle; filters
  lib/
    db.ts                         # Prisma client
    csv.ts                        # CSV parsing helpers (streaming)
    extract.ts                    # JSONPath helpers (jsonpath-plus)
    link.ts                       # linking/matching logic (Linked Events‑style)
    cost.ts                       # CPA/CPI calculations
    validate.ts                   # zod schemas
    realtime.ts                   # SSE pub/sub + log fan‑out
    http.ts                       # generic HTTP GET/POST (undici) + templating
  styles/
    globals.css
```

> Note: Former `mappings` feature is renamed to **`links`** to reflect Linked Events. Existing attribution tables remain, and we add generic **Entity/Source** support.

---

## Environment variables (`.env.example`)

```
# DB (dev)
DATABASE_URL="file:./dev.db"

# Segment (optional webhook verification)
SEGMENT_SIGNING_SECRET=""

# CSV limits
CSV_MAX_MB="25"

# Generic secret refs (use Replit Secrets for actual values)
# Example: create a secret named FB_ACCESS_TOKEN in Replit → reference its key here in Source.config

# External API refs (examples)
FB_ACCESS_TOKEN_REF="FB_ACCESS_TOKEN"        
FB_AD_ACCOUNT_ID_REF="FB_AD_ACCOUNT_ID"
GOOGLE_ADS_DEVELOPER_TOKEN_REF="GOOGLE_ADS_DEVELOPER_TOKEN"
GOOGLE_ADS_REFRESH_TOKEN_REF="GOOGLE_ADS_REFRESH_TOKEN"
```

---

## Data model (Prisma)

```prisma
// prisma/schema.prisma

datasource db { provider = "sqlite"; url = env("DATABASE_URL") }
generator client { provider = "prisma-client-js" }

model EventRaw {
  id           String   @id @default(cuid())
  receivedAt   DateTime @default(now())
  eventName    String
  userId       String?   // Segment userId
  anonymousId  String?   // Segment anonymousId
  sessionId    String?   // optional session linkage
  source       String    // e.g., 'segment' | 'track-api'
  ts           DateTime  // original event time
  properties   Json
  context      Json
  enriched     EventEnriched?
  @@index([eventName, ts])
}

model EventEnriched {
  id           String   @id @default(cuid())
  rawId        String   @unique
  raw          EventRaw @relation(fields: [rawId], references: [id])
  joinKey      String?     // key used to match (e.g., utm_campaign, gclid)
  entityId     String?     // linked Entity id
  attributes   Json        // selected fields from EntityRecord.data
  costPerEvent Decimal?    // computed attribution cost per event
  enrichedAt   DateTime @default(now())
}

// Generic Linked Events data graph (minimal, warehouse-like)
model Entity {               // a logical dataset we can enrich from
  id                 String  @id @default(cuid())
  name               String  @unique
  primaryKey         String  // pk inside EntityRecord.data
  enrichmentEnabled  Boolean @default(true)
  schemaJson         Json?
  createdAt          DateTime @default(now())
  updatedAt          DateTime @updatedAt
  records            EntityRecord[]
  sources            Source[]
}

model EntityRecord {         // cached rows (API/CSV → cached for fast enrich)
  id        String   @id @default(cuid())
  entityId  String
  entity    Entity   @relation(fields: [entityId], references: [id])
  pk        String
  data      Json
  updatedAt DateTime @default(now())
  @@index([entityId, pk])
}

model Source {               // API (GET) or CSV that populates an Entity
  id             String   @id @default(cuid())
  name           String
  kind           String   // 'api' | 'csv'
  entityId       String
  entity         Entity   @relation(fields: [entityId], references: [id])
  enabled        Boolean  @default(true)
  // config holds: baseUrl, path, method, headersTemplate, queryTemplate,
  // auth: { type: 'header'|'query'|'none', secretRef: 'FB_ACCESS_TOKEN', key: 'Authorization', prefix: 'Bearer ' }
  config         Json
  lastSyncAt     DateTime?
  lastSyncStatus String?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
}

model LinkRule {             // how to link an event to an Entity row
  id         String   @id @default(cuid())
  priority   Int      // lower first
  enabled    Boolean  @default(true)
  // event extraction
  eventPath  String   // JSONPath (e.g., $.properties.utm_campaign)
  // entity lookup
  entityId   String
  entity     Entity   @relation(fields: [entityId], references: [id])
  entityField String  // key in EntityRecord.data (e.g., 'campaign_code')
  matchType  String   // 'exact' | 'regex'
  // selection/mapping
  namespace  String?  // e.g., 'enrichment.campaign'
  selections Json?    // { fromEntityField: 'dest.event.properties.x', ... }
  createdAt  DateTime @default(now())
}

model Destination {          // where to send enriched events
  id         String   @id @default(cuid())
  name       String
  url        String
  method     String   @default("POST")
  headers    Json?
  authRef    String?  // secret ref name in Replit
  enabled    Boolean  @default(true)
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}

model Delivery {             // outbound delivery attempts
  id            String   @id @default(cuid())
  destinationId String
  destination   Destination @relation(fields: [destinationId], references: [id])
  rawId         String
  payload       Json
  status        String    // 'queued' | 'sent' | 'error'
  responseCode  Int?
  responseBody  String?
  createdAt     DateTime @default(now())
  sentAt        DateTime?
}

// Attribution (kept from original spec)
model SpendEntry {
  id          String   @id @default(cuid())
  campaignId  String
  date        DateTime
  cost        Decimal
  clicks      Int?
  impressions Int?
  metadata    Json?
  @@index([campaignId, date])
}

model JobRun {
  id         String   @id @default(cuid())
  kind       String   // 'enrich' | 'sync-entity' | 'recompute-costs'
  params     Json
  status     String   // 'queued' | 'running' | 'done' | 'error'
  startedAt  DateTime?
  finishedAt DateTime?
  message    String?
  createdAt  DateTime @default(now())
}

model LogEntry {             // central structured logs for UI & SSE
  id        String   @id @default(cuid())
  level     String   // 'info' | 'warn' | 'error'
  source    String   // 'ingest' | 'sync' | 'link' | 'enrich' | 'outbound'
  message   String
  meta      Json?
  createdAt DateTime @default(now())
  @@index([createdAt])
}
```

---

## API contracts (zod‑described)

### Health

* **GET `/api/health`** → `{ status: "ok" }`

### Ingest

* **POST `/api/ingest/segment`**

  * Accepts Segment webhook payload (Batch or Single). Optionally verify signature using `SEGMENT_SIGNING_SECRET`
  * Store into **EventRaw**; return `{ accepted: <n> }`
* **POST `/api/ingest/track`**

  * Accepts Segment Track‑compatible single event `{ event, userId?, anonymousId?, properties?, context?, timestamp? }`
  * Store into **EventRaw**; return the created id

### CSV Uploads

* **POST `/api/uploads/csv`** (multipart)

  * Body: `file`, `entityName`, `primaryKey`, optional `mappingHints`
  * Response: preview (first N rows), inferred columns, *Confirm import* token

### Entities (Linked datasets)

* **GET `/api/entities`** → list Entities
* **POST `/api/entities`** → create `{ name, primaryKey, schemaJson? }`
* **GET/PUT/DELETE `/api/entities/[id]`** → toggle `enrichmentEnabled`, update schema, or delete (with guard)

### Sources (populate Entities)

* **GET `/api/sources`** → list Sources with status
* **POST `/api/sources`** → create

  ```json
  {
    "name": "Facebook Spend API",
    "kind": "api",
    "entityId": "...",
    "config": {
      "baseUrl": "https://graph.facebook.com/v18.0",
      "path": "/act_${FB_AD_ACCOUNT_ID}/insights",
      "method": "GET",
      "auth": { "type": "query", "secretRef": "FB_ACCESS_TOKEN", "key": "access_token" },
      "queryTemplate": { "level": "adset", "time_range.since": "{{since}}", "time_range.until": "{{until}}" },
      "paging": { "cursorKey": "after" }
    }
  }
  ```
* **GET/PUT/DELETE `/api/sources/[id]`** → update config or delete
* **POST `/api/sources/[id]/sync`** → trigger fetch/import into **EntityRecord** (API GET or CSV re‑import)

### Link Rules (Linked Events semantics)

* **GET `/api/links/rules`** → list rules sorted by priority
* **POST `/api/links/rules`** → create many (overwrite mode)

  ```json
  {
    "rules": [
      {
        "priority": 1,
        "eventPath": "$.properties.utm_campaign",
        "entityId": "<campaigns-entity>",
        "entityField": "campaign_code",
        "matchType": "exact",
        "namespace": "enrichment.campaign",
        "selections": {
          "name": "properties.campaign_name",
          "source": "properties.campaign_source"
        }
      }
    ]
  }
  ```
* **POST `/api/links/test`** → `{ sampleEvent, rules? }` → link preview `{ matched: true/false, entityPk?, attributes }`

### Enrichment Jobs

* **POST `/api/enrich/run`** → enqueue enrichment over a scope

  * Body: `{ since?: ISO, until?: ISO, entityId?: string, reprocess?: boolean }`
  * Action: load **EntityRecord** cache (if needed), apply **LinkRules**, write **EventEnriched**, compute `costPerEvent` (see below)
* **POST `/api/enrich/test`** → dry‑run on a sample event

### Events & Monitoring

* **GET `/api/events`**

  * Query: `q?, page?, pageSize?, onlyEnriched?`
  * Response: paginated events (join with **EventEnriched** if requested)
* **GET `/api/stream/sse`**

  * SSE channel emitting: health pings, ingest counts, sync/enrich job status, `LogEntry` stream

### Destinations (outbound send of enriched events)

* **GET `/api/destinations`**, **POST `/api/destinations`**
* **GET/PUT/DELETE `/api/destinations/[id]`**
* **POST `/api/outbound/dispatch`**

  * Body: `{ destinationId, rawIds?: string[], filter?: { since?, until?, onlyEnriched? } }`
  * Action: builds payloads (raw + enrichment attributes), sends via configured HTTP method; records **Delivery** rows and logs

---

## Linking & enrichment logic (`lib/link.ts`, `lib/cost.ts`)

**Linking (Linked Events style)**

* Sort **LinkRule** by `priority`
* For each rule: extract **event value** at `eventPath` (JSONPath)
* Query **EntityRecord** for rows where `data[entityField]` matches (exact/regex). **First match wins**
* When matched: build an **attributes** object by copying `selections` from the Entity row into a namespaced structure (e.g., `properties.enrichment.campaign.*`); set `joinKey` and `entityId` on **EventEnriched**

**Cost per event**

* Compute by day & campaign: `SpendEntry.cost / count(AttributedEvents)` in the same date window
* Default window: local event day (configurable per request)
* If count = 0, write `costPerEvent = null` and append a warning to **JobRun.message**

**Write‑back**

* Upsert **EventEnriched** `{ rawId, entityId, joinKey, attributes, costPerEvent }`

---

## Admin GUI (App Router pages)

* **/** (Dashboard): health, live logs (SSE), latest events, pending jobs, CTA to Upload CSV / Sync Sources / Run Enrichment
* **/uploads**: CSV upload → preview → mapping picker → import summary (creates/updates **Entity** + **EntityRecord**)
* **/entities**: List CRUD of Entities, primaryKey, enable/disable `enrichmentEnabled`, view row counts
* **/sources**: Manage Sources (API/CSV). Configure `config` JSON with templated query/header fields, reference secrets by **secretRef** names; Test + Sync Now
* **/links**: Drag‑to‑reorder **LinkRule** priority; editor for eventPath/entityField/selections; right‑side **Test** panel (paste event JSON)
* **/enrich**: Run jobs, view **JobRun** history; drill into logs/messages
* **/destinations**: Configure outbound destination(s); test send
* **/events**: Table with toggle Raw/Enriched; filters by `eventName`, `entityId`, `date`; expandable row to show enrichment attributes

---

## Security & quality gates

* Verify Segment signatures if secret provided; otherwise warn in README
* Strict **zod** validation on every POST
* Generic rate limiting on ingest routes to avoid loops
* **Secrets never stored in DB**: store only **secret *reference names***; read actual tokens from Replit Secrets at runtime
* A11y: labels, focus states; responsive layout

---

## README (Agent must generate)

* **Setup:** `npm i` → `npm run prisma:generate` → `npm run prisma:migrate`
* **Run:** `npm run dev` (dev), `npm run build && npm run start` (prod)
* **Segment wiring:** create a Webhook Destination (or Function) → `/api/ingest/segment`; set optional signing secret
* **CSV import:** go to `/uploads`, preview, confirm; creates/updates **Entity** + **EntityRecord** rows
* **API source import:** create a **Source** (API) in `/sources`, set `config`, click **Sync Now**
* **Linking:** define **LinkRules** in `/links` (JSONPath + entity field); test with sample event
* **Enrichment:** run at `/enrich` or `POST /api/enrich/run`
* **Outbound send:** configure at `/destinations`; trigger `/api/outbound/dispatch`
* **Locked Versions:** list resolved dependency versions

---

## Verification checklist (must pass before completion)

* App runs via **Run**; binds to `$PORT`
* `/api/health` → `{ "status": "ok" }`; `/` renders dashboard
* Prisma migrations applied; SQLite file `dev.db` created
* CSV upload preview/import works; **Entity** + **EntityRecord** rows created
* Create an **API Source**, run **Sync**, rows appear under the target **Entity**
* Define **LinkRules**; **/links/test** returns matched attributes
* Enrichment job populates **EventEnriched** and displays counts
* **/events** shows Raw/Enriched toggle and filters
* Configure a **Destination**; **/outbound/dispatch** sends payloads and records **Delivery**
* Lint & typecheck clean; tests pass (placeholder OK)

---

## Troubleshooting rules

* Dependency conflict → downgrade to last compatible; record in README
* If `$PORT` missing, default to `3000` but honor when present
* For large CSVs, stream parse and chunk inserts; enforce `CSV_MAX_MB`
* If API Source uses pagination, support cursor/next‑page per `config.paging`

---

## Later roadmap (aligns with Linked Events & Data Graph)

1. **PostgreSQL migration** for production

   * Add precision/scale for Decimal columns (e.g., `@db.Decimal(12,4)`) where needed
2. **Advanced scheduling for Entity sync**

   * UI to set per‑Entity schedule (15m‑1d) and **Manual Sync** (useful for testing)
3. **Real‑time via WebSocket**

   * Add `/api/ws` using `ws`; keep SSE as fallback
4. **Advanced attribution models** (first/last/position/decay)

   * Add `AttributionModel`, `AttributionRun`, `Touchpoint`, `AttributionResult`
5. **Profiles/Identity overlay** (optional)

   * If needed, overlay identity graph (userId/anonymousId/sessionId) for cross‑session linking
6. **Role‑based access & audit**

   * Simple roles for admin/operator; full audit on **LogEntry** + mutations

---

## Copy‑paste starter prompt (use in Agent chat)

> **Use the spec in `replit.md` to build *Attribution Workbench — Linked Events MVP*.**
> Print a plan and exact file tree; wait for my **“Approve plan & start.”**
> Create a Next.js app, lock exact dependency versions, and generate README (run/test/troubleshooting).
> Implement Prisma schema/migrations, all API routes, and admin pages as defined. Add zod validation and centralized error handling.
> Add checkpoints after Scaffold, Health, DB, Ingest, Uploads, Entities/Sources, Linking, Enrichment, Outbound, and UI.
> If any step fails, rollback and fix before continuing.
> Include the Later roadmap sections as TODO stubs, but implement **SSE** now.
> Finish with the **Verification checklist** above.
