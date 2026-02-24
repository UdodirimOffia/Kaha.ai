# Kaha.ai — System Architecture Specification v1.0

## 1. Architecture Principles

- **Lean-first, scale-ready** — Year 1 runs on managed services with a 2–3 person engineering team. Every choice must work today with 3 customers and still hold at 50+.
- **UK data residency** — all customer data, backups, and processing stay in UK regions (eu-west-2). Non-negotiable for NHS.
- **Model-agnostic AI** — the agent layer abstracts across LLM providers (Claude, GPT-4o, Gemini, open-source). No vendor lock-in on any single model.
- **Multi-tenant by default** — every table, every query, every API call is tenant-scoped. Row-level security enforced at the database layer.
- **Human-in-the-loop** — the agent proposes, the human disposes. No autonomous execution without explicit approval. Every action is audited.
- **MCP-ready** — the agent architecture is designed around tool-calling and protocol interfaces so MCP supplier connectivity (Year 2) plugs in without a rewrite.
- **Compliance as code** — DSPT, Procurement Act 2023, Cyber Essentials, and GDPR requirements are encoded as automated checks, not manual checklists.

---

## 2. High-Level Architecture

```
                                    ┌──────────────────────────────┐
                                    │        USERS (Browser)       │
                                    │   Desktop / Tablet / Mobile  │
                                    └──────────────┬───────────────┘
                                                   │ HTTPS
                                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                              EDGE / CDN LAYER                                │
│                         Vercel Edge Network (Global)                         │
│                    Static assets, ISR, edge middleware                        │
└──────────────────────────────────┬───────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND APPLICATION                               │
│                    Next.js 15 (App Router, TypeScript)                        │
│                         Deployed on Vercel                                    │
│                                                                              │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐  ┌───────────────────┐   │
│  │ Auth Pages  │  │ App Shell /  │  │  Copilot   │  │  Server Actions   │   │
│  │ (Pre-Auth)  │  │   Sidebar    │  │  (Panel +  │  │  (Data Fetching)  │   │
│  │             │  │              │  │  Full Page) │  │                   │   │
│  └─────────────┘  └──────────────┘  └────────────┘  └───────────────────┘   │
└──────────────────────────────────┬───────────────────────────────────────────┘
                                   │ REST API + Realtime WebSocket
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                            BACKEND SERVICES                                  │
│                                                                              │
│  ┌────────────────────────────┐    ┌────────────────────────────────────┐    │
│  │     API LAYER              │    │      AI AGENT SERVICE              │    │
│  │  Next.js API Routes +     │    │   Python (FastAPI)                 │    │
│  │  Supabase Edge Functions   │    │   Deployed on Railway (UK)        │    │
│  │                            │    │                                    │    │
│  │  • CRUD operations         │    │  ┌──────────────────────────────┐ │    │
│  │  • Auth middleware         │    │  │  Agent Orchestrator          │ │    │
│  │  • File upload handling    │    │  │  (Task planner + executor)   │ │    │
│  │  • Webhook receivers       │    │  ├──────────────────────────────┤ │    │
│  │  • Rate limiting           │    │  │  LLM Router                  │ │    │
│  │                            │    │  │  (Claude / GPT-4o / Gemini)  │ │    │
│  └────────────┬───────────────┘    │  ├──────────────────────────────┤ │    │
│               │                    │  │  Tool Registry               │ │    │
│               │                    │  │  (Spend analysis, doc gen,   │ │    │
│               │                    │  │   classification, benchmark) │ │    │
│               │                    │  ├──────────────────────────────┤ │    │
│               │                    │  │  Copilot Engine              │ │    │
│               │                    │  │  (Context + streaming + NL)  │ │    │
│               │                    │  └──────────────────────────────┘ │    │
│               │                    └──────────────┬─────────────────────┘    │
│               │                                   │                          │
│               ▼                                   ▼                          │
│  ┌──────────────────────────────────────────────────────────────────────┐    │
│  │                      DATA LAYER (eu-west-2 London)                   │    │
│  │                                                                      │    │
│  │  ┌──────────────┐  ┌──────────┐  ┌────────────┐  ┌──────────────┐  │    │
│  │  │  PostgreSQL   │  │  Redis   │  │    S3      │  │  Supabase    │  │    │
│  │  │  (Supabase)   │  │ (Upstash)│  │ (Documents │  │  Realtime    │  │    │
│  │  │              │  │          │  │  & Exports) │  │  (WebSocket) │  │    │
│  │  │  • All app   │  │ • Task   │  │            │  │              │  │    │
│  │  │    data      │  │   queue  │  │ • Reports  │  │ • Agent      │  │    │
│  │  │  • RLS       │  │ • Cache  │  │   (PDF)    │  │   activity   │  │    │
│  │  │  • Audit log │  │ • Rate   │  │ • Drafts   │  │ • Notifs     │  │    │
│  │  │              │  │   limits │  │ • Uploads  │  │ • Copilot    │  │    │
│  │  └──────────────┘  └──────────┘  └────────────┘  └──────────────┘  │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                         EXTERNAL INTEGRATIONS                                │
│                                                                              │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────────────┐   │
│  │   Xero     │  │    SAP     │  │  Oracle    │  │  QuickBooks / Unit4  │   │
│  │   (OAuth)  │  │   (API)    │  │  (API)     │  │  (OAuth / API)       │   │
│  └────────────┘  └────────────┘  └────────────┘  └──────────────────────┘   │
│                                                                              │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────────────┐   │
│  │  LLM APIs  │  │  Email     │  │ Companies  │  │  MCP Suppliers       │   │
│  │  (Claude,  │  │  (Resend)  │  │  House API │  │  (Year 2+)          │   │
│  │  OpenAI,   │  │            │  │            │  │                      │   │
│  │  Google)   │  │            │  │            │  │                      │   │
│  └────────────┘  └────────────┘  └────────────┘  └──────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Technology Stack

### 3.1 Frontend

| Component | Technology | Rationale |
|---|---|---|
| Framework | Next.js 15 (App Router) | Server components, streaming, ISR. Deploys to Vercel with zero config. |
| Language | TypeScript 5.x | Type safety across the stack. Catches errors at build time. |
| Styling | Tailwind CSS 4 + shadcn/ui | Utility-first CSS. shadcn/ui provides accessible, customisable components. |
| Charts | Tremor (built on Recharts) | Dashboard charts, Copilot inline charts. Tremor provides pre-styled components; Recharts used directly for custom visualisations. |
| State | Zustand | Lightweight global state for sidebar, copilot panel, notifications. |
| Forms | React Hook Form + Zod | Performant forms with schema validation. |
| Data Fetching | TanStack Query + Supabase client | Caching, optimistic updates, real-time subscriptions. |
| Rich Text / Docs | Tiptap | For inline document editing (renegotiation letters, tender docs). |
| PDF Generation | @react-pdf/renderer | Client-side PDF generation for report downloads. |
| Icons | Lucide React | Consistent icon set as specified in frontend spec. |
| Testing | Vitest + Playwright | Unit tests (Vitest), E2E tests (Playwright). |

### 3.2 Backend — API Layer

| Component | Technology | Rationale |
|---|---|---|
| API Routes | Next.js Route Handlers | Simple CRUD and auth endpoints. Co-located with frontend for fast iteration. |
| Edge Functions | Supabase Edge Functions (Deno) | Webhook receivers, scheduled jobs, lightweight compute close to the database. |
| Validation | Zod | Shared schemas between frontend and backend. |
| Auth | Supabase Auth | Email/password, Google OAuth, Microsoft OIDC, TOTP 2FA. Built-in session management. |
| Rate Limiting | Upstash Ratelimit | Redis-based rate limiting per tenant, per endpoint. |
| File Upload | Supabase Storage (S3-compatible) | Spreadsheet uploads, org logos. Signed URLs for secure access. |

### 3.3 Backend — AI Agent Service

| Component | Technology | Rationale |
|---|---|---|
| Framework | Python 3.12 + FastAPI | Best ecosystem for AI/ML. Async-native. Strong typing with Pydantic. |
| LLM Abstraction | LiteLLM | Single interface to Claude, GPT-4o, Gemini, open-source models. Handles retries, fallback, cost tracking. |
| Agent Framework | Custom (not LangChain) | Lightweight tool-calling loop purpose-built for procurement. No framework bloat. |
| Spend Classification | scikit-learn + sentence-transformers | ML pipeline for categorising spend data into UNSPSC/eClass taxonomy. |
| Document Generation | Jinja2 templates + LLM | Templates for letters, tenders, POs. LLM fills in context-specific content. |
| Data Processing | Pandas + Polars | ETL, normalisation, benchmarking calculations. Polars for large datasets. |
| Task Queue | Celery + Redis (Upstash) | Async background jobs: report generation, data sync, classification. |
| Scheduling | Celery Beat | Scheduled tasks: recurring syncs, report generation, anomaly detection. |
| PDF Generation | WeasyPrint | Server-side PDF rendering from HTML/CSS. Agent generates reports → renders to PDF → uploads to S3. |
| Testing | pytest + httpx | Unit and integration tests. |

### 3.4 Data Layer

| Component | Technology | Rationale |
|---|---|---|
| Primary Database | PostgreSQL 16 (Supabase, eu-west-2) | Relational data, JSONB for flexible fields, full-text search, row-level security. |
| Cache / Queue | Redis (Upstash, eu-west-2) | Task queue backend, API response cache, rate limit counters. |
| Object Storage | AWS S3 (eu-west-2) via Supabase Storage | Generated reports (PDF), uploaded spreadsheets, draft documents. |
| Realtime | Supabase Realtime | WebSocket subscriptions for agent activity feed, notifications, copilot streaming. |
| Search | PostgreSQL `pg_trgm` + `tsvector` | Global search across reports, suppliers, categories. Good enough for Year 1. |
| Backup | Supabase PITR (Point-in-Time Recovery) | Continuous backups. 7-day recovery window (Pro plan). |

### 3.5 Infrastructure & DevOps

| Component | Technology | Rationale |
|---|---|---|
| Frontend Hosting | Vercel (Pro) | Global CDN, edge middleware, preview deployments, analytics. |
| AI Service Hosting | Railway (UK region) | Container hosting. Simple deploys from GitHub. Scales to zero. |
| DNS / SSL | Cloudflare | DNS, DDoS protection, SSL termination, wildcard subdomain routing (*.kaha.ai). |
| CI/CD | GitHub Actions | Build, test, lint, deploy on push. Preview deployments on PRs. |
| Secrets | Vercel Environment Variables + Railway Variables | Per-environment secrets. No `.env` files in repo. |
| Monitoring | Sentry (errors) + Supabase Dashboard (DB) | Error tracking, performance monitoring. |
| Uptime | Better Uptime or Checkly | Synthetic monitoring of all critical endpoints. |
| Email | Resend | Transactional emails (invites, password reset, report notifications). |

### 3.6 Cost Estimate (Year 1 — 3 Customers)

| Service | Monthly Cost | Notes |
|---|---|---|
| Supabase Pro | $25 | 8GB DB, 250GB bandwidth, PITR, 500MB storage |
| Vercel Pro | $20 | Unlimited deploys, analytics, preview environments |
| Railway | ~$10–30 | AI service (scales with usage, idles when not in use) |
| Upstash Redis | $10 | 10K commands/day, EU region |
| Resend | $0–20 | 3,000 emails/month free, then $20/month |
| AWS S3 | ~$5 | Document storage (minimal at 3 customers) |
| Cloudflare | $0 | Free tier covers DNS + DDoS + SSL |
| Sentry | $0 | Free tier (5K errors/month) |
| Claude API | ~$100–200 | Primary LLM usage (report gen, classification, copilot) |
| OpenAI API | ~$50 | Secondary/fallback LLM |
| **Total** | **~$250–350/month** | **~£2,400–3,400/year** (within £4,200 Year 1 budget) |

---

## 4. Service Architecture

The system is split into two backend services (not microservices — two services is the right level of separation for a lean team):

### 4.1 Service Boundaries

```
┌─────────────────────────────────────┐   ┌──────────────────────────────────┐
│         WEB SERVICE                 │   │      AI AGENT SERVICE            │
│    (Next.js + Supabase)             │   │    (Python FastAPI)              │
│                                     │   │                                  │
│  Responsibilities:                  │   │  Responsibilities:               │
│  • User authentication              │   │  • LLM orchestration             │
│  • CRUD for all entities            │   │  • Spend classification (ML)     │
│  • File upload / download           │   │  • Report generation             │
│  • Real-time subscriptions          │   │  • Document drafting             │
│  • Webhook ingestion                │   │  • Anomaly detection             │
│  • Email sending                    │   │  • Copilot query processing      │
│  • Frontend rendering               │   │  • ERP data sync + ETL          │
│                                     │   │  • Benchmark calculations        │
│  Talks to:                          │   │  • Background task execution     │
│  • Supabase (DB, Auth, Storage)     │   │                                  │
│  • AI Agent Service (HTTP)          │   │  Talks to:                       │
│  • Resend (email)                   │   │  • Supabase (DB direct)          │
│                                     │   │  • Redis (task queue)            │
│  Does NOT do:                       │   │  • LLM APIs (Claude, OpenAI)    │
│  • LLM calls                        │   │  • ERP APIs (Xero, SAP, etc.)  │
│  • ML inference                     │   │  • S3 (document storage)         │
│  • Data processing                  │   │                                  │
└─────────────────────────────────────┘   └──────────────────────────────────┘
```

### 4.2 Communication Between Services

| From | To | Method | Use Case |
|---|---|---|---|
| Web → Agent | HTTP POST (internal) | Trigger report generation, copilot queries, data sync |
| Agent → Web | Supabase DB writes + Realtime | Agent writes results to DB; frontend subscribes via Realtime |
| Agent → Agent | Celery task queue (Redis) | Chained tasks (classify → benchmark → generate report) |
| Web → User | Supabase Realtime (WebSocket) | Live notifications, agent activity, copilot streaming |
| External → Web | Webhook POST | ERP sync notifications (Xero, QuickBooks push events) |

### 4.3 Internal API Contract (Web ↔ Agent)

The Web service calls the Agent service via a private HTTP API. All requests include the `x-tenant-id` header for multi-tenant isolation.

```
POST /api/agent/classify         — Classify raw spend data
POST /api/agent/benchmark        — Run benchmarking on classified data
POST /api/agent/report/generate  — Generate a Spend Intelligence Report
POST /api/agent/document/draft   — Draft a renegotiation letter / tender / PO
POST /api/agent/copilot/query    — Process a Copilot natural language query
POST /api/agent/sync/trigger     — Trigger ERP data sync
GET  /api/agent/tasks/:taskId    — Check task status
POST /api/agent/anomaly/detect   — Run anomaly detection on recent data
```

Every response returns a `task_id` for async operations. The frontend polls or subscribes to the task status via Supabase Realtime.

---

## 5. Data Architecture

### 5.1 Multi-Tenancy Model

**Strategy: Shared database, shared schema, row-level security (RLS).**

Every table has an `org_id` column. Supabase RLS policies ensure that:
- Users can only read/write data belonging to their organisation
- RLS is enforced at the database level (not application level) — even a bug in the API cannot leak cross-tenant data
- The `org_id` is extracted from the authenticated user's JWT claims

```sql
-- Example RLS policy (applied to every tenant-scoped table)
CREATE POLICY "Tenant isolation" ON spend_records
  USING (org_id = (auth.jwt() ->> 'org_id')::uuid)
  WITH CHECK (org_id = (auth.jwt() ->> 'org_id')::uuid);
