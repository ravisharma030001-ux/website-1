# BusinessOS (003VXA) — Project Brief
> **Ground truth for every agent and engineer session. Read this before any task.**
> Last updated: 2026-11-01 | Branch: `ui-rebuild`

---

## 1. Product Summary

BusinessOS is a complete, all-in-one Business Operating System (SaaS) built for creative and media agencies. It consolidates CRM, Projects, Tasks, Finance, HR, Calendar, Documents, Automation, AI, and Client Portal into a single product — one workspace for an entire agency operation.

- **Internal code:** `003VXA`
- **Package name root:** `@bos/*`
- **Target users:** Creative directors, project managers, account executives, finance leads, and production teams at media/creative agencies (10–200 seats)
- **Pricing currency:** INR (Indian Rupee) — all monetary values in ₹ with `en-IN` locale formatting
- **Timezone default:** `Asia/Kolkata` (IST UTC+5:30)
- **Quotation numbering:** `QT-YYYY-0001` (zero-padded 4-digit sequence, resets each calendar year)
- **Client approval flow:** Secure token link (signed URL with HMAC, expiry 72 h), client clicks approve/reject in Client Portal, server stores signed approval record — **never** a plain email reply
- **Interface paradigm:** Dock-based navigation (floating left icon dock + top pill navigation). **No traditional sidebar.** The existing `Sidebar.tsx` shell is frozen; screen content sits inside `AuthenticatedShell`.
- **Density default:** `relaxed` (body text 14 px minimum, spacing comfortable); `compact` mode available (body text 12 px minimum)

---

## 2. Stack & Versions

### Frontend (`@bos/web`) — `src/apps/web/`
| Library | Version |
|---|---|
| React | 18.3.0 |
| Vite | 6.0.0 |
| TypeScript | 5.7.0 (strict + exactOptionalPropertyTypes) |
| React Router DOM | 6.28.0 |
| TanStack Query | 5.62.0 |
| Zustand | 5.0.0 |
| Framer Motion | 11.13.0 |
| Recharts | 2.14.0 |
| Lucide React | 0.468.0 |
| Zod | 3.24.0 |
| React Hook Form | 7.54.0 |
| Socket.IO client | 4.8.0 — **declared, not active** (realtime uses native WebSocket; see ADR-016) |
| axios | 1.7.0 |
| date-fns | 4.1.0 |

### Backend (`@bos/api`) — `src/services/api/`
| Library | Version |
|---|---|
| Fastify | 5.2.0 |
| Prisma ORM | (see @bos/db) |
| PostgreSQL | (external — Docker or free cloud; see ADR-015) |
| ioredis | 5.4.0 — **declared, not instantiated in source** |
| BullMQ | 5.30.0 — **declared, not instantiated in source** |
| argon2 | 0.41.0 |
| @fastify/jwt | 9.0.0 |
| @fastify/websocket | 11.0.0 — **active** (native WS gateway at `/ws`) |
| openai | 4.77.0 |
| @google/generative-ai | 0.21.0 |
| pino | 9.5.0 |

### Runtime Requirements
- **Node.js:** ≥ 20.0.0
- **pnpm:** ≥ 9.0.0 workspaces
- **Package manager:** pnpm (no npm/yarn)

---

## 3. Repository Layout

