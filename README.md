# Western Mart POS — System Analysis & Analytics README

> **Code name:** `meduim-pos` · **Domain:** Dual-currency Point of Sale (USD/KHR), KHQR payments, inventory control, and sales forecasting for a single small retail shop in Phnom Penh, Cambodia.

---

## Demo Link

> **Production Deployment Status:** Not deployed to a live host yet. The repository includes a ready-to-deploy Render Blueprint ([`../render.yaml`](../render.yaml)) and deployment guide ([`../docs/deploy-render.md`](../docs/deploy-render.md)).

| Environment | URL | Notes |
|---|---|---|
| **Planned Production (Render)** | `https://western-mart-pos.onrender.com` *(placeholder — not live yet)* | Blueprint configured for Render Free plan, Ohio region (matching Neon `us-east-2`), health check at `/api/health` |
| **Source Repository** | [github.com/TkVisalsak/POS-system](https://github.com/TkVisalsak/POS-system) | Public git remote configured on `origin` |
| **Local Web App (Dev)** | `http://localhost:5173` | Vite dev server with `/api` proxy to Express |
| **Local API Health Check** | `http://localhost:3000/api/health` | Returns `{"ok":true}` when PostgreSQL is reachable |
| **Phase 0 UI Prototype** | `http://localhost:5180/preview.html` | Mock-data preview served from `web/prototype/` |

---

## Table of Contents

1. [Demo Link](#demo-link)
2. [Business Understanding](#business-understanding)
   - [Context & Problem Statement](#context--problem-statement)
   - [Objectives & Scope](#objectives--scope)
   - [Stakeholders & Role-Based Access](#stakeholders--role-based-access)
   - [Core Business Questions (Q1–Q4)](#core-business-questions-q1q4)
3. [Data Understanding](#data-understanding)
   - [Database Schema Overview (16 Tables)](#database-schema-overview-16-tables)
   - [Entity-Relationship Diagram](#entity-relationship-diagram)
   - [Data Rules, Constraints & Integrity](#data-rules-constraints--integrity)
   - [Currency, Time Zone & Settings Model](#currency-time-zone--settings-model)
   - [Demo Dataset Profile](#demo-dataset-profile)
   - [Data Access Security (`insights_rw`)](#data-access-security-insights_rw)
4. [Screenshot of Visualization](#screenshot-of-visualization)
   - [System Analysis & Demo Metrics Overview](#system-analysis--demo-metrics-overview)
   - [Q1: Sales Trend & 14-Day Revenue Forecast](#q1-sales-trend--14-day-revenue-forecast)
   - [Q2: Product Health Classification](#q2-product-health-classification)
   - [Q3: Popular Products & Biggest Movers](#q3-popular-products--biggest-movers)
   - [Q4: Peak Times Heatmap & Weekly Profile](#q4-peak-times-heatmap--weekly-profile)
5. [Technology](#technology)
6. [Setup](#setup)
   - [Prerequisites](#prerequisites)
   - [Local Development Setup](#local-development-setup)
   - [Database & Demo Data Initialization](#database--demo-data-initialization)
   - [Nightly Insights Job (Python)](#nightly-insights-job-python)
   - [Running Automated Tests](#running-automated-tests)
   - [Production Build & Deployment](#production-build--deployment)
7. [Approach](#approach)
   - [System Architecture](#system-architecture)
   - [Backend Layering & Engineering Decisions](#backend-layering--engineering-decisions)
   - [Security & Financial Correctness Strategy](#security--financial-correctness-strategy)
   - [Analytics & Forecasting Methodology](#analytics--forecasting-methodology)
8. [Status](#status)
   - [Implementation Phases](#implementation-phases)
   - [Verification & Test Results](#verification--test-results)
   - [Known Limitations & Future Work](#known-limitations--future-work)
9. [Credit](#credit)

---

## Business Understanding

### Context & Problem Statement

Small retail shops in Cambodia routinely operate in **two currencies simultaneously**: prices are listed in **US Dollars (USD)**, customers pay in USD, **Cambodian Riel (KHR)**, **Bakong KHQR**, or split combinations, and change is typically returned as whole USD bills plus riel rounded to the nearest 100៛. Standard off-the-shelf POS tools rarely handle these mechanics reliably or provide trustworthy, small-shop analytics.

This system addresses four core operational pain points:

1. **Manual change & rounding errors** — Mixing USD/KHR cash during rush hours causes drawer discrepancies.
2. **Inventory drift** — Without unified tracking of sales, refunds, restocks, and adjustments, stock counts go out of sync with reality.
3. **Uncontrolled cashier mistakes** — Double taps, duplicate submissions, unauthorized refunds, and untracked stock edits cost money and lack auditability.
4. **Lack of actionable insight** — Raw transaction logs do not tell the owner whether revenue is trending up, which items are dead stock, what sells best, or when to schedule staff.

### Objectives & Scope

| Objective | How the System Meets It |
|---|---|
| Accurate dual-currency till | Exact integer arithmetic for USD (cents), KHR (riel), mixed change (`100×riel` units), and local KHQR QR generation |
| Always-accurate stock | Transactional stock updates with `FOR UPDATE` row locking, `stock_qty >= 0` DB constraint, and full `stock_movements` audit log |
| Protected sensitive actions | Owner 4–6 digit bcrypt-hashed PIN approval required for refunds, product deletions (by Inventory), and stock adjustments |
| End-of-day cash control | Daily cash drawer reconciliation comparing expected vs. counted USD/KHR, preserving redo history via `superseded_at` |
| Honest business analytics | Live SQL reports (`● Actual`) paired with nightly ML forecasts (`◇ Forecast`) that only display when beating a baseline |
| Bilingual Cambodia-first UX | Full English / Khmer interface (`Kantumruy Pro` + `Plus Jakarta Sans`) and bilingual 58/80 mm thermal receipts |

**In scope:** One shop, browser-based tills (tablet/laptop), three RBAC roles, customer-facing display via SSE, Bakong KHQR generation, nightly analytics.  
**Out of scope:** Multi-branch support, VAT/tax calculations, loyalty programs, and automatic bank webhook verification of KHQR payments (cashier confirms manually).

### Stakeholders & Role-Based Access

Enforced server-side across all **40 API endpoints** (39 mounted route handlers + `/api/health`) and reflected in the UI navigation:

| Screen / Capability | `OWNER` | `CASHIER` | `INVENTORY` |
|---|:---:|:---:|:---:|
| **Sell** (till, KHQR, split payment, receipts) | ✅ | ✅ | ❌ |
| **Customer Display** (`#display`, live SSE stream) | ✅ | ✅ | ❌ |
| **Sales History & Refunds** | ✅ (any date) | ✅ (today only; refund needs Owner PIN) | ❌ |
| **Products & Categories** (photos, pricing) | ✅ | View only (no cost price) | ✅ (delete needs Owner PIN) |
| **Stock** (restock, adjust, movement history) | ✅ | Low-stock alert only | ✅ (adjust needs Owner PIN) |
| **Daily Close** (cash reconciliation & redo) | ✅ | ❌ | ❌ |
| **Insights** (Q1–Q4 charts & forecasts) | ✅ | ❌ | ❌ |
| **Settings** (37 configurable rules & KHQR) | ✅ | Public subset only | Public subset only |
| **Users** (accounts, roles, passwords, PIN) | ✅ | Change own password | Change own password |

> *Note:* The `INVENTORY` role and Bakong KHQR settings were added in migration [`0004_inventory_role_and_khqr.sql`](../db/migrations/0004_inventory_role_and_khqr.sql).

### Core Business Questions (Q1–Q4)

| ID | Business Question | Insights Tab | Data Source |
|---|---|---|---|
| **Q1** | *Where are sales heading?* | Sales Trend | Live SQL (`trend()`) for daily/weekly actuals + Nightly Python (`q1_forecast()`) for 14-day forecast with 80% interval |
| **Q2** | *Which products are rising or failing?* | Product Health | Nightly Python (`q2_trends()` + `classify()`): `RISING`, `DECLINING`, `STABLE`, `FAILING`, `NEW` + cash tied up in dead stock |
| **Q3** | *What is popular?* | Popular | Live SQL (`popular()`): Top 10 by units, revenue, profit; top 8 biggest movers on finished days |
| **Q4** | *When are the peaks?* | Peak Times | Live SQL (`peaks()`) 8-week totals + Nightly Python (`q4_profile()` + `find_peaks()`) top 3 non-overlapping 2-hour windows |

---

## Data Understanding

### Database Schema Overview (16 Tables)

Defined across four plain-SQL migrations in [`../db/migrations/`](../db/migrations/) and executed via `node-pg-migrate`:

- **`0001_core.sql`** — `business_date()` function + 12 core operational tables
- **`0002_insights.sql`** — 4 analytics output tables + restricted `insights_rw` PostgreSQL role
- **`0003_regression_forecast.sql`** — Adds `REGRESSION` method, `holiday` column, and `regression_mae_usd`
- **`0004_inventory_role_and_khqr.sql`** — Adds `INVENTORY` role and 4 KHQR merchant settings

| Domain | Tables | Purpose |
|---|---|---|
| **Auth & Sessions (2)** | `users`, `user_sessions` | Bcrypt credentials, role (`OWNER`, `CASHIER`, `INVENTORY`), PIN lockout state, Postgres session store (`pos.sid`) |
| **Configuration (1)** | `settings` | 37 runtime JSONB business rules, each keeping an immutable `default_value` alongside the active `value` |
| **Catalog & Stock (3)** | `categories`, `products`, `stock_movements` | Bilingual names, unique barcodes, `bytea` WebP images (max 300 KB), non-negative stock, append-only movement ledger |
| **Sales & Refunds (5)** | `sales`, `sale_items`, `sale_payments`, `refunds`, `refund_items` | Idempotent `client_uuid`, global `receipt_no_seq` (starts 1001), captured `khr_rate` & `unit_cost`, split payments, partial refunds |
| **Reconciliation (1)** | `daily_closes` | Daily expected vs. counted USD/KHR, generated `diff_*` columns, KHQR totals, redo audit via `superseded_at` |
| **Insights & ML (4)** | `insight_runs`, `sales_forecast`, `product_trends`, `hourly_profile` | Nightly run log (`RUNNING`/`OK`/`FAILED`), MAE scores, 14-day forecasts with holidays, product health labels, 7×24 hourly profile |

### Entity-Relationship Diagram

```mermaid
erDiagram
  users ||--o{ sales : "rings up"
  users ||--o{ refunds : "processes / approves"
  users ||--o{ stock_movements : "records / approves"
  users ||--o{ daily_closes : closes
  categories ||--o{ products : groups
  products ||--o{ sale_items : "sold as"
  products ||--o{ stock_movements : "tracks qty"
  products ||--o{ product_trends : classified
  sales ||--|{ sale_items : contains
  sales ||--|{ sale_payments : "paid via"
  sales ||--o{ refunds : "refunded by"
  sales ||--o{ stock_movements : "SALE moves"
  refunds ||--|{ refund_items : contains
  sale_items ||--o{ refund_items : "returned from"
  refunds ||--o{ stock_movements : "REFUND moves"
  insight_runs ||--o{ sales_forecast : produces
  insight_runs ||--o{ product_trends : produces
  insight_runs ||--o{ hourly_profile : produces
```

### Data Rules, Constraints & Integrity

Critical invariants are enforced **twice** — in application services and inside PostgreSQL itself:

| Rule / Invariant | Database Enforcement |
|---|---|
| Stock can never go negative | `CHECK (stock_qty >= 0)` on `products` and `CHECK (qty_after >= 0)` on `stock_movements` |
| No duplicate sales/refunds (double-click safety) | `UNIQUE` constraint on `sales.client_uuid` and `refunds.client_uuid` |
| Sale arithmetic balances exactly | `CHECK (total_usd = subtotal_usd - line_discount_usd - order_discount_usd)` |
| Line net revenue balances exactly | `CHECK (net_usd = qty * unit_price - line_discount_usd - order_discount_share_usd)` |
| Single currency per payment leg | `CHECK ((amount_usd IS NULL) <> (amount_khr IS NULL))` on `sale_payments` |
| No over-refunding a sold line | `AFTER INSERT OR UPDATE` PL/pgSQL trigger `check_refund_qty()` raises `check_violation` |
| One active daily close per business day | Partial unique index `daily_closes_current_idx (business_date) WHERE superseded_at IS NULL` |
| Audit trail consistency | `CHECK` constraints tying `SALE`/`REFUND` movements to foreign keys and `RESTOCK` to `unit_cost` |
| Only owners can hold a PIN | `CHECK (role = 'OWNER' OR pin_hash IS NULL)` on `users` |
| Image metadata consistency | `CHECK ((image IS NULL) = (image_type IS NULL))` on `products` |

### Currency, Time Zone & Settings Model

- **Money types:** USD is `NUMERIC(12,2)` (returned by `pg` as strings, never JS floats); KHR is `integer` riel. Historical `khr_rate` and `unit_cost` are snapshotted per transaction so future rate/cost changes never rewrite history.
- **Business date:** Immutable SQL function `business_date(ts timestamptz)` maps timestamps to `(ts AT TIME ZONE 'Asia/Phnom_Penh')::date` (UTC+7, no DST). Indexed on `sales` so "today", daily closes, and all analytics share the same shop calendar. `DATE` values are returned from `pg` as plain `'YYYY-MM-DD'` strings to avoid server timezone shifts.
- **37 Settings keys:** Stored in `settings` (`33` core + `4` KHQR). Defaults include `khr_rate = 4100`, `khr_rounding_step = 100`, `khr_rounding_mode = "HALF_UP"`, `cost_method = "WEIGHTED_AVG"`, `trend_window_days = 28`, `dead_stock_days = 30`, `forecast_min_weeks = 8`, `forecast_horizon_days = 14`, `forecast_interval_pct = 80`, `opening_hour = 6`, `closing_hour = 22`, and `khqr_expiry_minutes = 10`.

### Demo Dataset Profile

`npm run seed:demo` generates a **deterministic 183-day simulation** across **27 products** (with WebP photos in `db/demo-images/`):

- **Volume:** ~77 sales/day (documented runs produced **14,100 sales / 23,223 lines / 56 refunds / 23,979 stock movements / 182 daily closes** locally, and **14,084 sales** on Neon).
- **Behavior modeled:** Weighted-average restocks, lunch & evening peaks, USD/KHR/KHQR/split payments, occasional discounts, ~1-in-250 refund rate, daily closes with occasional small variances, and an exchange rate transition (`4,080 → 4,100`).
- **Embedded product patterns:** Rising (Caffè Latte, Flat White, Kuy Teav, Grilled Sausage, Oreo), Declining (Americano, Doritos), Dead stock/Failing (Snickers Bar, Cheez-It Crackers), New (Matcha Latte, Num Pang Sandwich, Espresso Macchiato), and Out-of-stock (Coca-Cola).
- **Important caveat:** Demo sales do **not** simulate Cambodian holiday dips, so the holiday coefficients in OLS regression are verified via unit tests rather than demo data. `settings.demo_data = true` marks demo runs in `insight_runs.is_demo` (the on-screen DEMO banner was removed on request on 2026-10-20).

### Data Access Security (`insights_rw`)

The nightly Python analytics job authenticates with the least-privilege **`insights_rw`** PostgreSQL role:

- **Allowed:** `SELECT` on `sales`, `sale_items`, `refunds`, `refund_items`, `products`, `categories`, `settings`; `SELECT`/`INSERT`/`UPDATE` on the 4 insight tables + `insight_runs_id_seq`.
- **Denied:** Cannot read `users` or `user_sessions`, cannot modify sales/settings, and cannot `DELETE` any row.

---

## Screenshot of Visualization

All screenshots below are real captures from the Western Mart POS Insights module (demo dataset) copied into [`./assets/`](./assets/), accompanied by a generated system-analysis overview chart.

### System Analysis & Demo Metrics Overview

Summary visualization comparing documented walk-forward forecast errors across two demo runs, Q2 Product Health distribution, PostgreSQL table breakdown, and automated QA coverage:

![System Analysis and Demo Metrics Overview](./assets/system-metrics-overview.png)

### Q1: Sales Trend & 14-Day Revenue Forecast

Shows daily actual revenue (solid blue line) seamlessly joined to the 14-day forecast (dashed line) with its shaded 80% prediction interval, plus the walk-forward MAE comparison panel and upcoming Cambodian public holiday note:

![Q1 Sales Trend and 14-Day Forecast](./assets/insights-sales-trend.png)

*Observed snapshot (2026-10-20 demo data):* Weekly revenue $303.57 (`▼ 6.5%` vs prior week), weekly profit $170.24, 14-day forecast $3,387.66. **Holt-Winters** selected with MAE **$22.78/day** vs Regression $22.89/day vs Baseline $25.12/day (beats baseline by 9%).

### Q2: Product Health Classification

Displays rule-based health labels (`RISING`, `DECLINING`, `STABLE`, `FAILING`, `NEW`) comparing the last 28 days against the prior 28 days, with filter cards and a dead-stock cash-tied-up alert banner:

![Q2 Product Health Classification](./assets/insights-product-health.png)

*Observed snapshot (2026-10-20 demo data):* 27 active products — **4 Rising**, **4 Declining**, **14 Stable**, **2 Failing** ($24.15 / 99,000៛ tied up at cost), and **3 New** (< 8 weeks old).

### Q3: Popular Products & Biggest Movers

Live SQL ranking toggleable by **This week / This month** and **Units / Revenue / Profit**, paired with the **Biggest movers vs last period** panel (comparing finished days only):

![Q3 Popular Products and Biggest Movers](./assets/insights-popular.png)

*Observed snapshot (2026-10-20 demo data):* Top sellers by units led by Vital Water 500ml (30), Grilled Sausage (24), and Oreo (17).

### Q4: Peak Times Heatmap & Weekly Profile

Combines the 8-week live transaction-count heatmap (actual totals) with the nightly average hourly profile highlighting the **top 3 non-overlapping 2-hour peak windows** inside shop opening hours (06:00–22:00):

![Q4 Peak Times Heatmap and Weekly Profile](./assets/insights-peak-times.png)

*Observed snapshot (2026-10-20 demo data):* Peak #1 **Fri 11:00–13:00** (~27 tx/2h), Peak #2 **Tue 11:00–13:00** (~26.5 tx/2h), Peak #3 **Wed 11:00–13:00** (~26.1 tx/2h).

---

## Technology

Exact versions verified from [`../package.json`](../package.json), [`../web/package.json`](../web/package.json), [`../insights/requirements.txt`](../insights/requirements.txt), [`../.nvmrc`](../.nvmrc), and [`../.github/workflows/insights.yml`](../.github/workflows/insights.yml):

| Layer | Technology & Version | Role |
|---|---|---|
| **Runtime** | Node.js `24` (`.nvmrc`; `>=22.12` supported), Python `3.13` | Server runtime & nightly analytics job |
| **Backend API** | `express` `^5.3.0`, `zod` `^4.6.7` | REST JSON API (`/api/*`), native async error forwarding, strict input validation |
| **Auth & Security** | `express-session` `^1.19.0`, `connect-pg-simple` `^10.0.0`, `bcrypt` `^6.0.0` | Postgres-backed sessions, `HttpOnly`/`SameSite=Lax`/`Secure` cookies, CSRF `jsonOnly` guard, rate limiting, bcrypt password & PIN hashing |
| **KHQR Payments** | `bakong-khqr` `^1.0.20` (override `axios@1.20.0`), `qrcode` `^1.5.4` | Local National Bank of Cambodia KHQR string generation & QR canvas rendering |
| **Frontend Web App** | `react` `^19.3.0`, `react-dom` `^19.3.0`, `vite` `^8.3.4`, `@vitejs/plugin-react` `^6.1.2` | SPA till, back-office screens, and SSE customer display |
| **Styling & Charts** | `tailwindcss` `^4.3.3`, `@tailwindcss/vite` `^4.3.3`, `recharts` `^3.10.1` | Touch-friendly light theme, bilingual typography (`Plus Jakarta Sans` + `Kantumruy Pro`), interactive charts |
| **Database** | PostgreSQL `18` (Neon serverless + local `embedded-postgres` `^18.4.0-beta.17`), `pg` `^8.23.1`, `node-pg-migrate` `^9.0.0` | Pooled app connections, direct migration connections, SQL migrations |
| **Data Science / ML** | `pandas` `3.0.6`, `numpy` `2.5.4`, `statsmodels` `0.15.0`, `psycopg[binary]` `3.3.6`, `holidays` `0.106` | Holt-Winters smoothing, OLS regression, Cambodian lunar holidays, rule-based labeling |
| **Testing** | `vitest` `^5.0.4`, `supertest` `^7.3.1`, Python `unittest` | Money math, checkout logic, HTTP integration/concurrency tests, ML unit tests |
| **CI/CD & Hosting** | GitHub Actions (`cron: "0 19 * * *"` UTC = 02:00 Phnom Penh), Render Blueprint (`render.yaml`) | Automated nightly insights pipeline & single-service web deployment |

---

## Setup

### Prerequisites

- **Node.js** `22.12+` (recommended: `24 LTS` per `.nvmrc`) and `npm`
- **Python** `3.13` (for the nightly insights script and its unit tests)
- **PostgreSQL 17+** (a [Neon](https://neon.tech) project with `main` and `dev` branches, or local Postgres)

### Local Development Setup

```sh
# 1. Install server + web workspace dependencies
npm install

# 2. Configure environment variables (never commit .env)
cp .env.example .env
# Edit .env: set DATABASE_URL (pooled), DIRECT_URL (direct), and SESSION_SECRET
```

Start the API and frontend dev servers in two terminals:

```sh
npm run dev      # Express API on http://localhost:3000 (watch mode)
npm run dev:web  # Vite dev server on http://localhost:5173 (proxies /api → :3000)
```

### Database & Demo Data Initialization

```sh
npm run migrate:up          # Apply migrations 0001 → 0004 via DIRECT_URL
npm run seed                # Create owner & cashier logins (prints credentials once if unset in .env)
npm run seed:demo           # Dev only: 27 products + 6 months of demo sales (sets demo_data = true)
npm run db:insights-login   # Set password for insights_rw role (requires INSIGHTS_DB_PASSWORD in .env)
```

*Rollback / reset utilities:*
- `npm run migrate:down` rolls back the most recent migration.
- `SEED_ALLOW_RESET=1 npm run seed:demo -- --reset` wipes products, sales, and insights on **dev only** (users kept).

### Nightly Insights Job (Python)

```sh
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\pip install -r insights/requirements.txt
# macOS / Linux:
# .venv/bin/pip install -r insights/requirements.txt

# Run once manually (use the direct, non-pooler insights_rw URL)
INSIGHTS_DATABASE_URL="postgresql://insights_rw:...@.../neondb?sslmode=require" .venv/Scripts/python insights/run.py
```

For automated nightly runs at **02:00 Asia/Phnom_Penh (`0 19 * * *` UTC)**, set the GitHub Actions repository secret `INSIGHTS_DATABASE_URL` for [`.github/workflows/insights.yml`](../.github/workflows/insights.yml).

### Running Automated Tests

```sh
# Server, money, checkout, concurrency & API tests (55 tests)
# Uses TEST_DATABASE_URL if set (WIPES it!), else spins up a throwaway embedded-postgres instance
npm test

# Python analytics unit tests (8 tests, no database required)
cd insights
python -m unittest test_run.py
```

### Production Build & Deployment

```sh
npm ci --include=dev && npm run build && npm run migrate:up
NODE_ENV=production DATABASE_URL=... SESSION_SECRET=... npm start
```

Express automatically serves both `/api/*` and the compiled SPA from `web/dist` as a single HTTPS service (configured in [`../render.yaml`](../render.yaml) with health check `/api/health`).

---

## Approach

### System Architecture

```mermaid
flowchart LR
  subgraph Shop["Shop Devices"]
    Till["Till Browser\n(Tablet / Laptop)"]
    Display["Customer Screen\n(#display via SSE)"]
  end

  subgraph App["Single Node.js Process (Express 5)"]
    Static["Static React SPA\n(web/dist)"]
    API["JSON API\n(/api/* · 40 endpoints)"]
    SSE["In-Memory SSE Hub\n(display.service.js)"]
    API --- SSE
  end

  subgraph DB["Neon PostgreSQL 18"]
    Pooler["Pooled Endpoint\n(DATABASE_URL)"]
    Direct["Direct Endpoint\n(DIRECT_URL / INSIGHTS_DATABASE_URL)"]
    PG[("16 Tables\n12 Core · 4 Insights")]
    Pooler --> PG
    Direct --> PG
  end

  subgraph Batch["GitHub Actions (02:00 UTC+7)"]
    Py["insights/run.py\n(role: insights_rw)"]
  end

  Till -- "HTTPS + pos.sid cookie" --> API
  Till -- "SPA" --> Static
  Display -- "EventSource /api/display/events" --> SSE
  API -- "pg Pool (max 5)" --> Pooler
  Py -- "psycopg (least privilege)" --> Direct
```

### Backend Layering & Engineering Decisions

Every API feature follows a strict 5-layer separation under [`../server/src/`](../server/src/):

1. **Routes (`routes/`, 13 files)** — Map URL + HTTP method to role guards (`requireUser`, `requireRole`) and controllers.
2. **Controllers (`controllers/`, 12 files)** — Thin request handlers; parse input, enforce `ownerApproval()` PIN checks, return HTTP status codes. No SQL.
3. **Validators (`validators/`, 8 files)** — Zod schemas requiring USD strings (`"12.50"`) and integer riel — never floats.
4. **Services (`services/`, 13 files)** — Business logic and parameterized SQL wrapped in `withTransaction` when atomic.
5. **Pure Libraries (`lib/`, 3 files)** — `money.js`, `checkout.js`, and `http-error.js`. **`money.js` is shared directly** by the backend, the React frontend, and `db/seed.js` so till previews and saved totals compute identically (though the server always re-prices from DB records).

**Notable performance & reliability patterns:**
- **Single-statement checkout CTE:** `createSale` inserts the sale, items, stock decrements, movement ledger, and payment rows in one SQL statement (`WITH s AS (...), items AS (...), stock AS (...), moves AS (...), pays AS (...)`), cutting cross-region Neon latency for a 3-line sale from **6.2–8.3 s → 2.8–3.5 s**.
- **Deadlock-free row locking:** Product rows are locked with `SELECT ... FOR UPDATE` in sorted `id` order so concurrent tills never deadlock or oversell.
- **Session efficiency:** `disableTouch: true` avoids rewriting `user_sessions` on every request while preserving a 16-hour login window.
- **Zero-storage deploy:** Product photos are resized in the browser to ~256 px WebP and stored as `bytea` in PostgreSQL (capped at 300 KB).
- **Offline-friendly barcode scanning:** Rapid key bursts (< 80 ms between keys ending in Enter) add matching barcodes to the cart even when the search input is unfocused.

### Security & Financial Correctness Strategy

- **No floating-point money:** All arithmetic uses integer cents, integer riel, or `cents × rate` ("riel×100") integer units for mixed USD/KHR change calculations.
- **CSRF defense without CORS overhead:** `jsonOnly` middleware rejects non-GET/HEAD/OPTIONS writes without `Content-Type: application/json` (`415`), and cookies use `HttpOnly; SameSite=Lax; Secure` (in production).
- **Brute-force protection:** Login rate limiting (`10` failures per `username|ip` per 15 min → `429`), dummy bcrypt hash checks to resist username enumeration, and Owner PIN lockout (`5` failures → 5-minute lock → `423`).
- **Session fixation prevention:** Session ID is regenerated on every login; deactivated users are locked out on the very next request via `loadUser`.

### Analytics & Forecasting Methodology

Implemented in [`../insights/run.py`](../insights/run.py):

1. **Data preparation:** Net daily revenue (`sale_items.net_usd` on sale date minus `refund_items.amount_usd` on refund date) on Phnom Penh business dates up to **yesterday** (excluding today's partial day). Missing days filled with `0.0`.
2. **Q1 competing forecasters** (minimum `8` weeks of history required):
   - **Baseline (`BASELINE`):** Mean of the same weekday over the last 4 weeks.
   - **Holt-Winters (`HOLT_WINTERS`):** Additive damped trend + additive 7-day seasonality (`statsmodels.tsa.holtwinters.ExponentialSmoothing`); 80% interval from 1,000 simulated paths.
   - **Linear Regression (`REGRESSION`):** OLS (`statsmodels.api.OLS`) on linear trend + weekday dummies + 4 Cambodian holiday groups (`khmer_new_year`, `pchum_ben`, `water_festival`, `other_holiday`) fetched dynamically via the `holidays` (`KH`) package so lunar dates are never hard-coded. Unseen holiday groups produce zero effect.
   - **Selection rule:** Up to **8 rolling weekly walk-forward origins** (14-day horizon, ≥ 28 days training) scored by **MAE**. The lowest-MAE model wins **only if it beats `BASELINE`**; otherwise `BASELINE` is shown with empirical residual quantiles. All outputs are clipped at `0`.
3. **Q2 product classification order:** `NEW` (< 56 days) → `FAILING` (stock > 0 & no sale in ≥ 30 days) → `RISING` (≥ +5 units **and** ≥ +25% or from zero) → `DECLINING` (≤ −5 units **and** ≤ −25%) → `STABLE`. Requiring **both** unit and percentage thresholds prevents noise on low-volume items.
4. **Q4 peak window detection:** Greedy selection of top `3` non-overlapping `2`-hour consecutive windows fully inside opening hours (`06:00–22:00`), ranked by sum of 8-week average hourly transactions.

---

## Status

### Implementation Phases

| Phase | Deliverable | Current Status |
|---|---|---|
| **0** | Single-file React prototype (`Sell` + `Insights`) | ✅ Approved |
| **1** | Neon setup, SQL migrations (`0001`–`0004`), deterministic seed, ERD | ✅ Complete & tested (local + Neon) |
| **2** | Express 5 JSON API, RBAC (`OWNER`/`CASHIER`/`INVENTORY`), KHQR, SSE display | ✅ Complete (**55 / 55 tests pass**) |
| **3** | Bilingual React 19 SPA (8 core screens + Login + Customer Display) | ✅ Complete (headless Chrome verified) |
| **4** | Live SQL Actual reports (Q1–Q4) | ✅ Complete & tested |
| **5** | Nightly Python insights (Holt-Winters, OLS + KH holidays, Q2, Q4) + GitHub Action | ✅ Complete (**8 / 8 unit tests pass**) |
| **6** | Production build, Render Blueprint (`render.yaml`), deploy guide | 🟡 Ready to deploy (**live host not yet deployed**) |

### Verification & Test Results

| Check | Result | Notes |
|---|---|---|
| **Server & API tests (`npm test`)** | ✅ **55 / 55 pass** (local); **42 / 42 pass** (Neon prior run) | Money math, checkout, stock race conditions, PIN lockouts, deadlock regression tests, KHQR, customer display |
| **Python insights tests (`test_run.py`)** | ✅ **8 / 8 pass** | Classification rules, non-overlapping peaks, baseline, Cambodian lunar holidays, unseen holiday safety |
| **Forecast accuracy (demo data)** | ✅ Verified | `2026-10-15` Neon run: Regression **$25.69**, Holt-Winters $26.48, Baseline $29.59 · `2026-10-20` UI run: Holt-Winters **$22.78**, Regression $22.89, Baseline $25.12 |
| **Headless Chrome E2E click-through** | ✅ Pass | Cashier + Owner flows, wrong/right PIN, Khmer tablet & phone widths, zero unexpected JS errors |
| **Production mode check** | ✅ Pass | Refuses boot without `SESSION_SECRET`; serves SPA deep links; `HttpOnly; Secure; SameSite=Lax` cookie behind proxy |
| **Cross-region Neon latency (OH ↔ KH)** | ⚠️ Measured | ~300 ms/RTT → 2.8–3.5 s per 3-line sale, 7.0 s full Insights load; **co-locating app + DB in Singapore (`ap-southeast-1`)** will reduce RTT to ~1 ms |

### Known Limitations & Future Work

- **Not yet tested on physical hardware / live services:** real thermal receipt printers (58/80 mm), physical USB barcode scanners, real mobile/tablet devices, live Render deployment, and GitHub Actions execution on GitHub.
- **Manual KHQR confirmation:** QR generation is real/local, but confirmation is ticked manually by the cashier (future work: Bakong Open API polling/webhook).
- **Single-instance customer screen:** SSE display state is stored in Node memory (`Map`), so horizontal scaling would require a shared store (e.g., Postgres/Redis).
- **Shop closed days:** Ad-hoc or weekly shop closures are currently filled as `$0` sales days in forecasting (future work: configurable closed-day calendar).
- **Demo data vs. holidays:** Holiday effects are validated synthetically in `test_run.py`; real sales history spanning Khmer New Year, Pchum Ben, and Water Festival is needed to calibrate actual impacts.
- **Future roadmap:** Automatic Bakong API verification, Singapore region migration (`ap-southeast-1`), multi-instance display sync, closed-day calendar, supplier purchase orders, and multi-branch support.

---

## Credit

- **Author & Maintainer:** **TkVisalsak** (`visalsak2005@gmail.com`) — [github.com/TkVisalsak/POS-system](https://github.com/TkVisalsak/POS-system) (4 commits on current git history).
- **Key Open-Source & Platform Technologies:**
  - [Node.js](https://nodejs.org/), [Express 5](https://expressjs.com/), [Zod](https://zod.dev/), [node-postgres](https://node-postgres.com/), [node-pg-migrate](https://salsita.github.io/node-pg-migrate/), [bcrypt](https://github.com/kelektiv/node.bcrypt.js)
  - [React 19](https://react.dev/), [Vite](https://vite.dev/), [Tailwind CSS 4](https://tailwindcss.com/), [Recharts](https://recharts.org/), [qrcode](https://github.com/soldair/node-qrcode)
  - [bakong-khqr](https://www.npmjs.com/package/bakong-khqr) (National Bank of Cambodia KHQR standard)
  - [PostgreSQL](https://www.postgresql.org/) & [Neon](https://neon.tech/)
  - [pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/), [statsmodels](https://www.statsmodels.org/), [psycopg](https://www.psycopg.org/), [holidays](https://pypi.org/project/holidays/)
  - [Vitest](https://vitest.dev/), [Supertest](https://github.com/ladjs/supertest), [Render](https://render.com/)
- **Fonts:** Plus Jakarta Sans & Kantumruy Pro (Khmer/Latin readability).
- **System Analysis & Visualization Package:** Generated in [`western-mart-pos-system-analysis/`](./) from verified repository source files, migrations, automated test suites, and documented demo-data runs.
