# Kaha.ai — Front-End Specification v1.0

## Design Principles

- **Report-first, not dashboard-first** — the primary output is a document with actions, not a live dashboard
- **Approval-centric** — every agent action requires human sign-off; the UI makes this effortless
- **Minimal clicks to value** — a procurement lead should see savings within minutes of connecting data
- **Clarity over density** — designed for CFOs and procurement directors, not data engineers

---

## Navigation Structure

### Pre-Auth (no sidebar)
```
/ (Login Page) → Org Gate → Org Login → 2FA → App
```
Note: No marketing website for MVP. The root URL is the login page. Marketing site (`/marketing`) and demo request (`/demo`) are deferred to later.

### Main App Sidebar (persistent, collapsible)
```
MVP (Year 1):
├── Dashboard
├── Copilot (always visible, top of nav with distinct styling)
├── Reports
├── Spend Explorer
├── Actions & Approvals
├── Suppliers
├── Data Sources
├── Settings
└── User avatar + org name (bottom)

Year 2 additions:
├── Agent Activity
├── Saved Views

Year 3 additions:
├── Benchmarks (Cross-Org)
```

### Top Bar
Search (global) | Notifications bell | Help/Support

### Separate Apps
- `suppliers.kaha.ai` — MCP Supplier Portal (Year 2–3)
- `admin.kaha.ai` — Internal Admin Super-Panel (Year 2)

---

## Route Paths (for implementation)

Every page must have a corresponding route. Use these exact paths:

### Auth (no sidebar)
| Route | Screen | Description |
|---|---|---|
| `/` | 1.1 Org Login Gate | Enter org subdomain or email (this IS the homepage) |
| `/login/:orgSlug` | 1.2 Org Login | Email/password for specific org |
| `/login/select-org` | 1.3 Multi-Org Picker | Choose between orgs |
| `/login/2fa` | 1.4 Two-Factor Auth | TOTP code entry |
| `/forgot-password` | 1.5 Password Reset | Email-based reset flow |
| `/invite/:token` | 1.6 Invite Accept | New user joins existing org |
| `/register` | 1.7 Org Registration | New org setup (admin only) |

### Onboarding (auth required, no sidebar)
| Route | Screen | Description |
|---|---|---|
| `/onboarding` | 2.0 Onboarding Wizard | 4-step first-time setup |

### Main App (auth required, sidebar visible)
| Route | Screen | Description |
|---|---|---|
| `/dashboard` | 3.0 Dashboard | Home / overview |
| `/reports` | 4.1 Report List | All reports |
| `/reports/:reportId` | 4.2 Individual Report | Single report view |
| `/spend` | 5.1 Spend Overview | Treemap / spend explorer |
| `/spend/categories` | 5.2 Spend by Category | Category table |
| `/spend/suppliers` | 5.3 Spend by Supplier | Supplier spend table |
| `/spend/departments` | 5.4 Spend by Department | Department table |
| `/spend/anomalies` | 5.5 Anomaly Alerts | AI-detected anomalies |
| `/actions` | 6.1 Approval Queue | Pending / completed actions |
| `/actions/:actionId` | 6.2 Action Detail | Preview & approve |
| `/actions/audit` | 6.3 Audit Trail | Full action log |
| `/suppliers` | 7.1 Supplier Directory | All suppliers |
| `/suppliers/:supplierId` | 7.2 Supplier Detail | Single supplier view |
| `/suppliers/compare` | 7.3 Supplier Comparison | Side-by-side compare |
| `/data-sources` | 8.1 Connected Sources | Manage connections |
| `/data-sources/add` | 8.2 Add New Connection | Add connector / upload |
| `/data-sources/history` | 8.3 Sync History | Sync log |
| `/settings` | 9.1 Organisation Settings | Org config |
| `/settings/users` | 9.2 User Management | RBAC / invite users |
| `/settings/workflows` | 9.3 Approval Workflows | Approval chain rules |
| `/settings/notifications` | 9.4 Notifications | Notification prefs |
| `/settings/agent` | 9.5 Agent Configuration | Autonomy level |
| `/settings/api` | 9.6 API & Integrations | API keys / webhooks |
| `/settings/compliance` | 9.7 Compliance & Security | DSPT / Cyber Essentials |
| `/copilot` | 10.0 Copilot (full page) | Natural language agent interface |

Note: The Copilot also exists as a **slide-over panel** accessible from every screen via the sidebar icon or keyboard shortcut (`Cmd+K` / `Ctrl+K`). The `/copilot` route is the full-page view.

### Year 2+ Routes
| Route | Screen | Description |
|---|---|---|
| `/benchmarks` | 12.1 Cross-Org Benchmarks | Peer comparison |
| `/benchmarks/:category` | 12.2 Category Drill-Down | Category benchmark detail |
| `/benchmarks/settings` | 12.3 Benchmarking Settings | Opt-in / data sharing |
| `/agent-activity` | 14.1 Agent Activity Feed | Live agent monitor |
| `/agent-activity/:taskId` | 14.2 Agent Task Detail | Single task detail |
| `/saved-views` | 15.1 Saved Views List | Saved filters |
| `/saved-views/builder` | 15.2 Custom Report Builder | Build custom report |
| `/notifications` | 16.1 Notifications Inbox | Full notification centre |

### Separate Apps
| URL | Screen | Description |
|---|---|---|
| `suppliers.kaha.ai/` | 13.1 Supplier Landing | Supplier network homepage |
| `suppliers.kaha.ai/register` | 13.2 Supplier Registration | Supplier sign-up |
| `suppliers.kaha.ai/dashboard` | 13.3 Supplier Dashboard | RFQ inbox & metrics |
| `suppliers.kaha.ai/catalogue` | 13.4 Catalogue Management | Pricing & products |
| `suppliers.kaha.ai/mcp` | 13.5 MCP Connection | API / webhook setup |
| `suppliers.kaha.ai/analytics` | 13.6 Supplier Analytics | Performance stats |
| `admin.kaha.ai/customers` | 18.1 Customer Management | Internal admin |
| `admin.kaha.ai/health` | 18.2 System Health | Internal monitoring |
| `admin.kaha.ai/analytics` | 18.3 Usage Analytics | Internal analytics |
| `admin.kaha.ai/billing` | 18.4 Billing | Internal billing |
| `admin.kaha.ai/mcp` | 18.5 MCP Network Monitor | Internal MCP monitor |

---

## Screen-by-Screen Specification

---

### 0. PUBLIC PAGES (deferred — not in MVP)

Marketing landing page and demo request form are deferred. For MVP, the root URL (`/`) is the login page (see 1.1 below). The marketing site will be built separately when needed for public-facing sales.

---

### 1. AUTH SCREENS

#### 1.1 Organisation Login Gate (route: `/` — this is the homepage)
The very first screen anyone sees when they visit kaha.ai. It is the login page.

```
┌──────────────────────────────────────────────────┐
│                                                  │
│              [Kaha.ai Logo]                      │
│                                                  │
│         Sign in to your organisation             │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  yourorg.kaha.ai                         │    │
│  │  Enter your organisation's workspace URL │    │
│  └──────────────────────────────────────────┘    │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │           OR enter your email            │    │
│  │  name@organisation.co.uk                 │    │
│  └──────────────────────────────────────────┘    │
│                                                  │
│            [Continue →]                          │
│                                                  │
│  Don't have an account? Contact us                │
│                                                  │
└──────────────────────────────────────────────────┘
```

- **Option A**: Enter org subdomain (e.g. `nhs-trust-x.kaha.ai`) → routes to that org's login
- **Option B**: Enter email address → system looks up which org the email belongs to → routes automatically
- If user belongs to multiple orgs → org picker list appears (name + sector badge for each)
- "Don't have an account? Contact us" link at bottom (opens mailto: or external link)

