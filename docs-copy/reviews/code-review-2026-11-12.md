# Code Review — `/dev/lime-overview` — 2026-11-12

Reviewer: Automated (R3i scope). Branch: `ui-rebuild`.

---

## CR-01 Dev toolbar floating over content

**File:** `LimeOverviewPage.tsx` lines 776-820; `LimeOverviewPage.css` lines 1875-1910

**Problem:** `.lime-dev-toolbar` uses `position: fixed; bottom: 16px; right: 16px; z-index: 9999`.
This overlaps the board content in every screenshot and audit capture.
Dev controls must not appear in evidence captures.

**Fix:** Move the toolbar into the `<header>` utility strip (right of the topnav controls),
using flex layout. Add `data-audit-hidden` so the audit script can hide it via CSS.

---

## CR-02 Hardcoded hex values in `lime-overview-sample-data.ts`

**File:** `lime-overview-sample-data.ts` lines 88-150

**Problem:** `iconColor` and `iconBg` fields carry raw hex strings (`#D97706`, `#FEF3C7`,
`#2563EB`, `#DBEAFE`, etc.). These bypass the token system and break dark mode.

**Fix:** Remove `iconColor`/`iconBg` from tiles. Add a `iconTone` field instead.
Map `iconTone` → semantic CSS class (e.g. `lime-tile-icon-amber`) in the renderer.
Each tone class resolves `background-color`/`color` via `var(--ds-color-chip-*-bg/text)`.

---

## CR-03 Raw `px` values and `rgba` shadows in relaxed top-bar rules

**File:** `LimeOverviewPage.css` lines 1559-1561, 1632-1634, 1639-1641, 1644-1648, 1680-1690, 1721-1724

**Problem:** Multiple relaxed-density rules use hardcoded `rgba(15, 23, 42, 0.05)`,
`rgba(15, 23, 42, 0.04)`, `rgba(132, 204, 22, 0.3)`, `rgba(163, 230, 53, 0.25)`,
`rgba(255, 255, 255, 0.06)`. Also several raw `px` heights (`min-height: 60px`, `52px`).

**Fix:** Add named shadow tokens to `tokens.json` (`shadow-ring-dark`, `shadow-ring-brand`,
`shadow-ring-brand-highlight`, `shadow-ring-dark-sm`, `shadow-ring-light`).
Replace all `rgba()` shadow fragments with `var(--ds-shadow-ring-*)`.
Replace raw heights with `var(--ds-density-*)` token vars where they exist.

---

## CR-04 Unbounded resize listener — no debounce

**File:** `LimeOverviewPage.tsx` lines 84-88

**Problem:**
```ts
const onResize = () => setTilesDefaultVisible(getDefaultTileCount())
window.addEventListener('resize', onResize)
```
Fires synchronously on every pixel of resize. Causes layout thrash and jitter.

**Fix:** Replace with `ResizeObserver` on the `.lime-frame-window` root element.
`ResizeObserver` is natively coalesced and fires once per animation frame.

---

## CR-05 Outer margin on `.lime-dock-theme-switch`

**File:** `LimeOverviewPage.css` line 302

**Problem:** `.lime-dock-theme-switch { margin-bottom: 12px }` — explicit outer margin
on a component violates Project Brief §6.3 (no component outer margins).

**Fix:** Remove `margin-bottom: 12px`. The dock uses `gap: 12px` between dock items;
`.lime-dock-theme-switch` is already inside `.lime-dock-bottom` which has `gap: 8px`.

---

## CR-06 Token path incorrect in PROJECT_BRIEF

**File:** `docs/PROJECT_BRIEF.md`

**Problem:** One reference describes the token path as `tokens.json` without the
full relative sub-path `settings/tokens.json`. The repo layout table in line 84 is
correct, but line 161 should be verified.

**Status:** Line 161 reads `src/packages/ui/src/ds/settings/tokens.json` — **correct**.
No correction needed. Marking as verified.

---

## CR-07 Missing performance rules in PROJECT_BRIEF

**File:** `docs/PROJECT_BRIEF.md` §6 Engineering Rules

**Problem:** No rules exist for:
- Gating data queries by active tab / open modal
- Lazy-loading chart components
- Prohibiting Framer `layout` prop on list containers
- Virtualizing lists >30 rows
- Prohibiting `?? []` fallback arrays on query results

**Fix:** Append as §6.9 Performance Rules for Rebuilt Screens.

---

## CR-08 Performance quick wins not tracked

**File:** Backlog / `docs/PROJECT_BRIEF.md`

**Problem:** Three quick-win items are not in any tracked backlog:
1. `socket.io-client` is in `@bos/web` dependencies but not used (adds ~200 kB)
2. `@tanstack/react-query-devtools` is in `dependencies` not `devDependencies`
3. Plus Jakarta Sans font loading strategy unverified (may load from CDN, not self-hosted)

**Fix:** Add to PROJECT_BRIEF backlog table.
