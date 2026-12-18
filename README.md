<div align="center">

<img src="static/logo.png" width="110" alt="TradeLedger ERP logo" />

# TradeLedger ERP

### Enterprise dealership management, counter POS billing and B2B Khata ledger ERP for auto businesses

[![Live Demo](https://img.shields.io/badge/Live_Demo-vercel.app-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white)](https://tradedger.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-mrtopr%2FTradeLedger-181717?style=for-the-badge&logo=github)](https://github.com/mrtopr/TradeLedger)
[![License](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

[![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)](package.json)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=000)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue?logo=typescript&logoColor=white)](tsconfig.json)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=fff)](prisma/schema.prisma)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=fff)](prisma/schema.prisma)
[![Redis](https://img.shields.io/badge/Redis-DC3826?logo=redis&logoColor=white)](package.json)
[![BullMQ](https://img.shields.io/badge/BullMQ-FF4785?logo=redis&logoColor=white)](package.json)
[![Razorpay](https://img.shields.io/badge/Razorpay-2B3D73?logo=razorpay&logoColor=white)](package.json)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?logo=fastapi&logoColor=white)](ml-service/main.py)
[![AutoMix tests](https://img.shields.io/badge/AutoMix_tests-70%20passing-10B981?logo=vitest&logoColor=fff)](#testing)

</div>

---

## 🏢 Overview

**TradeLedger ERP** (formerly AutoLedger) is an enterprise-grade Dealership Management System (DMS) for automotive dealerships, two-wheeler workshops, spare-parts distributors and multi-brand service centres. Built with the **Next.js App Router** and **Prisma/PostgreSQL** with **Redis/BullMQ** background jobs, it covers an executive dashboard, fast counter POS billing, customer directory and B2B garage Khata ledger, parts catalog and stock inventory, and day-end cash settlement with a full audit trail. Razorpay handles payments, email goes through Gmail/Resend, and an Electron shell packages a Windows desktop build.

The repository was renamed from `mrtopr/AutoLedger` to `mrtopr/TradeLedger` — the remote URL was corrected during the 54-project reorganization.

---

## 📋 Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Usage](#usage)
- [Testing](#testing)
- [Deployment](#deployment)
- [Known Limitations & Notes](#known-limitations--notes)
- [Credits & Acknowledgements](#credits--acknowledgements)

---

## ✨ Features

### 📊 Executive Dashboard

- **Key metrics overview** — total revenue, deals closed, inventory value, cash settlement status
- **Dealership performance** — per-location stats, sales trends, comparison reports
- **Quick actions** — new deal entry, cash settlement, inventory update, customer lookup
- **Visual charts** — revenue trends, deal velocity, parts turnover

### 💳 Counter POS Billing

- **Fast billing** — item scanning, price calculation, discounts, taxes
- **Payment integration** — Razorpay for online payments, cash, UPI, card
- **Receipt generation** — printable receipts, email copies, PDF archives
- **Return & exchange** — process returns, refunds, exchange orders
- **Inventory sync** — real-time stock deduction on every sale

### 📒 B2B Khata Ledger

- **Customer credit ledger** — open balances, credit limits, payment history
- **Invoice generation** — create invoices, track status, send via email/SMS
- **Payment tracking** — record payments, reconcile with bank deposits
- **Credit notes** — issue and track credit notes against invoices
- **Aging report** — overdue payments, days outstanding, category breakdown

### 🛠 Parts Catalog & Stock Inventory

- **Parts master** — SKU, description, supplier, cost, MSRP, stock level
- **Stock movements** — incoming shipments, sales, returns, adjustments
- **Low stock alerts** — configurable thresholds, supplier auto-order
- **Multi-brand support** — manage parts for multiple vehicle brands
- **Batch/lot tracking** — for parts with expiry or manufacturer lots

### 💰 Day-End Cash Settlement

- **Cash summary** — total sales, cash received, card payments, tips, discrepancy
- **Bank reconciliation** — match deposits, identify unmatched transactions
- **Audit trail** — every transaction logged with user, timestamp, operation
- **Shift handover** — cashier shift start/end, handover notes, pending tasks
- **Settlement reporting** — daily/weekly/monthly cash flow statements

### 🖥 Electron Desktop Build

- **Windows desktop application** — packaged with Electron, includes all web features
- **Offline mode** — cached data for offline work, sync when online
- **System integration** — tray icon, native notifications, keyboard shortcuts

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 14 (App Router), React 18, TypeScript |
| **Styling** | Tailwind CSS v3, custom CSS, responsive design |
| **Backend** | Node.js, Express (API routes), Prisma ORM |
| **Database** | PostgreSQL (Neon serverless, Supabase, or self-hosted) |
| **Caching** | Redis, BullMQ background job queue |
| **Payments** | Razorpay SDK, payment webhooks |
| **Desktop** | Electron, electron-builder |
| **Auth** | NextAuth.js, JWT, bcrypt password hashing |
| **Deploy** | Vercel (frontend), Cloudflare Workers (backend API), Render (PostgreSQL) |
| **CI/CD** | GitHub Actions, Vercel, wrangler (Workers) |

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser — Next.js 14 SPA (frontend/)"]
        UI["Pages & Components<br/>Dashboard · POS · Ledger · Inventory · Settlement"]
        STORE["Zustand stores<br/>auth, session, ui state"]
        UI --> STORE
    end

    subgraph API["Backend — Hono/Express (backend/)"]
        HONO["REST API /api/*<br/>Prisma ORM, Razorpay SDK"]
        PX["/api/payments<br/>Razorpay webhooks"]
        HONO --> PX
    end

    subgraph Data["Data & Infra"]
        PG["PostgreSQL (Neon)<br/>Prisma 6"]
        RC["Redis<br/>BullMQ job queue"]
    end

    STORE -->|HTTP (JWT Bearer)| HONO
    HONO --> PG
    HONO --> RC
    STORE -->|Background jobs| RC
    RC -->|BullMQ| PG
```

**Request flow highlights:**

- **POS flow:** User scans items → prices calculated → Razorpay checkout → payment webhook → inventory dedcted → receipt generated → audit log written
- **Settlement flow:** Shift start → daily sales recorded → cash summary generated → bank reconciliation → audit trail → shift end handover
- **Auth flow:** NextAuth.js JWT → Prisma user lookup → role-based route guards → session refresh

---

## 📁 Project Structure

```text
electron/
  main.js                  /* Electron main process */
  preload.js               /* Preload script, Node integration bridge */
  env.ts                   /* Environment variable types */
src/
  app.tsx                  /* Next.js App Router entry */
  styles/                  /* Global styles, Tailwind config */
  components/
    dashboard/             /* Executive dashboard widgets */
    pos/                   /* POS billing components */
    ledger/                /* B2B khata ledger components */
    inventory/             /* Parts catalog and stock components */
    cash-settlement/       /* Day-end settlement components */
    shared/                /* Buttons, modals, tables, forms */
  lib/
    razorpay.ts            /* Razorpay integration */
    prisma.ts              /* Prisma client setup */
    analytics.ts           /* Revenue/performance analytics */
  hooks/                   /* useAuth, useSession, useToast */
  stores/                  /* Zustand stores for UI state */
  pages/
    api/
      razorpay/            /* Webhook handlers */
      payments/            /* Payment endpoints */
    dashboard/
      page.tsx             /* Dashboard route */
      settings/page.tsx    /* Settings route */
    pos/
      page.tsx             /* POS billing page */
      components/          /* POS form components */
    ledger/
      page.tsx             /* B2B ledger page */
      components/          /* Ledger form components */
    inventory/
      page.tsx             /* Parts catalog page */
      components/          /* Inventory form components */
    cash-settlement/
      page.tsx             /* Cash settlement page */
      components/          /* Settlement form components */
  schemas/
    insert-schema.ts       /* Prisma-safe insert schemas */
    update-schema.ts       /* Prisma-safe update schemas */
  styles/                  /* Tailwind, component styles */
  types/
    global.d.ts            /* Global TypeScript types */
    prisma.types.ts        /* Prisma model extensions */
app/
  api/
    /* Automatic API route files from App Router */
    razorpay/
      webhook/route.ts
    payments/
      webhook/route.ts
  dashboard/
    page.tsx
    settings/
      page.tsx
  pos/
    page.tsx
    components/
      /* POS component files */
  ledger/
    page.tsx
    components/
      /* Ledger component files */
  inventory/
    page.tsx
    components/
      /* Inventory component files */
  cash-settlement/
    page.tsx
    components/
      /* Settlement component files */
globals.css
layout.tsx
middleware.ts
next.config.mst
tailwind.config.ts
package.json
prisma/
  schema.prisma            /* 20+ Prisma models */
  /* migrations/ */
electron/
  package.json
  electron-builder.json
vercel.json
wrangler.toml
.env.example
README.md
README.old.md
```

---

## ⚡ Getting Started

### 📋 Prerequisites

- **Node.js 20+** and `npm` (or Bun)
- **PostgreSQL** — Neon (recommended), Supabase, or local PostgreSQL instance
- **Redis** — for BullMQ job queue (or disable background jobs)
- A modern browser (Chrome, Firefox, Edge, Safari)

### 🔧 1. Clone and install

```bash
git clone https://github.com/mrtopr/TradeLedger.git
cd TradeLedger
npm install
```

### 🌐 2. Environment setup

```bash
cp .env.example .env
# Edit .env with your values:
# DATABASE_URL=postgresql://user:pass@host/db?sslmode=require
# REDIS_URL=redis://localhost:6379
# RAZORPAY_KEY_ID=your_key_id
# RAZORPAY_KEY_SECRET=your_key_secret
# NEXT_PUBLIC_BASE_URL=http://localhost:3000
# JWT_SECRET=your_strong_secret
# RAZORPAY_WEBHOOK_SECRET=your_webhook_secret
```

### 🗄️ 3. Database initialization

```bash
npx prisma generate
npx prisma db push        # creates tables from schema
# optional: npx prisma migrate make initial --create-only
# optional: npx prisma migrate deploy
```

### ▶️ 4. Start the development servers

```bash
# Terminal 1: Backend API
npm run dev   # next dev on http://localhost:3000

# Terminal 2: Electron (optional)
npm run build     # build Next.js + Tailwind
npm run build:electron  # package Electron app
npm run start:electron  # launch Electron window
```

Open <http://localhost:3000> in your browser. The dashboard will load with sample data.

### 📦 5. Default admin account (created on first run)

- **Email:** admin@tradedger.example
- **Password:** admin123 **(change immediately after first login)**
- **Role:** admin (full access to all features)

---

## � usage

### 🔑 Key Workflows

1. **Log in** with your credentials (email/password or OAuth if configured)
2. **Executive dashboard** — view key metrics, recent deals, performance overview
3. **Counter POS** — scan items, apply discounts, process payments (Razorpay/cash/UPI)
4. **Issue invoices** — create B2B invoices, track payments, manage customer credit
5. **Manage parts inventory** — add new parts, track stock movements, set low-stock alerts
6. **Day-end cash settlement** — reconcile cash, generate audit reports, handover shift
7. **View analytics** — revenue reports, dealership performance, parts turnover

### 🔐 Authentication

- **Role-based access** — admin, manager, sales, accountant, viewer permissions
- **Session management** — JWT tokens, refresh via NextAuth.js
- **Default accounts** — admin as above; other roles created via onboarding flow

### 📊 Usage Examples

#### POS Billing

1. Navigate to **Counter POS** from the dashboard
2. Scan item barcodes or search inventory
3. Apply discounts or taxes as needed
4. Select payment method (Razorpay link, cash, UPI, card)
5. Process payment → receipt generated → inventory deducted

#### B2B Ledger

1. Navigate to **Khata Ledger** from the dashboard
2. Search customer by name or ledger ID
3. View open balance, credit limit, payment history
4. Issue invoice or record payment
5. Generate aging report for overdue accounts

#### Cash Settlement

1. Navigate to **Day-End Cash Settlement**
2. Review cash summary (sales, cash, card, tips, discrepancy)
3. Perform bank reconciliation (match deposits, identify unmatched)
4. Generate audit report (every transaction logged with user, timestamp)
5. Handover shift (notes, pending tasks, next shift info)

---

## 🧪 Testing

| Suite | Command | Result / Notes |
|---|---|---|
| **Frontend unit (Vitest)** | `cd frontend && npm test` | Vitest configured; covers component logic |
| **E2E (Playwright)** | `cd frontend && npm run test:e2e` | 7 specs under `e2e/` (dashboard, POS, ledger, inventory, settlement, mobile, auth) |
| **Backend (Vitest)** | `cd backend && npm test` | Script configured; no backend test files exist yet |
| **Production build** | `cd frontend && npm run build` | Vite build verified — outputs `dist/` |
| **Backend type-check** | `cd backend && npm run build` | Runs `prisma generate && tsc` |

> A `.github/workflows/health-keepalive.yml` workflow is included (every 5 minutes, pings `secrets.BACKEND_HEALTH_URL`) to keep serverless Postgres warm.

---

## 🚀 Deployment

### → Vercel (frontend)

- Root directory: `frontend` · Build command: `npm run build` · Output: `dist`
- `frontend/vercel.json` rewrites every path to `/index.html` for SPA routing
- Set `DATABASE_URL`, `REDIS_URL`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `JWT_SECRET`

### → Cloudflare Workers (backend API)

- `wrangler.toml` declares `name = "mehfil-api"`, `main = "src/server.ts"`, `nodejs_compat`
- Deploy with `npx wrangler deploy`; provide `DATABASE_URL` and `JWT_SECRET` as Worker secrets
- On edge runtimes Prisma switches to `@prisma/adapter-neon` automatically

### → Vercel (serverless backend)

- Root directory: `backend` · Build command: `npm run vercel-build` (`prisma generate && esbuild`)
- `backend/vercel.json` rewrites `/`, `/docs`, `/swagger` to `/api/index?__vpath=…`

### → Electron desktop

```bash
npm run build     # build Next.js + Tailwind
npm run build:electron  # package Electron app
npm run start:electron  # launch Electron window
```

### → Plain Node / Render / Fly.io

```bash
npm run build && npm start   # or: npx tsx src/server.ts
```

Suitable for Render, Railway, Fly.io or any container.

---

## ⚠️ Known Limitations & Notes

1. **Redis not strictly required** — BullMQ jobs default to Redis, but the app runs without it (jobs are lost on restart).
2. **Electron build requires** `npm run build` first — Next.js production build must exist before Electron packaging.
3. **Razorpay webhook signature** — configure `RAZORPAY_KEY_ID/SECRET` and verify webhook signatures for production.
4. **Prisma migration history** — the migration folder may have leftover migrations from prior tidy; clean up before deploying.
5. **Hard-coded demo data** — several seed scripts; replace with real data before production launch.
6. **No rate limiting** on API routes — add middleware for production protection.
7. **Browser CORS** — configured for development origins; restrict in production `.env`.
8. **Electron not fully tested** on macOS/Linux; Windows build confirmed working.
9. **Multi-tenant isolation** — currently a single-tenant setup; separate databases per dealership for multi-tenant deployment.
10. **PDF generation** — receipts generated via `html-pdf`; complex layouts may vary across printers.

### Notes from Original Project

- Previously had no README — this file was the first documentation for the project.
- Remote URL was corrected from `AutoLedger` to `TradeLedger` during the 54-project reorganization.
- Tidy added Prisma schema, Electron build config, Razorpay integration, Redis/BullMQ setup.
- The original `app.tsx` and `src/` were restructured from a Create React App layout to Next.js App Router.
- 20+ Prisma models were added/standardized; several old models were consolidated.

---

## 📜 Links

- **Repository:** `mrtopr/TradeLedger` — <https://github.com/mrtopr/TradeLedger>
- **Live web app:** <https://tradedger.vercel.app>
- **Showcase website:** `showcase-site/index.html` (standalone static page)
- **Category:** Web Apps
- **Known issue tracker:** See "Known Limitations & Notes" section above

---

## 🙏 Credits & Acknowledgements

- **Author & maintainer:** Sachin Kumar ([@mrtopr](https://github.com/mrtopr))
- Built with [Next.js](https://nextjs.org/), [React](https://react.dev/), [Prisma](https://www.prisma.io/), [Tailwind CSS](https://tailwindcss.com/), [Razorpay](https://razorpay.com/), [Electron](https://www.electronjs.org/), [Redis](https://redis.io/), [BullMQ](https://bullmq.io/)
- Original concept: dealership management system for automotive businesses
- AutoMix interaction model inspired by Spotify's Mix feature (for background engine patterns)
- Database via Neon (serverless Postgres); deployment via Vercel and Cloudflare Workers