```
003VXA/
├── src/
│   ├── apps/web/                  ← React 18 + Vite 6 frontend (@bos/web)
│   │   ├── src/
│   │   │   ├── App.tsx            ← Route tree + PrivateRoute guards
│   │   │   ├── components/        ← Shared components (shell, overlays, primitives)
│   │   │   ├── hooks/             ← TanStack Query hooks per domain
│   │   │   ├── pages/             ← Route page components
│   │   │   ├── stores/            ← Zustand stores (ui, auth, theme, timer, ai-*)
│   │   │   └── config.ts          ← API_BASE_URL, env config
│   │   └── index.html
│   ├── packages/
│   │   ├── ui/                    ← Design system (@bos/ui) 🔒 PARTIALLY FROZEN
│   │   │   ├── src/
│   │   │   │   ├── theme/         ← tokens.css, glass.css, index.css  🔒 FROZEN
│   │   │   │   └── ds/            ← Design system components, tokens, tools
│   │   │   │       ├── settings/tokens.json  ← DS token source of truth
│   │   │   │       ├── tokens.generated.css  ← Generated from tokens.json
│   │   │   │       ├── primitives.css        ← DS primitive styles
│   │   │   │       ├── patterns.css          ← DS composite pattern styles
│   │   │   │       ├── layout.css            ← DS layout styles
│   │   │   │       └── tools/               ← ui-audit.mjs, ui-parity.mjs, build-tokens.mjs
│   │   ├── db/                    ← Prisma schema + DB client (@bos/db)
│   │   │   └── prisma/schema.prisma  ← 59 models, single source of truth for DB
│   │   └── shared/                ← Shared types/utils (@bos/shared)
│   └── services/
│       ├── api/                   ← Fastify 5 backend (@bos/api)
│       ├── jobs/                  ← BullMQ background jobs
│       └── ai/                    ← AI service layer
├── docs/
│   ├── PROJECT_BRIEF.md           ← THIS FILE — read every session
│   ├── DECISIONS.md               ← Architecture decision records
│   ├── HANDOFF.md                 ← Current state, last commit, next steps
│   ├── WIRING_MAP.md              ← Route-by-route component/hook/endpoint map
│   ├── design-reference/          ← Reference HTML, screenshots, parity reports
│   │   ├── lime-overview.html     ← DESIGN SOURCE OF TRUTH (static reference)
│   │   └── lime-spec.json         ← Extracted design tokens and measurements
│   ├── ui-rebuild-inventory.md    ← Phase R0 audit — READ before any UI change
│   ├── ui-rebuild-inventory-b.md  ← Phase R0b — routes, components, hooks
│   └── ui-rebuild-inventory-c.md  ← Phase R0c — fake data, backend mapping
├── Software Docs/                 ← 44 business spec docs + DESIGN.md + MOTION.md
│   └── UI/                        ← UI specs: UI-MASTER-SPEC, screen designs, tokens
├── .agents/
│   └── BUILD_PLAN.md              ← Full bug audit + phase roadmap + progress tracker
├── GEMINI.md                      ← Agent session pointer (points here)
├── AGENTS.md                      ← All-agent session pointer (points here)
└── THEME_FROZEN.md                ← Theme freeze declaration
```

---

## 4. Branches & Git Rules

| Branch | Purpose |
|---|---|
| `main` | Stable, production-ready baseline |
| `ui-rebuild` | **Active development branch** — all rebuild work happens here |
| `archive/old-ui` | Pre-rebuild baseline snapshot |

**Git rules:**
1. All work on branch `ui-rebuild`. Never commit directly to `main`.
2. Commit after **each completed step** — not at the end of a session.
3. Commit message format: `feat(ui): <scope> — <description>` for UI changes, `fix(ui): ...`, `docs: ...`
4. Never rewrite history on `ui-rebuild` (no force-push).
5. Tag releases: `pre-ui-rebuild` (existing), future `v0.2.0-alpha` etc.

---

## 5. Design Source of Truth

### Primary Reference
- **File:** `docs/design-reference/lime-overview.html`
- **Screenshots:** `docs/design-reference/lime-overview.png` (1440), `lime-overview-1024.png`
- **Spec:** `docs/design-reference/lime-spec.json` — extracted measurements, colors, typography
- **Parity report:** `docs/design-reference/lime-parity-report.md`

This reference defines the **complete visual language** for all screens:

| Element | Specification |
|---|---|
| **Outer frame** | `max-width: 1480px`, `background: #F8FAFC`, `border-radius: 32px`, `box-shadow: 0 25px 50px -12px rgba(0,0,0,0.25)`, outer `background: #E5E7EB` |
| **Top navigation** | `background: rgba(226,232,240,0.6)`, `border-radius: 9999px`, `padding: 4px`; active pill = `background: white`, `border-radius: 9999px`, lime dot `#84CC16` |
| **Left dock** | `width: 56px`, `background: #F1F5F9`, `border-radius: 28px`; active icon = `background: #0F172A` (navy); active indicator = 4px lime left bar |
| **Summary tiles** | `background: white`, `border-radius: 16px`, `padding: 12px 14px`; icon 32px, tinted chip, count, caption |
| **AI banner** | `background: #020617` (slate-950), lime sparkle, `Explore AI` = light pill, `Open Assistant` = lime pill |
| **Kanban column** | Plain text header + count chip (no background); card `background: white`, `border-radius: 16px` |
| **Kanban card** | Priority chip, tag chip, title, progress bar (lime), due pill (tinted), avatar stack (28px circles), counts |
| **Toolbar** | Board/Timeline/List/Calendar view switcher; `Filters` ghost; `Ask AI Assistant` dark pill; `Create [X]` lime gradient button |
| **Typography** | **Plus Jakarta Sans** (weight 400/500/600/700/800) — NOT Space Grotesk or Hanken Grotesk for rebuilt screens |
| **Color palette** | Neutral grays, `#0F172A` navy, lime `#84CC16` → `#A3E635`; **no pastels, no hatched tiles, no arbitrary accent colors** |

