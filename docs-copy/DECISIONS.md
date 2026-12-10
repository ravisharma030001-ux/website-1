# BusinessOS (003VXA) — Architecture Decision Records
> Append new decisions at the bottom. Never edit past decisions; add a superseding entry if one changes.
> Last updated: 2026-11-01

---

## ADR-001 — Design Language: Lime Reference HTML as Single Source of Truth
**Date:** 2026-10-28  
**Status:** Accepted  
**Context:** The product needed a cohesive visual identity across 17+ screens. Multiple competing references existed (Liquid Glass theme, legacy screens, pastels).  
**Decision:** `docs/design-reference/lime-overview.html` is the sole design source of truth. The reference defines: outer frame (#F8FAFC, 32px radius), top pill nav, left 56px dock, summary tile grid, AI banner, Kanban card anatomy, color palette (neutral grays + #0F172A navy + lime #84CC16→#A3E635), and Plus Jakarta Sans typography.  
**Consequences:** All rebuilt screens must visually match this reference. No pastels, no hatched tiles, no new accent colors. Design system tokens must represent reference values.  

---

## ADR-002 — CSS Architecture: Tokens Only, No Tailwind in Source
**Date:** 2026-10-24  
**Status:** Accepted  
**Context:** The codebase had 0 CSS Modules, 0 Tailwind active (tailwind-merge present but 0 imports), and 32 global CSS files. Choices were: adopt Tailwind, adopt CSS Modules, or standardize on vanilla CSS + design tokens.  
**Decision:** Vanilla CSS with `var(--ds-*)` design tokens. All styling through `src/packages/ui/src/ds/settings/tokens.json` compiled to `tokens.generated.css`. No Tailwind in source files. No CSS Modules.  
**Consequences:** `pnpm ui:tokens` enforces no hardcoded values. `pnpm ui:lint` enforces no `!important`. Token files are the single source of raw values.  

---

## ADR-003 — Legacy CSS Firewall: PostCSS Scoping
**Date:** 2026-10-29  
**Status:** Accepted  
**Context:** Legacy CSS rules from the old theme were leaking into rebuilt `.ds-root` components, overriding design tokens.  
**Decision:** A build-time PostCSS plugin (`legacyFirewallPlugin` in `postcss.config.js`) appends `:where(:not(.ds-root, .ds-root *))` to every selector in legacy CSS imports. Skips `html`, `:root`, and `body` selectors. Result: legacy rules never apply inside `.ds-root`.  
**Consequences:** Old screens unchanged (before/after pixel diff verified). New DS screens unaffected by legacy specificity. Ad-hoc `:not()` patches and `!important` overrides in global CSS are forbidden.  

---

## ADR-004 — Typography: Plus Jakarta Sans for Rebuilt Screens
**Date:** 2026-10-28  
**Status:** Accepted  
**Context:** The legacy app uses Space Grotesk (headings) and Hanken Grotesk (body). The lime reference uses Plus Jakarta Sans throughout.  
**Decision:** All rebuilt screens (Phase R4+) use Plus Jakarta Sans exclusively. Loaded via Google Fonts in `index.html`. Legacy screens retain their existing fonts until migrated.  
**Consequences:** Token `--ds-font-family-sans: 'Plus Jakarta Sans', sans-serif`. Two font stacks co-exist during migration; this is acceptable.  

---

## ADR-005 — Data Display: No Fake or Fallback Data
**Date:** 2026-10-26  
**Status:** Accepted  
**Context:** The Phase R0c audit found 20+ instances of hardcoded static data (`?? 18`, `?? 2`, `'Alex Rivera'`, static KPI arrays) in production UI code.  
**Decision:** No UI component may render invented numbers or placeholder strings. Accepted states: (1) loading skeleton, (2) empty state with CTA, (3) error state with retry. `TODO(wiring): ...` comments allowed where an endpoint doesn't exist yet.  
**Consequences:** Requires proper TanStack Query hooks for all data. Fake data removal is part of every screen rebuild task.  

---

## ADR-006 — Currency: INR / en-IN Throughout
**Date:** 2026-10-24  
**Status:** Accepted  
**Context:** Target market is Indian creative agencies. Currency display was inconsistent (USD `$` and INR `₹` mixed).  
**Decision:** All monetary values display in INR using `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })`. No USD display in any screen. Seed data uses realistic INR amounts.  
**Consequences:** All format utility functions must use `en-IN` locale. Chart Y-axis labels use `₹` prefix with lakh/crore shorthand where appropriate (e.g., `₹1.2L`, `₹45K`).  

---

## ADR-007 — Density Modes: Relaxed Proposed Default, Compact Available
**Date:** 2026-10-29  
**Status:** Proposed — values not yet finalized; to be approved in Phase R3f  
**Context:** Different team roles need different information density (finance leads want dense tables; executives want relaxed dashboards).  
**Decision (proposed):** Default density is `relaxed`. Exact token values (font size, line height, spacing scale) to be defined and approved during R3f. `compact` mode available. Applied via `data-density` attribute on `:root` by `DsRoot` — **not** the legacy theme store (`theme.store.ts`). Token values branch per mode in `tokens.json`.  
**Consequences:** Every text element tested at both densities. 12 px is the absolute floor in compact; 14 px minimum body in relaxed. `pnpm ui:audit` enforces per mode.  

> **Superseding note (2026-10-31):** Status changed from Accepted to Proposed. The density system is technically wired (DsRoot applies `data-density`) but token values have not been reviewed against a real agency user. Exact values and the toggle UI path will be confirmed in R3f before this becomes Accepted.  

---

## ADR-008 — Navigation Paradigm: Dock Interface Only
**Date:** 2026-10-28  
**Status:** Accepted  
**Context:** The legacy app uses a traditional collapsible sidebar. The reference design uses a compact 56px icon dock (left) + top pill navigation.  
**Decision:** All rebuilt screens render in the dock paradigm. The existing `Sidebar.tsx` shell is frozen but its collapse/icon logic remains intact. New screens use the DS `Frame` + `DockShell` layout pattern. No new sidebar-style navigation elements.  
**Consequences:** Mobile at ≤768px: dock becomes a bottom tab bar. Top pill nav hidden at ≤1024px (collapses to hamburger or hidden). Frame goes full-bleed below 768px.  

---

## ADR-009 — Client Portal: Token-Based Access and Approval Flow
**Date:** 2026-10-24  
**Status:** Partially implemented — see current vs. target below  
**Context:** Client deliverable approvals needed to be legally traceable.

**Routes verified in `src/services/api/src/routes/portal.ts` (read 2026-11-01):**
- `GET /api/portal/access/:identifier` — validates portal token or agency JWT; returns `{ valid, clientId, clientName, orgId, orgName, branding, isAgencyPreview }` [V portal.ts:152]
- `GET /api/portal/workspace/:identifier` — full sanitized client workspace (projects, milestones, deliverables + reviews, invoices, KPI metrics) [V portal.ts:179]
- `GET /api/portal/invoices/:invoiceId?clientId=` — itemized invoice with line items and payments [V portal.ts:290]
- `POST /api/portal/deliverables/:deliverableId/approve` — formal client approval [V portal.ts:319]
- `POST /api/portal/deliverables/:deliverableId/request-changes` — client revision feedback [V portal.ts:466]

**Routes listed in earlier docs that do NOT exist (corrected):**
- `GET /api/portal/auth/validate-token` — **does not exist**; validation is `GET /api/portal/access/:identifier`
- `POST /api/portal/auth/generate-token` — **does not exist**; no token-generation endpoint
- `POST /api/portal/invite` — **does not exist**; agency manually sets `portalToken` on `Client` record
- `POST /api/portal/reject` — **does not exist**; clients use `POST .../request-changes` instead
- `POST /api/portal/pay` — **does not exist**

**Current implementation (verified):**
- Portal access: `portalToken` field on `Client` record, prefix `bos_pt_`, checked against `portalTokenExpiry`. Tokens set by agency — no dedicated generation endpoint [V portal.ts:60–91].
- Approval: `POST /api/portal/deliverables/:deliverableId/approve` — body: `{ signatoryName(min 2), notes?(max 1000), confirmation: true, token? }`. Deliverable must be in `IN_REVIEW` (lifecycle guard). Stores `signatoryName`, `signedAt`, `approvalNotes` on `Deliverable`; updates `Review` record; creates `AuditEvent`. Emits `deliverable.approved` to org room [V portal.ts:319–461].
- Request-changes: `POST /api/portal/deliverables/:deliverableId/request-changes` — body: `{ reviewerName(min 2), feedback(min 5), token? }`. Transitions to `CHANGES_REQUESTED`; increments version; updates `Review`; creates `AuditEvent`; emits `deliverable.changes_requested` [V portal.ts:466–607].
- **NOT stored (current):** IP address, device fingerprint — target only.
- Plain email replies: not accepted.

**Target decision (not yet built):**
- Approval record should also capture: IP address, user-agent/device string, and portal user ID if authenticated.
- Link expiry and revocation: `portalTokenExpiry` exists; a `POST /api/portal/revoke` endpoint still needed.
- Approval record should be truly append-only.
- `POST /api/portal/invite` endpoint to generate and distribute tokens (target for B2 — not current).

**Consequences:** Current flow stores name + timestamp + audit event. IP/device capture requires a B2 backend task. `DeliverableReviewer` table referenced in earlier docs does not exist — the actual model is `Review` [V schema.prisma].  

---

## ADR-010 — AI Storage: dev-store-volatile in Development
**Date:** 2026-10-25  
**Status:** Accepted  
**Context:** Development needs realistic data without requiring a live PostgreSQL connection for every agent session.  
**Decision:** API in dev mode uses an in-memory dev-store-volatile (resets on restart). `ensureDevAuth()` generates genuine Fastify-signed JWTs. Switching to PostgreSQL requires `DATABASE_URL` env var.  
**Consequences:** Dev data resets on each server restart — this is expected. No fake JWT strings (previously `'dev-jwt-token'`). Production always uses PostgreSQL.  

---

## ADR-011 — Quotation & Invoice Numbering: YYYY-Sequence Format
**Date:** 2026-10-24  
**Status:** Accepted  
**Context:** Clients expected professionally formatted document numbers. Inconsistent formats existed.  
**Decision:** Quotations: `QT-YYYY-0001`. Invoices: `INV-YYYY-0001`. 4-digit zero-padded sequence, resets on calendar year change. Server generates on create; never client-generated.  
**Consequences:** `POST /api/finance/invoices` returns the generated number. Display in Finance and Client Portal.  

---

## ADR-012 — Phase R3e: Legacy CSS Firewall Replaces !important Patches
**Date:** 2026-10-29  
**Status:** Accepted  
**Context:** Earlier sessions added `!important` declarations and ad-hoc `:not([class*="ds-"])` patches to prevent legacy CSS leaking. These violated stylelint rules and were fragile.  
**Decision:** Reverted all `!important` and `:not()` patches. Implemented PostCSS build-time firewall (ADR-003). Stylelint `declaration-no-important: true` now enforces the rule permanently.  
**Consequences:** Old screens continue to work (verified by pixel diff). Stylelint runs in CI. No future `!important` workarounds.  

---

## ADR-013 — Backend Scope Exception: Minimal Targeted Additions in B1
**Date:** 2026-10-31  
**Status:** Accepted  
**Context:** The "backend untouched" rule (ADR in PROJECT_BRIEF § 6.7) applies to screen rebuilds. However, several backend gaps block frontend correctness.  
**Decision:** A dedicated B1 phase authorizes the following minimal backend additions only:
- Fix Prisma enum exposures (e.g. `TaskStatus.BACKLOG` missing from API responses)
- `GET /api/capabilities` — returns list of enabled features/models for the org
- `GET /api/reports/overview-aggregate` — KPI aggregate for Overview page
- `GET /api/projects/:id/enriched` — project with computed health, budget remaining, tasks summary
- `PATCH /api/crm/opportunities/:id` — update deal stage/value (currently missing)
- `GET /api/ai/actions/pending-count` — count of AI actions pending human approval
- Demo seed update: realistic INR data, `BACKLOG` tasks, all enum values represented
**Consequences:** All B1 changes require their own test files. No changes to existing route signatures. Screen rebuilds may proceed in parallel but must not depend on B1 until B1 is committed.

---

## ADR-014 — Stitch: Per-Screen Design Sources in Lime Style
**Date:** 2026-10-31  
**Status:** Accepted  
**Context:** The lime reference (`lime-overview.html`) only shows the Overview/Projects board. All other screens need adapted designs before their rebuild waves start.  
**Decision:** A "Stitch" phase produces one `.html` file per screen (e.g. `docs/design-reference/stitch-tasks.html`) using the same lime design language — Plus Jakarta Sans, same frame, top nav, dock, card anatomy, palette. These become per-screen design sources of truth. Stitch files are generated from spec docs in `Software Docs/` and approved before the corresponding screen wave begins.  
**Consequences:** Each Wave A–H screen must have a Stitch file approved before work starts. Stitch files are static HTML, not built by Vite. They live in `docs/design-reference/`.

---

## ADR-015 — Database Default: Real PostgreSQL (Docker or Free Cloud)
**Date:** 2026-10-31  
**Status:** Accepted  
**Context:** ADR-010 documents `dev-store-volatile` as the dev default. This is a fallback for agentless sessions but should not be the recommended dev workflow.  
**Decision:** The recommended dev database is a real PostgreSQL instance: either Docker Desktop (`docker compose up db`) or a free cloud PostgreSQL (e.g. Neon, Supabase free tier) with a separate `DATABASE_URL` in `.env`. A separate test database (`TEST_DATABASE_URL`) is required for automated tests. The dev-store-volatile remains available as a last-resort fallback but is not documented as the default.  
**Consequences:** `docker-compose.yml` (or equivalent) should exist at repo root. `.env.example` must document both `DATABASE_URL` and `TEST_DATABASE_URL`. The Prisma `seed.ts` populates the real database.

---

## ADR-016 — Realtime: Native WebSocket Gateway, Not Socket.IO
**Date:** 2026-10-31  
**Status:** Accepted (corrects earlier documentation)  
**Context:** Earlier docs and the wiring map listed `socket.io-client` as the realtime transport. Code inspection shows otherwise.  
**Decision (verified):** The frontend uses a native `WebSocket` class (`src/apps/web/src/lib/realtime.ts:64`) connecting to `${API_BASE_URL.replace(/^http/, 'ws')}/ws?token=…`. The server uses `@fastify/websocket`. Socket.IO client is a declared dependency but is **not imported anywhere in the web source**. Event names follow the `entity.action` convention: `task.created`, `task.updated`, `project.created`, `presence.update`, `presence.leave`, `deliverable.approved`. Redis/ioredis and BullMQ are in `package.json` but are **not instantiated** in any API source file — they are reserved for future job queue work.  
**Consequences:** All wiring map entries must reference the native WebSocket gateway. The `socket.io-client` dependency may be removed when confirmed unused. BullMQ/Redis entries in the stack table are marked "declared, not active."

---

## ADR-017 — Portable Free-Tier Hosting
**Date:** 2026-10-31  
**Status:** Accepted (decision default)  
**Context:** The project needs a hosting strategy that is cost-free for early agency trials.  
**Decision:** Target hosting: Fastify API on Railway or Render free tier; PostgreSQL on Neon or Supabase free tier; React frontend on Vercel or Netlify free tier. No vendor lock-in — all services are swappable. Self-hostable on a single VPS. No proprietary managed service required.  
**Consequences:** No AWS-specific services used (AWS SDK in package.json is for S3-compatible storage only). Docker images must be produced. CI/CD via GitHub Actions.

---

## ADR-018 — Shared Enums Generated from Prisma Schema
**Date:** 2026-10-31  
**Status:** Accepted  
**Context:** Frontend `TaskStatus`, `Priority`, `InvoiceStatus` etc. were defined manually and drifted from the Prisma schema (missing `BACKLOG`, `PENDING_APPROVAL`, `PARTIALLY_PAID`, `VOID`; wrong enum names `Priority` vs `TaskPriority`; wrong `OrgRole` vs `MembershipRole`).  
**Decision:** A build step in `@bos/shared` generates TypeScript enums from `schema.prisma` using `prisma-json-types-generator` or a custom script. The generated file (`src/packages/shared/src/enums.generated.ts`) is the single source of truth for enum values on the frontend. Page-level hand-written enum definitions are deleted.  
**Consequences:** `pnpm db:generate` must also regenerate shared enums. Any frontend code referencing old enum names must be updated. This is part of B1/B3.

---


## ADR-019 — Backend Phases B1/B2/B3: Supersedes ADR-013
**Date:** 2026-11-01  
**Status:** Accepted — supersedes ADR-013  
**Context:** ADR-013 described B1 as a minimal targeted addition with a limited endpoint list. The actual scope committed at `b3e462b` and the Master Build Playbook define a broader three-phase plan. ADR-013 also included `GET /api/projects/:id/enriched` and an org-features capabilities endpoint — both have been replaced by better designs.

**Decision:**

**B1 — Foundation** (authorized — committed `b3e462b`):
- Real PostgreSQL (Docker or free cloud) with separate test database
- Indexes migration for `orgId` and common filter columns
- Shared enums generated from `schema.prisma` (including `BACKLOG`, `PENDING_APPROVAL`, `PARTIALLY_PAID`, `VOID`, `VIEWER`, `CONTRACTOR`)
- Page limits on all unbounded list endpoints
- Zod validation on all mutating endpoints that lack it
- `/api/v1` prefix alias
- Request ID header, `/health` and `/ready` endpoints
- Money columns enforced as `Decimal` with currency code stored on every record
- Projects list query fix (N+1 eliminated)
- Capabilities, overview aggregate, AI pending-action count, demo seeds (committed in backend merge)

**B2 — New Endpoints** (authorized — planned):
- `GET /api/me/preferences` and `PATCH /api/me/preferences` — JSON column includes Quick Dock layout
- `GET /api/me/capabilities` — per-user role + permission list (replaces the org-features endpoint from ADR-013)
- `GET /api/overview?range=` — aggregate with monthly revenue, expenses, pipeline counts
- `GET /api/projects?include=counts,members` — list-level enrichment (replaces `GET /api/projects/:id/enriched` from ADR-013; avoids N per-project calls)
- `PATCH /api/crm/opportunities/:id` — update deal stage and value
- AI prepared-actions table with state machine and pending count
- Notification filter parameters
- Demo seed, empty-org seed, heavy-load seed
- `POST /api/portal/invite` — token generation endpoint for client portal access

**B3 — Test Hardening** (authorized — planned):
- Generated cross-organization isolation tests for every route
- Forbidden-role tests per endpoint
- Concurrency tests for idempotent money mutations

**Superseded items from ADR-013:**
- `GET /api/projects/:id/enriched` — replaced by list-level enrichment (`include=counts,members`) in B2
- `GET /api/capabilities` (org-features) — replaced by `GET /api/me/capabilities` (per-user) in B2

**Consequences:** ADR-013 is superseded by this ADR for scope definition. B1 is committed. B2 and B3 are planned.

---
*Cross-references: [PROJECT_BRIEF.md](PROJECT_BRIEF.md) · [HANDOFF.md](HANDOFF.md) · [WIRING_MAP.md](WIRING_MAP.md)*
