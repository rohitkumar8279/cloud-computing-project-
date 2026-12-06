# CampusCare Lite — Serverless Campus Complaint Management System

**Live Deployment:** https://campuscare-lite.rkcloud.workers.dev

CampusCare Lite is a **serverless, event-driven** campus complaint portal built on **Cloudflare Workers**, **Cloudflare D1 (SQLite)**, **Workers Static Assets**, and **Cloudflare Cron Triggers**.  
Students can submit complaints with optional photo or PDF evidence, track their submissions, and view live analytics—while an admin can resolve or reopen complaints and a scheduled cron job generates a daily summary report automatically.

---

## 1. Project Idea & Problem Statement

- **Problem:** In a campus environment, students need an easy way to report issues (Hostel, Mess, Network, Academics, Library, Transport, etc.) and track whether they are resolved, while admins need a quick dashboard and daily summary reports.
- **Cloud Goal:** Build and deploy a full-stack cloud application **without provisioning or managing any 24x7 server (VM)**. The backend runs only on demand when an HTTP request arrives or when the daily cron schedule fires.

---

## 2. Cloud Computing Concepts Demonstrated

| Cloud Concept | Implementation in CampusCare Lite |
|---|---|
| **Serverless / FaaS (Function as a Service)** | Backend logic in `src/index.js` runs as a Cloudflare Worker (`fetch()` and `scheduled()`), with zero server/OS management. |
| **Event-Driven Architecture** | Execution happens only on two events: incoming HTTP requests (`/api/*`) and scheduled cron events. |
| **Managed Database (DBaaS)** | **Cloudflare D1** (`campuscare-db`) provides a serverless SQLite database bound to the Worker via `env.DB`. |
| **Scheduled Triggers (Cron)** | Configured in `wrangler.toml` (`30 2 * * *` UTC = **8:00 AM IST daily**) to automatically record daily summary reports. |
| **Static Asset Hosting at Edge** | `public/index.html` is served directly from Cloudflare's edge network via the `[assets]` binding. |
| **Infrastructure as Code (IaC)** | `wrangler.toml` declaratively defines the Worker entry point, static assets, D1 database binding, and cron trigger. |
| **Secrets Management** | `ADMIN_KEY` is stored encrypted in Cloudflare (`wrangler secret put ADMIN_KEY`) instead of hardcoding credentials. |
| **Scale-to-Zero & Auto-Scaling** | Scales automatically under load and consumes zero compute when idle while staying deployed 24x7. |
| **Shared Responsibility Model** | Cloudflare secures and patches the runtime, network, and hardware; our code handles validation, SQL binding, and admin key checks. |

---

## 3. Traditional Server (IaaS) vs. Serverless (This Project)

| Aspect | Traditional VM / Server (e.g., AWS EC2) | Serverless (Cloudflare Workers + D1) |
|---|---|---|
| **Setup** | Provision VM, install OS, Node.js, reverse proxy, and DB | Write Worker code + `wrangler.toml` + `schema.sql` |
| **Execution** | Runs 24x7 even with zero traffic | Runs only when a request or cron event triggers |
| **Scaling** | Manual load balancers / auto-scaling groups | Automatic at Cloudflare edge |
| **Maintenance** | Manual OS updates, security patches, uptime monitoring | Fully managed by Cloudflare |
| **Cron Jobs** | Server `crontab` fails if the VM is stopped | Managed Cloudflare Cron Trigger runs reliably |
| **Idle Cost** | Paid/consumed while server stays on | Nothing executes while idle (free tier friendly) |

---

## 4. System Architecture

```text
+-------------------------------------------------------------------+
|                        Student / Admin Browser                    |
|              (Single-page UI: public/index.html)                  |
+---------------------------------+---------------------------------+
                                  |
             +--------------------+--------------------+
             | Static UI (/)                           | API Calls (/api/*)
             v                                         v
+-------------------------+               +-------------------------+
| Cloudflare Edge Assets  |               |   Cloudflare Worker     |
|    ([assets] binding)   |               |     (src/index.js)      |
+-------------------------+               |  - fetch() handler      |
                                          |  - scheduled() handler  |
                                          +------------+------------+
                                                       ^
+-------------------------+                            | SQL (env.DB)
| Cloudflare Cron Trigger |----------------------------+
|   "30 2 * * *" (UTC)    |                            v
|   Daily 8:00 AM IST     |               +-------------------------+
+-------------------------+               |     Cloudflare D1       |
                                          |     (campuscare-db)     |
                                          |  - complaints           |
                                          |  - attachments          |
                                          |  - reports              |
                                          +-------------------------+
```