```

### 5.2 Core Database Schema

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CORE ENTITIES                                │
│                                                                     │
│  organisations ──────< users                                        │
│       │                  │                                          │
│       │                  │ (created_by / approved_by)               │
│       ├──────< data_sources                                         │
│       │           │                                                 │
│       │           └──────< sync_logs                                │
│       │                                                             │
│       ├──────< spend_records                                        │
│       │           │                                                 │
│       │           └── category_id ──> categories                    │
│       │           └── supplier_id ──> suppliers                     │
│       │                                                             │
│       ├──────< suppliers                                            │
│       │           │                                                 │
│       │           ├──────< contracts                                │
│       │           └──────< supplier_contacts                        │
│       │                                                             │
│       ├──────< reports ──────< recommendations                      │
│       │                          │                                  │
│       │                          └──────< actions (1:many)          │
│       │                                                             │
│       ├──────< copilot_conversations ──────< copilot_messages       │
│       │                                                             │
│       ├──────< notifications                                        │
│       │                                                             │
│       ├──────< agent_tasks                                          │
│       │                                                             │
│       └──────< approval_workflows                                   │
│                                                                     │
│                     SYSTEM TABLES                                    │
│                                                                     │
│  categories (global taxonomy — not per-org)                         │
│  benchmarks (market pricing data — not per-org)                     │
│  audit_log (immutable append-only log)                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.3 Table Definitions

#### Organisations & Users

```sql
-- organisations
CREATE TABLE organisations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name            TEXT NOT NULL,
  slug            TEXT NOT NULL UNIQUE,              -- subdomain: nhs-trust-x
  sector          TEXT NOT NULL,                      -- 'nhs_trust' | 'local_authority' | 'university' | 'mid_market' | 'other'
  size_employees  INTEGER,
  annual_spend    BIGINT,                             -- in pence (£1 = 100)
  currency        TEXT DEFAULT 'GBP',
  financial_year_start INTEGER DEFAULT 4,             -- month (April for NHS)
  logo_url        TEXT,
  compliance_modules JSONB DEFAULT '[]',              -- ['dspt', 'procurement_act_2023']
  agent_autonomy  TEXT DEFAULT 'standard',            -- 'conservative' | 'standard' | 'proactive'
  copilot_settings JSONB DEFAULT '{}',
  status          TEXT DEFAULT 'active',              -- 'active' | 'suspended' | 'trial'
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