### Design System (`src/packages/ui/src/ds/`)
All rebuilt screens must use the DS component library:
- Tokens from `src/packages/ui/src/ds/settings/tokens.json` → compiled to `tokens.generated.css`
- DS components: `Button`, `Chip`, `Avatar`, `KpiTile`, `SummaryTile`, `Kanban`, `DataTable`, `FilterBar`, `ViewSwitcher`, `StatusPill`, `Modal`, `Drawer`, `Toast`, etc.
- CSS classes prefix: `ds-*` inside `.ds-root` wrapper

### Density Modes (Proposed — to be finalized in Phase R3f)

> Density values are **proposed**. Token values, toggle UI, and exact measurements will be approved in R3f and applied by `DsRoot` (`src/packages/ui/src/ds/DsRoot.tsx`) via `data-density` attribute — **not** the legacy `theme.store.ts`. ADR-007 status is Proposed.

| Mode | Body text min | Caption / chip min | Spacing | Status |
|---|---|---|---|---|
| `relaxed` (proposed default) | 14 px | 12 px | Comfortable | Proposed |
| `compact` | 12 px | 12 px | Tight | Proposed |

12 px is the absolute floor in all modes — no exceptions. `pnpm ui:audit` enforces per mode.

---

## 6. Engineering Rules

### 6.1 Tokens Only — No Hardcoded Values
- **All** colors, spacing, radii, shadows, font sizes must reference `var(--ds-*)` or `var(--color-*)` CSS custom properties.
- Zero hardcoded hex (`#84CC16`), rgb, hsl, or arbitrary pixel values in page or component CSS.
- Exception: Token definition files (`tokens.json`, `tokens.generated.css`) are the only place raw values appear.
- Violation check: `pnpm ui:tokens` scans for hardcoded values and fails on any.

### 6.2 No `!important`
- `!important` is **forbidden** in all DS styles and rebuilt page CSS.
- Enforced by stylelint rule `declaration-no-important: true` in `.stylelintrc.json`.
- Legacy CSS firewall handles legacy CSS specificity — never use `!important` as a workaround.

### 6.3 No Component Outer Margins
- Components must **never** set their own `margin` on the outer element.
- All spacing between components is handled by layout containers (`gap`, `padding` on parent).
- Exception: `margin-block` on typographic elements within content areas.

### 6.4 Minimum Text Size
- **Relaxed density:** 14 px body, 12 px minimum for any text element (badges, captions, chips).
- **Compact density:** 12 px minimum for any text element — strictly no sub-12 px text.
- Violation check: `pnpm ui:audit --browser` scans for sub-12 px computed font sizes and fails.

### 6.5 Lime Usage Rules
- Lime (`#84CC16` / `#A3E635`) is **only** permitted as fill/accent background, progress bar fill, or gradient button background.
- **Never** use lime as a raw text color (contrast fails on white backgrounds).
- Text on lime fills must use dark text: `#111111` or `var(--ds-color-on-brand)`.
- Lime gradient button: `background: linear-gradient(135deg, #84CC16, #A3E635)`, dark text.
- `brand-text` token (`var(--ds-color-brand-text)`) is the only approved lime-adjacent text token — use only for progress labels and active indicators where the reference shows it.

### 6.6 One Component Per Purpose
- Single source of truth for each primitive. No duplicate or parallel implementations.
- If a DS component exists, use it. Do not create a local copy inside a page file.

### 6.7 Backend Untouched
- Backend API, database models, Prisma schema, and service logic remain **completely untouched** unless a phase explicitly authorizes backend changes.
- All UI work is frontend-only unless stated otherwise.
- Any backend change requires: written reason + explicit user approval + dedicated commit.

### 6.8 No Fake or Fallback Data
- **Never** display invented numbers, placeholder names, or deceptive fallbacks (e.g., `?? 18`, `?? 2`, `'Alex Rivera'`).
- If real data is loading: show a skeleton state.
- If real data is empty: show a proper empty state with a call-to-action.
- If real data fails: show an error state with a retry button.
- If a data source doesn't exist yet (endpoint not built): leave the tile/card with an empty state, documented as `TODO(wiring): endpoint not yet available`.