#### 1.2 Organisation Login
After org is identified, the user authenticates.

```
┌──────────────────────────────────────────────────┐
│                                                  │
│   [Kaha.ai Logo]                                 │
│   Signing in to: NHS Trust X                     │
│   [org logo if uploaded]                         │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  Email                                   │    │
│  └──────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────┐    │
│  │  Password                                │    │
│  └──────────────────────────────────────────┘    │
│                                                  │
│            [Sign In]                             │
│                                                  │
│  ── or ──                                        │
│                                                  │
│  [G] Sign in with Google                         │
│  [M] Sign in with Microsoft                      │
│                                                  │
│  Forgot password?    Not your org? Go back       │
│                                                  │
└──────────────────────────────────────────────────┘
```

- Organisation name and logo displayed at top (confirms user is in the right workspace)
- Email + password fields
- SSO buttons: "Sign in with Google" / "Sign in with Microsoft" (enterprise SSO via SAML/OIDC configurable per org in Settings)
- "Forgot password?" → password reset flow (email link)
- "Not your org? Go back" → returns to org gate (screen 1.1)

#### 1.3 Multi-Org Picker
Shown when a user's email is associated with more than one organisation.

```
┌──────────────────────────────────────────────────┐
│                                                  │
│   [Kaha.ai Logo]                                 │
│   Choose an organisation                         │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  [NHS icon] NHS Trust X                  │    │
│  │  nhs-trust-x.kaha.ai          [Select →]│    │
│  └──────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────┐    │
│  │  [Building icon] Acme Manufacturing      │    │
│  │  acme.kaha.ai                  [Select →]│    │
│  └──────────────────────────────────────────┘    │
│                                                  │
└──────────────────────────────────────────────────┘
```

- List of organisations the user belongs to
- Each row: org logo/icon | org name | subdomain | "Select" button
- Selecting routes to org login (1.2) or straight in if session is active

#### 1.4 Two-Factor Authentication
- Shown after successful email/password login (mandatory for all users)
- TOTP code entry (6-digit authenticator app code)
- "Use a recovery code instead" link
- First-time setup: QR code + manual key display, verify with first code

#### 1.5 Password Reset Flow
- **Step 1**: Enter email → "If this email exists, we've sent a reset link"
- **Step 2**: Email contains link → opens reset page
- **Step 3**: New password + confirm password → "Password updated. Sign in."

#### 1.6 Invite Accept Flow
When an admin invites a new user to their organisation:
- User receives email with invite link
- Link opens: "You've been invited to join [Org Name] on Kaha.ai"
- Form: Name | Set password | Confirm password
- "Join [Org Name]" → account created → redirected to 2FA setup → then onboarding or dashboard

#### 1.7 Organisation Registration (Admin only, invite-only in Year 1)
New organisation setup — initiated after a successful demo/sales conversation.

- **Step 1 — Organisation Details**:
  - Organisation name
  - Sector: NHS Trust | Local Authority | University | Mid-Market Business | Other
  - Organisation size (employees)
  - Preferred subdomain: `[______].kaha.ai` (auto-suggested from org name, editable)

- **Step 2 — Admin Account**:
  - Admin name, email, password
  - Set up 2FA immediately

- **Step 3 — Legal**:
  - Accept Terms of Service
  - Accept Data Processing Agreement
  - For public sector: acknowledge data residency (UK only)

- **Step 4 — Confirmation**:
  - "Your workspace is ready: [orgname].kaha.ai"
  - "Continue to setup →" → enters Onboarding Wizard (screen 2)

---

### 2. ONBOARDING WIZARD (first-time only, 4 steps)

**Step 1 — Organisation Profile**
- Organisation name, sector, size (number of employees)
- Annual procurement spend (dropdown ranges: <£1M, £1M–£10M, £10M–£50M, £50M–£200M, £200M+)
- Primary contact details

**Step 2 — Connect Your Data**
- Grid of supported connectors with logos:
  - Oracle | SAP | Xero | QuickBooks | Unit4
  - "Upload Spreadsheet" (CSV / XLSX) — drag-and-drop zone
- Each connector: click → OAuth flow or API key entry
- Status indicator per connection: Connecting... | Connected | Error
- "Skip for now" option (can connect later in Settings)

**Step 3 — Configure Preferences**
- Currency (default GBP)
- Reporting frequency: Monthly | Quarterly | On-demand
- Compliance modules toggle: DSPT | Procurement Act 2023 | None
- Notification preferences: Email | In-app | Both

**Step 4 — Review & Launch**
- Summary of setup
- "Start Analysis" button — triggers first data ingestion
- Estimated time to first report (e.g. "Your first Spend Intelligence Report will be ready in approximately 2 hours")

---

### 3. DASHBOARD (Home)

The landing page after login. Overview of the organisation's procurement health.

#### Layout (top to bottom):

**Row 1 — Key Metrics (4 cards)**
| Card | Content |
|---|---|
| Total Analysed Spend | £ value + period (e.g. "£12.4M — Last 12 months") |
| Savings Identified | £ value + % of total spend (e.g. "£847K — 6.8%") |
| Actions Pending Approval | Count with urgency indicator (e.g. "7 actions waiting") |
| Reports Generated | Count + latest report date |

**Row 2 — Savings Opportunity Chart**
- Horizontal bar chart: Top 10 savings opportunities ranked by £ value
- Each bar = one recommendation
- Click any bar → navigates to that recommendation in the relevant Report

**Row 3 — Two-column layout**

Left column: **Recent Reports**
- List of 3–5 most recent Spend Intelligence Reports
- Each row: Report title | Date generated | # of recommendations | Total savings identified
- "View all reports →" link

Right column: **Pending Approvals**
- List of 3–5 actions awaiting human approval
- Each row: Action type icon | Brief description | £ impact | "Review" button
- "View all actions →" link

**Row 4 — Spend Trend**
- Line chart: Monthly spend over last 12 months
- Overlay: dotted line showing projected spend if recommendations are implemented
- Toggle: by category | by supplier | by department

---

### 4. REPORTS

The core of the product. This is where Spend Intelligence Reports live.

#### 4.1 Report List
- Table/list view of all generated reports
- Columns: Report Title | Date | Period Covered | # Recommendations | Total Savings | Status (New / Reviewed / Actioned)
- Filters: Date range | Status | Minimum savings threshold
- Sort: by date (default newest) | by savings amount
- "Generate New Report" button (top right) → triggers on-demand analysis

#### 4.2 Individual Report View

This is the **primary output screen** — designed to feel like reading a consultant's report, not staring at a dashboard.

**Report Header**
- Report title (e.g. "Q4 2026 Spend Intelligence Report")
- Generated date | Period covered | Organisation name
- "Download PDF" button | "Share" button (email link to colleagues)
- Overall savings summary: "This report identifies £847,000 in potential savings across 23 recommendations"

**Executive Summary Section**
- 3–5 bullet point summary of the most impactful findings
- Auto-generated narrative text (reads like a consultant wrote it)

**Recommendations List**
Each recommendation is a collapsible card:

```
┌─────────────────────────────────────────────────────────┐
│ #1  ▼ Priority: HIGH        Estimated Savings: £124,000 │
│                                                         │
│ "You are paying 34% above market for office supplies    │
│  from Supplier X"                                       │
│                                                         │
│ Category: Office Supplies                               │
│ Current Supplier: Supplier X                            │
│ Current Annual Spend: £365,000                          │
│ Market Benchmark: £241,000                              │
│                                                         │
│ Recommended Actions:                                    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ ○ Renegotiate with Supplier X     [View Draft ✉]   │ │
│ │ ○ Switch to Supplier Y (£228K)    [View Quote]     │ │
│ │ ○ Switch to Supplier Z (£235K)    [View Quote]     │ │
│ └─────────────────────────────────────────────────────┘ │
│                                                         │
│ [Approve & Execute]  [Dismiss]  [Flag for Review]       │
└─────────────────────────────────────────────────────────┘
```

