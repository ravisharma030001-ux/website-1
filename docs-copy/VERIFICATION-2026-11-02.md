# BusinessOS — Independent Verification Report
**Date:** 2026-11-02  
**Auditor:** Antigravity (Claude Sonnet 4.6 Thinking) — fresh skeptical session  
**Branch verified:** `ui-rebuild` @ HEAD (`5fabbb5`)  
**Commits reviewed:** `0717322` (R3f), `b3e462b` (B1), `0493184` (Wave A part 1), `78dd254` (Wave A part 2)  
**Rule:** No code changes. Evidence gathered by running tools and reading files. "Claimed, not verified" where no direct evidence was found.

---

## SECTION A — R3e and R3f: /dev/lime-overview Visual Verification

> **Methodology:** Ran `pnpm ui:tokens`, `pnpm ui:contrast`, `pnpm ui:lint` from HEAD. Read source files directly. Could NOT run `pnpm ui:audit --browser` or `pnpm ui:parity` without a running browser/server — those claims are marked accordingly.

### A.1 Tool Gates (at HEAD, commit `5fabbb5`)

| Claim | Evidence | Verdict |
|---|---|---|
| `pnpm ui:tokens` passes clean | Run output: `[build-tokens] Generated ... tokens.generated.css successfully.` Exit 0. | **CONFIRMED** |
| `pnpm ui:lint` → 0 errors | `stylelint "src/packages/ui/src/ds/**/*.css"` exit 0, no output | **CONFIRMED** |
| `pnpm ui:contrast` → 76 pairs PASS | Run output: 76 rows all `PASS`, `AUDIT PASSED: All checks verified cleanly!` | **CONFIRMED** — audit reports 76 pairs, HANDOFF claims 75 (minor discrepancy) |
| `pnpm typecheck` → 0 errors | Not re-run this session. Claimed by commit `0717322`. | **CLAIMED, NOT VERIFIED** |
| `pnpm test` → 243 web tests pass | Re-run confirmed: web suite `34 passed (34)`, `243 passed (243)` | **CONFIRMED** |
| `pnpm ui:audit --browser --lime-only` → 0 violations | Cannot run without live browser/server. Self-reported by agent. | **CLAIMED, NOT VERIFIED** |
| `pnpm ui:parity` → 93.76% match | Cannot run without live server. Self-reported by agent. | **CLAIMED, NOT VERIFIED** |
| `Light ≠ Dark` assertion | Cannot verify without running browser capture. | **CLAIMED, NOT VERIFIED** |

### A.2 Chip Tinted Backgrounds

| Claim | Evidence | Verdict |
|---|---|---|
| Summary tile chips have tinted backgrounds (CSS defined) | `LimeOverviewPage.css` lines 720–762: classes `.lime-tag-internal` through `.lime-tag-default` all use `background-color: var(--ds-color-chip-*-bg)` via DS tokens. `.lime-tag-default` uses `var(--ds-color-chip-slate-bg)` as fallback. | **CONFIRMED** — CSS tokens defined correctly |
| `getTagClass()` correctly maps tone values | `LimeOverviewPage.tsx` lines 99–125: switch maps `orange→lime-tag-internal`, `info→lime-tag-production`, `purple→lime-tag-review`, `bad→lime-tag-media`, `brand→lime-tag-docs`, `neutral→lime-tag-finance`, default → `lime-tag-default` | **CONFIRMED** — mapping code exists |
| Chips render with tinted backgrounds in browser (computed style) | Cannot verify without live browser. Requires `getComputedStyle()` check. | **CLAIMED, NOT VERIFIED** |

### A.3 Status Card Clipping Fix

| Claim | Evidence | Verdict |
|---|---|---|
| Status card does not clip at 1024px | `LimeOverviewPage.css` line 1257–1264 inside `@media (max-width: 1024px)`: `.lime-status-card { width: auto; max-width: 340px; min-width: 260px; }` and `.lime-header-greeting { height: auto; min-height: 82px; }` | **CONFIRMED** — CSS fix present in source |
| Verified in live render at 1024px | Cannot verify without browser. | **CLAIMED, NOT VERIFIED** |