### 6.9 Evidence Rules — Never Claim Done Without Proof
Every completed task must produce:
1. **File paths** of every changed file (relative to repo root)
2. **Typecheck output:** `pnpm typecheck` — must show `0 errors`
3. **Test output:** `pnpm test` — must show all passing (or document pre-existing failures)
4. **Lint output:** `pnpm ui:lint` — 0 errors
5. **Browser screenshot** for any visual change: file path, viewport, timestamp, printed `data-ds-mode` and mean color values — confirms the file is fresh and the screen isn't blank
6. For parity tasks: `pnpm ui:parity` output table with match percentages
7. **Light ≠ Dark assertion**: any parity or audit run must verify light and dark captures are not identical pixel-for-pixel

### 6.10 Reliability Standards
- `pnpm typecheck` must pass with 0 errors before any commit.
- `pnpm test` must pass or any new failures must be explicitly justified.
- No `any` type unless wrapped in a documented type guard.
- No `console.log` left in committed code (use `pino` logger on backend, remove from frontend).
- All forms must use `react-hook-form` + Zod validation — never uncontrolled inputs.

### 6.11 Performance Rules for Rebuilt Screens

> Added in R3i (2026-11-15). Apply to every rebuilt screen (Phase R3+).

| Rule | Detail |
|---|---|
| **Gate queries by active tab / open modal** | Never call `useQuery` for a tab's data until that tab is selected or its modal is open. Use `enabled: isActive` or `enabled: isOpen`. |
| **Lazy-load chart components** | All chart components must be wrapped in `React.lazy()` + `<Suspense>`. Never import them at the top of a page file. |
| **No Framer `layout` prop on list containers** | `layout` on a list forces every sibling to animate on mount. Use `layoutId` only on the specific element that transitions between states. |
| **Virtualize lists above 30 rows** | Any list that can exceed 30 rows must use `@tanstack/react-virtual` or a similar virtualizer. Never render all rows into the DOM. |
| **No fallback arrays on query results** | Never write `data ?? []` when `data` is passed as a prop to a component. Use conditional rendering or a proper loading/empty state instead. |

#### Performance Backlog (quick wins — not yet scheduled)

| Item | Action |
|---|---|
| `socket.io-client` in `@bos/web` dependencies | Verify it is unused; remove if confirmed (saves ~200 kB bundle). |
| `@tanstack/react-query-devtools` in `dependencies` | Move to `devDependencies` so it tree-shakes in production builds. |
| Plus Jakarta Sans font loading | Verify whether it is self-hosted or loaded from Google Fonts CDN; self-host if on CDN to remove third-party DNS dependency. |

---

## 7. Decision Defaults

| Decision | Default |
|---|---|
| **Database** | PostgreSQL via Prisma ORM, single `DATABASE_URL`. Dev mode uses in-memory dev-store-volatile. |
| **Currency** | INR (₹) — `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })` |
| **Locale** | `en-IN` for all number, date and currency formatting |
| **Timezone** | `Asia/Kolkata` (UTC+5:30) — default for date display, calendar events, and report ranges |
| **Quotation numbering** | `QT-YYYY-0001` — 4-digit zero-padded, year-reset sequence |
| **Invoice numbering** | `INV-YYYY-0001` — same pattern |
| **Client approvals** | Secure signed token URL, 72 h expiry, stored approval record — never plain email |
| **Navigation** | Dock-based only (left 56px icon dock + top pill nav). No traditional sidebar. |
| **Density** | `relaxed` default (14 px body). User can switch to `compact` in Settings > Appearance. |
| **Font** | Plus Jakarta Sans for rebuilt screens. Legacy screens use Space Grotesk / Hanken Grotesk until migrated. |
| **AI storage mode (dev)** | `dev-store-volatile` — in-memory, resets on server restart. Production uses PostgreSQL. |
| **Auth** | JWT (argon2 passwords). Dev mode: `ensureDevAuth()` generates genuine Fastify-signed tokens. |
| **Port (dev)** | Frontend: `http://localhost:3000` · API: `http://localhost:4000` |

---

## 8. Commands

### Install & Setup
```bash
pnpm install                    # Install all workspace dependencies
pnpm db:generate                # Generate Prisma client
pnpm db:migrate                 # Run database migrations (dev)
pnpm db:seed                    # Seed database with realistic agency data
```