Each recommendation card contains:
- Priority badge: HIGH (red) | MEDIUM (amber) | LOW (green)
- Plain-English finding (the problem statement)
- Data: current spend, benchmark, variance %, supplier name, category
- Recommended actions (1–3 options) — each with a "View Draft" link that shows the pre-generated document (renegotiation letter, PO, tender doc)
- Action buttons: "Approve & Execute" | "Dismiss" | "Flag for Review"
- Expand to see supporting data: price history chart, supplier comparison table, compliance notes

**Compliance Notes Section** (public sector only)
- Procurement Act 2023 compliance checklist for relevant recommendations
- DSPT status indicators
- Audit trail references

---

### 5. SPEND EXPLORER

Interactive exploration of the organisation's spend data. This is supplementary to Reports — for users who want to dig deeper.

#### 5.1 Spend Overview
- **Treemap visualisation**: spend by category (size = £ value, colour = variance from benchmark)
- Click any category → drills down to suppliers within that category
- Time period selector: Last 3 months | 6 months | 12 months | Custom range

#### 5.2 Spend by Category
- Table: Category | Total Spend | # Suppliers | Benchmark | Variance | Trend (sparkline)
- Click any row → category detail view
- Filter by department
- Export to CSV

#### 5.3 Spend by Supplier
- Table: Supplier Name | Total Spend | # Categories | # POs | Contract Expiry | Risk Flag
- Click any row → supplier detail view (all spend with this supplier, contract history, benchmarks)
- Filter by category, department, contract status

#### 5.4 Spend by Department
- Table: Department | Total Spend | # Suppliers | # Categories | Savings Opportunity
- Click any row → department breakdown
- Highlights cross-department duplicate spending

#### 5.5 Anomaly Alerts
- List of AI-detected anomalies:
  - Price spikes (e.g. "Unit price for Item X increased 47% in March")
  - Unusual purchase patterns (e.g. "12 POs to same supplier in one week — usually 2/month")
  - Contract expiry warnings (e.g. "3 contracts expiring within 30 days")
- Each alert: description | severity | recommended action | "Investigate" button

---

### 6. ACTIONS & APPROVALS

The command centre for human-in-the-loop execution.

#### 6.1 Approval Queue
- Tab layout: **Pending** | In Progress | Completed | Dismissed

**Pending tab** (default):
- List of all actions awaiting approval
- Each item:
  ```
  ┌──────────────────────────────────────────────────────┐
  │ [Icon] Renegotiation Letter — Supplier X             │
  │ From Report: Q4 2026 Spend Intelligence Report       │
  │ Estimated Impact: £124,000 savings                   │
  │ Generated: 14 Feb 2026                               │
  │                                                      │
  │ [Preview]  [Approve]  [Edit & Approve]  [Dismiss]    │
  └──────────────────────────────────────────────────────┘
  ```

**Action types with icons:**
- Renegotiation letter (envelope icon)
- Tender document (document icon)
- Purchase order consolidation (merge icon)
- Supplier switch recommendation (swap icon)
- Agent-to-agent quote request (robot icon) — Year 2+

#### 6.2 Action Detail / Preview
Opens when user clicks "Preview" on any action:

- Full rendered document (the draft letter, PO, or tender doc)
- Editable — user can modify before approving
- Side panel showing:
  - Supporting data (why this action was recommended)
  - Compliance checklist (for public sector)
  - Estimated impact
- Action bar: "Approve & Send" | "Edit" | "Dismiss" | "Request Changes" (sends back to agent for revision)

#### 6.3 Audit Trail
- Chronological log of all actions taken
- Each entry: timestamp | action type | initiated by (agent) | approved by (user) | status | outcome
- Filterable by date, action type, user, status
- Exportable (CSV/PDF) for compliance reporting

---

### 7. SUPPLIERS

Directory of all suppliers the organisation works with.

#### 7.1 Supplier Directory
- Searchable, filterable table:
  - Supplier Name | Total Spend (12mo) | # Active Contracts | Categories | MCP Status | Risk Rating
- MCP Status column: "Connected" (green) | "Not Connected" (grey) | "Pending" (amber)
- Risk Rating: auto-calculated based on spend concentration, contract terms, market alternatives

#### 7.2 Supplier Detail Page
- Header: Supplier name, contact info, MCP connection status
- **Spend tab**: spend history (chart + table), category breakdown, PO history
- **Contracts tab**: active contracts, terms, expiry dates, renewal alerts
- **Benchmarks tab**: how this supplier's pricing compares to market and alternatives
- **Communications tab**: history of agent-generated and human-sent communications
- **Notes tab**: internal notes (editable by team)

#### 7.3 Supplier Comparison
- Side-by-side comparison of 2–4 suppliers for the same category
- Metrics: unit price, delivery terms, contract flexibility, total cost of ownership
- AI-generated recommendation at the top
- "Generate Tender" button → creates procurement-compliant tender document

---

### 8. DATA SOURCES

Manage connections to finance/ERP systems.

#### 8.1 Connected Sources
- Grid of connected systems with status cards:
  ```
  ┌────────────────────────┐
  │ [Xero Logo]            │
  │ Xero                   │
  │ Status: Connected ●    │
  │ Last sync: 2 hours ago │
  │ Records: 14,832        │
  │                        │
  │ [Sync Now] [Settings]  │
  └────────────────────────┘
  ```
- Sync frequency indicator
- Error states: "Authentication expired" | "Sync failed" | "Rate limited"