-- users
CREATE TABLE users (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  email           TEXT NOT NULL,
  full_name       TEXT NOT NULL,
  role            TEXT NOT NULL,                      -- 'admin' | 'approver' | 'viewer' | 'auditor'
  auth_id         UUID NOT NULL,                      -- Supabase Auth user ID
  totp_enabled    BOOLEAN DEFAULT false,
  last_active_at  TIMESTAMPTZ,
  status          TEXT DEFAULT 'active',              -- 'active' | 'invited' | 'deactivated'
  notification_prefs JSONB DEFAULT '{}',
  copilot_personality TEXT DEFAULT 'professional',    -- 'professional' | 'concise' | 'detailed'
  language        TEXT DEFAULT 'en',                   -- 'en' | 'ar'
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now(),
  UNIQUE(org_id, email)
);
```

#### Spend Data

```sql
-- data_sources
CREATE TABLE data_sources (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  type            TEXT NOT NULL,                      -- 'xero' | 'sap' | 'oracle' | 'quickbooks' | 'unit4' | 'spreadsheet'
  name            TEXT NOT NULL,                      -- display name
  config          JSONB NOT NULL DEFAULT '{}',        -- encrypted connection config
  status          TEXT DEFAULT 'connected',           -- 'connected' | 'disconnected' | 'error' | 'syncing'
  last_sync_at    TIMESTAMPTZ,
  record_count    INTEGER DEFAULT 0,
  sync_frequency  TEXT DEFAULT 'daily',               -- 'hourly' | 'daily' | 'weekly' | 'manual'
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

-- sync_logs
CREATE TABLE sync_logs (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  data_source_id  UUID NOT NULL REFERENCES data_sources(id),
  status          TEXT NOT NULL,                      -- 'running' | 'completed' | 'failed'
  records_synced  INTEGER DEFAULT 0,
  error_message   TEXT,
  started_at      TIMESTAMPTZ DEFAULT now(),
  completed_at    TIMESTAMPTZ,
  duration_ms     INTEGER
);

-- categories (global — not per-org)
CREATE TABLE categories (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code            TEXT NOT NULL UNIQUE,               -- UNSPSC or custom code
  name            TEXT NOT NULL,
  parent_id       UUID REFERENCES categories(id),     -- hierarchical taxonomy
  level           INTEGER NOT NULL DEFAULT 1           -- 1 = top level, 2 = sub, etc.
);

-- suppliers
CREATE TABLE suppliers (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  name            TEXT NOT NULL,
  registration_number TEXT,                           -- Companies House number
  contact_email   TEXT,
  contact_phone   TEXT,
  address         JSONB,
  mcp_status      TEXT DEFAULT 'not_connected',       -- 'connected' | 'not_connected' | 'pending'
  risk_rating     TEXT DEFAULT 'medium',              -- 'low' | 'medium' | 'high'
  risk_factors    JSONB DEFAULT '[]',
  notes           TEXT,
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

-- contracts
CREATE TABLE contracts (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  supplier_id     UUID NOT NULL REFERENCES suppliers(id),
  title           TEXT NOT NULL,
  start_date      DATE,
  end_date        DATE,
  annual_value    BIGINT,                             -- pence
  terms           JSONB,
  status          TEXT DEFAULT 'active',              -- 'active' | 'expired' | 'pending_renewal'
  renewal_alert_sent BOOLEAN DEFAULT false,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- supplier_contacts
CREATE TABLE supplier_contacts (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  supplier_id     UUID NOT NULL REFERENCES suppliers(id),
  name            TEXT NOT NULL,
  email           TEXT,
  phone           TEXT,
  role            TEXT,                               -- 'primary' | 'accounts' | 'sales' | 'other'
  is_primary      BOOLEAN DEFAULT false,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- spend_records (the core data — one row per transaction/invoice line)
CREATE TABLE spend_records (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  data_source_id  UUID NOT NULL REFERENCES data_sources(id),
  supplier_id     UUID REFERENCES suppliers(id),
  category_id     UUID REFERENCES categories(id),
  department      TEXT,
  description     TEXT,
  amount          BIGINT NOT NULL,                    -- pence (always positive)
  currency        TEXT DEFAULT 'GBP',
  transaction_date DATE NOT NULL,
  po_number       TEXT,
  invoice_number  TEXT,
  classification_confidence REAL,                     -- 0.0–1.0 ML confidence score
  raw_data        JSONB,                              -- original fields from ERP
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- Indexes (all performance-critical indices in one place)
CREATE INDEX idx_spend_org_date ON spend_records(org_id, transaction_date DESC);
CREATE INDEX idx_spend_org_category ON spend_records(org_id, category_id);
CREATE INDEX idx_spend_org_supplier ON spend_records(org_id, supplier_id);
CREATE INDEX idx_spend_org_department ON spend_records(org_id, department);
CREATE INDEX idx_actions_org_status ON actions(org_id, status);
CREATE INDEX idx_recommendations_report ON recommendations(report_id, rank);
CREATE INDEX idx_notifications_user ON notifications(user_id, read, created_at DESC);
CREATE INDEX idx_audit_log_org_date ON audit_log(org_id, created_at DESC);
CREATE INDEX idx_copilot_messages_conv ON copilot_messages(conversation_id, created_at);
CREATE INDEX idx_copilot_convos_user ON copilot_conversations(user_id, updated_at DESC);
CREATE INDEX idx_agent_tasks_org ON agent_tasks(org_id, status, created_at DESC);
CREATE INDEX idx_contracts_expiry ON contracts(org_id, end_date);
CREATE INDEX idx_supplier_contacts ON supplier_contacts(supplier_id);
CREATE INDEX idx_webhook_deliveries ON webhook_deliveries(endpoint_id, created_at DESC);
```

#### Reports & Actions

```sql
-- reports
CREATE TABLE reports (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  title           TEXT NOT NULL,
  period_start    DATE NOT NULL,
  period_end      DATE NOT NULL,
  executive_summary TEXT,                             -- markdown narrative
  total_savings   BIGINT DEFAULT 0,                   -- pence
  recommendation_count INTEGER DEFAULT 0,
  status          TEXT DEFAULT 'generating',          -- 'generating' | 'ready' | 'reviewed' | 'actioned'
  pdf_url         TEXT,                               -- S3 URL to generated PDF
  generated_by    TEXT DEFAULT 'agent',               -- 'agent' | 'user_requested' | 'scheduled'
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- recommendations
CREATE TABLE recommendations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  report_id       UUID NOT NULL REFERENCES reports(id),
  rank            INTEGER NOT NULL,                   -- order within report
  priority        TEXT NOT NULL,                      -- 'high' | 'medium' | 'low'
  finding         TEXT NOT NULL,                      -- plain English problem statement
  category_id     UUID REFERENCES categories(id),
  supplier_id     UUID REFERENCES suppliers(id),
  current_spend   BIGINT,                             -- pence
  benchmark_spend BIGINT,                             -- pence
  estimated_savings BIGINT,                           -- pence
  variance_pct    REAL,                               -- e.g., 34.0
  supporting_data JSONB,                              -- charts data, comparison tables
  compliance_notes JSONB,                             -- Procurement Act 2023, DSPT notes
  status          TEXT DEFAULT 'new',                 -- 'new' | 'reviewed' | 'actioned' | 'dismissed'
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- actions (the human-in-the-loop queue)
-- One recommendation can spawn multiple actions (e.g., "renegotiate" AND "switch supplier" options).
-- An action can also exist without a recommendation (e.g., user-requested via Copilot).
CREATE TABLE actions (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  recommendation_id UUID REFERENCES recommendations(id), -- NULL if Copilot-initiated
  type            TEXT NOT NULL,                      -- 'renegotiation' | 'tender' | 'po_consolidation' | 'supplier_switch' | 'quote_request'
  title           TEXT NOT NULL,
  description     TEXT,
  estimated_impact BIGINT,                            -- pence
  status          TEXT DEFAULT 'pending',             -- 'pending' | 'in_progress' | 'approved' | 'dismissed' | 'completed' | 'failed'
  document_url    TEXT,                               -- S3 URL to draft document
  document_content TEXT,                              -- markdown/HTML content (editable)
  approved_by     UUID REFERENCES users(id),
  approved_at     TIMESTAMPTZ,
  dismissed_by    UUID REFERENCES users(id),
  dismissed_at    TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

-- audit_log (immutable — no UPDATE or DELETE allowed)
CREATE TABLE audit_log (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL,
  user_id         UUID,                               -- NULL for agent-initiated
  action_type     TEXT NOT NULL,                      -- 'action_approved' | 'action_dismissed' | 'report_generated' | 'data_synced' | 'user_invited' | ...
  entity_type     TEXT,                               -- 'action' | 'report' | 'supplier' | 'user' | ...
  entity_id       UUID,
  details         JSONB,                              -- context-specific payload
  ip_address      INET,
  user_agent      TEXT,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- No UPDATE or DELETE policy on audit_log
-- Enforced via RLS + no UPDATE/DELETE grants to application role
```

#### Agent & Copilot

```sql
-- agent_tasks (tracks every background operation the agent performs)
CREATE TABLE agent_tasks (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  type            TEXT NOT NULL,                      -- 'classify' | 'benchmark' | 'report' | 'document' | 'sync' | 'anomaly' | 'copilot'
  status          TEXT DEFAULT 'queued',              -- 'queued' | 'running' | 'completed' | 'failed'
  progress        REAL DEFAULT 0,                     -- 0.0–1.0
  progress_message TEXT,                              -- "Processing 14,832 / 19,044 transactions"
  triggered_by    TEXT NOT NULL,                      -- 'scheduled' | 'user_requested' | 'anomaly_detected' | 'copilot'
  input_params    JSONB,
  output          JSONB,                              -- result payload
  error_message   TEXT,
  tokens_used     INTEGER DEFAULT 0,                  -- LLM tokens consumed
  cost_usd        REAL DEFAULT 0,                     -- estimated cost
  started_at      TIMESTAMPTZ,
  completed_at    TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- copilot_conversations
CREATE TABLE copilot_conversations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  user_id         UUID NOT NULL REFERENCES users(id),
  title           TEXT,                               -- auto-generated from first message
  pinned          BOOLEAN DEFAULT false,
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

-- copilot_messages
CREATE TABLE copilot_messages (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID NOT NULL REFERENCES copilot_conversations(id),
  org_id          UUID NOT NULL,                      -- denormalised for RLS
  role            TEXT NOT NULL,                      -- 'user' | 'assistant'
  content         TEXT NOT NULL,                      -- markdown text
  rich_components JSONB,                              -- [{type: 'chart', data: {...}}, {type: 'table', ...}]
  context         JSONB,                              -- {screen: '/suppliers/123', entity_id: '...'}
  tokens_used     INTEGER DEFAULT 0,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- notifications
CREATE TABLE notifications (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  user_id         UUID NOT NULL REFERENCES users(id),
  type            TEXT NOT NULL,                      -- 'report_ready' | 'action_pending' | 'anomaly' | 'sync_complete' | 'sync_failed' | 'contract_expiring'
  title           TEXT NOT NULL,
  body            TEXT,
  priority        TEXT DEFAULT 'info',                -- 'info' | 'warning' | 'urgent'
  action_url      TEXT,                               -- deep link into the app
  read            BOOLEAN DEFAULT false,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- approval_workflows
CREATE TABLE approval_workflows (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  name            TEXT NOT NULL,
  rules           JSONB NOT NULL,                     -- [{threshold: 10000, approver_role: 'admin'}, ...]
  action_types    TEXT[] DEFAULT '{}',                -- which action types this applies to
  is_active       BOOLEAN DEFAULT true,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- benchmarks (global market data — populated by Kaha.ai, not per-org)
CREATE TABLE benchmarks (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  category_id     UUID NOT NULL REFERENCES categories(id),
  sector          TEXT,                               -- NULL = cross-sector
  region          TEXT DEFAULT 'uk',
  unit_price_avg  BIGINT,                             -- pence per unit
  unit_price_p25  BIGINT,                             -- 25th percentile
  unit_price_p75  BIGINT,                             -- 75th percentile
  sample_size     INTEGER,
  source          TEXT,                               -- 'market_data' | 'peer_comparison' | 'nhs_scs'
  period_start    DATE,
  period_end      DATE,
  updated_at      TIMESTAMPTZ DEFAULT now()
);
```

### 5.4 JSONB Field Schemas

All JSONB fields have defined structures. These are validated at the application layer using Pydantic (Python) or Zod (TypeScript).

```typescript
// organisations.compliance_modules
type ComplianceModules = ('dspt' | 'procurement_act_2023' | 'cyber_essentials' | 'gcc_pdpl')[]

// organisations.copilot_settings
type CopilotSettings = {
  daily_brief: boolean           // default: true
  suggested_prompts: boolean     // default: true
  data_access: 'full' | 'read_only'  // default: 'full'
  keyboard_shortcut: string      // default: 'Cmd+K'
}

// users.notification_prefs
type NotificationPrefs = {
  report_ready: 'email' | 'in_app' | 'both' | 'off'
  action_pending: 'email' | 'in_app' | 'both' | 'off'
  contract_expiring: 'email' | 'in_app' | 'both' | 'off'
  anomaly_detected: 'email' | 'in_app' | 'both' | 'off'
  sync_failed: 'email' | 'in_app' | 'both' | 'off'
  weekly_digest: 'email' | 'off'
}

// approval_workflows.rules
type ApprovalRules = {
  threshold_pence: number        // actions above this £ value trigger this rule
  approver_role: 'admin' | 'approver'
  approver_user_id?: string      // optional: specific user instead of role
  require_2nd_approval?: {       // optional: multi-step chain
    threshold_pence: number
    approver_role: 'admin'
  }
}[]

// spend_records.raw_data
// Structure varies by source. Always contains:
type RawData = {
  source_type: 'xero' | 'sap' | 'oracle' | 'quickbooks' | 'unit4' | 'spreadsheet'
  source_record_id: string       // original ID from the ERP
  original_fields: Record<string, unknown>  // all fields as received
  imported_at: string            // ISO timestamp of import
}

// copilot_messages.rich_components
type RichComponent = (
  | { type: 'chart'; chartType: 'bar' | 'line' | 'pie' | 'treemap'; data: object; title?: string }
  | { type: 'table'; columns: { key: string; label: string }[]; rows: Record<string, unknown>[] }
  | { type: 'action_card'; actionId: string; title: string; status: string; previewUrl?: string }
  | { type: 'document_preview'; content: string; editable: boolean }
  | { type: 'quick_actions'; actions: { label: string; url?: string }[] }
  | { type: 'progress'; taskId: string; progress: number; message: string }
  | { type: 'navigation'; url: string; label: string }
  | { type: 'citation'; source: string; entityType: string; entityId: string }
  | { type: 'confirmation'; message: string; confirmLabel: string; cancelLabel: string }
)[]

// copilot_messages.context
type MessageContext = {
  screen: string                 // route path, e.g. '/suppliers/123'
  entity_type?: string           // 'supplier' | 'report' | 'category' | ...
  entity_id?: string             // UUID of the entity being viewed
}
```

### 5.5 Data Flow — Spend Ingestion Pipeline

```
Raw Data (ERP / Spreadsheet)
        │
        ▼
┌───────────────────┐
│  1. EXTRACT       │  ERP connector pulls invoices/POs/transactions
│     (Connector)   │  OR user uploads CSV/XLSX
└────────┬──────────┘
         │ raw records (JSON)
         ▼
┌───────────────────┐
│  2. TRANSFORM     │  Normalise field names, currencies, dates
│     (ETL)         │  Deduplicate, validate, clean
│                   │  Match/create supplier records
└────────┬──────────┘
         │ cleaned records
         ▼
┌───────────────────┐
│  3. CLASSIFY      │  ML model assigns UNSPSC category to each record
│     (ML Pipeline) │  Confidence score 0.0–1.0
│                   │  Low-confidence records flagged for human review
└────────┬──────────┘
         │ classified records
         ▼
┌───────────────────┐
│  4. LOAD          │  Write to spend_records table
│     (DB Write)    │  Update supplier aggregates
│                   │  Update data_source record_count
└────────┬──────────┘
         │ trigger
         ▼
┌───────────────────┐
│  5. BENCHMARK     │  Compare each category's spend against benchmarks table
│     (Analysis)    │  Calculate variance, percentiles, trend
│                   │  Flag anomalies (price spikes, pattern changes)
└────────┬──────────┘
         │ enriched data
         ▼
┌───────────────────┐
│  6. REPORT GEN    │  LLM generates executive summary + recommendations
│     (Agent)       │  Ranks recommendations by £ impact
│                   │  Drafts action documents for top recommendations
│                   │  Writes report + recommendations + actions to DB
└────────┬──────────┘
         │
         ▼
   Notification: "Your report is ready"
```

---

## 6. API Architecture

### 6.1 API Design Principles

- **RESTful JSON API** — standard HTTP methods, consistent resource naming
- **Versioned** — `/api/v1/...` prefix on all endpoints
- **Tenant-scoped** — `org_id` extracted from JWT, never passed as parameter
- **Paginated** — cursor-based pagination for all list endpoints (not offset)
- **Rate-limited** — per-tenant, per-endpoint limits
- **Consistent errors** — standard error envelope: `{ error: { code, message, details } }`

### 6.2 Authentication

All API calls require a valid Supabase session token in the `Authorization: Bearer <token>` header.

**Auth flow:**
```
1. User enters org slug/email at /
2. Frontend resolves org → calls /api/v1/auth/resolve-org
3. User enters credentials → Supabase Auth sign-in
4. If 2FA enabled → TOTP challenge (Supabase Auth MFA)
5. JWT issued with custom claims: { org_id, role, user_id }
6. All subsequent API calls include JWT
7. Supabase RLS enforces tenant isolation at DB level
```

### 6.3 Endpoint Catalogue

#### Auth

```
POST   /api/v1/auth/resolve-org          — Resolve email/slug to org details
POST   /api/v1/auth/login                — Email/password login (delegates to Supabase)
POST   /api/v1/auth/login/sso            — Initiate SSO flow (Google/Microsoft)
POST   /api/v1/auth/verify-2fa           — Verify TOTP code
POST   /api/v1/auth/forgot-password      — Send password reset email
POST   /api/v1/auth/reset-password       — Reset password with token
POST   /api/v1/auth/accept-invite        — Accept invite, create account
POST   /api/v1/auth/register-org         — Register new organisation (admin)
POST   /api/v1/auth/refresh              — Refresh session token
POST   /api/v1/auth/logout               — Sign out
```

#### Organisations

```
GET    /api/v1/org                        — Get current org details
PATCH  /api/v1/org                        — Update org settings (admin)
POST   /api/v1/org/logo                   — Upload org logo (admin)
```

#### Users

```
GET    /api/v1/users                      — List users in org
GET    /api/v1/users/:id                  — Get user details
POST   /api/v1/users/invite               — Invite user (admin)
PATCH  /api/v1/users/:id                  — Update user role/status (admin)
DELETE /api/v1/users/:id                  — Deactivate user (admin)
PATCH  /api/v1/users/me                   — Update own profile/preferences
```

#### Dashboard

```
GET    /api/v1/dashboard/metrics          — KPI cards (total spend, savings, pending, reports)
GET    /api/v1/dashboard/savings-chart    — Top 10 savings opportunities
GET    /api/v1/dashboard/recent-reports   — Latest 5 reports
GET    /api/v1/dashboard/pending-actions  — Latest 5 pending approvals
GET    /api/v1/dashboard/spend-trend      — Monthly spend trend (12 months)
```

#### Reports

```
GET    /api/v1/reports                    — List reports (paginated, filterable)
GET    /api/v1/reports/:id                — Get single report with recommendations
POST   /api/v1/reports/generate           — Trigger on-demand report generation
GET    /api/v1/reports/:id/pdf            — Download report as PDF (signed S3 URL)
POST   /api/v1/reports/:id/share          — Share report via email
```

#### Spend Explorer

```
GET    /api/v1/spend/overview             — Treemap data (category breakdown)
GET    /api/v1/spend/by-category          — Category table with benchmarks
GET    /api/v1/spend/by-supplier          — Supplier spend table
GET    /api/v1/spend/by-department        — Department spend table
GET    /api/v1/spend/anomalies            — Anomaly alerts list
GET    /api/v1/spend/trend                — Spend trend over time (configurable)
```

#### Actions & Approvals

```
GET    /api/v1/actions                    — List actions (filterable by status)
GET    /api/v1/actions/:id                — Get action detail with document
PATCH  /api/v1/actions/:id/approve        — Approve action (approver+)
PATCH  /api/v1/actions/:id/dismiss        — Dismiss action (approver+)
PATCH  /api/v1/actions/:id/document       — Edit action document before approval
POST   /api/v1/actions/:id/request-changes — Send back to agent for revision
POST   /api/v1/actions/:id/execute        — Agent executes approved action (internal only — called by agent service after approval)
GET    /api/v1/actions/audit-trail        — Full audit log (paginated)
```

#### Suppliers

```
GET    /api/v1/suppliers                  — List suppliers (paginated, filterable)
GET    /api/v1/suppliers/:id              — Supplier detail (spend, contracts, benchmarks)
GET    /api/v1/suppliers/:id/spend        — Supplier spend history
GET    /api/v1/suppliers/:id/contracts    — Supplier contracts
GET    /api/v1/suppliers/compare          — Compare 2–4 suppliers (query params: ids[])
PATCH  /api/v1/suppliers/:id/notes        — Update supplier notes
```

#### Data Sources

```
GET    /api/v1/data-sources               — List connected sources
POST   /api/v1/data-sources               — Add new connection
GET    /api/v1/data-sources/:id           — Source details
PATCH  /api/v1/data-sources/:id           — Update source config
DELETE /api/v1/data-sources/:id           — Disconnect source
POST   /api/v1/data-sources/:id/sync      — Trigger manual sync
GET    /api/v1/data-sources/:id/history   — Sync history
POST   /api/v1/data-sources/upload        — Upload spreadsheet (multipart)
GET    /api/v1/data-sources/upload/:id/preview — Preview uploaded data (first 10 rows)
POST   /api/v1/data-sources/upload/:id/confirm — Confirm upload with column mapping
```

#### Settings

```
GET    /api/v1/settings/workflows         — List approval workflows
POST   /api/v1/settings/workflows         — Create workflow
PATCH  /api/v1/settings/workflows/:id     — Update workflow
DELETE /api/v1/settings/workflows/:id     — Delete workflow
GET    /api/v1/settings/notifications     — Get notification preferences
PATCH  /api/v1/settings/notifications     — Update notification preferences
GET    /api/v1/settings/agent             — Get agent configuration
PATCH  /api/v1/settings/agent             — Update agent configuration (admin)
GET    /api/v1/settings/api-keys          — List API keys
POST   /api/v1/settings/api-keys          — Create API key
DELETE /api/v1/settings/api-keys/:id      — Revoke API key
GET    /api/v1/settings/compliance        — Get compliance status
PATCH  /api/v1/settings/compliance        — Update compliance settings (admin)
GET    /api/v1/settings/webhooks          — List webhook endpoints
POST   /api/v1/settings/webhooks          — Create webhook endpoint
PATCH  /api/v1/settings/webhooks/:id      — Update webhook endpoint
DELETE /api/v1/settings/webhooks/:id      — Delete webhook endpoint
POST   /api/v1/settings/webhooks/:id/test — Send test event to endpoint
GET    /api/v1/settings/webhooks/:id/deliveries — Webhook delivery log
POST   /api/v1/settings/export            — Request full data export (GDPR)
DELETE /api/v1/org                        — Request org deletion (admin, soft-delete)
```

#### Copilot

```
POST   /api/v1/copilot/query              — Send message, get streaming response
GET    /api/v1/copilot/conversations      — List conversations
GET    /api/v1/copilot/conversations/:id  — Get conversation with messages
POST   /api/v1/copilot/conversations      — Create new conversation
DELETE /api/v1/copilot/conversations/:id  — Delete conversation
PATCH  /api/v1/copilot/conversations/:id/pin — Pin/unpin conversation
GET    /api/v1/copilot/suggestions        — Get context-aware suggested prompts
```

#### Notifications

```
GET    /api/v1/notifications              — List notifications (paginated)
PATCH  /api/v1/notifications/:id/read     — Mark notification as read
POST   /api/v1/notifications/read-all     — Mark all as read
```

#### Search

```
GET    /api/v1/search?q=...               — Global search across all entities
```

---

## 7. Agent Architecture

The agent is the core of Kaha.ai. It is not a chatbot wrapper — it is a task-oriented AI system with access to tools, data, and external services.

### 7.1 Agent Orchestrator

The orchestrator is a **plan-and-execute loop** that decomposes complex tasks into steps, executes them using tools, and maintains state throughout.

```python
# Simplified orchestrator loop (pseudocode)

class AgentOrchestrator:
    def __init__(self, llm: LLMRouter, tools: ToolRegistry, org_id: str):
        self.llm = llm
        self.tools = tools
        self.org_id = org_id

    async def execute(self, task: AgentTask) -> AgentResult:
        # 1. Build system prompt with org context
        system_prompt = build_system_prompt(self.org_id, task.type)

        # 2. Plan-and-execute loop
        messages = [{"role": "user", "content": task.input_params}]
        max_iterations = 20  # safety limit

        for i in range(max_iterations):
            # 3. Call LLM with tool definitions
            response = await self.llm.chat(
                messages=messages,
                tools=self.tools.get_definitions(task.type),
                system=system_prompt
            )

            # 4. If LLM returns tool calls, execute them
            if response.tool_calls:
                for tool_call in response.tool_calls:
                    result = await self.tools.execute(
                        tool_call.name,
                        tool_call.arguments,
                        org_id=self.org_id
                    )
                    messages.append(tool_result_message(tool_call, result))

                    # Update task progress
                    await update_task_progress(task.id, i / max_iterations)

            # 5. If LLM returns final text (no tool calls), we're done
            else:
                return AgentResult(
                    output=response.content,
                    tokens_used=response.usage.total_tokens
                )

        raise AgentTimeoutError(f"Agent exceeded {max_iterations} iterations")
```

### 7.2 LLM Router

The LLM Router abstracts across providers so the system can switch models without changing application code.

```
┌─────────────────────────────────────────────────────────────┐
│                       LLM ROUTER                            │
│                                                             │
│  Input: messages + tools + config                           │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │  Task-based  │  │  Cost-based   │  │  Fallback        │   │
│  │  routing     │  │  routing      │  │  chain           │   │
│  │              │  │               │  │                  │   │
│  │  Report gen  │  │  High-value   │  │  Claude →        │   │
│  │  → Claude    │  │  → Claude     │  │  GPT-4o →        │   │
│  │  Opus        │  │  Opus/Sonnet  │  │  Gemini →        │   │
│  │              │  │               │  │  Open source     │   │
│  │  Classify    │  │  Bulk ops     │  │                  │   │
│  │  → Claude    │  │  → Haiku /    │  │  Auto-retry      │   │
│  │  Haiku       │  │  GPT-4o-mini  │  │  on failure      │   │
│  │              │  │               │  │                  │   │
│  │  Copilot     │  │               │  │                  │   │
│  │  → Claude    │  │               │  │                  │   │
│  │  Sonnet      │  │               │  │                  │   │
│  └─────────────┘  └──────────────┘  └──────────────────┘   │
│                                                             │
│  Powered by LiteLLM — single API for all providers          │
│  Logs: model, tokens, cost, latency per call                │
└─────────────────────────────────────────────────────────────┘
```

**Model assignment by task type:**

| Task | Primary Model | Fallback | Rationale |
|---|---|---|---|
| Report generation | Claude Sonnet 4.6 | GPT-4o | Long-form narrative + analysis. Claude excels at structured reports. |
| Document drafting | Claude Sonnet 4.6 | GPT-4o | Renegotiation letters, tenders. Needs professional UK English. |
| Spend classification | Claude Haiku 4.5 | GPT-4o-mini | High volume, low latency needed. Haiku is fast and cheap. |
| Anomaly detection | Claude Sonnet 4.6 | GPT-4o | Needs reasoning about patterns. Medium complexity. |
| Copilot (interactive) | Claude Sonnet 4.6 | GPT-4o | Best balance of speed and quality for conversation. |
| Copilot (complex analysis) | Claude Opus 4.6 | Claude Sonnet 4.6 | Deep multi-step reasoning when Copilot handles complex workflows. |
| Benchmarking narrative | Claude Haiku 4.5 | GPT-4o-mini | Simple templated output. Speed matters more than depth. |

### 7.3 Tool Registry

The agent executes actions through a registry of typed tools. Each tool is a Python function with a schema that the LLM can call.

```
┌─────────────────────────────────────────────────────────────┐
│                      TOOL REGISTRY                          │
│                                                             │
│  DATA QUERY TOOLS (read-only):                              │
│  ├── query_spend          — SQL queries against spend data  │
│  ├── query_suppliers      — Lookup supplier info            │
│  ├── query_contracts      — Contract details + expiry       │
│  ├── query_benchmarks     — Market benchmark data           │
│  ├── query_reports        — Past report summaries           │
│  ├── query_audit_log      — Audit trail entries             │
│  └── calculate_savings    — £ savings calculator            │
│                                                             │
│  ANALYSIS TOOLS:                                            │
│  ├── classify_spend       — ML classification pipeline      │
│  ├── detect_anomalies     — Statistical anomaly detection   │
│  ├── benchmark_category   — Compare category vs. market     │
│  ├── compare_suppliers    — Side-by-side supplier analysis  │
│  └── trend_analysis       — Time-series trend detection     │
│                                                             │
│  GENERATION TOOLS:                                          │
│  ├── generate_report      — Full Spend Intelligence Report  │
│  ├── draft_renegotiation  — Supplier renegotiation letter   │
│  ├── draft_tender         — Procurement-compliant tender    │
│  ├── draft_po             — Purchase order document         │
│  └── generate_summary     — Executive summary for CFO       │
│                                                             │
│  ACTION TOOLS (require human approval):                     │
│  ├── create_action        — Add to approval queue           │
│  ├── send_notification    — Notify user                     │
│  └── navigate_user        — Deep-link navigation command    │
│                                                             │
│  SYSTEM TOOLS (admin role required, called via Copilot):     │
│  ├── update_settings      — Modify org/agent settings       │
│  ├── invite_user          — Send user invite                │
│  ├── update_user_role     — Change user role                │
│  ├── trigger_sync         — Manually trigger data sync      │
│  └── update_compliance    — Toggle compliance modules       │
│                                                             │
│  All tools above are MVP (Year 1).                          │
│                                                             │
│  MCP TOOLS (Year 2+):                                       │
│  ├── mcp_request_quote    — Send RFQ to supplier agent      │
│  ├── mcp_negotiate        — Counter-offer in negotiation    │
│  └── mcp_place_order      — Submit PO to supplier agent     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Tool definition example:**

```python
@tool(
    name="query_spend",
    description="Query spend data for the current organisation. Returns aggregated spend by the specified dimension.",
    requires_approval=False
)
async def query_spend(
    dimension: Literal["category", "supplier", "department", "month"],
    period_start: date | None = None,
    period_end: date | None = None,
    category_id: str | None = None,
    supplier_id: str | None = None,
    limit: int = 20,
    org_id: str = Depends(get_org_id)  # injected, never from LLM
) -> SpendQueryResult:
    """Executes a parameterised SQL query — no raw SQL from LLM."""
    ...
```

### 7.4 Human-in-the-Loop Enforcement

The agent **never** executes side-effects without human approval. This is enforced at three levels:

```
Level 1: Tool-level
  └── Tools marked requires_approval=True cannot execute directly.
      They create an action record in the DB with status='pending'.

Level 2: Orchestrator-level
  └── The orchestrator's system prompt explicitly states:
      "You must NEVER execute actions directly. Always use create_action
       to add to the approval queue."

Level 3: Database-level
  └── The agent service's DB role has INSERT-only access to the actions
      table. It cannot UPDATE status to 'approved' — only the web
      service (acting on behalf of a human user) can do that.

Approval flow:
  Agent creates action (status: pending)
    → Notification sent to approvers
    → User reviews in UI (Action Detail / Preview)
    → User clicks "Approve" → web API sets status: approved
    → Agent picks up approved action → executes
    → Audit log entry created
```

### 7.5 Spend Classification Pipeline

```
Raw transaction description
  e.g. "STAPLES UK LTD - PRINTER PAPER A4 500PK x20"
         │
         ▼
┌───────────────────────┐
│  1. TEXT PREPROCESSING │
│  - Lowercase           │
│  - Remove PO/invoice # │
│  - Normalise supplier  │
│    name variants       │
└────────┬──────────────┘
         │
         ▼
┌───────────────────────┐
│  2. EMBEDDING          │
│  sentence-transformers │
│  (all-MiniLM-L6-v2)   │
│  → 384-dim vector      │
└────────┬──────────────┘
         │
         ▼
┌───────────────────────┐
│  3. CLASSIFIER         │
│  scikit-learn          │
│  (Logistic Regression  │
│   or Random Forest)    │
│  trained on labelled   │
│  procurement data      │
│  → UNSPSC category     │
│  → confidence score    │
└────────┬──────────────┘
         │
         ├── confidence ≥ 0.85 → auto-assign category
         │
         ├── confidence 0.5–0.85 → assign + flag for review
         │
         └── confidence < 0.5 → use LLM fallback
                    │
                    ▼
            ┌───────────────┐
            │  LLM FALLBACK │
            │  Claude Haiku  │
            │  "Classify     │
            │  this spend    │
            │  item into     │
            │  UNSPSC"       │
            └───────────────┘
```

The classifier improves over time as:
1. More customer data feeds into the training set
2. Human corrections on flagged items become new training examples
3. Cross-customer patterns emerge (anonymised)

### 7.6 Report Generation Pipeline

```
Trigger: scheduled | user_requested | post-sync
         │
         ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 1: DATA ASSEMBLY                                       │
│  - Pull all spend_records for the reporting period            │
│  - Aggregate by category, supplier, department               │
│  - Join with benchmarks table                                │
│  - Calculate variances, trends, anomalies                    │
│  - Identify expiring contracts                               │
│  → Output: structured JSON blob (all data, no narrative yet) │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 2: RECOMMENDATION RANKING                              │
│  - Score each savings opportunity by:                        │
│    - £ impact (40% weight)                                   │
│    - Ease of implementation (30% weight)                     │
│    - Contract timing — is it expiring soon? (20% weight)     │
│    - Compliance relevance (10% weight)                       │
│  - Rank top 20–30 recommendations                            │
│  → Output: ranked list with scores                           │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 3: NARRATIVE GENERATION (LLM)                          │
│  - System prompt: "You are a senior procurement consultant   │
│    writing for a CFO. Be specific, use £ figures, be         │
│    actionable."                                              │
│  - Input: structured JSON from Steps 1–2                     │
│  - Output:                                                   │
│    - Executive summary (3–5 bullets, plain English)           │
│    - Per-recommendation: finding text, supporting narrative   │
│    - Compliance notes (if public sector)                     │
│  - Model: Claude Sonnet 4.6                                  │
│  → Output: report object with text fields populated          │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 4: DOCUMENT DRAFTING                                   │
│  - For top 5–10 recommendations, draft action documents:     │
│    - Renegotiation letters (from Jinja2 template + LLM)     │
│    - Tender documents (procurement-compliant template)       │
│    - PO consolidation plans                                  │
│  - Each document → action record (status: pending)           │
│  → Output: actions with document_content populated           │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 5: PDF GENERATION + NOTIFICATION                       │
│  - Render report as PDF → upload to S3                       │
│  - Write report + recommendations + actions to DB            │
│  - Send notification: "Your report is ready"                 │
│  - Update agent_tasks status → completed                     │
└──────────────────────────────────────────────────────────────┘
```

---

## 8. Copilot Architecture

The Copilot is a conversational interface backed by the same agent orchestrator, with additional context management and streaming capabilities.

### 8.1 Copilot Request Flow

```
User types: "What did we spend on IT last quarter?"
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│  FRONTEND                                                    │
│  1. Capture user message                                     │
│  2. Attach context: { screen: '/dashboard', entity: null }   │
│  3. POST /api/v1/copilot/query (streaming)                   │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  WEB API                                                     │
│  4. Authenticate user, extract org_id                        │
│  5. Forward to AI Agent Service                              │
│  6. Stream response back via SSE (Server-Sent Events)        │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  COPILOT ENGINE (within AI Agent Service)                    │
│                                                              │
│  7. Build context:                                           │
│     - Conversation history (last 20 messages)                │
│     - Screen context (what page the user is on)              │
│     - Organisation context (sector, compliance, preferences) │
│     - Available data summary (what data sources exist)       │
│                                                              │
│  8. System prompt:                                           │
│     "You are Kaha, a procurement intelligence assistant.     │
│      You have access to [org_name]'s spend data.             │
│      The user is currently on [screen].                      │
│      Respond concisely. Use tools to query data.             │
│      For actions that change state, always create_action     │
│      instead of executing directly."                         │
│                                                              │
│  9. Agent orchestrator loop:                                 │
│     - LLM decides to call query_spend tool                   │
│     - Tool returns: IT spend = £487,200 across 14 suppliers  │
│     - LLM generates narrative + chart data                   │
│     - Streams tokens back as they're generated               │
│                                                              │
│ 10. Response includes:                                       │
│     - Text content (streamed)                                │
│     - Rich components (chart data, table data, action cards) │
│     - Suggested follow-up prompts                            │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Streaming Protocol

The Copilot uses Server-Sent Events (SSE) for real-time streaming of responses.

```
Event stream format:

data: {"type": "text_delta", "content": "Your IT spend "}
data: {"type": "text_delta", "content": "over the last quarter "}
data: {"type": "text_delta", "content": "was £487,200."}
data: {"type": "component", "component": {"type": "chart", "chartType": "bar", "data": [...]}}
data: {"type": "text_delta", "content": "\n\nTop 3 suppliers:\n"}
data: {"type": "component", "component": {"type": "table", "columns": [...], "rows": [...]}}
data: {"type": "text_delta", "content": "\nWant me to investigate pricing?"}
data: {"type": "suggestions", "prompts": ["Yes, investigate TechCorp", "Show me the trend", "Compare to last year"]}
data: {"type": "done", "tokens_used": 1247, "message_id": "msg_abc123"}
```

### 8.3 Rich Response Components

The Copilot renders structured components alongside text. Each component type has a typed schema:

```typescript
type CopilotComponent =
  | { type: 'chart'; chartType: 'bar' | 'line' | 'pie' | 'treemap'; data: ChartData; title?: string }
  | { type: 'table'; columns: Column[]; rows: Row[]; sortable?: boolean }
  | { type: 'action_card'; actionId: string; title: string; status: 'pending' | 'running' | 'complete'; previewUrl?: string }
  | { type: 'document_preview'; content: string; editable: boolean; actionId?: string }
  | { type: 'quick_actions'; actions: { label: string; action: string; url?: string }[] }
  | { type: 'progress'; taskId: string; progress: number; message: string }
  | { type: 'navigation'; url: string; label: string }
  | { type: 'citation'; source: string; entityType: string; entityId: string }
  | { type: 'confirmation'; message: string; confirmLabel: string; cancelLabel: string; actionPayload: object }
```

### 8.4 Context Injection

The Copilot is context-aware. Before every LLM call, the system injects relevant context based on where the user is:

```python
def build_copilot_context(org_id: str, user: User, screen_context: dict) -> str:
    context_parts = []

    # Organisation context (always included)
    org = get_org(org_id)
    context_parts.append(f"Organisation: {org.name} ({org.sector})")
    context_parts.append(f"Data sources: {', '.join(get_source_names(org_id))}")
    context_parts.append(f"Compliance: {', '.join(org.compliance_modules)}")

    # Screen-specific context
    screen = screen_context.get("screen", "")
    entity_id = screen_context.get("entity_id")

    if screen.startswith("/suppliers/") and entity_id:
        supplier = get_supplier(entity_id)
        context_parts.append(f"User is viewing supplier: {supplier.name}")
        context_parts.append(f"Total spend (12mo): £{supplier.total_spend / 100:,.0f}")

    elif screen.startswith("/reports/") and entity_id:
        report = get_report(entity_id)
        context_parts.append(f"User is viewing report: {report.title}")
        context_parts.append(f"Period: {report.period_start} to {report.period_end}")

    elif screen == "/spend":
        context_parts.append("User is on the Spend Explorer overview page")

    # User context
    context_parts.append(f"User role: {user.role}")
    context_parts.append(f"Preferred response style: {user.copilot_personality}")

    return "\n".join(context_parts)
```

---

## 9. Integration Architecture

### 9.1 ERP Connectors

Each ERP integration follows a standard connector interface:

```python
class ERPConnector(ABC):
    """Base class for all ERP/finance system connectors."""

    @abstractmethod
    async def authenticate(self, config: dict) -> AuthResult:
        """Establish connection (OAuth, API key, etc.)"""

    @abstractmethod
    async def fetch_transactions(
        self, since: datetime | None = None
    ) -> list[RawTransaction]:
        """Pull transactions/invoices since last sync."""

    @abstractmethod
    async def fetch_suppliers(self) -> list[RawSupplier]:
        """Pull supplier/vendor master data."""

    @abstractmethod
    async def fetch_purchase_orders(
        self, since: datetime | None = None
    ) -> list[RawPurchaseOrder]:
        """Pull PO data."""

    @abstractmethod
    def get_auth_type(self) -> Literal["oauth2", "api_key", "basic"]:
        """Return authentication method."""
```

**Connector implementations:**

| System | Auth Method | Data Available | Sync Method |
|---|---|---|---|
| Xero | OAuth 2.0 | Invoices, contacts, POs, bank transactions | Webhook (push) + polling |
| QuickBooks Online | OAuth 2.0 | Bills, vendors, POs, expenses | Webhook + polling |
| SAP S/4HANA | OAuth 2.0 / API key | Purchase orders, invoices, vendors, materials | OData API polling |
| Oracle ERP Cloud | OAuth 2.0 | POs, invoices, suppliers, receipts | REST API polling |
| Unit4 | API key | POs, invoices, suppliers | REST API polling |
| Spreadsheet | N/A (file upload) | User-defined columns | One-time import |

### 9.2 Spreadsheet Import Pipeline

```
User uploads file (CSV / XLSX)
         │
         ▼
┌───────────────────┐
│  1. PARSE         │  Read file → extract headers + rows
│                   │  Detect delimiter, encoding, date formats
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  2. PREVIEW       │  Return first 10 rows to frontend
│                   │  Show column names + sample data
└────────┬──────────┘
         │  User maps columns to schema
         ▼
┌───────────────────┐
│  3. VALIDATE      │  Check required fields (amount, date, description)
│                   │  Validate data types, flag errors
│                   │  Return validation report to user
└────────┬──────────┘
         │  User confirms
         ▼
┌───────────────────┐
│  4. IMPORT        │  Apply column mapping
│                   │  Run through standard ETL → classify → load
│                   │  Store original file in S3 for audit
└───────────────────┘
```

### 9.3 MCP Protocol Layer (Year 2+)

Kaha.ai implements MCP for agent-to-agent procurement communication. The architecture is designed now, built in Year 2.

```
KAHA.AI (Buyer Side)                     SUPPLIER SYSTEM
┌─────────────────────┐                 ┌─────────────────────┐
│                     │                 │                     │
│  Agent Orchestrator │                 │  Supplier Agent     │
│       │             │                 │       │             │
│       ▼             │                 │       ▼             │
│  ┌──────────────┐   │    MCP/HTTPS    │  ┌──────────────┐   │
│  │  MCP Client  │◄──┼────────────────►│  │  MCP Server  │   │
│  │              │   │   OAuth 2.1     │  │              │   │
│  │  Tools:      │   │   JSON-RPC      │  │  Tools:      │   │
│  │  - rfq/send  │   │                 │  │  - rfq/recv  │   │
│  │  - quote/get │   │                 │  │  - quote/send│   │
│  │  - po/send   │   │                 │  │  - po/recv   │   │
│  │  - negotiate │   │                 │  │  - negotiate │   │
│  └──────────────┘   │                 │  └──────────────┘   │
│                     │                 │                     │
└─────────────────────┘                 └─────────────────────┘

MCP message flow (quote request):
  1. Kaha agent calls mcp_request_quote tool
  2. MCP Client serialises request as JSON-RPC
  3. HTTPS POST to supplier's MCP endpoint
  4. Supplier's MCP Server deserialises, routes to handler
  5. Supplier agent (or auto-responder) generates quote
  6. Response sent back via MCP
  7. Kaha agent receives quote, adds to comparison matrix
  8. All exchanges logged in audit_log
```

### 9.4 OAuth 2.0 Flow (ERP Connections)

```
User clicks "Connect Xero" in UI
         │
         ▼
┌───────────────────────────────────────────────────────────┐
│  1. Frontend redirects to:                                 │
│     /api/v1/data-sources/oauth/xero/authorize              │
│                                                            │
│  2. Backend generates state token, stores in Redis         │
│     Redirects to Xero auth URL with:                       │
│     - client_id                                            │
│     - redirect_uri = /api/v1/data-sources/oauth/callback   │
│     - scope = accounting.transactions.read                 │
│     - state = <random token>                               │
│                                                            │
│  3. User authenticates with Xero, grants access            │
│                                                            │
│  4. Xero redirects back to callback URL with code + state  │
│                                                            │
│  5. Backend validates state, exchanges code for tokens      │
│     - access_token (short-lived)                           │
│     - refresh_token (long-lived, encrypted at rest)         │
│                                                            │
│  6. Tokens encrypted with AES-256-GCM, stored in           │
│     data_sources.config (JSONB, encrypted)                  │
│                                                            │
│  7. Initial sync triggered automatically                    │
│                                                            │
│  8. Refresh token rotation handled automatically by         │
│     the sync scheduler (before expiry)                     │
└───────────────────────────────────────────────────────────┘
```

---

## 10. Authentication & Multi-Tenancy

### 10.1 Auth Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   AUTH FLOW                               │
│                                                          │
│  1. Org Resolution                                       │
│     User enters slug/email → API resolves to org_id      │
│                                                          │
│  2. Authentication                                       │
│     ├── Email/Password → Supabase Auth signInWithPassword │
│     ├── Google SSO → Supabase Auth signInWithOAuth        │
│     └── Microsoft SSO → Supabase Auth signInWithOAuth     │
│                                                          │
│  3. MFA Challenge                                        │
│     Supabase Auth MFA (TOTP) — mandatory for all users   │
│                                                          │
│  4. JWT Issued                                           │
│     Custom claims added via Supabase Auth hook:           │
│     {                                                    │
│       "sub": "user-uuid",                                │
│       "org_id": "org-uuid",                              │
│       "role": "admin",                                   │
│       "org_slug": "nhs-trust-x"                          │
│     }                                                    │
│                                                          │
│  5. Session Management                                   │
│     - Access token: 1 hour expiry                        │
│     - Refresh token: 7 days expiry                       │
│     - Stored in httpOnly secure cookie                   │
│     - Supabase handles rotation                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 10.2 RBAC Model

| Permission | Admin | Approver | Viewer | Auditor |
|---|---|---|---|---|
| View dashboard | Yes | Yes | Yes | Yes |
| View reports | Yes | Yes | Yes | Yes |
| View spend data | Yes | Yes | Yes | Yes |
| View audit trail | Yes | No | No | Yes |
| Approve actions | Yes | Yes | No | No |
| Dismiss actions | Yes | Yes | No | No |
| Edit action documents | Yes | Yes | No | No |
| Use Copilot (read queries) | Yes | Yes | Yes | Yes |
| Use Copilot (action triggers) | Yes | Yes | No | No |
| Manage users | Yes | No | No | No |
| Update org settings | Yes | No | No | No |
| Configure agent | Yes | No | No | No |
| Manage data sources | Yes | No | No | No |
| Configure workflows | Yes | No | No | No |
| Export data | Yes | Yes | No | Yes |

RBAC is enforced at two levels:
1. **API middleware** — checks `role` from JWT before processing the request
2. **Database RLS** — policies can incorporate role checks for fine-grained access

### 10.3 Multi-Org User Support

A single email can belong to multiple organisations. When this is detected:
1. `resolve-org` API returns `multi_org: true` with list of orgs
2. Frontend shows Multi-Org Picker (Screen 1.3)
3. User selects org → JWT is issued for that specific org
4. Switching orgs = new auth session (new JWT with different `org_id`)

### 10.4 Subdomain Routing

```
Cloudflare DNS: *.kaha.ai → Vercel

Vercel middleware (edge):
  1. Extract subdomain from Host header
     e.g., "nhs-trust-x.kaha.ai" → slug = "nhs-trust-x"
  2. If slug == "www" or no slug → serve login page (org gate)
  3. If slug == "suppliers" → serve Supplier Portal app
  4. If slug == "admin" → serve Admin Panel app
  5. Otherwise → serve main app, pre-populate org context from slug
```

---

## 11. Security Architecture

### 11.1 Encryption

| Layer | Method | Details |
|---|---|---|
| In transit | TLS 1.3 | All HTTP traffic via Cloudflare SSL. No HTTP allowed. |
| At rest (DB) | AES-256 | Supabase encrypts all data at rest on managed PostgreSQL. |
| At rest (S3) | AES-256-SSE | AWS S3 server-side encryption for all stored documents. |
| Sensitive fields | AES-256-GCM (application-level) | OAuth tokens, API keys encrypted before DB storage. Encryption key in environment variable, not in DB. |
| Backups | Encrypted | Supabase PITR backups are encrypted. |

### 11.2 DSPT Compliance (NHS)

The Data Security and Protection Toolkit is mandatory for any supplier handling NHS data. Kaha.ai addresses each of the 10 NDG standards:

| NDG Standard | How Kaha.ai Complies |
|---|---|
| 1. Personal confidentiality | Spend data does not contain patient data. Privacy policy in place. |
| 2. Staff responsibilities | RBAC enforced. All users must complete onboarding. Role-specific permissions. |
| 3. Training | Admin can track user access via audit log. Training completion tracked externally (Year 1). |
| 4. Managing access | RBAC with 4 roles. 2FA mandatory. Session expiry. Deactivation on leave. |
| 5. Process reviews | Audit trail is immutable and exportable. Quarterly review process documented. |
| 6. Responding to incidents | Incident response plan documented. Sentry alerts for errors. 72-hour GDPR breach notification process. |
| 7. Continuity planning | Supabase PITR. Multi-AZ database. Vercel global CDN. Documented recovery procedures. |
| 8. Unsupported systems | All dependencies are actively maintained. Automated dependency updates via Dependabot. |
| 9. IT protection | E2E encryption. Rate limiting. Input validation. OWASP Top 10 addressed. Pen testing scheduled Q2. |
| 10. Accountable suppliers | All sub-processors documented. DPA in place with Supabase, AWS, Vercel, Anthropic. UK data residency. |

### 11.3 Audit Logging

Every significant action is logged to the immutable `audit_log` table:

```
Events logged:
├── Authentication
│   ├── user_login
│   ├── user_logout
│   ├── login_failed
│   ├── password_reset
│   └── 2fa_setup
├── Actions
│   ├── action_created (by agent)
│   ├── action_approved (by user)
│   ├── action_dismissed (by user)
│   ├── action_edited (by user)
│   └── action_executed (by agent)
├── Data
│   ├── data_source_connected
│   ├── data_source_disconnected
│   ├── sync_started
│   ├── sync_completed
│   ├── sync_failed
│   └── spreadsheet_uploaded
├── Reports
│   ├── report_generated
│   ├── report_viewed
│   ├── report_shared
│   └── report_downloaded
├── Admin
│   ├── user_invited
│   ├── user_deactivated
│   ├── role_changed
│   ├── settings_updated
│   └── workflow_modified
└── Agent
    ├── agent_task_started
    ├── agent_task_completed
    ├── agent_task_failed
    ├── copilot_query
    └── anomaly_detected
```

**Retention**: Audit logs are retained for 7 years (public sector compliance requirement). Archived to cold storage (S3 Glacier) after 1 year.

### 11.4 Agent Sandboxing

The AI agent service runs in a restricted environment:

```
Agent Service Security Constraints:
├── Network: Can only reach
│   ├── Supabase (database)
│   ├── Redis (task queue)
│   ├── LLM APIs (Claude, OpenAI, Google)
│   ├── ERP APIs (Xero, SAP, etc.)
│   └── S3 (document storage)
│   Cannot reach: arbitrary internet URLs, internal admin services
│
├── Database: Limited role
│   ├── SELECT on all tenant-scoped tables (via RLS)
│   ├── INSERT on: agent_tasks, recommendations, actions, audit_log, copilot_messages
│   ├── UPDATE on: agent_tasks (own tasks only), spend_records (classification fields only)
│   └── CANNOT: UPDATE actions.status to 'approved', DELETE anything, access other tenants
│
├── Execution: No shell access
│   ├── No subprocess calls
│   ├── No file system writes (except /tmp for temp processing)
│   └── No dynamic code execution (no eval/exec)
│
└── Cost: Hard limits
    ├── Max tokens per task: 100,000 (configurable per task type)
    ├── Max tasks per org per hour: 50
    └── Max concurrent tasks per org: 5
```

---

## 12. Event Architecture

### 12.1 Async Task Queue

Background jobs are processed via Celery with Redis as the broker.

```
┌────────────────────────────────────────────────────────┐
│                   TASK QUEUE                            │
│                                                        │
│  Priority Queues:                                      │
│  ├── HIGH    — copilot queries (user waiting)          │
│  ├── MEDIUM  — report generation, document drafting    │
│  └── LOW     — scheduled syncs, anomaly detection,     │
│               classification batch jobs                │
│                                                        │
│  Task Types:                                           │
│  ├── classify_spend_batch    (LOW, up to 30 min)       │
│  ├── run_benchmarks          (LOW, up to 10 min)       │
│  ├── generate_report         (MEDIUM, up to 5 min)     │
│  ├── draft_document          (MEDIUM, up to 2 min)     │
│  ├── sync_erp_data           (LOW, up to 15 min)       │
│  ├── detect_anomalies        (LOW, up to 5 min)        │
│  ├── process_copilot_query   (HIGH, up to 30 sec)      │
│  └── send_notification       (HIGH, up to 5 sec)       │
│                                                        │
│  Workers:                                              │
│  ├── 2 workers for HIGH queue (always running)         │
│  ├── 2 workers for MEDIUM queue                        │
│  └── 1 worker for LOW queue                            │
│  (Year 1 config — scales with customer count)          │
│                                                        │
│  Retry Policy:                                         │
│  ├── LLM calls: 3 retries with exponential backoff     │
│  ├── ERP syncs: 3 retries, then mark as failed         │
│  └── Notifications: 2 retries, then drop               │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### 12.2 Real-Time Updates

Supabase Realtime provides WebSocket subscriptions for live UI updates:

```typescript
// Frontend subscription examples

// 1. Agent activity feed (Year 2 feature, but architecture ready)
supabase
  .channel('agent-tasks')
  .on('postgres_changes', {
    event: '*',
    schema: 'public',
    table: 'agent_tasks',
    filter: `org_id=eq.${orgId}`
  }, (payload) => {
    updateAgentFeed(payload)
  })
  .subscribe()

// 2. New notifications
supabase
  .channel('notifications')
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'notifications',
    filter: `user_id=eq.${userId}`
  }, (payload) => {
    showNotificationToast(payload.new)
    incrementNotificationCount()
  })
  .subscribe()

// 3. Action status changes (approval queue updates)
supabase
  .channel('actions')
  .on('postgres_changes', {
    event: 'UPDATE',
    schema: 'public',
    table: 'actions',
    filter: `org_id=eq.${orgId}`
  }, (payload) => {
    updateActionStatus(payload.new)
  })
  .subscribe()
```

### 12.3 Scheduled Jobs

```
┌──────────────────────────────────────────────────────────┐
│                 SCHEDULED JOBS (Celery Beat)              │
│                                                          │
│  Every 1 hour:                                           │
│  └── Sync ERP data (for orgs with hourly sync enabled)   │
│                                                          │
│  Every 6 hours:                                          │
│  └── Run anomaly detection on recent transactions        │
│                                                          │
│  Every 24 hours (02:00 UTC):                             │
│  ├── Sync ERP data (for orgs with daily sync)            │
│  ├── Check contract expiry (30/60/90 day warnings)       │
│  ├── Refresh OAuth tokens nearing expiry                 │
│  └── Clean up expired temp files in /tmp and S3          │
│                                                          │
│  Monthly (1st of month, 03:00 UTC):                      │
│  ├── Generate scheduled reports (for orgs with monthly)  │
│  └── Aggregate usage stats for billing                   │
│                                                          │
│  Quarterly (1st of quarter, 03:00 UTC):                  │
│  └── Generate scheduled reports (for orgs with quarterly)│
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 12.4 Email Notifications

```
Trigger                        → Email Template                → Recipient
────────────────────────────────────────────────────────────────────────────
Report ready                   → "Your Q4 report is ready"     → All users (per prefs)
Action pending approval        → "7 actions awaiting review"   → Approvers + Admins
Contract expiring (30 days)    → "3 contracts expiring soon"   → Admins
Anomaly detected (high sev)    → "Price spike detected"        → Admins
Data sync failed               → "Xero sync failed"           → Admins
User invited                   → "You've been invited"         → Invited user
Password reset                 → "Reset your password"         → Requesting user
Weekly digest (if enabled)     → "Weekly procurement summary"  → Users (per prefs)
```

All emails sent via Resend API. Templates are React Email components (co-located in the Next.js project).

---

## 13. Observability

### 13.1 Logging

```
Application logs:
├── Web Service → Vercel runtime logs (structured JSON)
├── AI Agent Service → Railway logs (structured JSON)
├── Database → Supabase query logs (slow query detection)
└── All services use structured logging:
    {
      "timestamp": "2026-02-24T14:32:05Z",
      "level": "info",
      "service": "agent",
      "org_id": "org-uuid",
      "task_id": "task-uuid",
      "message": "Report generation completed",
      "duration_ms": 34500,
      "tokens_used": 8432
    }
```

### 13.2 Monitoring & Alerting

| Metric | Tool | Alert Threshold |
|---|---|---|
| Error rate (5xx) | Sentry | > 1% of requests |
| API latency (p95) | Vercel Analytics | > 2 seconds |
| Agent task failure rate | Custom (DB query) | > 10% of tasks |
| Database connections | Supabase Dashboard | > 80% of pool |
| LLM API errors | LiteLLM logging | > 5% of calls |
| Queue depth | Redis monitoring | > 100 pending tasks |
| Disk/storage usage | Supabase Dashboard | > 80% capacity |
| Token spend (daily) | Custom (DB aggregate) | > $50/day (Year 1) |

Alerts delivered via: Sentry email + (Year 2) Slack/PagerDuty integration.

### 13.3 LLM Cost Tracking

Every LLM call is logged with cost data:

```sql
-- Tracked in agent_tasks table: tokens_used, cost_usd
-- Aggregate queries for cost monitoring:

-- Daily cost by org
SELECT org_id, DATE(created_at), SUM(cost_usd)
FROM agent_tasks
GROUP BY org_id, DATE(created_at);

-- Cost by task type
SELECT type, AVG(cost_usd), SUM(cost_usd)
FROM agent_tasks
WHERE created_at > now() - interval '30 days'
GROUP BY type;
```

---

## 14. Performance & Scaling

### 14.1 Year 1 Performance Targets

| Metric | Target | Notes |
|---|---|---|
| Page load (TTFB) | < 200ms | Vercel edge caching + ISR |
| API response (CRUD) | < 300ms | Supabase direct queries |
| Copilot first token | < 1 second | Streaming SSE, LLM latency |
| Report generation | < 5 minutes | Background task, user notified |
| ERP sync (daily) | < 15 minutes | Per org, depends on data volume |
| Spend classification | < 10ms per record | ML model inference (batch) |
| Concurrent users | 50 | 3 orgs × ~15 users each |

### 14.2 Scaling Strategy (Year 2+)

```
3 customers                    16 customers                   45+ customers
(Year 1)                       (Year 2)                       (Year 3)
─────────────────────────────────────────────────────────────────────────────

Supabase Pro                   Supabase Pro                   Supabase Team
(shared infra)                 (may need dedicated compute)   (dedicated compute,
                                                               read replicas)

Railway 1 instance             Railway 2-3 instances          Railway/AWS ECS
(scales to zero)               (always-on, load balanced)     (auto-scaling group)

Upstash Redis                  Upstash Pro                    AWS ElastiCache
(serverless)                   (dedicated)                    (dedicated, larger)

1 Celery worker                3-5 Celery workers             Auto-scaling workers
                                                              (based on queue depth)

Vercel Pro                     Vercel Pro                     Vercel Enterprise
                                                              (or self-hosted on AWS)
```

### 14.3 Database Optimisation

```
Indexes: All 14 performance-critical indices are defined in Section 5.3.

Partitioning (Year 2+ when data grows):
├── spend_records: PARTITION BY RANGE (transaction_date)  — monthly partitions
└── audit_log: PARTITION BY RANGE (created_at)            — monthly partitions

Materialised views (for dashboard performance):
├── mv_org_spend_summary      — pre-aggregated KPIs per org
├── mv_category_benchmarks    — category vs. benchmark per org
└── mv_supplier_rankings      — supplier spend rankings per org
   (refreshed every 6 hours or after sync)
```

---

## 15. Testing Strategy

### 15.1 Test Pyramid

```
                    ┌───────────┐
                    │   E2E     │  Playwright — critical user flows
                    │  (few)    │  Login → report → approve → audit
                    ├───────────┤
                    │Integration│  API + DB tests (pytest + httpx)
                    │ (medium)  │  Agent tool execution, ERP connectors
                    ├───────────┤
                    │   Unit    │  Pure functions, ML pipeline, utils
                    │  (many)   │  Vitest (frontend), pytest (agent)
                    └───────────┘
```

### 15.2 Key Test Suites

| Suite | What It Tests | Tool | When |
|---|---|---|---|
| Frontend unit | Components, hooks, utilities | Vitest + React Testing Library | Every PR |
| API integration | Endpoint responses, auth, RBAC | pytest + httpx | Every PR |
| Agent tools | Tool execution, data queries | pytest | Every PR |
| Classification ML | Accuracy on labelled test set | pytest + sklearn metrics | Weekly + before deploys |
| Report generation | LLM output quality (spot-check) | pytest + manual review | Before major deploys |
| E2E critical paths | Login, report view, approve action | Playwright | Nightly + before deploys |
| Security | OWASP checks, auth bypass attempts | Manual + (Year 2) automated scanner | Monthly |

---

## 16. Year 2/3 Technical Roadmap

### 16.1 Year 2 — New Services & Features

```
Q5–Q6:
├── MCP Server Implementation
│   ├── Implement MCP JSON-RPC server for incoming supplier queries
│   ├── Tool definitions: rfq/receive, quote/send, po/receive
│   ├── OAuth 2.1 auth flow for supplier connections
│   └── Supplier portal frontend (suppliers.kaha.ai — separate Next.js app)
│
├── Agent Activity Monitor
│   ├── Real-time Supabase Realtime subscriptions (already architected)
│   ├── Frontend: /agent-activity route with live feed
│   └── Task detail view with reasoning chain display
│
├── Copilot Enhancements
│   ├── Shared conversations (link sharing, read-only)
│   ├── Scheduled prompts (Celery Beat tasks per user)
│   ├── Export chat to PDF
│   └── Voice input (Web Speech API → text → standard copilot flow)

Q7–Q8:
├── Admin Super-Panel
│   ├── Separate Next.js app (admin.kaha.ai)
│   ├── Direct DB access (bypasses tenant RLS, admin role)
│   ├── System health monitoring dashboard
│   └── Customer management + impersonation (audit logged)
│
├── Saved Views & Custom Reports
│   ├── Saved filter presets stored in DB
│   ├── Custom report builder (section toggles, scheduled generation)
│   └── Email delivery of scheduled reports
│
├── Notifications Centre (full-page)
│   ├── Expanded notification UI with tabs and filtering
│   └── Email digest preview and scheduling
│
├── Cross-Org Benchmarking (data pipeline)
│   ├── Anonymised spend aggregation pipeline
│   ├── Peer group matching (sector + size)
│   ├── Separate benchmarks_aggregate table (no org attribution)
│   └── Opt-in/opt-out controls per org
```

### 16.2 Year 3 — GCC & Localisation

```
Q9–Q10:
├── Arabic / RTL Localisation
│   ├── next-intl for i18n framework
│   ├── RTL CSS via Tailwind dir="rtl" utilities
│   ├── Arabic translation files (UI labels, system messages)
│   ├── LLM prompt templates in Arabic for report/document generation
│   └── Hijri calendar support (optional display alongside Gregorian)
│
├── GCC Compliance Module
│   ├── Saudi PDPL compliance checks in audit trail
│   ├── UAE data residency (deploy to AWS me-south-1 Bahrain)
│   ├── VAT handling (5% UAE/Saudi)
│   └── GCC supplier verification integration
│
├── Cross-Org Benchmarking (frontend)
│   ├── /benchmarks route with efficiency score, peer comparison
│   ├── Category drill-down with distribution histograms
│   └── Benchmarking settings (opt-in controls)
│
├── Infrastructure Scaling
│   ├── Move AI service from Railway to AWS ECS (eu-west-2)
│   ├── Add read replica for Supabase PostgreSQL
│   ├── Implement database partitioning on spend_records
│   └── Add CDN caching for generated PDF reports
```

---

## 17. Deployment & Environment Strategy

### 17.1 Environments

| Environment | Purpose | Database | URL |
|---|---|---|---|
| Local | Development | Local Supabase (Docker) | localhost:3000 |
| Preview | PR review | Supabase branch database | pr-123.kaha.ai |
| Staging | Pre-production testing | Staging Supabase project | staging.kaha.ai |
| Production | Live customers | Production Supabase (eu-west-2) | *.kaha.ai |

### 17.2 CI/CD Pipeline

```
Developer pushes to feature branch
         │
         ▼
┌─────────────────────────┐
│  GitHub Actions          │
│  ├── Lint (ESLint,       │
│  │   Ruff, Prettier)     │
│  ├── Type check (tsc)    │
│  ├── Unit tests          │
│  │   (Vitest + pytest)   │
│  ├── Build check         │
│  └── Security audit      │
│      (npm audit, pip     │
│       audit)             │
└────────┬────────────────┘
         │ all pass
         ▼
┌─────────────────────────┐
│  Vercel Preview Deploy   │
│  (auto on every PR)      │
│  + Railway Preview       │
│  (agent service)         │
└────────┬────────────────┘
         │ PR merged to main
         ▼
┌─────────────────────────┐
│  Production Deploy       │
│  ├── Vercel auto-deploy  │
│  ├── Railway auto-deploy │
│  ├── DB migrations       │
│  │   (via Supabase CLI)  │
│  └── Smoke tests (E2E    │
│      against production) │
└─────────────────────────┘
```

### 17.3 Database Migrations

```
Managed via Supabase CLI:

supabase migration new <name>     — create new migration
supabase db push                  — apply to remote (staging/prod)
supabase db reset                 — reset local DB
supabase db diff                  — generate migration from schema changes

Migration naming: YYYYMMDDHHMMSS_description.sql
Example: 20260224143000_add_copilot_tables.sql

Rules:
- Migrations are forward-only (no rollback files — write compensating migrations)
- Always test on staging before production
- Never modify a migration that has been applied to production
- Use transactions for multi-statement migrations
```

---

## 18. Repository Structure

```
kaha-ai/
├── apps/
│   ├── web/                          # Next.js frontend + API routes
│   │   ├── app/                      # App Router pages
│   │   │   ├── (auth)/               # Auth pages (no sidebar)
│   │   │   │   ├── page.tsx          # / — Org Login Gate
│   │   │   │   ├── login/
│   │   │   │   ├── register/
│   │   │   │   └── ...
│   │   │   ├── (app)/                # Authenticated pages (sidebar)
│   │   │   │   ├── dashboard/
│   │   │   │   ├── reports/
│   │   │   │   ├── spend/
│   │   │   │   ├── actions/
│   │   │   │   ├── suppliers/
│   │   │   │   ├── data-sources/
│   │   │   │   ├── copilot/
│   │   │   │   ├── settings/
│   │   │   │   └── layout.tsx        # Sidebar + top bar shell
│   │   │   ├── onboarding/
│   │   │   └── api/v1/               # API route handlers
│   │   ├── components/               # React components
│   │   │   ├── ui/                   # shadcn/ui primitives
│   │   │   ├── copilot/              # Copilot panel + full page
│   │   │   ├── charts/               # Recharts/Tremor wrappers
│   │   │   ├── forms/                # Form components
│   │   │   └── layout/               # Sidebar, top bar, shell
│   │   ├── lib/                      # Utilities
│   │   │   ├── supabase/             # Supabase client + helpers
│   │   │   ├── api/                  # API client functions
│   │   │   └── utils/                # Formatting, dates, currency
│   │   ├── hooks/                    # Custom React hooks
│   │   ├── stores/                   # Zustand stores
│   │   ├── types/                    # TypeScript type definitions
│   │   ├── emails/                   # React Email templates
│   │   └── middleware.ts             # Edge middleware (subdomain routing)
│   │
│   └── agent/                        # Python AI Agent Service
│       ├── app/
│       │   ├── main.py               # FastAPI app entry
│       │   ├── api/                   # API endpoints
│       │   │   ├── agent.py           # /api/agent/* routes
│       │   │   └── copilot.py         # Copilot query endpoint
│       │   ├── agent/                 # Agent core
│       │   │   ├── orchestrator.py    # Plan-and-execute loop
│       │   │   ├── llm_router.py      # LiteLLM wrapper
│       │   │   ├── tools/             # Tool implementations
│       │   │   │   ├── query_spend.py
│       │   │   │   ├── query_suppliers.py
│       │   │   │   ├── generate_report.py
│       │   │   │   ├── draft_document.py
│       │   │   │   ├── classify.py
│       │   │   │   ├── benchmark.py
│       │   │   │   ├── anomaly.py
│       │   │   │   └── ...
│       │   │   └── prompts/           # System prompts (Jinja2)
│       │   ├── connectors/            # ERP integrations
│       │   │   ├── base.py            # ERPConnector ABC
│       │   │   ├── xero.py
│       │   │   ├── quickbooks.py
│       │   │   ├── sap.py
│       │   │   ├── oracle.py
│       │   │   ├── unit4.py
│       │   │   └── spreadsheet.py
│       │   ├── ml/                    # ML models
│       │   │   ├── classifier.py      # Spend classification model
│       │   │   ├── embeddings.py      # Sentence transformer
│       │   │   └── models/            # Trained model artifacts
│       │   ├── tasks/                 # Celery task definitions
│       │   │   ├── sync.py
│       │   │   ├── classify.py
│       │   │   ├── report.py
│       │   │   └── scheduled.py
│       │   ├── db.py                  # Database connection (Supabase)
│       │   └── config.py              # Settings (Pydantic BaseSettings)
│       ├── tests/
│       ├── requirements.txt
│       └── Dockerfile
│
├── packages/
│   └── shared/                       # Shared types/schemas (if needed)
│       └── types.ts
│
├── supabase/
│   ├── migrations/                   # SQL migration files
│   ├── seed.sql                      # Dev seed data
│   └── config.toml                   # Supabase project config
│
├── .github/
│   └── workflows/
│       ├── ci.yml                    # Lint + test + build
│       └── deploy.yml                # Production deploy
│
├── turbo.json                        # Turborepo config (monorepo)
├── package.json                      # Root package.json
└── README.md
```

---

## 19. Key Technical Decisions — Rationale

| Decision | Choice | Why | Alternative Considered |
|---|---|---|---|
| Monorepo | Yes (Turborepo) | Frontend + agent in one repo. Shared types. Single CI pipeline. | Separate repos (adds coordination overhead for small team) |
| Database | PostgreSQL via Supabase | Relational data fits procurement domain. RLS for multi-tenancy. Managed service = less ops. UK region. | Firebase (NoSQL, harder for complex queries). Raw AWS RDS (more ops work). |
| AI service language | Python | Best ML/AI ecosystem. LiteLLM, scikit-learn, pandas, sentence-transformers. | Node.js (weaker ML ecosystem) |
| Frontend framework | Next.js 15 | SSR/SSG, API routes, streaming, Vercel deployment. Industry standard. | Remix (less ecosystem), SvelteKit (smaller team familiarity) |
| LLM orchestration | Custom (not LangChain) | LangChain adds abstraction complexity. Our agent loop is simple: call LLM, execute tools, repeat. | LangChain/LangGraph (over-engineered for our use case) |
| Task queue | Celery + Redis | Mature, battle-tested, excellent for Python async jobs. | BullMQ (Node-only), SQS (AWS lock-in), Temporal (over-engineered Year 1) |
| Auth | Supabase Auth | Built-in with DB. MFA, SSO, session management. Free with Supabase. | Auth0 (extra cost), NextAuth.js (less features than Supabase Auth) |
| Real-time | Supabase Realtime | Free with Supabase. Postgres LISTEN/NOTIFY. No extra service. | Socket.io (self-hosted), Pusher (extra cost), Ably (extra cost) |
| Hosting | Vercel + Railway | Both deploy from GitHub. Minimal ops. Vercel for frontend edge perf. Railway for Python backend. | AWS ECS (more ops, better for Year 3 scale) |
| Email | Resend | Modern API, React Email templates, good deliverability, UK GDPR compliant. | AWS SES (cheaper at scale, worse DX), SendGrid (heavier) |
| Server-side PDF | WeasyPrint | Pure Python, renders HTML/CSS to PDF. No headless browser dependency. | Puppeteer (heavier, Node-only), wkhtmltopdf (deprecated), Prince (expensive) |

---

## 20. Tenant Provisioning Flow

When a new organisation is registered (via Screen 1.7 or internal admin), the following operations execute in sequence:

```
Admin clicks "Register Organisation" (screen 1.7, step 4: Confirmation)
         │
         ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 1: CREATE ORG RECORD                                   │
│                                                              │
│  INSERT INTO organisations (name, slug, sector, size, ...)   │
│                                                              │
│  Validation before insert:                                   │
│  • slug is unique (check DB)                                 │
│  • slug is URL-safe (lowercase, hyphens only, 3–32 chars)   │
│  • slug is not reserved (api, app, www, admin, suppliers,    │
│    login, register, status, support, help, docs, blog)       │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 2: CREATE ADMIN USER                                   │
│                                                              │
│  a) Supabase Auth: create user (email, password)             │
│     → returns auth_id (UUID)                                 │
│  b) INSERT INTO users (org_id, email, full_name,             │
│     role='admin', auth_id)                                   │
│  c) Supabase Auth: set custom JWT claims                     │
│     → { org_id, role: 'admin', org_slug }                   │
│  d) Trigger TOTP setup flow (mandatory 2FA)                  │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 3: CONFIGURE SUBDOMAIN                                 │
│                                                              │
│  For MVP (Year 1):                                           │
│  • Wildcard DNS (*.kaha.ai) already points to Vercel         │
│  • No per-tenant DNS action needed — Vercel edge middleware  │
│    resolves the slug from the Host header at runtime         │
│                                                              │
│  For Year 2+ (if custom domains needed):                     │
│  • Cloudflare API: add CNAME record for custom domain        │
│  • Vercel API: add custom domain to project                  │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 4: SEED DEFAULT DATA                                   │
│                                                              │
│  a) Copy global category taxonomy into org-visible scope     │
│     (categories table is global — no seeding needed)         │
│                                                              │
│  b) Create default approval workflow:                        │
│     INSERT INTO approval_workflows (org_id, name, rules)     │
│     → "Default: all actions require admin approval"          │
│     → rules: [{ threshold_pence: 0, approver_role: 'admin' }]│
│                                                              │
│  c) Set default notification preferences for admin user:     │
│     UPDATE users SET notification_prefs = {                  │
│       report_ready: 'both',                                  │
│       action_pending: 'both',                                │
│       contract_expiring: 'email',                            │
│       anomaly_detected: 'both',                              │
│       sync_failed: 'email',                                  │
│       weekly_digest: 'email'                                 │
│     }                                                        │
│                                                              │
│  d) Create default agent configuration:                      │
│     (stored in organisations table — already has defaults:   │
│      agent_autonomy='standard', copilot_settings={...})      │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 5: SEND WELCOME + REDIRECT TO ONBOARDING              │
│                                                              │
│  a) Send welcome email via Resend:                           │
│     "Welcome to Kaha.ai — your workspace is ready at         │
│      [orgname].kaha.ai"                                      │
│                                                              │
│  b) Log to audit_log: 'org_created'                          │
│                                                              │
│  c) Redirect user to /onboarding (step 2.0)                 │
│                                                              │
│  Total provisioning time: < 3 seconds                        │
└──────────────────────────────────────────────────────────────┘
```

**Tenant deprovisioning** (org deletion / GDPR erasure — see Section 24):
- Soft-delete first (set `organisations.status = 'deleted'`, RLS immediately blocks all access)
- Hard-delete after 30-day grace period (admin can undo within 30 days)
- Hard-delete cascades through all org-scoped tables + S3 objects

---

## 21. Server-Side PDF Generation

The agent generates Spend Intelligence Reports as PDFs for download and email. This is separate from the frontend's `@react-pdf/renderer` (which handles one-off client-side exports).

### 21.1 Pipeline

```
Report data (JSON)
  │  (executive summary, recommendations, charts data,
  │   compliance notes, org branding)
  │
  ▼
┌───────────────────────┐
│  1. RENDER HTML        │
│                        │
│  Jinja2 templates:     │
│  • report_base.html    │  ← page layout, header, footer, page numbers
│  • executive_summary   │  ← narrative section
│  • recommendation_card │  ← one per recommendation
│  • chart_embed         │  ← SVG charts (generated via matplotlib)
│  • compliance_section  │  ← DSPT / Procurement Act notes
│  • appendix            │  ← supporting data tables
│                        │
│  CSS: report_style.css │  ← print-optimised, A4 sizing, org colours
│                        │
│  Output: complete HTML │
│  document with inline  │
│  SVG charts and tables │
└────────┬──────────────┘
         │
         ▼
┌───────────────────────┐
│  2. HTML → PDF         │
│                        │
│  WeasyPrint converts   │
│  HTML+CSS to PDF       │
│                        │
│  Features used:        │
│  • @page rules (A4)    │
│  • Page breaks         │
│  • Headers/footers     │
│  • Table of contents   │
│  • Org logo embedding  │
│  • Print colour mode   │
└────────┬──────────────┘
         │
         ▼
┌───────────────────────┐
│  3. UPLOAD TO S3       │
│                        │
│  Path:                 │
│  s3://kaha-documents/  │
│  {org_id}/reports/     │
│  {report_id}.pdf       │
│                        │
│  Metadata:             │
│  • Content-Type:       │
│    application/pdf     │
│  • x-amz-server-side-  │
│    encryption: AES256  │
└────────┬──────────────┘
         │
         ▼
┌───────────────────────┐
│  4. UPDATE DB + NOTIFY │
│                        │
│  UPDATE reports        │
│  SET pdf_url = '...',  │
│      status = 'ready'  │
│                        │
│  INSERT notification   │
│  → "Your report is     │
│     ready to download" │
│                        │
│  Send email (if prefs) │
└───────────────────────┘
```

### 21.2 Chart Rendering for PDF

Charts in PDFs cannot use JavaScript (no Recharts/Tremor). Instead:

```python
# Agent service generates static SVG charts using matplotlib

import matplotlib
matplotlib.use('Agg')  # non-interactive backend
import matplotlib.pyplot as plt
import io

def render_bar_chart(data: list[dict], title: str) -> str:
    """Returns SVG string for embedding in HTML report."""
    fig, ax = plt.subplots(figsize=(8, 4))
    ax.barh(
        [d['label'] for d in data],
        [d['value'] for d in data],
        color='#4F46E5'  # brand indigo
    )
    ax.set_title(title)
    ax.set_xlabel('£')

    buf = io.StringIO()
    fig.savefig(buf, format='svg', bbox_inches='tight')
    plt.close(fig)
    return buf.getvalue()
```

Charts rendered: savings bar chart, spend trend line, category treemap, supplier comparison bars.

### 21.3 Download Flow

```
User clicks "Download PDF" on report page
  │
  ▼
GET /api/v1/reports/:id/pdf
  │
  ▼
API checks: user has access (RLS), report has pdf_url
  │
  ▼
Generate signed S3 URL (expires in 5 minutes)
  │
  ▼
302 redirect to signed URL → browser downloads PDF
```

Signed URLs ensure PDFs are only accessible to authenticated users from the correct org, even though they're stored on S3.

---

## 22. Error Handling Contract

### 22.1 Standard Error Response Format

Every API error returns this envelope:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description of the problem",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ],
    "request_id": "req_abc123def456"
  }
}
```

- `code` — machine-readable error code (see catalogue below)
- `message` — safe to display to the user
- `details` — optional array of field-level errors (for validation)
- `request_id` — unique ID for tracing in logs (included in all responses via header too)

### 22.2 HTTP Status Code Usage

| Status | When Used |
|---|---|
| 200 | Successful read/update |
| 201 | Resource created |
| 204 | Successful delete (no body) |
| 400 | Validation error, malformed request |
| 401 | Not authenticated (missing/expired token) |
| 403 | Authenticated but insufficient role (RBAC denial) |
| 404 | Resource not found (or not in tenant scope — never reveal other tenants exist) |
| 409 | Conflict (e.g. duplicate slug, concurrent edit) |
| 422 | Business logic error (e.g. "Cannot approve own action") |
| 429 | Rate limited |
| 500 | Unexpected server error |
| 503 | Service unavailable (LLM API down, DB unreachable) |

### 22.3 Error Code Catalogue

```
AUTH_ERRORS:
├── AUTH_INVALID_CREDENTIALS     — Wrong email or password
├── AUTH_ACCOUNT_LOCKED          — Too many failed attempts (locked 15 min)
├── AUTH_2FA_REQUIRED            — 2FA code not provided
├── AUTH_2FA_INVALID             — Incorrect TOTP code
├── AUTH_TOKEN_EXPIRED           — Session expired, needs refresh
├── AUTH_ORG_NOT_FOUND           — Slug/email doesn't match any org
├── AUTH_USER_DEACTIVATED        — Account has been deactivated
└── AUTH_INVITE_EXPIRED          — Invite link has expired

PERMISSION_ERRORS:
├── FORBIDDEN_ROLE               — User's role lacks permission
├── FORBIDDEN_TENANT             — Attempting to access another org's data
└── FORBIDDEN_SELF_APPROVE       — Cannot approve own action (if configured)

VALIDATION_ERRORS:
├── VALIDATION_ERROR             — One or more fields invalid (see details[])
├── DUPLICATE_SLUG               — Org slug already taken
├── DUPLICATE_EMAIL              — Email already registered in this org
└── FILE_TOO_LARGE               — Upload exceeds 50MB limit

RESOURCE_ERRORS:
├── NOT_FOUND                    — Resource doesn't exist
├── ALREADY_APPROVED             — Action already approved
├── ALREADY_DISMISSED            — Action already dismissed
└── REPORT_GENERATING            — Report still generating, not ready yet

INTEGRATION_ERRORS:
├── ERP_AUTH_EXPIRED             — OAuth token expired, needs reconnect
├── ERP_SYNC_FAILED              — Data sync failed (see message for details)
├── ERP_RATE_LIMITED             — ERP API rate limit hit, retry later
└── UPLOAD_PARSE_ERROR           — Spreadsheet couldn't be parsed

AGENT_ERRORS:
├── AGENT_TASK_FAILED            — Background task failed
├── AGENT_TIMEOUT                — Task exceeded time limit
├── LLM_UNAVAILABLE              — All LLM providers failed (primary + fallback)
├── LLM_RATE_LIMITED             — LLM API rate limited, retry shortly
└── CLASSIFICATION_LOW_CONFIDENCE — ML classifier unsure, needs human review

SYSTEM_ERRORS:
├── INTERNAL_ERROR               — Unexpected server error (logged to Sentry)
├── SERVICE_UNAVAILABLE          — Dependent service down
└── RATE_LIMITED                  — Too many requests from this tenant/user
```

### 22.4 LLM Failure & Retry Strategy

LLM calls are the most failure-prone external dependency. The retry strategy:

```
┌─────────────────────────────────────────────────────────────┐
│                   LLM RETRY CHAIN                            │
│                                                              │
│  Attempt 1: Primary model (e.g. Claude Sonnet 4.6)          │
│    ├── Success → return                                      │
│    ├── Rate limited (429) → wait 2s → retry same model       │
│    ├── Server error (5xx) → wait 5s → retry same model       │
│    └── Timeout (>30s) → fall to attempt 2                    │
│                                                              │
│  Attempt 2: Primary model (retry)                            │
│    ├── Success → return                                      │
│    └── Any failure → fall to attempt 3                       │
│                                                              │
│  Attempt 3: Fallback model (e.g. GPT-4o)                    │
│    ├── Success → return                                      │
│    └── Any failure → fall to attempt 4                       │
│                                                              │
│  Attempt 4: Fallback model (retry)                           │
│    ├── Success → return                                      │
│    └── Any failure → raise LLM_UNAVAILABLE                   │
│                                                              │
│  Total max wait: ~45 seconds                                 │
│  Total max attempts: 4                                       │
│                                                              │
│  For Copilot (user waiting):                                 │
│  • Max 2 attempts (primary + fallback), 15s total timeout    │
│  • If both fail → stream error message to user:              │
│    "I'm having trouble connecting. Try again in a moment."   │
│                                                              │
│  For background tasks (no one waiting):                      │
│  • Full 4-attempt chain                                      │
│  • If all fail → mark agent_task as 'failed'                │
│  • Retry entire task after 5 minutes (up to 3 task retries)  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

All failures are logged with: model, error type, latency, retry attempt number, request_id.

---

## 23. GDPR & Data Privacy Implementation

### 23.1 Legal Basis

| Data Type | Legal Basis | Retention |
|---|---|---|
| User account data | Contract (service delivery) | Until account deletion + 30 days |
| Spend/procurement data | Contract (service delivery) | Until org deletion + 30 days |
| Audit logs | Legitimate interest (compliance) | 7 years (public sector requirement) |
| Copilot conversations | Contract (service delivery) | Until user deletes or account deletion |
| LLM interaction logs | Legitimate interest (quality) | 90 days, then anonymised |
| Email addresses (notifications) | Contract + consent (for marketing) | Until unsubscribe or deletion |

### 23.2 Right to Portability (Data Export)

Settings 9.7 offers "Export all data". Implementation:

```
User clicks "Export All Data" → confirmation dialog
  │
  ▼
POST /api/v1/settings/export
  │
  ▼
Background task (Celery) assembles export:
  │
  ├── organisations → org_profile.json
  ├── users → users.json (own org only)
  ├── spend_records → spend_data.csv (full history)
  ├── suppliers → suppliers.csv
  ├── contracts → contracts.csv
  ├── reports → reports/ (individual JSON + PDF files)
  ├── recommendations → included in reports
  ├── actions → actions.json (with document content)
  ├── audit_log → audit_log.csv
  ├── copilot_conversations → conversations.json
  └── data_sources → data_sources.json (config redacted — no OAuth tokens)
  │
  ▼
Package as .zip → upload to S3 (signed URL, expires 24h)
  │
  ▼
Email notification: "Your data export is ready to download"
  │
  ▼
Audit log entry: 'data_exported'

Format: JSON + CSV (machine-readable, as required by GDPR Art. 20)
Max processing time: 1 hour (for large orgs)
```

### 23.3 Right to Erasure (Account/Org Deletion)

Settings 9.7 offers "Delete account / organisation". Implementation:

```
Admin clicks "Delete Organisation" → confirmation dialog
  → Type org name to confirm → "I understand this is permanent"
  │
  ▼
PATCH /api/v1/org/delete
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 1: SOFT DELETE (immediate)                            │
│                                                              │
│  UPDATE organisations SET status = 'deleted',                │
│    deleted_at = now()                                        │
│  WHERE id = :org_id                                          │
│                                                              │
│  Effect:                                                     │
│  • RLS policies block ALL queries (status check in policy)   │
│  • Users cannot log in (auth hook checks org status)         │
│  • Data still exists in DB (recoverable for 30 days)         │
│  • Subdomainservices 404 immediately                         │
│                                                              │
│  Send email: "Your Kaha.ai workspace has been scheduled      │
│  for deletion. You have 30 days to request recovery."        │
│                                                              │
│  Audit log entry: 'org_deletion_requested'                   │
└──────────────────────────┬───────────────────────────────────┘
                           │ 30 days later (Celery scheduled task)
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 2: HARD DELETE (irreversible)                         │
│                                                              │
│  Cascade delete in order (respecting foreign keys):          │
│                                                              │
│  1. copilot_messages (WHERE org_id = :org_id)                │
│  2. copilot_conversations                                    │
│  3. notifications                                            │
│  4. audit_log → MOVE to anonymised_audit_archive             │
│     (org_id replaced with hash, user names removed,          │
│      retained for 7 years per compliance)                    │
│  5. actions                                                  │
│  6. recommendations                                          │
│  7. reports                                                  │
│  8. agent_tasks                                              │
│  9. spend_records                                            │
│  10. sync_logs                                               │
│  11. contracts                                               │
│  12. supplier_contacts                                       │
│  13. suppliers                                               │
│  14. data_sources                                            │
│  15. approval_workflows                                      │
│  16. users → Supabase Auth: delete auth accounts              │
│  17. organisations (finally, delete the org row)              │
│                                                              │
│  S3 cleanup:                                                 │
│  • Delete all objects under s3://kaha-documents/{org_id}/    │
│  • Delete uploaded spreadsheets                              │
│  • Delete generated PDFs                                     │
│                                                              │
│  Supabase Storage:                                           │
│  • Delete org logo and any uploaded files                    │
│                                                              │
│  Audit log entry: 'org_hard_deleted' (in system log,         │
│  not tenant log — the tenant no longer exists)               │
│                                                              │
│  Total hard delete time: < 5 minutes (depends on data size)  │
└──────────────────────────────────────────────────────────────┘
```

**Individual user deletion** (user requests removal from an org):
- Admin deactivates user → Supabase Auth account disabled
- User's `copilot_conversations` and `notifications` deleted
- User's name anonymised in `audit_log` (replaced with "Deleted User")
- User row soft-deleted, hard-deleted after 30 days

### 23.4 Data Processing Agreements

Required DPAs with all sub-processors:

| Sub-Processor | Data Processed | DPA Status |
|---|---|---|
| Supabase (DB, Auth, Storage) | All customer data | Supabase DPA (GDPR-compliant, EU SCCs) |
| AWS (S3, eu-west-2) | Documents, PDFs, uploads | AWS DPA (GDPR-compliant) |
| Vercel (frontend hosting) | No customer data at rest (SSR only) | Vercel DPA |
| Railway (AI service hosting) | Customer data in transit during processing | Railway DPA |
| Anthropic (Claude API) | Spend descriptions, report text (no PII) | Anthropic DPA (zero data retention on API) |
| OpenAI (GPT-4o fallback) | Same as Anthropic | OpenAI DPA (zero data retention on API) |
| Upstash (Redis) | Task queue payloads (contains org_id, task params) | Upstash DPA |
| Resend (email) | User email addresses, notification content | Resend DPA |
| Cloudflare (DNS, CDN) | No customer data (DNS/TLS only) | Cloudflare DPA |
| Sentry (error tracking) | Error messages (may contain org_id, scrubbed PII) | Sentry DPA |

**LLM data policy**: No customer spend data is used for model training. Both Anthropic and OpenAI have zero-retention API policies — data is processed and discarded, never stored or trained on.

---

## 24. Outbound Webhook Architecture

Settings 9.6 allows customers to configure webhooks that notify external systems when events occur in Kaha.ai.

### 24.1 Webhook Configuration

```sql
-- webhook_endpoints (stored in DB)
CREATE TABLE webhook_endpoints (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL REFERENCES organisations(id),
  url             TEXT NOT NULL,                      -- HTTPS only
  secret          TEXT NOT NULL,                      -- for HMAC signing
  events          TEXT[] NOT NULL,                    -- which events to send
  is_active       BOOLEAN DEFAULT true,
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

-- webhook_deliveries (delivery log)
CREATE TABLE webhook_deliveries (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL,
  endpoint_id     UUID NOT NULL REFERENCES webhook_endpoints(id),
  event_type      TEXT NOT NULL,
  payload         JSONB NOT NULL,
  status          TEXT DEFAULT 'pending',             -- 'pending' | 'delivered' | 'failed'
  http_status     INTEGER,                            -- response status code
  attempts        INTEGER DEFAULT 0,
  next_retry_at   TIMESTAMPTZ,
  delivered_at    TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT now()
);
```

### 24.2 Supported Events

```
report.generated          — New Spend Intelligence Report is ready
report.shared             — Report shared via email

action.created            — New action added to approval queue
action.approved           — Action approved by user
action.dismissed          — Action dismissed by user
action.executed           — Approved action executed by agent

sync.completed            — ERP data sync finished
sync.failed               — ERP data sync failed

anomaly.detected          — AI detected spend anomaly

contract.expiring         — Contract expiring within 30 days

user.invited              — New user invited to org
user.joined               — Invited user accepted and joined
```

### 24.3 Payload Format

```json
{
  "id": "evt_abc123",
  "type": "action.approved",
  "created_at": "2026-02-24T14:32:05Z",
  "org_id": "org_xyz789",
  "data": {
    "action_id": "act_def456",
    "type": "renegotiation",
    "title": "Renegotiation Letter — Supplier X",
    "estimated_impact": 12400000,
    "approved_by": "user_ghi012",
    "approved_at": "2026-02-24T14:32:05Z"
  }
}
```

### 24.4 Security — HMAC Signing

Every webhook delivery is signed using the endpoint's secret key so the receiver can verify authenticity:

```python
import hmac
import hashlib

def sign_webhook(payload_json: str, secret: str) -> str:
    """Generate HMAC-SHA256 signature for webhook payload."""
    return hmac.new(
        key=secret.encode('utf-8'),
        msg=payload_json.encode('utf-8'),
        digestmod=hashlib.sha256
    ).hexdigest()

# Included in HTTP headers:
# X-Kaha-Signature: sha256=<hex digest>
# X-Kaha-Event: action.approved
# X-Kaha-Delivery: evt_abc123
# X-Kaha-Timestamp: 1740406325
```

Receiver verifies by computing the same HMAC and comparing. The timestamp header prevents replay attacks (reject if > 5 minutes old).

### 24.5 Delivery & Retry Logic

```
Event occurs (e.g. action approved)
  │
  ▼
For each active webhook endpoint subscribed to this event:
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  DELIVERY ATTEMPT                                            │
│                                                              │
│  POST to endpoint URL                                        │
│  Headers: X-Kaha-Signature, X-Kaha-Event, Content-Type      │
│  Body: JSON payload                                          │
│  Timeout: 10 seconds                                         │
│                                                              │
│  Success (2xx response):                                     │
│  → Mark delivery as 'delivered'                              │
│  → Done                                                      │
│                                                              │
│  Failure (non-2xx, timeout, connection error):               │
│  → Mark delivery as 'pending', increment attempts            │
│  → Schedule retry with exponential backoff:                  │
│     Attempt 1: immediate                                     │
│     Attempt 2: 1 minute later                                │
│     Attempt 3: 5 minutes later                               │
│     Attempt 4: 30 minutes later                              │
│     Attempt 5: 2 hours later                                 │
│  → After 5 failed attempts: mark as 'failed'                │
│  → If endpoint fails 10 consecutive deliveries:             │
│     → Auto-disable endpoint (set is_active = false)          │
│     → Email admin: "Webhook endpoint disabled due to         │
│       repeated failures"                                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 24.6 API Endpoints

```
GET    /api/v1/settings/webhooks              — List webhook endpoints
POST   /api/v1/settings/webhooks              — Create endpoint (URL + events + secret auto-generated)
PATCH  /api/v1/settings/webhooks/:id          — Update endpoint (URL, events, active status)
DELETE /api/v1/settings/webhooks/:id          — Delete endpoint
POST   /api/v1/settings/webhooks/:id/test     — Send test event to verify endpoint
GET    /api/v1/settings/webhooks/:id/deliveries — Delivery log (last 100 deliveries)
```