### Development
```bash
pnpm dev                        # Start API + web concurrently
pnpm dev:web                    # Frontend only → http://localhost:3000
pnpm dev:api                    # Backend only  → http://localhost:4000
pnpm db:studio                  # Prisma Studio → http://localhost:5555
```

### Build
```bash
pnpm build                      # Build API then web
pnpm build:web                  # Web only (tsc + vite build)
pnpm build:api                  # API only
```

### Test & Quality
```bash
pnpm test                       # Run all tests (API + web)
pnpm typecheck                  # TypeScript strict check across monorepo
pnpm lint                       # ESLint across monorepo
```

### Design System Tools
```bash
pnpm ui:tokens                  # Validate tokens, check for hardcoded values
pnpm ui:contrast                # Check all token pairs meet WCAG 4.5:1
pnpm ui:lint                    # Stylelint DS CSS (no !important, no hardcoded)
pnpm ui:audit --browser         # Full audit: Axe, sub-12px, contrast, overflow
pnpm ui:audit --browser --lime-only  # Audit /dev/lime-overview only
pnpm ui:parity                  # Pixel-level parity comparison vs reference
```

### Database
```bash
pnpm db:generate                # Regenerate Prisma client after schema changes
pnpm db:migrate                 # Run pending migrations
pnpm db:push                    # Push schema without migration (dev only)
pnpm db:seed                    # Seed realistic data
pnpm db:studio                  # Open Prisma Studio
```

---

## 9. Definition of Done — Full Wiring Checklist

A screen is **done** when all items below are verified with concrete evidence (not assumed).

### Data (read paths)
- [ ] Every collection uses a TanStack Query hook (`use*` in `src/apps/web/src/hooks/`)
- [ ] No module-scoped static arrays drive rendered output
- [ ] No `?? <number>` or hardcoded placeholder values in rendered output
- [ ] Loading → skeleton state (`Skeleton` DS component)
- [ ] Empty → `EmptyState` DS component with CTA
- [ ] Error → error card with retry; error message shown

### Reading & display
- [ ] INR formatting via `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })`
- [ ] Dates in `Asia/Kolkata` timezone
- [ ] All enums from `@bos/shared/enums.generated.ts` (not hand-written strings)
- [ ] No sub-12 px text (compact); no sub-14 px body text (relaxed)

### Writing paths (mutations)
- [ ] All forms use `react-hook-form` + Zod schema validation
- [ ] Create / update / delete mutations use `useMutation` from TanStack Query
- [ ] Optimistic updates or explicit loading state on mutation
- [ ] Success → toast notification; Error → inline error with retry

### Access control
- [ ] Routes check `MembershipRole` — OWNER/ADMIN/MANAGER see all; MEMBER sees own; VIEWER read-only; CONTRACTOR scoped; CLIENT_PORTAL scoped
- [ ] Forbidden actions hidden from unauthorized roles (not just server-rejected)
- [ ] `PrivateRoute` wraps all authenticated routes

### Live updates
- [ ] Realtime subscription via `useRealtimeSync` hook (`src/apps/web/src/hooks/useRealtimeSync.ts`)
- [ ] Entity-specific events (e.g. `task.created`, `task.updated`) invalidate relevant TanStack Query cache keys
- [ ] Presence state handled via `useRealtimePresenceStore`

### States verified by automated capture
- [ ] Populated state (real data from seeded DB)
- [ ] Loading state (skeleton visible during fetch delay)
- [ ] Empty state (empty-organisation capture)
- [ ] Error state (forced-500 capture)
- [ ] Forbidden state (wrong-role JWT capture)

### Navigation
- [ ] All internal links use `<Link to="…">` or `useNavigate()`
- [ ] Breadcrumbs / back navigation present where reference shows them
- [ ] Deep links work (URL params restore state)

### Quality gates
- [ ] `pnpm typecheck` → 0 errors
- [ ] `pnpm test` → all passing (or failures explicitly justified with issue link)
- [ ] `pnpm ui:lint` → 0 errors (no `!important`, no hardcoded values)
- [ ] `pnpm ui:tokens` → clean
- [ ] `pnpm ui:contrast` → all text/bg pairs ≥ 4.5:1
- [ ] `pnpm ui:audit --browser` → 0 Axe violations, 0 sub-12 px, 0 computed-contrast violations
- [ ] No horizontal overflow at 360, 390, 768, 1024, 1440 px