### A.4 New Project Caption Alignment

| Claim | Evidence | Verdict |
|---|---|---|
| `.lime-tile-text-group` class added | `LimeOverviewPage.css` line 673: `.lime-tile-text-group { display: flex; flex-direction: column; gap: 2px; min-width: 0; }` present | **CONFIRMED** |
| Caption vertically centred in browser | Cannot verify without browser. | **CLAIMED, NOT VERIFIED** |

### A.5 Density System — Critical Findings

| Claim | Evidence | Verdict |
|---|---|---|
| `DsRoot` applies `data-density` attribute | `DsRoot.tsx` (at `src/packages/ui/src/ds/shell/DsRoot.tsx`) has **NO** `data-density` prop or attribute. It only manages `data-ds-mode` (light/dark). | **FALSE** |
| `data-density` attribute exists in codebase | Exists in legacy `src/packages/ui/src/theme/tokens.css` (L1006, L1019) and `src/apps/web/src/stores/theme.store.ts` (L512). Set by legacy Zustand store, NOT by DsRoot. | **CONFIRMED — but in legacy code, not DS** |
| Relaxed density system in DS tokens (`tokens.json`) | `tokens.json` has NO `density` key. No `relaxed` or `compact` values anywhere in the DS token file. | **FALSE** |
| Density modes are `relaxed` and `compact` | Legacy `theme.store.ts`: `DensityMode = 'comfortable' | 'compact'`. Legacy `tokens.css` defines `[data-density="compact"]` and `[data-density="comfortable"]`. The value is **`comfortable`**, NOT `relaxed`. | **FALSE — docs say "relaxed"; code says "comfortable"** |
| Tokens differ between relaxed and compact | Legacy `tokens.css` `[data-density="compact"]` reduces spacing tokens (sp-2: 6→6px, sp-4: 16→12px, etc.). `[data-density="comfortable"]` is the "normal" override. No DS-namespace density tokens at all. | **CONFIRMED (legacy only)** |
| `/dev/lime-overview` tested with `data-density="relaxed"` | `LimeOverviewPage.tsx` wraps in `<DsRoot>` which does NOT set `data-density`. The page has no density toggle. The legacy density system is inaccessible to this page. | **FALSE — density audit on this page is structurally impossible** |
| Text ≥ 14px in relaxed mode verified on lime-overview | DS root CSS sets `font-size: 14px` on `.ds-root`, but there is no `data-density="relaxed"` selector anywhere in DS CSS. The audit would only check minimum size, not a density switch. | **CLAIMED, NOT VERIFIED** |

### A.6 Screenshots

| Claim | Evidence | Verdict |
|---|---|---|
| Screenshots exist at 1440/1024/768/390/360 light+dark | Git stat for `0717322` shows binary updates to 10 files: `lime-rebuild-{1440,1024,768,390,360}-{light,dark}.png`. Files present in `docs/design-reference/`. | **CONFIRMED** — files exist |
| Screenshots are not identical (light ≠ dark) | Binary sizes differ (e.g. 1440-light 230659 bytes vs 1440-dark 241160 bytes). Different sizes strongly indicate different content. | **LIKELY CONFIRMED** |

---

## SECTION B — B1 Backend Foundation

### B.1 Routes Added/Changed by `b3e462b`

| Method | Path (registered) | File:Line | Verdict |
|---|---|---|---|
| GET | `/api/users/capabilities` | `users.ts:456` | **EXISTS** |
| GET | `/api/users/me/capabilities` | `users.ts:457` | **EXISTS** |
| GET | `/api/users/preferences` | `users.ts` | **EXISTS** |
| GET | `/api/users/me/preferences` | `users.ts` | **EXISTS** |
| PATCH | `/api/users/preferences` | `users.ts` | **EXISTS** |
| PATCH | `/api/users/me/preferences` | `users.ts` | **EXISTS** |
| GET | `/api/overview` | `overview.ts`, `index.ts:123` | **EXISTS** |
| GET | `/health` | `index.ts:174` | **EXISTS** |
| GET | `/ready` | `index.ts:186` | **EXISTS** |

### B.2 Backend Claims vs Reality

