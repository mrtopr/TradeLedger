# TradeLedger ERP (AutoLedger)

> Enterprise dealership management, counter POS billing and B2B Khata ledger ERP for auto businesses.

Enterprise-grade Dealership Management System (DMS) for automotive dealerships, two-wheeler workshops, spare-parts distributors and multi-brand service centres. Built with the Next.js App Router and Prisma/PostgreSQL with Redis/BullMQ background jobs, it covers an executive dashboard, fast counter POS billing, customer directory and B2B garage Khata ledger, parts catalog and stock inventory, and day-end cash settlement with an audit trail. Razorpay handles payments, email goes through Gmail/Resend, and an Electron shell packages a Windows desktop build. Extended docs live in `docs/`, `Requirement_Doc/` and `project_audit/`.

## Features

- Executive dealership dashboard (`/`) and high-speed counter POS billing (`/pos`)
- Customer directory and B2B garage Khata digital ledger (`/customers`)
- Parts catalog and stock inventory (`/inventory`)
- Day-end cash settlement and audit trail (`/audit`)
- JWT auth (bcryptjs) with Zod validation and Prisma-backed data model
- Background jobs with BullMQ + Redis/ioredis (or Upstash REST) and maintenance-mode gating
- Razorpay payments/webhooks, Gmail/Resend email delivery, xlsx/qrcode exports
- Electron desktop build (`electron/`) with one-click Windows launcher `Launch-TradeLedger-ERP.bat`
- Vitest tests (`tests/`), pre-deploy check (`release:check`), DB backup script, Docker Compose file
- Docs: `docs/`, `Requirement_Doc/`, `project_audit/`, `README.old.md` (product tour, demo links, architecture)

## Tech Stack

- Next.js (App Router)
- React
- TypeScript
- Tailwind CSS
- Radix UI
- cmdk
- Prisma
- PostgreSQL
- Redis/BullMQ + ioredis
- Razorpay
- Zod
- bcryptjs
- jsonwebtoken
- nodemailer
- xlsx
- qrcode
- framer-motion
- lucide-react
- Electron + electron-builder
- Vitest
- tsx

## Project Structure

```text
.agents/
  rules/
  skills/
  workflows/
.github/
  workflows/
Requirement_Doc/  (+5 more)
  01_PRD.md
  02_ARCHITECTURE.md
  03_DATA_MODEL.sql
app/  (+21 more)
  api/
  components/
  context/
backups/
  backup-pre-recompute-2026-10-12T20-06-20-303Z.json
components/
  aceternity/
  magicui/
  ui/
docs/  (+8 more)
  screenshots/
  ARCHITECTURE.md
  DESIGN.md
electron/
  main.js
  preload.js
lib/
  utils.ts
prisma/  (+1 more)
  migrations/
  baseline_init.sql
  schema.prisma
project_audit/  (+14 more)
  00_EXECUTIVE_SUMMARY.md
  01_PROJECT_STRUCTURE.md
  02_ARCHITECTURE.md
public/  (+3 more)
  images/
  screenshots/
  vendor/
scripts/  (+5 more)
  backup-db.ps1
  backup-db.sh
  check-db.js
server/
  lib/
tests/  (+18 more)
  integration/
  backupRestoreDR.test.ts
  billFormatAndAnimations.test.ts
types/
  firebase.d.ts
.env.example
.gitignore
LICENSE
Launch-TradeLedger-ERP.bat
README.md
README.old.md
components.json
docker-compose.yml
middleware.ts
next-env.d.ts
... +7 more files
```

## Getting Started

### Prerequisites

- Node.js 20+ and npm
- PostgreSQL database
- Redis or Upstash account for queues
- Optional Razorpay and email credentials
- Windows for desktop packaging

### Installation

```bash
npm install        # runs prisma generate via postinstall
copy .env.example .env   # then fill in values
```

### Run

```bash
npm run db:push        # sync schema (or: npm run prisma:migrate)
npm run prisma:seed    # seed demo data
npm run dev            # http://localhost:3000
npm run electron:dev   # desktop shell in development
npm run build && npm start   # production web
```

### Environment Variables

| Variable | Purpose |
| --- | --- |
| `NODE_ENV`, `APP_ENV`, `PORT`, `NEXT_PUBLIC_APP_URL`, `LOG_LEVEL`, `TRUST_PROXY` | Runtime and server basics |
| `DATABASE_URL`, `DIRECT_URL` | PostgreSQL pooled and direct connection strings |
| `JWT_SECRET` | Secret for signing auth tokens |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis REST credentials for queues/cache |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | Razorpay payments and webhook verification |
| `GMAIL_USER`, `GMAIL_APP_PASSWORD`, `RESEND_API_KEY`, `EMAIL_FROM` | Email delivery through Gmail SMTP or Resend |
| `MAINTENANCE_MODE`, `MAINTENANCE_BYPASS_KEY` | Maintenance-mode gating and bypass key |
| `ALLOW_TEST_OTP`, `ALLOW_DEV_PASSWORDS` | Development/test conveniences — never enable in production |

## Usage

- Scripts: `dev`, `dev:turbo`, `build`, `start`, `electron:dev`, `electron:build`, `app:dist` (portable Windows build), `test`, `test:watch`, `prisma:generate`, `prisma:migrate`, `prisma:migrate:deploy`, `db:migrate:status`, `prisma:seed`, `db:push`, `db:init:fresh`, `db:studio`, `release:check`, `backup`.
- Run `npm run release:check` before deploying and `bash ./scripts/backup-db.sh` for database backups (requires bash).
- Rich operational and demo documentation is in `docs/`, `Requirement_Doc/` and `project_audit/`, plus the full original README in `README.old.md`.

## Notes

- `ALLOW_TEST_OTP` / `ALLOW_DEV_PASSWORDS` relax authentication — keep them disabled outside development.
- The Electron main process lives in `electron/`; desktop installers are produced with `electron-builder` and require Windows for the portable build.
- Some demo/live links and seeded credentials described in `README.old.md` may be stale — treat them as historical.
- Original 16 KB README (demo access, visual product tour, architecture, invariants) is preserved as `README.old.md`.

## Links

- **Repository:** [https://github.com/mrtopr/AutoLedger](https://github.com/mrtopr/AutoLedger)
- **Category:** Web Apps