### Required evidence captures (per screen)

Screenshots must include: file path, timestamp, viewport, printed `data-ds-mode`, and mean color.

| Capture | Viewport | Mode | Notes |
|---|---|---|---|
| Populated | 1440 | light | Real data visible |
| Populated | 1440 | dark | `light ≠ dark` pixel-verified |
| Populated | 1024 | light | — |
| Populated | 768 | light | — |
| Populated | 390 | light | — |
| Populated (relaxed density) | 1440 | light | `data-density="relaxed"` |
| Populated (compact density) | 1440 | light | `data-density="compact"` |
| Loading skeleton | 1440 | light | Observed API call in-flight |
| Empty organisation | 1440 | light | No data in org |
| Forced 500 | 1440 | light | API returns 500 |
| Forbidden role | 1440 | light | Wrong-role JWT |

### Fresh-session verifier
Before marking any screen complete, a fresh session must:
1. Start dev servers from scratch (`pnpm dev`)
2. Log in with a real JWT (no dev-store bypass)
3. Navigate to the screen
4. Confirm: populated state shows real data; loading state visible during navigation; empty state reachable by clearing org data

### Documentation
- [ ] `docs/WIRING_MAP.md` route entry fully filled with `[V]` tags
- [ ] `docs/HANDOFF.md` updated with commit hash and what's next
- [ ] Committed on `ui-rebuild` with `feat(ui): <screen> — <description>`

---

## 10. Phase List & Current Status

### History (Completed)
> **⚠️ Verification audit 2026-11-02:** Multiple claims in this table are false or unverified. See docs/VERIFICATION-2026-11-02.md. Items marked ⚠️ have confirmed discrepancies.
| Phase | Name | Status |
|---|---|---|
| R0 | Project inventory, typecheck fixes | ✅ COMPLETE |
| R0b | Route, component and hook audit | ✅ COMPLETE |
| R0c | Fake data and backend mapping audit | ✅ COMPLETE |
| R1 | Scaffolding, token system, legacy CSS firewall setup (PostCSS `@layer` scoping, stylelint enforcement) | ✅ COMPLETE |
| R2a | DS Primitives: Button, Chip, Avatar, Input, KpiTile, SummaryTile, StatusPill + showcase `/dev/ds` | ✅ COMPLETE |
| R2b | DS audit fixes: browser capture pipeline, contrast scan, overflow detection | ✅ COMPLETE |
| R2c | DS Composite Patterns: DataTable, FilterBar, ViewSwitcher, Kanban, Charts + showcase `/dev/ds/patterns` | ✅ COMPLETE |
| R3 | Dock Shell layout: Frame, DockShell, DockNav, TopNav, AppShell wiring + showcase `/dev/shell` | ✅ COMPLETE |
| R3b | Dock Shell fixes: audit pipeline integration, icon rendering, responsive breakpoints | ✅ COMPLETE |
| R3c | Lime overview page parity: full pixel-match extraction from reference HTML, all tile variants | ✅ COMPLETE |
| R3d | Lime overview parity details: Kanban columns, avatar stacks, icon set, 768/390 responsive | ✅ COMPLETE |
| R3e | Lime overview: dark mode, tinted chips, legacy CSS firewall (ADR-012), full evidence suite | ✅ COMPLETE |
| R3f | Lime overview: chip tint fix, status card 1024px, tile caption alignment | ⚠️ CLAIMED — commit `0717322`; ui:tokens/lint/contrast confirmed ✅; browser audit and parity (93.76%) claimed but NOT independently re-verified; density audit INVALID — DsRoot has no data-density prop; no relaxed token exists (legacy uses comfortable/compact). See VERIFICATION-2026-11-02.md §A. |
| B1 | Backend foundation: routes, capabilities, overview aggregate, preferences, orgId indexes, page limits, Zod, health/ready, money Decimal(15,2) | ⚠️ CLAIMED — commit `b3e462b`; routes confirmed [V]; test count "718" is FALSE (actual: 534 API + 243 web); enums.generated.ts does not exist (file is enums.ts, hand-authored); no /api/v1 alias. See VERIFICATION-2026-11-02.md §B. |
| Wave A | Public / auth pages: Forgot, Reset, Verify Email, Invite, Onboarding, 404, 500, Maintenance — endpoints wired | ⚠️ PARTIALLY DONE — commits `0493184`, `78dd254`; endpoints wired [V]; NO auth form uses react-hook-form (all raw useState); LoginPage has fake marketing numbers + hardcoded hex; /profile NOT wired. See VERIFICATION-2026-11-02.md §C. |