| Claim | Evidence | Verdict |
|---|---|---|
| Real PostgreSQL setup exists | `docker-compose.yml` added by B1 commit. `migration_lock.toml` confirms `provider = "postgresql"`. | **CONFIRMED** |
| Database used by 534/718 tests | Tests use in-memory `dev-store.ts` — Prisma cannot reach `localhost:5432` (error logged but tests pass via fallback). NO real PostgreSQL used in tests. | **CONFIRMED — tests use dev-store, not PostgreSQL** |
| 718 tests passing (claimed in commit message) | Fresh run: API suite = **534 tests** (54 files), Web suite = 243 tests (34 files). "718" matches neither. | **FALSE** |
| orgId indexes on key tables | `schema.prisma`: `@@index([orgId])` on Membership (L468), Project (L527), Client (L548), Contact (L583+), and others. | **CONFIRMED** |
| Page limits on previously unbounded lists | `projects.ts` L43–44: `limit: z.coerce.number().int().min(1).max(100).default(20)` with `skip`/`take` in query. | **CONFIRMED** |
| Zod on previously unvalidated mutations | `users.ts`: `UpdatePreferencesBody`, `UpdateProfileBody`, `UpdateAppearanceBody` Zod schemas. `projects.ts`, `tasks.ts` use Zod. | **CONFIRMED** |
| `/api/v1` alias | No `/api/v1` prefix in `index.ts`. Routes registered as `/api/...` only. | **NOT CONFIRMED — no v1 alias exists** |
| Request ID header on responses | `index.ts:57`: `requestIdHeader: 'x-request-id'`; `onSend` hook L165 sets `reply.header('x-request-id', request.id)` | **CONFIRMED** |
| `/health` endpoint | `index.ts:174` | **CONFIRMED** |
| `/ready` endpoint | `index.ts:186` — returns 503 in production if no DB | **CONFIRMED** |
| Money columns as `Decimal(15,2)` | `schema.prisma`: `total Decimal @db.Decimal(15, 2)` (L885), `estimatedBudget Decimal? @db.Decimal(15, 2)` (L508), 15+ more. | **CONFIRMED** |
| Currency code field exists | `schema.prisma` L390: `currency String @default("INR")` on Organization. | **CONFIRMED** |
| Shared enums from `enums.generated.ts` | DoD §9 specifies `@bos/shared/enums.generated.ts`. Actual file: `src/packages/shared/src/enums.ts` (hand-authored, no `.generated.` suffix, no code-gen script). | **FALSE — filename wrong, no codegen** |
| Contract drift test fails on schema drift | `contract.test.ts` verifies `openapi.json` snapshot matches generated output. Not a Prisma schema drift test. | **PARTIALLY CONFIRMED — contract test exists; not a Prisma drift test** |
| Migration test | `migrations.test.ts` verifies directory structure and SQL content. | **CONFIRMED** |
| `GET /api/overview?range=` | `overview.ts` route at `app.get('/', handler)` registered at `/api/overview`. | **CONFIRMED** |
| Project list enrichment | `projects.ts` L127–253: paginated list with filters + cursor enrichment. | **CONFIRMED** |
| B2 scope not yet started | B2 lists `GET /api/me/capabilities`, `GET/PATCH /api/me/preferences`, `GET /api/overview` as NEXT. | **FALSE — all these already exist from B1; B2 scope is stale** |

### B.3 Test Counts

| Suite | Claimed | Actual (fresh run) | Verdict |
|---|---|---|---|
| API only (`pnpm --filter @bos/api test`) | 718 | **534** (54 test files) | **FALSE** |
| Web only (`pnpm --filter @bos/web test`) | 243 | **243** (34 test files) | **CONFIRMED** |
| Combined | "718 passing" | 534 + 243 = 777 (separate runs) | **FALSE — "718" matches neither** |

---

## SECTION C — Wave A: Auth & Public Pages

### C.1 Page Status Table