#### 8.2 Add New Connection
- Grid of available connectors (Oracle, SAP, Xero, QuickBooks, Unit4)
- "Upload Spreadsheet" option with:
  - Drag-and-drop zone
  - Template download link ("Download our spend data template")
  - Column mapping UI (if uploaded file doesn't match template)
  - Validation: shows preview of first 10 rows, highlights errors

#### 8.3 Sync History
- Log of all data syncs: timestamp | source | records synced | status | duration
- Error details for failed syncs

---

### 9. SETTINGS

#### 9.1 Organisation Settings
- Organisation name, sector, logo upload
- Default currency
- Financial year start month
- Compliance modules: toggle DSPT / Procurement Act 2023

#### 9.2 User Management
- User list: Name | Email | Role | Last Active | Status
- Roles (RBAC):
  - **Admin**: full access, manage users, approve all actions
  - **Approver**: view reports, approve/reject actions, view spend data
  - **Viewer**: read-only access to reports and spend data
  - **Auditor**: read-only access to everything including audit trail
- Invite user (email)
- Deactivate user

#### 9.3 Approval Workflows
- Configure approval rules:
  - "Actions above £X require approval from [role/specific user]"
  - "Tender documents require approval from [role]"
  - Multi-step approval chains (e.g. department head → procurement director → CFO)
- Default: all actions require at least one approval

#### 9.4 Notifications
- Per-event toggles (email / in-app / off):
  - New report generated
  - Action pending approval
  - Contract expiring within X days
  - Anomaly detected
  - Data sync failed
  - Weekly/monthly spend summary digest

#### 9.5 Agent Configuration
- Agent autonomy level:
  - **Conservative**: agent only generates reports, never drafts actions
  - **Standard** (default): agent generates reports and drafts actions for approval
  - **Proactive**: agent drafts actions and sends reminders if not reviewed within X days
- Spend categories to monitor (all by default, can exclude specific categories)
- Benchmarking preferences: market data only | peer comparison (if available) | both

#### 9.6 API & Integrations
- API key management (for programmatic access)
- Webhook configuration (notify external systems on events)
- MCP connection settings (Year 2+)

#### 9.7 Compliance & Security
- DSPT status and evidence tracker
- Cyber Essentials certification status
- Data retention policy settings
- Export all data (GDPR right to portability)
- Delete account / organisation (GDPR right to erasure)

---

### 10. COPILOT

The Copilot is the natural language interface to the entire Kaha.ai system. Users can talk to it the way they'd talk to a procurement analyst sitting next to them. It can answer questions, pull data, navigate the app, draft documents, trigger actions, and explain what the agent has done — all through conversation.

This is **not a chatbot bolted on**. The Copilot is the primary way many users will interact with Kaha.ai, especially those who don't want to click through dashboards.

**Accessed via**:
- Sidebar: "Copilot" nav item (opens full-page view at `/copilot`)
- Keyboard shortcut: `Cmd+K` / `Ctrl+K` (opens slide-over panel from any screen)
- Persistent floating button: bottom-right corner on all screens (opens slide-over panel)

#### 10.1 Copilot Slide-Over Panel

The primary interaction mode. Available from every screen without leaving the current context.

```
Any screen (e.g. Dashboard)                  Copilot Panel
┌─────────────────────────────────┐┌─────────────────────────────┐
│                                 ││                             │
│  [Current page content          ││  [Kaha Copilot]    [✕] [⤢] │
│   remains visible but           ││                             │
│   dimmed/shifted left]          ││  Good morning. You have     │
│                                 ││  3 actions pending and      │
│                                 ││  a new report from today.   │
│                                 ││                             │
│                                 ││  USER: Show me our top      │
│                                 ││  overpaying categories      │
│                                 ││                             │
│                                 ││  KAHA: Here are your top 5  │
│                                 ││  categories by overspend:   │
│                                 ││                             │
│                                 ││  [Inline bar chart]         │
│                                 ││                             │
│                                 ││  1. Medical Devices +34%    │
│                                 ││  2. Office Supplies +28%    │
│                                 ││  3. IT Services +22%        │
│                                 ││  ...                        │
│                                 ││                             │
│                                 ││  Want me to draft           │
│                                 ││  renegotiation letters for  │
│                                 ││  any of these?              │
│                                 ││                             │
│                                 ││  [Yes, all 5] [Top 3 only]  │
│                                 ││  [Show me the report first] │
│                                 ││                             │
│                                 ││ ┌─────────────────────────┐ │
│                                 ││ │ Ask anything...    [↑]  │ │
│                                 ││ └─────────────────────────┘ │
│                                 ││                             │
└─────────────────────────────────┘└─────────────────────────────┘
```

- **Width**: 420px (fixed, slides in from right)
- **Close**: X button or `Esc` key
- **Expand**: ⤢ button opens full-page view (`/copilot`)
- **Context-aware**: knows what screen the user is on and what data is visible
- **Persists across navigation**: panel stays open as user navigates between pages

#### 10.2 Copilot Full-Page View (route: `/copilot`)

For longer conversations, deeper analysis, or when the user wants the Copilot to be the primary workspace.

```
┌─────────────────────────────────────────────────────────────────┐
│ [Sidebar]  Kaha Copilot                          [New Chat ↻]  │
│─────────────────────────────────────────────────────────────────│
│                                                                 │
│ Conversation    │  Main Chat Area                               │
│ History         │                                               │
│ (left panel,    │  KAHA: Good morning. Here's your daily brief: │
│  collapsible)   │                                               │
│                 │  ┌───────────────────────────────────────────┐ │
│ Today           │  │ DAILY BRIEF — 23 Feb 2026                │ │
│ ├ "Top overpay" │  │                                           │ │
│ ├ "Q4 report"   │  │ • 3 actions awaiting your approval       │ │
│                 │  │ • New report generated: Q4 2026 Spend    │ │
│ Yesterday       │  │   Intelligence (£847K savings found)     │ │
│ ├ "Supplier X"  │  │ • 2 contracts expiring within 30 days   │ │
│                 │  │ • Anomaly: 47% price spike on Item Y     │ │
│ Last Week       │  │                                           │ │
│ ├ "Budget prep" │  │ [Review Actions] [Open Report]           │ │
│                 │  │ [View Expiring Contracts]                 │ │
│ ☆ Pinned        │  └───────────────────────────────────────────┘ │
│ ├ "NHS Trust    │                                               │
│    comparison"  │  USER: Draft renegotiation letters for our    │
│                 │  top 3 overpaying categories                  │
│                 │                                               │
│                 │  KAHA: I'll draft 3 renegotiation letters.    │
│                 │  Here's what I'm preparing:                   │
│                 │                                               │
│                 │  ┌───────────────────────────────────────────┐ │
│                 │  │ ⏳ TASK: Drafting renegotiation letters   │ │
│                 │  │                                           │ │
│                 │  │ 1. ✅ Medical Devices — Supplier A        │ │
│                 │  │    Savings: £124K | [Preview Draft]       │ │
│                 │  │ 2. ✅ Office Supplies — Supplier B        │ │
│                 │  │    Savings: £87K  | [Preview Draft]       │ │
│                 │  │ 3. ⏳ IT Services — Supplier C            │ │
│                 │  │    Generating...                          │ │
│                 │  └───────────────────────────────────────────┘ │
│                 │                                               │
│                 │  All 3 drafts are ready. They've been added   │
│                 │  to your Approval Queue.                      │
│                 │                                               │
│                 │  [Review All in Approval Queue]               │
│                 │  [Preview Each Here First]                    │
│                 │                                               │
│                 │ ┌───────────────────────────────────────────┐ │
│                 │ │ Ask anything...                      [↑]  │ │
│                 │ └───────────────────────────────────────────┘ │
│                 │                                               │
│                 │ Suggestions:                                  │
│                 │ [What's our spend vs last quarter?]           │
│                 │ [Find duplicate suppliers]                    │
│                 │ [Show contracts expiring this month]          │
└─────────────────────────────────────────────────────────────────┘
```

#### 10.3 What the Copilot Can Do

The Copilot has access to the full system. Here is every category of action it can perform:

**Data Queries (read-only, instant)**
- "What did we spend on IT last quarter?"
- "Show me our top 10 suppliers by spend"
- "Compare Q3 vs Q4 office supplies costs"
- "Which departments have the most duplicate suppliers?"
- "What's our average unit price for Category X vs market benchmark?"
- "How much have we saved since we started using Kaha.ai?"

Response format: text narrative + inline charts/tables. Every data point links back to its source (report, spend record, supplier page).

**Navigation Commands (instant)**
- "Open the latest report"
- "Take me to Supplier X's page"
- "Show me the audit trail for last month"
- "Go to data sources"

Response: navigates the app to the relevant screen. In slide-over mode, the background page changes.

**Report & Document Generation (agent task, seconds to minutes)**
- "Generate a spend report for Q4"
- "Draft a renegotiation letter for Supplier X"
- "Create a tender document for office supplies"
- "Build a comparison of our top 3 IT suppliers"
- "Prepare a board-ready summary of savings this year"

Response: shows progress indicator → delivers document inline or links to Reports/Approvals. Documents requiring approval are automatically added to the Approval Queue.

**Action Execution (requires human approval)**
- "Renegotiate with Supplier X" → drafts letter → adds to Approval Queue
- "Switch office supplies to Supplier Y" → drafts PO → adds to Approval Queue
- "Consolidate purchase orders for Category X" → generates consolidated PO → adds to Approval Queue
- "Send a quote request to 3 suppliers for Category X" (Year 2, MCP) → sends agent-to-agent RFQs

Response: the Copilot always explains what it's about to do and either asks for confirmation inline or routes to the Approval Queue. **It never executes actions without human approval.**

**System Configuration**
- "Add a new user: john@org.co.uk as Viewer"
- "Change reporting frequency to monthly"
- "Turn on Procurement Act 2023 compliance"
- "Set approval threshold to £10,000"

Response: confirms the change and applies it (admin role required). Shows "You don't have permission" for non-admin users.

**Explanations & Coaching**
- "Why did you flag Supplier X as high risk?"
- "Explain this recommendation"
- "What does the Procurement Act 2023 require for this tender?"
- "How is the savings figure calculated?"

Response: plain-English explanation with references to source data, regulations, or methodology.

#### 10.4 Copilot Response Components

The Copilot renders rich responses, not just text. Here are the component types it can embed in conversation:

| Component | Example Use | Description |
|---|---|---|
| **Text** | All responses | Narrative text, always in plain English |
| **Inline Chart** | "Show IT spend by supplier" | Bar, line, pie, or treemap rendered inside the chat |
| **Data Table** | "Compare 3 suppliers" | Compact sortable table embedded in response |
| **Action Card** | "Draft renegotiation letter" | Shows task status (pending/running/complete) with preview link |
| **Document Preview** | "Preview the draft letter" | Rendered document (letter, PO, tender) inline, editable |
| **Quick Actions** | After any insight | Clickable button chips: "Approve", "View Report", "Explore Category" |
| **Progress Indicator** | Long-running tasks | Animated progress bar with step-by-step status |
| **Navigation Link** | "Open Supplier X page" | Clickable deep-link that navigates the app |
| **Citation** | Every data point | Small linked reference: "Source: Q4 2026 Report, Rec #3" |
| **Confirmation Dialog** | Before any action | "I'll draft 3 letters and add them to approvals. Proceed?" [Yes] [No] |

#### 10.5 Copilot Conversation Features

**Conversation History**
- All conversations saved per user
- History sidebar (left panel in full-page view): grouped by Today | Yesterday | Last Week | Older
- Searchable: find past conversations by keyword
- Pin important conversations (starred, always at top)
- Delete individual conversations

**Context Awareness**
- **Screen context**: if user is on `/suppliers/123` and asks "How does this compare?", the Copilot knows they mean Supplier 123
- **Report context**: if user is viewing a report and asks "Explain recommendation #3", it knows which report
- **Conversation context**: maintains full conversation history within a session — follow-up questions work naturally ("What about last year?" after asking about Q4)
- **Organisation context**: knows the user's org, sector, compliance requirements, connected data sources

**Multi-Turn Workflows**
The Copilot handles complex, multi-step workflows conversationally:

```
USER: I want to review our facilities management spend and take action

KAHA: Your FM spend over the last 12 months was £1.2M across 8 suppliers.
      Here's the breakdown:

      [Bar chart: FM spend by supplier]

      I've identified 3 opportunities totalling £186K in potential savings:
      1. Cleaning contract (£72K) — 31% above market
      2. Security services (£64K) — 2 duplicate suppliers
      3. Waste management (£50K) — contract expired, no renegotiation

      Which would you like to act on?

      [Act on all 3] [Start with #1] [Show me more detail first]

USER: Act on all 3

KAHA: I'll prepare the following:
      1. Renegotiation letter to CleanCo Ltd (cleaning)
      2. Supplier consolidation plan for security (merge 2 → 1)
      3. Tender document for waste management (new procurement)

      Generating... ████████░░ 67%

KAHA: All 3 documents are ready:
      ┌────────────────────────────────────────────────┐
      │ ✅ Renegotiation — CleanCo Ltd    [Preview]    │
      │ ✅ Consolidation — Security       [Preview]    │
      │ ✅ Tender — Waste Management      [Preview]    │
      └────────────────────────────────────────────────┘

      [Send All to Approval Queue] [Preview Each First]

USER: Preview the cleaning one

KAHA: [Renders full renegotiation letter inline, editable]

      Looks good? You can edit directly or:
      [Approve & Send to Queue] [Edit] [Regenerate] [Discard]
```

**Daily Brief**
When the Copilot is opened for the first time each day (or on the full-page view), it proactively shows a daily brief:
- Actions pending approval (count + summary)
- New reports generated since last login
- Contracts expiring within 30 days
- Anomalies detected
- Quick-action buttons for each item

**Suggested Prompts**
Shown when the chat is empty or after each response. Context-aware:
- On Dashboard: "What's changed since yesterday?" | "Show me top savings opportunities" | "Any anomalies this week?"
- On Reports page: "Summarise this report" | "Which recommendations have the highest impact?"
- On Supplier page: "Compare this supplier to alternatives" | "Show contract history"
- On Spend Explorer: "What's driving the increase in this category?" | "Find duplicate suppliers"
- Default: "Generate a report" | "Draft a renegotiation letter" | "Show expiring contracts"

#### 10.6 Copilot Settings

Added to Settings → Agent Configuration (section 9.5):

- **Copilot personality**: Professional (default) | Concise | Detailed
  - Professional: balanced, explains reasoning briefly
  - Concise: short answers, minimal explanation, just the data
  - Detailed: thorough explanations, more context, good for new users
- **Daily brief**: On (default) | Off
- **Suggested prompts**: On (default) | Off
- **Copilot data access**: Full access (default) | Read-only (can query but not trigger actions)
- **Copilot keyboard shortcut**: Cmd+K (default, configurable)

---

## Global Components

### Notifications Panel
- Slide-out panel from bell icon
- Grouped by: Today | This Week | Earlier
- Each notification: icon | message | timestamp | action link
- "Mark all read" | per-notification dismiss

### Global Search
- Search bar in top nav
- Searches across: reports, suppliers, categories, recommendations, actions
- Results grouped by type with quick-nav links

### Empty States
Every section needs a helpful empty state for new users:
- Dashboard (no data): "Connect your first data source to get started" + illustration
- Reports (none yet): "Your first Spend Intelligence Report will appear here once your data has been analysed"
- Approvals (none pending): "No actions pending — you're all caught up"
- Suppliers (none): "Suppliers will appear here once your spend data is analysed"

### Loading States
- Skeleton screens for all data-heavy views
- Progress indicator for long operations (data ingestion, report generation)
- "Analysing your spend data..." with estimated completion time

---

## User Flows

### Flow 1: Brand New Organisation Setup
```
Demo happens offline (email/call) → Kaha.ai sends invite link → Admin clicks link
→ Org Registration (4 steps: org details → admin account → legal → confirmation)
→ Onboarding Wizard (4 steps: profile → connect data → preferences → launch)
→ Dashboard (empty, shows "Analysing your spend data...")
→ Notification: "Your first report is ready" → Report View
```

### Flow 2: First-Time User (Invited to Existing Org)
```
Receives email invite → Clicks link → Invite Accept page
→ Sets name + password → 2FA setup → Dashboard
```

### Flow 3: Returning User — Login
```
kaha.ai (lands on login page) → Enter email or org subdomain
→ Org Login (email + password or SSO) → 2FA code → Dashboard
```

### Flow 4: Returning User — Daily Check
```
Login → Dashboard → See "3 actions pending" → Click → Approval Queue
→ Preview each action → Approve / Edit & Approve / Dismiss → Back to Dashboard
```

### Flow 5: Review a New Report
```
Dashboard → "New report available" card → Report View
→ Read executive summary → Expand recommendation cards
→ Click "View Draft" on a renegotiation letter → Preview → "Approve & Execute"
```

### Flow 6: Deep Dive into Spend
```
Dashboard → Click savings bar → Report recommendation detail
→ Click "Explore this category" → Spend Explorer (category view)
→ Filter by supplier → Supplier comparison → "Generate Tender"
```

### Flow 7: Upload New Data
```
Sidebar → Data Sources → "Add Connection" → Upload Spreadsheet
→ Drag file → Column mapping → Validate → Confirm
→ "Analysing new data..." → New report generated → Notification
```

### Flow 8: Compliance Audit
```
Settings → Compliance & Security → View DSPT checklist
→ Sidebar → Actions & Approvals → Audit Trail tab
→ Filter by date range → Export PDF
```

### Flow 9: Use the Copilot
```
Cmd+K (any screen) → Copilot panel slides open
→ "What did we spend on IT last quarter?"
→ Copilot responds with chart + breakdown → "Want me to investigate Supplier X pricing?"
→ "Yes" → Copilot drafts renegotiation letter → Adds to Approval Queue
→ "Show me the draft" → Renders letter inline → User edits and approves
```

### Flow 10: Copilot Multi-Step Workflow
```
Click "Copilot" in sidebar → Full-page view
→ Daily brief appears → "3 actions pending, 1 new report, 2 contracts expiring"
→ "Draft renewals for the expiring contracts"
→ Copilot generates 2 renewal recommendation documents
→ [Preview Each] → User reviews → [Send All to Approval Queue]
```

### Flow 11: Supplier Connects to MCP Network (Year 2–3)
```
suppliers.kaha.ai → "Register" → Company details + verification
→ Upload product catalogue → Configure auto-response rules
→ Set up MCP connection → Test connection → Dashboard → Start receiving RFQs
```

### Flow 12: Multi-Org User
```
kaha.ai (login page) → Enter email → Multi-Org Picker
→ Select "NHS Trust X" → Org Login → 2FA → NHS Trust X Dashboard
→ (Later) Sidebar → User avatar → "Switch Organisation" → Org Picker
→ Select "Acme Manufacturing" → Acme Dashboard
```

---

## Responsive Considerations

- **Primary target**: Desktop (1280px+) — this is an enterprise B2B tool used at desks
- **Tablet**: Supported (iPad landscape) — for meetings and presentations
- **Mobile**: Read-only view of reports and notifications only — no approvals on mobile (security)

---

## Design Tokens (suggested)

| Token | Value | Usage |
|---|---|---|
| Primary | #1A1A2E (deep navy) | Sidebar, headers, primary text |
| Accent | #4F46E5 (indigo) | Buttons, links, active states |
| Success | #059669 (emerald) | Savings amounts, positive variance, connected status |
| Warning | #D97706 (amber) | Medium priority, pending states, expiry warnings |
| Danger | #DC2626 (red) | High priority, overspend, errors |
| Background | #F9FAFB (light grey) | Page background |
| Surface | #FFFFFF | Cards, panels |
| Text Primary | #111827 | Body text |
| Text Secondary | #6B7280 | Labels, captions |

---

## Typography (suggested)

| Element | Font | Size | Weight |
|---|---|---|---|
| H1 (page title) | Inter | 28px | 700 |
| H2 (section) | Inter | 22px | 600 |
| H3 (card title) | Inter | 18px | 600 |
| Body | Inter | 15px | 400 |
| Caption/label | Inter | 13px | 500 |
| Metric (large number) | Inter | 36px | 700 |

---

## Iconography

- Use a consistent icon set (Lucide or Phosphor recommended)
- Action type icons: envelope (renegotiation), file-text (tender), git-merge (consolidation), repeat (switch), bot (agent-to-agent)
- Status icons: circle-check (approved), clock (pending), x-circle (dismissed), alert-triangle (anomaly)

---

## Year 2+ Screens (Full Specifications)

These screens are not in the MVP but are fully spec'd for when they ship.

---

### 11. COPILOT ENHANCEMENTS (Year 2)

Year 2 upgrades to the Copilot (which ships in MVP as Section 10). These enhancements deepen the conversational capabilities.

#### 11.1 Advanced Chat View

```
┌─────────────────────────────────────────────────────────┐
│ Ask Kaha                                    [New Chat ↻]│
│─────────────────────────────────────────────────────────│
│                                                         │
│ Chat History (left sidebar, collapsible):               │
│ ├── Today                                               │
│ │   ├── "IT spend breakdown"                            │
│ │   └── "Supplier X alternatives"                       │
│ ├── Yesterday                                           │
│ │   └── "Q3 vs Q4 comparison"                           │
│ └── Last Week                                           │
│     └── "Contract renewals this month"                  │
│                                                         │
│ Main chat area:                                         │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ USER: What did we spend on IT last quarter?         │ │
│ │                                                     │ │
│ │ KAHA: In Q3 2026, your total IT spend was £487,200  │ │
│ │ across 14 suppliers. Here's the breakdown:          │ │
│ │                                                     │ │
│ │ [Embedded bar chart: IT spend by supplier]          │ │
│ │                                                     │ │
│ │ Top 3 suppliers:                                    │ │
│ │ 1. TechCorp Ltd — £198,400 (40.7%)                 │ │
│ │ 2. CloudServe UK — £112,000 (23.0%)                │ │
│ │ 3. DataSafe plc — £67,800 (13.9%)                  │ │
│ │                                                     │ │
│ │ I noticed TechCorp pricing is 22% above market.    │ │
│ │ Want me to generate a renegotiation recommendation? │ │
│ │                                                     │ │
│ │ [Yes, generate recommendation] [Show me more detail]│ │
│ └─────────────────────────────────────────────────────┘ │
│                                                         │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Ask Kaha anything about your spend...          [↑]  │ │
│ └─────────────────────────────────────────────────────┘ │
│                                                         │
│ Suggested prompts:                                      │
│ [Which contracts expire this month?]                    │
│ [Compare Q3 vs Q4 spend]                                │
│ [Find duplicate suppliers across departments]           │
└─────────────────────────────────────────────────────────┘
```

The Year 2 chat view builds on the MVP Copilot (Section 10) with these additional capabilities:

**Year 2 enhancements to Copilot:**
- **Shared conversations**: share a Copilot conversation with a colleague via link (read-only). Useful for procurement directors sharing analysis with CFOs
- **Scheduled prompts**: "Every Monday at 9am, show me a weekly spend summary" — Copilot runs the query automatically and delivers via notification
- **Export chat to PDF**: formatted export of any conversation for sharing or audit
- **Multi-user threads**: tag colleagues in a conversation (@john — what do you think about this supplier switch?) — they see the thread in their Copilot
- **Voice input** (optional): microphone button for hands-free queries (useful in meetings)
- **Copilot API**: programmatic access to the Copilot for integrations (e.g. Slack bot that forwards Copilot queries)

#### 11.2 Proactive Copilot Notifications
In Year 2, the Copilot becomes proactive — it doesn't just respond, it initiates:
- "I noticed a 47% price spike on Item Y. Want me to investigate?"
- "3 contracts expire this month. Want me to draft renewal recommendations?"
- "Your Q4 report is ready. Here's a 3-line summary: ..."
- These appear as notification cards in the Copilot panel and in the notification centre

---

### 12. CROSS-ORG BENCHMARKING DASHBOARD (Year 3)

Anonymised, aggregated benchmarking across all Kaha.ai customers. Shows how your organisation's spend compares to peers in your sector. Requires opt-in from participating organisations.

**Accessed via**: Sidebar nav item "Benchmarks" (added in Year 3) — only visible to orgs that have opted in

#### 12.1 Benchmarking Overview

```
┌─────────────────────────────────────────────────────────┐
│ Cross-Organisation Benchmarks                           │
│ Comparing your spend against 34 anonymised peers        │
│ Sector: NHS Trusts | Size: 2,000–5,000 employees       │
│─────────────────────────────────────────────────────────│
│                                                         │
│ Overall Spend Efficiency Score: 72/100                  │
│ [Progress bar: green up to 72, grey to 100]             │
│ You're in the top 35% of NHS trusts for spend           │
│ efficiency.                                             │
│                                                         │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Category Benchmarks (table):                        │ │
│ │                                                     │ │
│ │ Category    | Your £/unit | Peer Avg | Peer Best |  │ │
│ │             |             |          | Quartile  |  │ │
│ │ ────────────┼─────────────┼──────────┼───────────│  │ │
│ │ Med Devices | £14.20      | £11.80   | £9.50     |  │ │
│ │ Office Supp | £8.40       | £7.10    | £5.80     |  │ │
│ │ IT Services | £22.00      | £24.50   | £18.00    |  │ │
│ │ Facilities  | £31.00      | £28.40   | £22.00    |  │ │
│ └─────────────────────────────────────────────────────┘ │
│                                                         │
│ Colour coding: Green = below peer avg (good)            │
│                Red = above peer avg (opportunity)        │
│                Blue = below best quartile (excellent)    │
└─────────────────────────────────────────────────────────┘
```

**Key components:**
- **Spend Efficiency Score**: 0–100 composite score based on variance from peer benchmarks across all categories
- **Peer group selector**: filter by sector (NHS / Local Authority / Mid-Market) and org size
- **Category benchmark table**: your unit cost vs. peer average vs. best quartile, per category
- **Savings opportunity from benchmarking**: "If you matched the peer average across all categories, you'd save an estimated £X"

#### 12.2 Category Drill-Down
- Click any category row → detailed benchmark view
- Distribution chart: histogram showing where your spend sits in the peer distribution (anonymised)
- Trend: how your ranking has changed over the last 3/6/12 months
- Linked recommendations: "Kaha.ai has identified 3 actions to improve your ranking in this category" → links to relevant report recommendations

#### 12.3 Benchmarking Settings
- Opt-in / opt-out toggle (org admin only)
- Data sharing controls: which categories to include/exclude
- Anonymisation confirmation: "Your data is aggregated and anonymised. No organisation can identify your specific spend."
- Data contribution summary: what you share vs. what you receive

---

### 13. MCP SUPPLIER PORTAL (Year 2–3)

A separate, lightweight web app for **suppliers** (not Kaha.ai's procurement customers). Allows suppliers to connect their systems to the Kaha.ai MCP network so they can receive and respond to agent-to-agent quote requests, negotiations, and purchase orders.

**Accessed via**: Separate URL (e.g. `suppliers.kaha.ai`) — distinct from the main product

#### 13.1 Supplier Landing Page

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   [Kaha.ai Logo] Supplier Network                       │
│                                                         │
│   Connect your systems to receive AI-powered            │
│   quote requests and purchase orders from Kaha.ai       │
│   customers.                                            │
│                                                         │
│   [Register Your Organisation]  [Login]                 │
│                                                         │
│   How it works:                                         │
│   1. Register and verify your organisation              │
│   2. Connect your product catalogue / pricing API       │
│   3. Configure auto-response rules                      │
│   4. Start receiving quote requests automatically       │
│                                                         │
│   Benefits:                                             │
│   • Reach procurement teams at NHS trusts,              │
│     councils, and mid-market companies                  │
│   • Respond to RFQs in seconds, not days                │
│   • No listing fee (Year 1–2)                           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### 13.2 Supplier Registration
- Company name, registration number (Companies House), contact details
- Verification: Companies House API lookup to confirm identity
- Product categories supplied (multi-select from standardised taxonomy)
- Regions served
- Accept Supplier Network terms

#### 13.3 Supplier Dashboard

```
┌─────────────────────────────────────────────────────────┐
│ Supplier Dashboard — Acme Office Supplies Ltd           │
│─────────────────────────────────────────────────────────│
│                                                         │
│ ┌────────────┐ ┌────────────┐ ┌────────────┐           │
│ │ Pending    │ │ Responded  │ │ Won        │           │
│ │ Requests   │ │ This Month │ │ This Month │           │
│ │    5       │ │    12      │ │    3       │           │
│ └────────────┘ └────────────┘ └────────────┘           │
│                                                         │
│ Incoming Quote Requests:                                │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ RFQ-2026-0847 | Office Supplies | Qty: 5,000 units │ │
│ │ Buyer: [Anonymised until accepted]                  │ │
│ │ Deadline: 28 Feb 2026                               │ │
│ │ [View Details]  [Auto-Respond]  [Decline]           │ │
│ └─────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ RFQ-2026-0851 | IT Equipment | Qty: 200 units      │ │
│ │ Buyer: [Anonymised until accepted]                  │ │
│ │ Deadline: 5 Mar 2026                                │ │
│ │ [View Details]  [Auto-Respond]  [Decline]           │ │
│ └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

**Key sections:**
- **Metric cards**: Pending requests | Responded | Won | Win rate
- **Incoming RFQ list**: quote requests from Kaha.ai customer agents
  - Each RFQ: reference number, category, quantity, deadline, anonymised buyer
  - Actions: "View Details" | "Auto-Respond" (uses pre-configured pricing) | "Manual Response" | "Decline"
- **Response history**: all past quote responses with outcomes (won / lost / pending)
- **Active orders**: POs received through the network

#### 13.4 Catalogue & Pricing Management
- Upload product catalogue (CSV or API connection)
- Set pricing tiers: per-unit pricing, volume discounts, contract-based pricing
- Configure auto-response rules:
  - "Auto-respond to all RFQs in [category] with catalogue pricing"
  - "Auto-respond if quantity is below [X] units"
  - "Require manual review for orders above £[X]"
- Pricing visibility: choose whether to make pricing visible to agents or require per-RFQ quotes

#### 13.5 MCP Connection Settings
- API endpoint configuration for agent-to-agent communication
- Authentication: OAuth 2.1 setup
- Webhook URLs for real-time notifications
- Test connection button: sends a test RFQ and verifies response
- Connection status: Active | Inactive | Error (with diagnostics)

#### 13.6 Supplier Analytics
- Quote response time (avg, trend)
- Win rate by category
- Revenue through Kaha.ai network (monthly/quarterly)
- Comparison: your response time vs. network average (anonymised)

---

### 14. AGENT ACTIVITY MONITOR (Year 2)

A real-time view of what the Kaha.ai agent is doing. Gives users transparency into autonomous operations.

**Accessed via**: Sidebar nav item "Agent Activity" (added in Year 2)

#### 14.1 Live Activity Feed

```
┌─────────────────────────────────────────────────────────┐
│ Agent Activity                              [Pause Feed]│
│─────────────────────────────────────────────────────────│
│                                                         │
│ ● LIVE  2 tasks running                                 │
│                                                         │
│ 14:32:05  [Running] Analysing Q4 spend data...          │
│           Progress: ████████░░ 78%                       │
│           14,832 / 19,044 transactions processed         │
│                                                         │
│ 14:30:12  [Running] Requesting quotes from 3 suppliers  │
│           via MCP for Category: Office Supplies          │
│           ├── Supplier A: Response received ✓            │
│           ├── Supplier B: Awaiting response...           │
│           └── Supplier C: Response received ✓            │
│                                                         │
│ 14:28:44  [Completed] Generated renegotiation letter     │
│           for Supplier X → sent to Approval Queue        │
│           [View in Approvals →]                          │
│                                                         │
│ 14:15:00  [Completed] Classified 342 new transactions   │
│           from Xero sync                                 │
│                                                         │
│ 13:55:22  [Completed] Anomaly detected: 47% price spike │
│           on Item Y from Supplier Z                      │
│           [View Anomaly →]                               │
│                                                         │
│ Filters: [All] [Running] [Completed] [Errors]           │
└─────────────────────────────────────────────────────────┘
```

**Features:**
- Real-time streaming feed of agent operations
- Each entry: timestamp | status badge (Running/Completed/Error/Waiting for Approval) | description | progress bar (for long operations) | link to relevant screen
- Filters: All | Running | Completed | Errors | Waiting for Approval
- Pause/resume feed
- Click any entry → expanded detail view showing the full chain of agent reasoning and data sources used

#### 14.2 Agent Task Detail
- Expanded view of a single agent operation
- Shows: what triggered it (scheduled / user-requested / anomaly-detected)
- Step-by-step breakdown of what the agent did (reasoning chain)
- Data sources consulted
- Output produced (report, recommendation, draft action)
- Time taken, tokens consumed (for cost transparency)

---

### 15. SAVED VIEWS & CUSTOM REPORTS (Year 2)

Lets users save filtered views of spend data and schedule custom report generation.

**Accessed via**: "Save this view" button on Spend Explorer + Sidebar nav item "Saved Views"

#### 15.1 Saved Views List
- Table: View Name | Created By | Type (Spend / Supplier / Category) | Filters Applied | Last Opened
- Click any row → opens Spend Explorer with saved filters pre-applied
- "Create New View" button

#### 15.2 Custom Report Builder
```
┌─────────────────────────────────────────────────────────┐
│ Custom Report Builder                                   │
│─────────────────────────────────────────────────────────│
│                                                         │
│ Report Name: [_______________________________]          │
│                                                         │
│ Include sections:                                       │
│ ☑ Executive Summary                                     │
│ ☑ Top Savings Opportunities                             │
│ ☑ Category Breakdown                                    │
│ ☐ Supplier Risk Assessment                              │
│ ☑ Contract Renewal Alerts                               │
│ ☐ Cross-Department Duplicate Analysis                   │
│ ☑ Compliance Status                                     │
│                                                         │
│ Filters:                                                │
│ Categories: [All ▼]  Departments: [All ▼]               │
│ Suppliers: [All ▼]   Min Savings: [£____]               │
│                                                         │
│ Schedule:                                               │
│ ○ One-time  ● Monthly  ○ Quarterly                      │
│ Day: [1st ▼]  Recipients: [+ Add email]                 │
│                                                         │
│ [Preview Report]  [Save & Schedule]                     │
└─────────────────────────────────────────────────────────┘
```

- Toggle sections to include/exclude
- Apply filters (categories, departments, suppliers, minimum savings threshold)
- Schedule: one-time | weekly | monthly | quarterly
- Recipients: list of email addresses to auto-send
- Preview before saving

---

### 16. NOTIFICATIONS CENTRE (Year 2 — expanded)

Upgrades the basic notification panel from MVP into a full notification management screen.

**Accessed via**: Bell icon in top bar (expanded version)

#### 16.1 Notifications Inbox
```
┌─────────────────────────────────────────────────────────┐
│ Notifications                    [Mark All Read] [⚙]    │
│─────────────────────────────────────────────────────────│
│ Tabs: [All] [Reports] [Approvals] [Anomalies] [System] │
│                                                         │
│ TODAY                                                   │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ 🔴 NEW  14:32                                       │ │
│ │ New Spend Intelligence Report generated              │ │
│ │ Q4 2026 report — 23 recommendations, £847K savings  │ │
│ │ [View Report →]                                      │ │
│ └─────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ 🟡 PENDING  13:15                                   │ │
│ │ 3 actions awaiting your approval                     │ │
│ │ Renegotiation letters for Suppliers X, Y, Z          │ │
│ │ [Review Actions →]                                   │ │
│ └─────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ 🔵 INFO  11:00                                      │ │
│ │ Data sync completed — Xero                           │ │
│ │ 342 new transactions imported                        │ │
│ └─────────────────────────────────────────────────────┘ │
│                                                         │
│ THIS WEEK                                               │
│ ...                                                     │
└─────────────────────────────────────────────────────────┘
```

- Filterable tabs: All | Reports | Approvals | Anomalies | System
- Each notification: priority colour | timestamp | title | description | action link
- Bulk actions: mark all read, dismiss all
- Settings gear → links to notification preferences (Settings 9.4)

#### 16.2 Email Digest Preview
- Preview of what the weekly/monthly email digest looks like
- Toggle: "Send me a weekly summary every [Monday ▼] at [9:00 AM ▼]"

---

### 17. ARABIC / RTL LOCALISATION (Year 3 — GCC)

Not a separate screen but a system-wide configuration that affects all screens.

#### 17.1 Language Switcher
- Added to user avatar dropdown (bottom of sidebar): "Language: English ▼"
- Options: English (default) | العربية (Arabic)
- Per-user setting (not org-wide — same org can have users in different languages)

#### 17.2 RTL Layout Changes
When Arabic is selected, the entire UI mirrors:
- Sidebar moves to **right** side
- All text alignment flips to right-to-left
- Charts and tables retain LTR for numerical data but labels/headers are RTL
- Navigation flows right-to-left
- Icons that imply direction (arrows, chevrons) are mirrored

#### 17.3 Arabic Content
- All UI labels, buttons, navigation, and system messages translated
- Agent-generated report content: reports generated in Arabic when language is set to Arabic
  - Executive summaries, recommendations, and action descriptions all in Arabic
  - Financial figures remain in standard numerals (not Eastern Arabic numerals) — configurable
- Draft communications (renegotiation letters, tender docs): generated in Arabic with option to switch to English per document
- Date format: Gregorian (default) with option for Hijri calendar display alongside

#### 17.4 GCC-Specific Compliance Module
- Settings toggle: "GCC Compliance" (alongside DSPT and Procurement Act 2023)
- When enabled:
  - Saudi PDPL (Personal Data Protection Law) compliance checklist in audit trail
  - UAE data residency indicators
  - VAT treatment notes (5% UAE/Saudi VAT) on financial summaries
  - Supplier directory includes GCC supplier verification status

---

### 18. ADMIN SUPER-PANEL (Year 2 — Internal Only)

**Not customer-facing.** An internal admin tool for the Kaha.ai team to manage customers, monitor system health, and handle support.

**Accessed via**: Separate URL (e.g. `admin.kaha.ai`) — restricted to Kaha.ai staff

#### 18.1 Customer Management
- List all organisations: Org Name | Sector | Plan | MRR | # Users | Status | Created Date
- Click org → view all org details, usage stats, data sources, reports generated
- Impersonate user (for support debugging — with audit log)
- Disable/enable org account

#### 18.2 System Health
- API response times (p50, p95, p99)
- Agent task queue depth and processing times
- Data sync success/failure rates across all customers
- LLM API usage: tokens consumed, cost, by model (Claude, GPT-4o, etc.)
- Error rate dashboard with alerting thresholds

#### 18.3 Usage Analytics
- Active users (DAU/WAU/MAU) across all customers
- Reports generated per week/month
- Actions approved/dismissed ratio
- Most-used features (heatmap)
- Agent chat queries per day (Year 2+)

#### 18.4 Billing & Subscriptions
- Customer billing status: Active | Past Due | Trial | Churned
- Contract details: plan tier, annual value, renewal date, onboarding fee status
- Invoice history
- Revenue dashboard: MRR, ARR, churn rate, LTV:CAC

#### 18.5 MCP Network Monitor (Year 2–3)
- Connected suppliers: count, status, response times
- RFQ volume: requests sent, responses received, win rates
- Network health: latency, error rates, authentication issues
- Supplier onboarding pipeline