### Active & Planned
| Phase | Name | Status |
|---|---|---|
| **B2** | Backend endpoints STILL NEEDED beyond B1: GET /api/projects?include=counts,members UI hook, PATCH /api/crm/opportunities/:id UI hook, AI prepared-actions state machine, notification filters, portal invite, seeds refinement. NOTE: GET/PATCH /api/me/preferences, GET /api/me/capabilities, GET /api/overview?range= already exist from B1 — do NOT re-implement. | 🔲 NEXT |
| **B3** | Test hardening: cross-org isolation tests, forbidden-role tests, concurrency tests for money mutations | 🔲 |
| **Wave A fixes** | Remove LoginPage marketing stats + hardcoded hex; migrate all 6 auth forms to react-hook-form + Zod; wire /profile to GET/PATCH /api/users/me | 🔲 REQUIRED before Wave A counts as DoD-complete |
| **Density system** | Implement data-density in DsRoot + DS tokens (relaxed/compact). Legacy theme.store.ts uses comfortable/compact; DsRoot has no density support; no relaxed token in DS. | 🔲 REQUIRED before density audit claims are valid |
| **Stitch** | Per-screen design sources in lime style (`docs/design-reference/stitch-*.html`) for all screens | 🔲 |
| **Wave B** | Shell overlays: AppShell rebuild (Frame + DockShell + DockNav + TopNav), Notifications Drawer, Command Palette, Timer Widget, Profile Settings, Appearance Settings, Task Detail Drawer, Invite Member | 🔲 |
| **Wave C** | Overview page (live data wiring — `GET /api/overview`, `GET /api/reports/financials`) | 🔲 |
| **Wave D** | Tasks page (Board, List, Calendar views; Task Create Modal; Task Detail Drawer) | 🔲 |
| **Wave E** | Projects + Project Detail (Portfolio, Overview, Tasks, Files, Team, Timeline tabs) | 🔲 |
| **Wave F** | CRM (Contacts, Leads, Deals), Finance (Invoices, Payments, Expenses, Recurring, Quotations), Team, Campaigns | 🔲 |
| **Wave G** | Calendar, Documents, Automation, AI Assistant, Reports, Client Portal (Welcome, Deliverables, Review & Approval, Milestones, Invoices, Expired Link) | 🔲 |
| **Wave H** | Production, Resources, Settings, Email Templates, Print Views (Invoice, Call Sheet) | 🔲 |
| **R5** | Remove old UI: retire legacy CSS, old theme files, Liquid Glass shell | 🔲 |
| **R6** | Hardening: end-to-end tests, accessibility audit, performance, security review | 🔲 |
| **R7** | Packaging: Windows desktop wrapper (Tauri/Electron), Android wrapper, deployment pipeline | 🔲 |

---

## 11. Frozen Files — Authorized Replacement Phases

The owner has authorized the rebuild. Each file below may **only** be modified inside its designated replacing phase. Do not touch outside that phase without explicit written authorization.

| File | Current Status | Replacing Phase | Notes |
|---|---|---|---|
| `src/packages/ui/src/theme/tokens.css` | Frozen — legacy glass tokens | R5 (remove old UI) | Replace with DS tokens only after all screens rebuilt |
| `src/packages/ui/src/theme/glass.css` | Frozen — glass material layer | R5 | Retire with old UI |
| `src/packages/ui/src/index.css` | Frozen — blob animations, global resets | R5 | Retain only reset rules needed by DS |
| `src/apps/web/src/components/shell/AppShell.tsx` | Frozen — blob layer + layout shell | Wave B (shell overlays) | Replace with DS Frame + DockShell |
| `src/apps/web/src/components/shell/Sidebar.tsx` | Frozen — legacy glass sidebar | Wave B | Replace with DS Dock nav |
| `src/apps/web/src/components/shell/Topbar.tsx` | Frozen — legacy glass topbar | Wave B | Replace with DS TopNav |
| `src/apps/web/src/stores/theme.store.ts` | Frozen — Zustand theme store | Wave B | Slim down; density/contrast moved to DsRoot |
| `src/apps/web/src/pages/settings/GlassCustomizer.tsx` | Frozen — appearance panel | Wave H (Settings wave) | Replace with DS-native appearance panel |
| `src/apps/web/src/pages/settings/SettingsPage.tsx` | Frozen — settings shell | Wave H | Rebuild with DS tabs |