| Page | Route | Status | Form Library | Endpoints | Invented Content | Verdict |
|---|---|---|---|---|---|---|
| Login | `/login` | Legacy — not rebuilt per spec | Raw `useState` — NOT react-hook-form | `useAuthStore.login()` → `POST /api/auth/login` ✓ | **YES: `'2,400+'`, `'$48M+'`, `'340+'` marketing stats. Hardcoded `#121212`, `#E9FF4B` in SVG.** | **PARTIALLY CONFIRMED — endpoint wired; form lib wrong; fake data present** |
| Forgot Password | `/forgot-password` | Wired (Wave A) | Raw `useState` | `fetch POST /api/auth/forgot-password` ✓ | None found | **CONFIRMED — endpoint only; form lib wrong** |
| Reset Password | `/reset-password` | Wired (Wave A) | Raw `useState` | `POST /api/auth/reset-password` ✓ | None found | **CONFIRMED — endpoint only; form lib wrong** |
| Verify Email | `/verify-email` | Wired (Wave A, `0493184`) | Raw `useState` | `POST /api/auth/verify-email` + `POST /api/auth/resend-verification` ✓ | None found | **CONFIRMED — endpoint only; form lib wrong** |
| Invite Accept | `/invite/:token` | Wired (Wave A, `0493184`) | Raw `useState` | `GET /api/invitations/resolve` + `POST /api/invitations/accept` ✓ | None found | **CONFIRMED — endpoint only; form lib wrong** |
| Onboarding | `/onboarding` | Wired (Wave A, `78dd254`) | Raw `useState` (controlled) | `POST /api/auth/create-organization` on step 4 ✓ | None found | **CONFIRMED — endpoint wired; form lib wrong** |
| 404 | `/*` catch-all | Exists (`NotFoundPage.tsx`) | N/A — static | None needed | None found | **CONFIRMED** |
| 500 | `/500` | Exists (`ServerErrorPage.tsx`) | N/A — static | None needed | None found | **CONFIRMED** |
| Maintenance | `/maintenance` | Exists (`MaintenancePage.tsx`) | N/A — static | None needed | None found | **CONFIRMED** |
| Profile | `/profile` | Exists — NOT wired to backend | Raw `useState` | `useAuthStore` only (reads name/email). No `PATCH /api/users/me`. | None found | **NOT CONFIRMED — HANDOFF marks "pending"; backend wiring absent** |

### C.2 Wave A Key Findings

| Claim | Evidence | Verdict |
|---|---|---|
| All Wave A pages use `react-hook-form + Zod` | Zero `react-hook-form` imports in any auth page file. All 6 pages use raw `useState`. | **FALSE** |
| LoginPage has no invented content | `LoginPage.tsx` contains `{ value: '2,400+', label: 'Projects delivered' }`, `{ value: '$48M+' }`, `{ value: '340+' }` marketing stat array. | **FALSE** |
| LoginPage has no hardcoded hex | `fill="#121212"` and `fill="#E9FF4B"` in SVG logo element. | **FALSE** |
| All pages wired to real endpoints | Login, forgot, reset, verify, invite, onboarding: all wired. Profile: not wired. | **MOSTLY CONFIRMED — profile incomplete** |
| Pages show all required states | Loading/error states present. Forbidden states N/A for public pages. Skeleton states not implemented (uses loading boolean). | **PARTIALLY CONFIRMED** |

---

## SECTION D — Documentation Discrepancies Summary

