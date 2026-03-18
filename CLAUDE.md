# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A serverless uptime monitoring and status page for Neurond AI, forked from [UptimeFlare](https://github.com/lyc8503/UptimeFlare). It runs on Cloudflare Workers (backend monitoring) + Cloudflare Pages (Next.js frontend).

## Commands

### Root (Next.js frontend)
```bash
npm run dev       # Start Next.js dev server
npm run build     # Build the pages project
npm run lint      # Run ESLint
npm run preview   # Preview with Cloudflare Pages
```

### Worker (backend)
```bash
cd worker
npm run dev       # Local worker development via wrangler
npm run deploy    # Deploy worker to Cloudflare
```

### Deployment (CI/CD via GitHub Actions)
Deployment is fully automated via `.github/workflows/deploy.yml`. It handles:
1. Building the worker and Next.js pages
2. D1 database initialization (`deploy/init_d1.py`)
3. Terraform apply (`deploy.tf`)
4. Setting secrets via `wrangler secret put`
5. Publishing to Cloudflare Pages

Manual Terraform:
```bash
terraform init && terraform apply
```

## Architecture

### Two Cloudflare services work together:

**1. Cloudflare Worker** (`worker/src/`) — runs on a 1-minute cron schedule
- `index.ts` — entry point, cron handler, incident lifecycle management
- `monitor.ts` — HTTP/TCP health checks; supports Globalping API and Durable Object proxies for geo-distributed checks
- `store.ts` — D1 (SQLite) read/write; uses compact run-length + hex encoding for state
- `util.ts` — notifications (Teams Adaptive Cards), maintenance window checks, timezone formatting

**2. Cloudflare Pages** (`pages/`) — Next.js status page
- `pages/api/data.ts` — JSON API endpoint that reads D1 state
- `pages/api/badge.ts` — SVG badge endpoint
- `pages/index.tsx` and `pages/incidents.tsx` — main UI
- `components/` — React UI components (Mantine UI library)

### State Storage (D1)
Replaced KV in Jan 2026. Monitor state is stored in a compact columnar format with run-length encoding and hex-encoded numeric arrays for 90-day history. See `types/config.ts` for `MonitorStateCompacted`.

### Notification System
- Teams webhooks via Adaptive Cards (supports both legacy O365 connectors and new Workflows URLs)
- 5-minute grace period before sending DOWN alerts
- Per-monitor @mention routing to team members (configured in `uptime.config.ts`)
- All times formatted in Vietnam timezone (`Asia/Ho_Chi_Minh`)

## Key Configuration File

**`uptime.config.ts`** (804 lines) is the single source of truth for:
- Monitor definitions (8 prod + 7 staging services)
- Notification callbacks (`onStatusChange`, `onIncident`, `onAllChecksComplete`)
- Teams webhook and mention mappings
- Maintenance windows
- Grace period settings

When adding/modifying monitors, edit `uptime.config.ts`. The `monitorMention` object maps monitor IDs to Teams UPN email addresses for @mentions.

## Infrastructure as Code

`deploy.tf` defines all Cloudflare resources:
- D1 database with read replication
- Worker with D1 + Durable Object bindings and `* * * * *` cron trigger
- Pages project with D1 binding

Secrets (Teams webhook URL) are injected via `wrangler secret put` in the CI workflow, not via Terraform.

## Branching / PR Convention

Main branch is `main`. Feature branches follow `fix/` and `feat/` prefixes (e.g., `fix/miss-downtime-notification`).