---

---

## 12. Per-Screen Build Pipeline

Every screen in BusinessOS, without exception, must follow this pipeline in order. No step may be skipped; evidence is required at each gate.

### Pipeline Steps (in order)

1. **Design source** — A Stitch design in the lime style (`docs/design-reference/stitch-*.html`) or the golden pattern (`/dev/lime-overview`). No source, no build.
2. **Wiring spec first** — Fill the screen's entry in `docs/WIRING_MAP.md`: route, components, hooks, endpoints (method + path), request/response types, enums, permissions per role, realtime events, forms + validation, query keys + invalidation, and every state. Must be complete before any code is written.
3. **Gap check** — If an endpoint or field is missing, stop and raise a backend task. **Never invent or hard-code data in the UI.** Document as `TODO(wiring): endpoint not yet available`.
4. **Build from the design system only** — Use only DS components (`@bos/ui/ds`). Both `relaxed` and `compact` density. Light and dark modes. All states (loading skeleton, empty, error, forbidden, offline).
5. **Wire it** — Use the full Wiring Checklist in §9.
6. **Test at three levels:**
   - **Unit** — hook logic, utility functions, Zod schemas
   - **Component** — all states (populated, loading, empty, error, forbidden) via React Testing Library
   - **End-to-end** — critical flows via Playwright (see §13)
7. **Evidence** — Screenshots with assertions, list of real API calls observed (from network tab), empty-org capture, forced-error capture, forbidden-role capture. All per the captures table in §9.
8. **Fresh-session verification** — A clean context (new session, servers restarted) confirms populated, loading, empty states with no dev-store bypass. Then merge.

> [!IMPORTANT]
> Steps 2 and 3 are completed **before any code is written**. If a backend gap is found at step 3, the screen is blocked until the backend task is completed and merged.

### Session Operating Rules

1. **One agent, one branch, one task at a time.** Never run two sessions that edit the same files.
2. **Plan first, then execute.** Produce a short plan and get approval before any change.
3. **One phase or one screen per session.** Start a fresh session for each phase; begin by reading the project files in order.
4. **Commit after every step.** End every session with an updated `docs/HANDOFF.md`.
5. **A separate verifier session** (fresh context) checks the previous session's claims against real files and screenshots before merging.
6. **Rules in one place.** `docs/PROJECT_BRIEF.md` is the ground truth. `AGENTS.md` and `GEMINI.md` point here.

---

## 13. Critical End-to-End Flows

These 12 flows **must** have Playwright test coverage before Phase R6 (Hardening). Write them in `src/apps/web/src/tests/e2e/` during the relevant wave or as part of R6.

| # | Flow | Waves |
|---|---|---|
| 1 | Sign in → land on Overview with real numbers → sign out | Wave A, Wave C |
| 2 | Create a project → see it on the board → edit it → archive it | Wave E |
| 3 | Drag a task between columns → refresh → change persisted → second browser sees it live (realtime) | Wave D |
| 4 | Create an invoice → send it → record a payment → status changes to Paid → Overview totals update | Wave F |
| 5 | Lead to deal: convert a lead → move the deal through stages | Wave F |
| 6 | Client portal: open a secure link → review a deliverable → request changes → approve with signed name → team sees it | Wave G |
| 7 | Invite a team member → they accept → their role limits what they see (Member cannot open Finance) | Wave B |
| 8 | AI assistant: a prepared action appears → is approved → record is created → badge updates | Wave G |
| 9 | Start and stop the timer → time entry appears | Wave B |
| 10 | Mode (light/dark) and density (relaxed/compact) choices persist after refresh and across browsers | Wave B |
| 11 | A brand-new empty organization shows proper empty states, no fake data, throughout all screens | R6 |
| 12 | Network failure and 500 error show error states with working retry, on every wired screen | R6 |

> [!NOTE]
> Flows 1–9 are written during the wave that implements those screens. Flows 11 and 12 are written during R6 as cross-screen sweeps.

---

*Cross-references: [DECISIONS.md](DECISIONS.md) · [HANDOFF.md](HANDOFF.md) · [WIRING_MAP.md](WIRING_MAP.md) · [ui-rebuild-inventory.md](ui-rebuild-inventory.md) · [GEMINI.md](../GEMINI.md)*