### Cloud Service Mapping (Cloudflare vs. AWS)

| Role | Used in This Project (Cloudflare) | Equivalent in AWS |
|---|---|---|
| Serverless Compute (FaaS) | Cloudflare Workers (`fetch` / `scheduled`) | AWS Lambda |
| API Routing | Worker URL & `/api/*` (`run_worker_first`) | Amazon API Gateway |
| Serverless Database | Cloudflare D1 (SQLite) | Amazon DynamoDB / Aurora Serverless |
| Scheduled Jobs | Cloudflare Cron Triggers | Amazon EventBridge Scheduler |
| Secrets | Wrangler Secrets (`wrangler secret`) | AWS Secrets Manager / SSM |
| Static UI Hosting | Workers Static Assets (`[assets]`) | Amazon S3 + CloudFront |

*(Note: The `CampusCare/` directory in this repository contains the AWS reference architecture, while `campuscare-lite/` is the live, free-tier Cloudflare implementation.)*

---

## 5. Features Implemented

- **Submit Complaint:** Title (max 100 chars), category (`Hostel`, `Mess`, `Network`, `Academics`, `Library`, `Transport`, `Other`), optional location, description (max 500 chars), and optional evidence file (JPG, PNG, or PDF up to 250 KB).
- **Client-Side Image Compression:** Large JPG/PNG photos are automatically resized/compressed in the browser using HTML5 `<canvas>` before upload to stay within the 250 KB limit.
- **Live Dashboard:** Displays Total, Open, Resolved, and Resolution Rate (%) cards fetched from D1.
- **My Complaints & Notifications:** Tracks browser submissions via a local `client_id` and highlights a red notification dot on the bell icon when any of your complaints are marked resolved.
- **All Complaints with Search & Filters:** Filter complaints by status (`open` / `resolved`), category, or keyword search.
- **Admin Panel:** Protected by `x-admin-key`; allows marking complaints as `resolved` or reopening them (`open`), plus triggering a manual summary report.
- **Reports & Category Analytics:** Shows daily cron/manual report history from the `reports` table along with a category-wise bar chart.

---

## 6. Tech Stack & Project Structure

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (`public/index.html`)
- **Backend Runtime:** Cloudflare Workers (ES Modules, `src/index.js`)
- **Database:** Cloudflare D1 (`schema.sql`)
- **Tooling / CLI:** Node.js + Wrangler v4 (`package.json`, `wrangler.toml`)

```text
campuscare-lite/
├── public/
│   └── index.html        # Single-page UI (Dashboard, Submit, My/All Complaints, Admin, Reports)
├── src/
│   └── index.js          # Cloudflare Worker: HTTP API (fetch) + Cron job (scheduled)
├── schema.sql            # D1 SQL schema: complaints, attachments, reports tables
├── wrangler.toml         # IaC config: Worker name, [assets], [triggers] cron, [[d1_databases]]
├── package.json          # npm scripts for dev, DB migrations, deploy, and logs
├── .dev.vars             # Local-only ADMIN_KEY (git-ignored)
└── README.md             # Project documentation
```

---

## 7. Database Schema (`schema.sql`)

1. **`complaints`** — Stores complaint records:
   - `id`, `title`, `category`, `location`, `description`, `status` (`open` / `resolved`), `submitted_by`, `client_id`, `created_at`, `resolved_at`
2. **`attachments`** — Stores optional uploaded evidence (Base64 encoded, max 250 KB):
   - `complaint_id`, `file_name`, `mime`, `data`
3. **`reports`** — Stores periodic summary snapshots generated by cron or manual admin trigger:
   - `id`, `run_at`, `trigger_type` (`cron` / `manual`), `open_count`, `resolved_count`, `total_count`

---

## 8. API Endpoints (`src/index.js`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/complaints` | Public | Validates input & magic bytes of optional attachment, inserts into D1 (`201`) |
| `GET` | `/api/complaints` | Public | Lists up to 100 latest complaints (supports `?client_id=` filter) |
| `GET` | `/api/complaints/:id/attachment` | Public | Streams binary attachment with `nosniff` and restrictive CSP headers |
| `PATCH` | `/api/complaints/:id` | Admin (`x-admin-key`) | Updates status to `open` or `resolved` and sets/clears `resolved_at` |
| `GET` | `/api/stats` | Public | Returns `total`, `open`, `resolved`, `rate`, and `by_category` counts |
| `GET` | `/api/reports` | Public | Lists up to 20 latest generated summary reports |
| `POST` | `/api/run-report` | Admin (`x-admin-key`) | Manually invokes `generateReport(env, "manual")` |