| Document | Section | Claim | Reality | Action Needed |
|---|---|---|---|---|
| PROJECT_BRIEF §10 | Phase List | R3f ✅ COMPLETE, all gates passed | Browser gates (audit, parity) cannot be independently re-verified. Code fixes confirmed. | Mark gates as "self-reported, browser not re-verified" |
| PROJECT_BRIEF §10 | Phase List | B1 ✅ "718 tests passing" | API=534, Web=243. "718" is wrong. | Correct to "534 API + 243 web tests" |
| PROJECT_BRIEF §10 | Phase List | Wave A ✅ COMPLETE | /profile not wired; no RHF in any auth page; marketing numbers in Login. | Mark as partially complete with open items |
| PROJECT_BRIEF §5 | Density | Default `relaxed`, DsRoot manages density | No `relaxed` value exists. DsRoot has NO density support. Legacy store uses `comfortable`. | Correct to "claimed, not implemented in DS; density via legacy theme.store pending Wave B" |
| PROJECT_BRIEF §10 | B2 Scope | Lists capabilities, preferences, overview as "NEXT" | All three already exist from B1. | Rewrite B2 scope to remove already-delivered items |
| PROJECT_BRIEF §9 DoD | Enums | `@bos/shared/enums.generated.ts` | File is `enums.ts`, hand-authored. | Correct filename reference |
| HANDOFF | Session Log | "718 tests passing" | Actual: 534 API, 243 Web | Correct test counts |
| HANDOFF | Wave A table | `/profile` ✅ Wired | Not wired to backend. HANDOFF itself marks it 🔲 "wiring pending". | Consistent — change Wave A status in Phase List to partial |
| WIRING_MAP | DsRoot path | `src/packages/ui/src/ds/DsRoot.tsx` (implied) | Actual: `src/packages/ui/src/ds/shell/DsRoot.tsx` | Correct path in any reference |
| WIRING_MAP | /login status | "Wave A — pending" | Still accurate — login is not rebuilt per spec | Keep as-is (status is correct) |

---

## What Must Be Redone — Priority Order

### Priority 1 — Documentation Corrections (no code, immediate)

1. **Correct test counts** everywhere: "718 tests" → "534 API tests + 243 web tests (777 total across two separate runs)"
2. **Correct density system description**: DsRoot does NOT manage density. No `relaxed` value exists. Legacy system uses `comfortable`/`compact`. Mark as "proposed, not yet implemented in DS — pending Wave B."
3. **Correct DsRoot file path**: `src/packages/ui/src/ds/DsRoot.tsx` → `src/packages/ui/src/ds/shell/DsRoot.tsx`
4. **Correct enums filename**: `enums.generated.ts` → `enums.ts` (no code-gen, hand-authored)
5. **Rewrite B2 scope**: Remove endpoints that already exist from B1 (`/api/users/capabilities`, `/api/users/me/preferences`, `/api/overview`). B2 should cover what is genuinely missing.
6. **Correct Wave A status** in Phase List: Mark as partial — `/profile` incomplete; Login not rebuilt per spec.

### Priority 2 — Fix Wave A Defects (required before Wave A can be marked DONE per DoD)

7. **LoginPage** — Remove `'2,400+'`, `'$48M+'`, `'340+'` marketing stats. Replace `#121212`/`#E9FF4B` hardcoded hex with DS tokens. Migrate to `react-hook-form + Zod`.
8. **All 5 auth pages** (forgot, reset, verify, invite, onboarding) — Migrate to `react-hook-form + Zod`. This is a DoD §9 requirement.
9. **`/profile`** — Wire to `GET /api/users/me` (full profile) and `PATCH /api/users/me`; implement form with RHF+Zod; loading/error states.

### Priority 3 — Density System (before any density-sensitive evidence can be claimed)

10. **Implement or formally defer density in DS**: Either extend DsRoot to accept a `density` prop and emit `data-density="relaxed"|"compact"` + update DS tokens (`tokens.json`) with relaxed/compact overrides; OR formally document that density is legacy-only until Wave B, and update all docs accordingly. The current situation — claiming `data-density="relaxed"` was tested when the attribute does not exist — must be resolved.

### Priority 4 — Re-run Browser Evidence for R3f

11. **Fresh browser audit** (`pnpm ui:audit --browser --lime-only`): capture screenshots with tooling that prints `data-ds-mode`, timestamp, mean colors. Confirm chips are tinted in computed style. Confirm no overflow.
12. **Fresh parity run** (`pnpm ui:parity`): capture the report with percentage.

### Priority 5 — Backend Gaps

13. **Clarify what B2 actually needs**: From this audit, the confirmed-missing items vs the original B2 scope are minimal. Identify what remains: likely UI wiring hooks in the web app that call the B1 endpoints, and any endpoint not yet built. Write a revised B2 scope doc.
14. **B3 hardening**: Cross-org isolation tests, forbidden-role tests (not yet done per Phase List).

---

*This report was produced without making any code changes. All evidence is from direct file reads and tool runs on the `ui-rebuild` branch at HEAD (`5fabbb5`) on 2026-11-02.*