---

## 9. Security Measures

- **Secret Protection:** `ADMIN_KEY` is stored via `wrangler secret put ADMIN_KEY` in Cloudflare (and `.dev.vars` locally, which is git-ignored). Missing/wrong `x-admin-key` returns `401 Unauthorized`.
- **Magic-Byte File Verification:** `sniffMime()` inspects the actual file header bytes (`PNG`, `JPEG`, `PDF`) rather than trusting file extensions or client MIME types.
- **Safe Attachment Serving:** Attachments are served with `x-content-type-options: nosniff` and `content-security-policy: sandbox; default-src 'none'; img-src 'self' data:`.
- **SQL Injection Prevention:** All D1 queries use parameterized `.bind(...)` statements.
- **XSS Prevention:** UI renders all user-supplied fields using `textContent` rather than `innerHTML`.

---

## 10. End-to-End Setup & Deployment Steps

### Prerequisites
- Node.js (v22+) and npm
- A free Cloudflare account (no credit card required for Workers + D1 free tier)

### Step 1: Install Dependencies & Run Locally
```powershell
cd campuscare-lite
npm install
echo ADMIN_KEY=admin123 > .dev.vars
npm run db:local
npm run dev
```
- Local app runs at `http://localhost:8787`.
- Test local cron execution by visiting `http://localhost:8787/__scheduled?cron=30+2+*+*+*`.

### Step 2: Authenticate Wrangler with Cloudflare
```powershell
npx wrangler login
```

### Step 3: Create & Bind Cloudflare D1 Database
```powershell
npx wrangler d1 create campuscare-db
```
Copy the returned `database_id` into `wrangler.toml` under `[[d1_databases]]`:
```toml
[[d1_databases]]
binding = "DB"
database_name = "campuscare-db"
database_id = "4de3f06e-6d24-408f-bddb-5ae0c11438ca"
```

### Step 4: Initialize Remote Database Tables
```powershell
npm run db:remote
```

### Step 5: Set Production Admin Secret
```powershell
npx wrangler secret put ADMIN_KEY
```

### Step 6: Deploy to Cloudflare Edge
```powershell
npm run deploy
```
This publishes both the static UI and Worker API + Cron trigger to:  
**https://campuscare-lite.rkcloud.workers.dev**

### Step 7: Live Tail Logs (Optional Monitoring)
```powershell
npm run logs
```

---

## 11. Live Presentation / Demo Script (5-Minute Walkthrough)

1. **Introduction (30s):** Open https://campuscare-lite.rkcloud.workers.dev and explain that the entire app runs serverless on Cloudflare edge without any always-on VM.
2. **Submit Complaint (1m):** Fill in a sample complaint, attach an image/PDF, submit, and show the live Dashboard counters updating immediately.
3. **Database Persistence (30s):** Open **All Complaints**, search/filter, and refresh the page to prove data is persisted in Cloudflare D1.
4. **Admin Security & Resolution (1m):** Open **Admin Panel**, enter an incorrect key to demonstrate `401 Unauthorized`, then enter the correct `ADMIN_KEY` and mark the complaint as **resolved** (showing the notification bell dot update).
5. **Cron & Reports (1m):** Click **Run report now**, open **Reports**, and show the new summary row + category chart. Explain that the exact same `generateReport()` logic runs automatically every day at **8:00 AM IST** via `[triggers]`.
6. **Cloudflare Dashboard / IaC Wrap-Up (1m):** Briefly show `wrangler.toml` (IaC), `schema.sql`, and the Cloudflare Workers & Pages dashboard (Cron Trigger + Logs).

---

## 12. Known Limitations & Future Scope

- Single shared `ADMIN_KEY` instead of multi-user role-based authentication (e.g., JWT / OAuth).
- "My Complaints" uses a browser-generated `client_id` in `localStorage` rather than student login accounts.
- Attachments are stored as Base64 in D1 (250 KB limit); a production upgrade would store files in **Cloudflare R2** or **AWS S3**.
- Email/push notifications are not yet integrated.
