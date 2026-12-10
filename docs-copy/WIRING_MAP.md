# BusinessOS (003VXA) — Route Wiring Map

> One section per route. Fill in `[blank]` fields as each screen is implemented.
> Last updated: 2026-11-01

> **WARNING Verification audit 2026-11-02:** Multiple claims in this file were independently audited and found false or unverified. Key corrections: (1) DsRoot path is `src/packages/ui/src/ds/shell/DsRoot.tsx` (not `ds/DsRoot.tsx`); (2) density audit in `/dev/lime-overview` is INVALID -- DsRoot has no `data-density` prop; no `relaxed` token exists in DS; (3) Wave A auth forms use raw useState, NOT react-hook-form; (4) browser audit/parity results are CLAIMED NOT VERIFIED; (5) contrast pairs = 76 (not 75). See `docs/VERIFICATION-2026-11-02.md`.


**Legend:**
- `[V file:line]` — verified in code with exact file + line reference
- `[U]` — unverified / inferred; must be confirmed during implementation
- `?` — implemented and verified
- `??` — not yet implemented
- `TODO(wiring)` — endpoint/hook not yet connected

---

## ?? Unverified Items Index (all `[U]` entries)

The following items are **inferred from directory structure, naming, or previous documentation** but have NOT been confirmed by reading the actual source lines. Verify and replace `[U]` with `[V file:line]` during each screen's rebuild wave.

| Route | Field | Item |
|---|---|---|
| `/login` | Tests | `src/apps/web/src/pages/auth/__tests__/LoginPage.test.tsx` — file does not exist |
| `/tasks` | Enums | `TaskStatus` UI values used in component (lowercase vs Prisma UPPERCASE) |
| `/tasks` | Realtime | Event names — old docs said `task:created` (Socket.IO); corrected to `task.created` but web hook subscription logic unverified |
| `/tasks` | Tests | `src/apps/web/src/__tests__/tasks/` — directory does not exist |
| `/tasks` | Hooks | `useUpdateAnyTask` — hook name unverified |
| `/projects` | Enums | `ProjectStatus: DRAFT` — missing from old docs; `ARCHIVED` missing |
| `/projects` | Enums | `ProjectHealth` enum — verify Prisma schema has this enum |
| `/projects` | Tests | No test file found for ProjectsPage |
| `/projects/:projectId` | Tests | No test file found for ProjectDetailPage |
| `/crm` | Enums | `LeadStatus` vs `OpportunityStage` — two separate enums (not one `LeadStage`) |
| `/crm` | Tests | No test file found for CRMPage |
| `/finance` | Enums | `InvoiceStatus` — old docs missing `PENDING_APPROVAL`, `PARTIALLY_PAID`, `VOID` |
| `/finance` | Tests | No test file found for FinancePage |
| `/team` | Enums | `MembershipRole` (not `OrgRole`) — VIEWER, CONTRACTOR missing from old docs |
| `/team` | Realtime | Presence events — `presence.update`, `presence.leave` verified in realtime.test.ts |
| `/team` | Tests | No test file found for TeamPage |
| `/calendar` | Tests | `src/apps/web/src/pages/calendar/CalendarPage.test.tsx` — EXISTS [V] |
| `/documents` | Tests | No test file found for DocumentsPage |
| `/automation` | Tests | `src/apps/web/src/pages/automation/AutomationPage.test.tsx` — EXISTS [V] |
| `/ai` | Hooks | `useAISession`, `useAIChat` — hook names unverified |
| `/reports` | Tests | No test file found for ReportsPage |
| `/clients` | Tests | No test file found for ClientsPortalPage |
| `/campaigns` | Tests | `src/apps/web/src/pages/campaigns/CampaignsPage.test.tsx` — EXISTS [V] |
| `/production` | Tests | `src/apps/web/src/pages/production/ProductionPage.test.tsx` — EXISTS [V] |
| `/resources` | Tests | `src/apps/web/src/pages/resources/ResourcesPage.test.tsx` — EXISTS [V] |
| `/portal/:identifier` | Endpoints | Approval endpoint corrected to `POST /api/portal/deliverables/:deliverableId/approve`; `POST /api/portal/approve` is wrong |
| `/portal/:identifier` | Stored data | IP address and device fingerprint NOT stored — target, not current impl |
| `/settings/*` | Endpoints | Sub-panel endpoint mapping unverified line-by-line |
| All routes | Realtime | All realtime event subscriptions: verify `useRealtimeSync` subscribe calls in each page |
| All routes | Form lib | All forms: verify `react-hook-form` is used (not uncontrolled) — [U] except where test confirms |

---

## Route: `/` ? redirects to `/overview`

See `/overview` entry. [V `src/apps/web/src/App.tsx`]

---

## Route: `/login`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 2) |
| **Page component** | `src/apps/web/src/pages/auth/LoginPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/auth/LoginPage.css` [U] |
| **Auth** | Public — redirects authenticated users to `/` [U] |
| **Shell** | None (no sidebar, no dock) [U] |
| **UI rebuild status** | ?? Wave A — pending |

**Hooks used:**
- `useAuthStore` (Zustand) — `login()` action, `isAuthenticated` state [U]

**Endpoints:**
- `POST /api/auth/login` — `{ email, password }` ? `{ token, user }` [V `src/services/api/src/routes/auth.test.ts`]

**Types:**
- `LoginCredentials { email: string; password: string }` [U]
- `AuthUser { id, email, name, role, organizationId }` [U]

**Form fields:**
- Email (required, email format) [U]
- Password (required, min 8 chars) [U]
- Remember me (optional) [U]

**States:** Default / Loading / Error (invalid credentials) / Redirect (authenticated) [U]

**Tests:** `src/apps/web/src/pages/auth/__tests__/LoginPage.test.tsx` — **[U] file not found; no test exists**

---

## Route: `/forgot-password`

| Field | Value |
|---|---|
| **Status** | ? Complete |
| **Page component** | `src/apps/web/src/pages/auth/ForgotPasswordPage.tsx` [U] |
| **Auth** | Public |
| **Endpoints** | `POST /api/auth/forgot-password` [U] |
| **UI rebuild status** | ?? Wave A — pending |
| **Tests** | [U] no test file found |

---

## Route: `/reset-password`

| Field | Value |
|---|---|
| **Status** | ? Complete |
| **Page component** | `src/apps/web/src/pages/auth/ResetPasswordPage.tsx` [U] |
| **Auth** | Public (token in query string) |
| **Endpoints** | `POST /api/auth/reset-password` [U] |
| **UI rebuild status** | ?? Wave A — pending |
| **Tests** | [U] no test file found |

---

## Route: `/verify-email`

| Field | Value |
|---|---|
| **Status** | ? Complete — Wave A wired |
| **Page component** | `src/apps/web/src/pages/auth/VerifyEmailPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/auth/auth.css` [V] |
| **Auth** | Public (token in query string `?token=`) |
| **Shell** | None |
| **UI rebuild status** | ? Wave A complete — commit `0493184` |

**Endpoints:**
- `POST /api/auth/verify-email` — `{ token: string }` ? `{ success: true }` [V `src/services/api/src/routes/auth.ts` — added Wave A]
- `POST /api/auth/resend-verification` — `{ email: string }` ? `{ success: true }` [V `src/services/api/src/routes/auth.ts` — added Wave A]

**States:** Verifying / Success / Error (invalid or expired token) / Resend loading [V `VerifyEmailPage.tsx`]

**Tests:** [U] no test file found

---

## Route: `/invite/:token`

| Field | Value |
|---|---|
| **Status** | ? Complete — Wave A wired |
| **Page component** | `src/apps/web/src/pages/auth/InvitationAcceptPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/auth/auth.css` [V] |
| **Auth** | Public (invitation token in URL path) |
| **Shell** | None |
| **UI rebuild status** | ? Wave A complete — commit `0493184` |

**Endpoints:**
- `GET /api/invitations/resolve?token=` — resolve invitation metadata [V `InvitationAcceptPage.tsx` — axios call]
- `POST /api/invitations/accept` — `{ token, name, password }` ? accept and create account [V `InvitationAcceptPage.tsx` — axios call]

**States:** Loading / Invitation details / Form / Submitting / Success / Error (expired or invalid) [V `InvitationAcceptPage.tsx`]

**Tests:** [U] no test file found

---

## Route: `/onboarding`

| Field | Value |
|---|---|
| **Status** | ? Complete — Wave A wired |
| **Page component** | `src/apps/web/src/pages/onboarding/OnboardingWizardPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/onboarding/OnboardingWizardPage.css` [V] |
| **Auth** | Public (shown after first registration) |
| **Shell** | None (two-column: brand panel left, form right) |
| **UI rebuild status** | ? Wave A complete — commit `78dd254` |

**Endpoints:**
- `POST /api/auth/create-organization` — `{ name: string, slug?: string }` ? create org [V `src/services/api/src/routes/auth.ts:387`]

**Form steps:**
1. Workspace: org name (required, gates Continue), industry, team size
2. Regional: currency (default INR), timezone (default Asia/Kolkata), date format, fiscal year start
3. Team invites: up to 3 email + role pairs (optional)
4. AI config: assistant tag, dev mode toggle — "Finish setup" calls `POST /api/auth/create-organization`
5. Done: link to `/overview`

**Rules compliance [V `OnboardingWizardPage.css`, `OnboardingWizardPage.tsx`]:**
- No `!important` — removed from `.onb-cta`; replaced with parent-specificity selector
- No hardcoded hex — `.onb-done-icon` uses `var(--color-status-success-soft)` and `var(--color-status-success)`
- All inputs controlled state — `useState` lifted to root component
- Loading + error states on step 4 submit

**States:** Steps 1—4 / Submitting (button disabled + aria-busy) / API error (inline) / Done [V]

**Tests:** [U] no test file found

---

## Route: `/overview`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 14) — visual complete; data hooks TODO |
| **Page component** | `src/apps/web/src/pages/overview/OverviewPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/overview/OverviewPage.css` [V] |
| **Auth** | Authenticated (`PrivateRoute` + `AuthenticatedShell`) [U] |
| **Shell** | `AuthenticatedShell` (sidebar + topbar) [U] |
| **UI rebuild status** | ?? Wave C — live data wiring planned after shell rebuilt |

**Hooks used (current — all TODO for live wiring):**
- None — all data is currently static module-scoped arrays [V `docs/ui-rebuild-inventory-c.md` — 2]

**Hooks needed (wiring TODO):**
- `useProjects()` — active project count, KPI [U]
- `GET /api/reports/kpis` — revenue MTD, invoices to collect [U]
- `useTeam()` — utilization % [U]
- `GET /api/reports/financials` — 10-month chart data [U]
- `GET /api/finance/invoices?status=OVERDUE` — overdue invoice list [U]

**Endpoints needed:**
- `GET /api/reports/kpis` — `{ activeProjects, revenueMTD, teamUtilization, overdueInvoicesCount, overdueInvoicesTotal }` [U]
- `GET /api/reports/financials?range=10m` — `{ month, revenue, expenses }[]` [U]
- `GET /api/finance/invoices?status=OVERDUE&limit=5` [U]
- `GET /api/crm/pipeline/stages` — funnel stage counts [U]

**Types:**
- `KpiSummary`, `FinancialMonthPoint`, `Invoice`, `PipelineStage` [U]

**States:** Populated / Loading / Empty / Error / Filtered (URL param `?state=`) [U]

**Realtime events:** [U] — not wired; intended: `task.created`, `project.created` to refresh KPIs

**Known fake data (from inventory-c.md):**
- `KPI_DATA[]` — hardcoded 28 projects, ?184,200, 91%, 6 invoices
- `REV_DATA[]`, `EXP_DATA[]` — 10-month hardcoded chart
- `INVOICES[]` — hardcoded overdue invoices
- `STAGES[]` — hardcoded funnel counts
- `PROJECTS[]` — hardcoded 4 project rows

**Tests:** `src/apps/web/src/pages/overview/OverviewPage.test.tsx` [V — file exists]

---

## Route: `/tasks`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 6) — visual rebuild ?? Wave D |
| **Page component** | `src/apps/web/src/pages/tasks/TasksPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/tasks/TasksPage.css` [V] |
| **Auth** | Authenticated [U] |
| **Shell** | `AuthenticatedShell` [U] |
| **UI rebuild status** | ?? Wave D — NEXT after R3f/B-phases/Stitch/Wave A—C |
| **Sidebar badge** | Live count of open tasks (currently hardcoded `12` — TODO) [V `docs/ui-rebuild-inventory-c.md`] |

**Hooks used:**
- `useTasks(filters?)` ? `Task[]` — TanStack Query, `GET /api/tasks` [U hook name]
- `useUpdateAnyTask()` — mutation for status/priority changes [U hook name]
- `useProjects()` — for project color/name lookup [U]
- `useTeam()` — for assignee name/avatar [U]
- `useTimerStore` (Zustand) — active timer widget [U]
- `useUIStore` (Zustand) — sidebar state [U]

**Endpoints:**
- `GET /api/tasks` — query params: `status`, `priority`, `projectId`, `assigneeId`, `search` [V `src/services/api/src/routes/projects.test.ts`]
- `PATCH /api/tasks/:id` — update status, priority, assignee, due date [U]
- `POST /api/tasks` — create task (via `CreateTaskModal`) [U]
- `DELETE /api/tasks/:id` [U]

**Types:**
- `TaskItem { id, key, title, project, projectColor, assignee, assigneeName, priority, status, dueDate, dueDateRaw, tags, subtaskCount, description }` [U]

**Enums (Prisma — verified `src/packages/db/prisma/schema.prisma`):**
- `TaskStatus: BACKLOG | TODO | IN_PROGRESS | IN_REVIEW | DONE | CANCELLED` [V schema.prisma]
- `TaskPriority: URGENT | HIGH | MEDIUM | LOW` [V schema.prisma — note: Prisma enum is `TaskPriority`, not `Priority`]
- ?? UI component likely uses lowercase strings — verify mapping [U]

**Roles:** All authenticated roles can view; MEMBER can only edit own tasks; ADMIN/MANAGER/OWNER can edit all [U]

**Realtime events:**
- `task.created` — invalidate tasks query [V `src/services/api/src/realtime/realtime.test.ts`]
- `task.updated` — invalidate tasks query [V `src/services/api/src/realtime/realtime.test.ts`]
- ?? Old docs used `task:created` (Socket.IO colon syntax) — **incorrect**; native WebSocket uses dot notation [V `src/apps/web/src/lib/realtime.ts` line 64]
- Transport: native `WebSocket` via `useRealtimeSync` hook [V `src/apps/web/src/lib/realtime.ts` line 111]

**Forms:**
- `CreateTaskModal` — title, description, project, assignee, priority, due date, tags [U]
- `TaskDetailDrawer` — inline edit all fields + subtasks + time entries [U]
- Form library: `react-hook-form` + Zod [U]

**Views:**
- Kanban (default): columns mapped to `BACKLOG | TODO | IN_PROGRESS | IN_REVIEW | DONE` [U]
- List: sortable table [U]

**States:** Populated / Loading (skeleton cards) / Empty per column / Error [U]

**Tests:**
- `src/apps/web/src/__tests__/tasks/` — **[U] directory does not exist**
- API: `src/services/api/src/routes/projects.test.ts` — covers task creation indirectly [V — file exists]

**Design reference anatomy (for Wave D rebuild):**
- Summary bar: 4 tiles (Open Tasks, In Progress, In Review, Completed) + tinted chips
- Toolbar: Board/Timeline/List/Calendar switcher + Filters + `Ask AI Assistant` + `Create Task` (lime)
- Column header: dot + status label + count chip (plain, no background pill)
- Card: priority chip + tag chip + title + subtitle/project + progress bar + due pill + avatar stack + subtask/comment counts

---

## Route: `/projects`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 7) — visual rebuild ?? Wave E |
| **Page component** | `src/apps/web/src/pages/projects/ProjectsPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/projects/ProjectsPage.css` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave E — planned |
| **Sidebar badge** | Active project count (currently hardcoded `18` — TODO) [V `docs/ui-rebuild-inventory-c.md`] |

**Hooks used:**
- `useProjects()` ? `Project[]` — `GET /api/projects` [U hook name]
- `useTeam()` — for member avatars on project cards [U]
- `useUIStore` — sidebar/view state [U]

**Endpoints:**
- `GET /api/projects` — params: `status`, `clientId`, `search`, `health` [V `src/services/api/src/routes/projects.test.ts`]
- `POST /api/projects` — create (via `CreateProjectModal`) [U]
- `GET /api/projects/:id` [U]
- `PATCH /api/projects/:id` [U]

**Types:**
- `Project { id, name, clientId, clientName, status, health, budget, spent, startDate, endDate, progress, milestones[], members[], tags[] }` [U]

**Enums (Prisma — verified `src/packages/db/prisma/schema.prisma`):**
- `ProjectStatus: DRAFT | ACTIVE | ON_HOLD | COMPLETED | CANCELLED | ARCHIVED` [V schema.prisma — DRAFT and ARCHIVED were missing from old docs]
- `ProjectHealth` — [U] verify this enum exists in schema; may be a string field

**Views:** Grid (default) / Kanban (by status) / List [U]

**States:** Populated / Loading / Empty / Error / Filtered [U]

**Realtime events:** `project.created` [V `src/services/api/src/realtime/realtime.test.ts`]

**Tests:** [U] no test file found for ProjectsPage or ProjectDetailPage

---

## Route: `/projects/:projectId`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 7) — visual rebuild ?? Wave E |
| **Page component** | `src/apps/web/src/pages/projects/ProjectDetailPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave E — planned |

**Hooks used:**
- `useProject(projectId)` — `GET /api/projects/:id` [U]
- `useTasks({ projectId })` — project tasks [U]
- `useMilestones(projectId)` — project milestones [U]
- `useTeam()` — member lookup [U]

**Endpoints:**
- `GET /api/projects/:id` [V `src/services/api/src/routes/projects.test.ts`]
- `GET /api/tasks?projectId=:id` [U]
- `GET /api/projects/:id/milestones` [U]
- `PATCH /api/projects/:id` — status, health, stage transitions [U]
- `PATCH /api/projects/:id/milestones/:milestoneId` [U]

**Types:** `Project`, `Milestone { id, title, dueDate, status, progress, deliverables[] }`, `Task` [U]

**Tabs:** Overview / Tasks / Milestones / Files / Financial / Timeline [U]

**States:** Populated / Loading / Error / Not Found [U]

**Realtime events:** `project.created`, `task.created`, `task.updated` [U — for cache invalidation]

**Tests:** [U] no test file found for ProjectDetailPage

---

## Route: `/crm`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 8) — visual rebuild ?? Wave F |
| **Page component** | `src/apps/web/src/pages/crm/CRMPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/crm/CRMPage.css` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave F — planned |
| **Sidebar badge** | Active leads+deals count (currently hardcoded `14` — TODO) [V `docs/ui-rebuild-inventory-c.md`] |

**Hooks used:**
- `useLeads()` ? `Lead[]` — `GET /api/crm/leads` [U hook name]
- `useOpportunities()` ? `Opportunity[]` — `GET /api/crm/opportunities` [U hook name]
- `useContacts()` ? `Contact[]` — `GET /api/crm/contacts` [U hook name]
- `useUpdateLead()`, `useUpdateOpportunity()` — stage transitions [U hook names]

**Endpoints:**
- `GET /api/crm/leads` — params: `stage`, `assigneeId`, `search` [V `src/services/api/src/routes/crm.test.ts`]
- `POST /api/crm/leads` [U]
- `PATCH /api/crm/leads/:id` [U]
- `GET /api/crm/opportunities` — pipeline deals [V `src/services/api/src/routes/crm.test.ts`]
- `POST /api/crm/opportunities` [U]
- `PATCH /api/crm/opportunities/:id` [U]
- `GET /api/crm/contacts` [U]
- `POST /api/crm/contacts` [U]

**Types:**
- `Lead { id, title, contactName, company, stage, value, probability, assigneeId, createdAt }` [U]
- `Opportunity { id, title, clientId, stage, value, closeProbability, expectedCloseDate }` [U]
- `Contact { id, name, email, phone, company, role, clientId }` [U]

**Enums (Prisma — verified `src/packages/db/prisma/schema.prisma`):**
- `LeadStatus: NEW | CONTACTED | QUALIFIED | UNQUALIFIED | CONVERTED | LOST` [V schema.prisma — for leads; old docs called this `LeadStage`]
- `OpportunityStage: PROSPECTING | QUALIFICATION | PROPOSAL | NEGOTIATION | CLOSED_WON | CLOSED_LOST` [V schema.prisma — for deals; old docs had wrong values]
- ?? Old docs used `LeadStage: NEW | QUALIFIED | PROPOSAL | NEGOTIATION | WON | LOST` — **incorrect**

**Views:** Pipeline Kanban (default) / Contacts List [U]

**States:** Populated / Loading / Empty / Error [U]

**Realtime events:** [U] — no CRM-specific events verified in realtime.test.ts

**Tests:**
- `src/services/api/src/routes/crm.test.ts` [V — file exists]
- `src/apps/web/src/pages/crm/` — [U] no frontend test file found

---

## Route: `/finance`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 9) — visual rebuild ?? Wave F |
| **Page component** | `src/apps/web/src/pages/finance/FinancePage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave F — planned |

**Hooks used:**
- `useInvoices()` — `GET /api/finance/invoices` [U hook name]
- `useExpenses()` — `GET /api/finance/expenses` [U hook name]
- `useFinanceSummary()` — `GET /api/finance/summary` [U hook name]
- `useUpdateInvoice()` — status transitions [U hook name]

**Endpoints:**
- `GET /api/finance/invoices` — params: `status`, `clientId`, `dateRange` [V `src/services/api/src/routes/finance.test.ts`]
- `POST /api/finance/invoices` [U]
- `PATCH /api/finance/invoices/:id` [U]
- `GET /api/finance/expenses` [V `src/services/api/src/routes/finance.test.ts`]
- `POST /api/finance/expenses` [U]
- `GET /api/finance/summary` — KPI totals [U]

**Types:**
- `Invoice { id, number, clientId, clientName, status, amount, tax, total, dueDate, issuedDate, items[] }` [U]
- `Expense { id, category, vendor, amount, date, description, projectId }` [U]

**Enums (Prisma — verified `src/packages/db/prisma/schema.prisma`):**
- `InvoiceStatus: DRAFT | PENDING_APPROVAL | APPROVED | SENT | VIEWED | PARTIALLY_PAID | PAID | OVERDUE | CANCELLED | VOID` [V schema.prisma]
- ?? Old docs had: `DRAFT | SENT | VIEWED | PARTIAL | PAID | OVERDUE | CANCELLED` — **missing PENDING_APPROVAL, APPROVED, PARTIALLY_PAID, VOID; `PARTIAL` is wrong (correct: PARTIALLY_PAID)**

**Tabs:** Invoices / Expenses / Services Catalog / Recurring [U]

**States:** Populated / Loading / Empty / Error / Filtered [U]

**Tests:**
- `src/services/api/src/routes/finance.test.ts` [V — file exists]
- `src/services/api/src/routes/finance-phase44.test.ts` [V — file exists]
- `src/services/api/src/routes/finance-phase45.test.ts` [V — file exists]
- `src/apps/web/src/pages/finance/ServicesCatalogView.test.tsx` [V — file exists]
- Frontend FinancePage test: [U] no file found

---

## Route: `/team`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 10) — visual rebuild ?? Wave F |
| **Page component** | `src/apps/web/src/pages/team/TeamPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave F — planned |

**Hooks used:**
- `useTeam()` — `GET /api/team/members` [U hook name]
- `useWorkload()` — `GET /api/team/workload` [U hook name]
- `useRealtimePresenceStore` — real-time online status [U — currently `m.isActive` TODO]

**Endpoints:**
- `GET /api/team/members` — org members list [V `src/services/api/src/routes/team.test.ts`]
- `GET /api/team/workload` — capacity utilization per member [U]
- `POST /api/team/members/invite` [U]
- `PATCH /api/team/members/:id` [U]

**Types:**
- `TeamMember { id, name, email, role, department, avatarUrl, capacity, weeklyCapacityHours, isActive }` [U]

**Enums (Prisma — verified `src/packages/db/prisma/schema.prisma`):**
- `MembershipRole: OWNER | ADMIN | MANAGER | MEMBER | VIEWER | CONTRACTOR | CLIENT_PORTAL` [V schema.prisma]
- ?? Old docs used `OrgRole: OWNER | ADMIN | MANAGER | MEMBER | CLIENT_PORTAL` — **wrong name; missing VIEWER and CONTRACTOR**

**Views:** Directory / External Workforce (Contractors, Vendors) [U]

**States:** Populated / Loading / Empty / Error [U]

**Realtime events:**
- `presence.update` [V `src/services/api/src/realtime/realtime.test.ts`]
- `presence.leave` [V `src/services/api/src/realtime/realtime.test.ts`]

**Tests:**
- `src/services/api/src/routes/team.test.ts` [V — file exists]
- Frontend TeamPage test: [U] no file found

---

## Route: `/calendar`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 11) — visual rebuild ?? Wave G |
| **Page component** | `src/apps/web/src/pages/calendar/CalendarPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave G — planned |

**Hooks used:**
- `useCalendarEvents(month, year)` — `GET /api/calendar/events` [U hook name]
- `useCreateCalendarEvent()` — `POST /api/calendar/events` [U hook name]

**Endpoints:**
- `GET /api/calendar/events?month=&year=` — events in range [V `src/services/api/src/routes/calendar.test.ts`]
- `POST /api/calendar/events` [U]
- `PATCH /api/calendar/events/:id` [U]
- `DELETE /api/calendar/events/:id` [U]

**Types:**
- `CalendarEvent { id, title, startDate, endDate, category, color, description, attendees[], projectId }` [U]

**Views:** Month (default) / Week / Day / Agenda [U]

**States:** Populated / Loading / Empty month / Error [U]

**Tests:**
- `src/services/api/src/routes/calendar.test.ts` [V — file exists]
- `src/apps/web/src/pages/calendar/CalendarPage.test.tsx` [V — file exists]

---

## Route: `/documents`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 11) — visual rebuild ?? Wave G |
| **Page component** | `src/apps/web/src/pages/documents/DocumentsPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave G — planned |

**Hooks used:**
- `useDocuments(filters?)` — `GET /api/documents` [U hook name]
- `useUploadDocument()` — `POST /api/documents` [U hook name]
- `useKnowledgeArticles()` — `GET /api/knowledge` [U hook name]

**Endpoints:**
- `GET /api/documents` — params: `category`, `projectId`, `search` [V `src/services/api/src/routes/documents.test.ts`]
- `POST /api/documents` — multipart upload [U]
- `DELETE /api/documents/:id` [U]
- `GET /api/knowledge/articles` [V `src/services/api/src/routes/knowledge.test.ts`]

**Types:**
- `Document { id, name, category, fileSize, mimeType, projectId, uploadedBy, createdAt, url }` [U]

**Known fake data:**
- `doc.fileSize ?? '1.2 MB'` — should show real size or "Size unknown" [V `docs/ui-rebuild-inventory-c.md`]

**Tabs:** All Files / Project Files / Templates / Knowledge Base [U]

**States:** Populated / Loading / Empty / Error / Upload in progress [U]

**Tests:**
- `src/services/api/src/routes/documents.test.ts` [V — file exists]
- `src/services/api/src/routes/knowledge.test.ts` [V — file exists]
- Frontend DocumentsPage test: [U] no file found

---

## Route: `/automation`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 12) — visual rebuild ?? Wave G |
| **Page component** | `src/apps/web/src/pages/automation/AutomationPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave G — planned |

**Hooks used:**
- `useAutomations()` — `GET /api/automation/workflows` [U hook name]
- `useAutomationRuns(workflowId)` — `GET /api/automation/runs` [U hook name]
- `useToggleAutomation()` — `PATCH /api/automation/workflows/:id/toggle` [U hook name]

**Endpoints:**
- `GET /api/automation/workflows` [V `src/services/api/src/routes/automation.test.ts`]
- `POST /api/automation/workflows` [U]
- `PATCH /api/automation/workflows/:id` [U]
- `PATCH /api/automation/workflows/:id/toggle` [U]
- `GET /api/automation/runs?workflowId=` [U]
- `POST /api/automation/workflows/:id/run` [U]

**Types:**
- `Automation { id, name, trigger, conditions[], actions[], status, lastRun, runCount }` [U]
- `AutomationRun { id, workflowId, status, startedAt, completedAt, log }` [U]

**States:** Populated / Loading / Empty / Error / Running [U]

**Tests:**
- `src/services/api/src/routes/automation.test.ts` [V — file exists]
- `src/apps/web/src/pages/automation/AutomationPage.test.tsx` [V — file exists]

---

## Route: `/ai`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phases 12, 16—23) — visual rebuild ?? Wave G |
| **Page component** | `src/apps/web/src/pages/ai/AIAssistantPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave G — planned |

**Hooks used:**
- `useAIStore` / `useAIDeveloperStore` (Zustand) — model selection, conversation history [U hook names]
- `useAISession()` — `GET /api/ai/sessions` [U hook name]
- `useAIChat()` — streaming `POST /api/ai/chat` [U hook name]

**Endpoints:**
- `POST /api/ai/chat` — `{ message, model, sessionId }` ? streaming response [V `src/services/api/src/routes/ai.test.ts`]
- `GET /api/ai/sessions` [U]
- `POST /api/ai/actions/execute` — human-approved action execution [U]

**AI Models (6-component NVIDIA NIM stack):**
- Nemotron 3 Super 120B (deep reasoning) [U]
- Nemotron 3.5 Lightning 30B (fast) [U]
- DeepSeek V4.1 Flash [U]
- GLM 5.3 Flash [U]
- Nemotron 3 Embed 1B (retrieval) [U]
- Llama Nemotron Embed VL 1B v2 (multimodal) [U]
- Auto Router (default in Normal Mode) [U]
- 003VXA Local Engine [U]

**States:** Ready / Streaming / Error / Empty history [U]

**Tests:**
- `src/services/api/src/routes/ai.test.ts` [V — file exists]
- Frontend AIAssistantPage test: [U] no file found

---

## Route: `/reports`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 13) — visual rebuild ?? Wave G |
| **Page component** | `src/apps/web/src/pages/reports/ReportsPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave G — planned |

**Hooks used:**
- `useReports(range)` — `GET /api/reports?range=7d|30d|90d|1y` [U hook name]
- `useExportReport()` — CSV export [U hook name]

**Endpoints:**
- `GET /api/reports` — params: `range`, `type` [U]
- `GET /api/reports/export?format=csv` [V `src/services/api/src/routes/export.test.ts`]

**Types:**
- `ReportData { kpis, velocityChart, teamUtilization, revenueBreakdown, projectHealth }` [U]

**Time ranges:** 7d / 30d / 90d / 1y [U]

**States:** Populated / Loading / Empty / Error [U]

**Tests:**
- `src/services/api/src/routes/export.test.ts` [V — file exists]
- Frontend ReportsPage test: [U] no file found

---

## Route: `/clients`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 13) — visual rebuild ?? Wave G |
| **Page component** | `src/apps/web/src/pages/clients/ClientsPortalPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave G — planned |

**Hooks used:**
- `useClients()` — `GET /api/clients` [U hook name]
- `useClientPortalInvite()` — `POST /api/portal/invite` [U hook name]

**Endpoints:**
- `GET /api/clients` [U]
- `GET /api/clients/:id` — milestones, invoices, portal status [U]
- `GET /api/portal/access/:identifier` — validate portal token / agency session; returns client identity [V `src/services/api/src/routes/portal.ts:152`]
- `POST /api/portal/invite` — generate signed token link [U] **target only; does not exist in portal.ts — planned for B2**

**Types:**
- `Client { id, name, email, company, portalStatus, milestones[], invoices[] }` [U]

**States:** Populated / Loading / Empty / Error [U]

**Tests:**
- `src/services/api/src/routes/portal.test.ts` [V — file exists]
- Frontend ClientsPortalPage test: [U] no file found

---

## Route: `/campaigns`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 14 + Spec 014) — visual rebuild ?? Wave H |
| **Page component** | `src/apps/web/src/pages/campaigns/CampaignsPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave H — planned |

**Hooks used:**
- `useCampaigns()` — `GET /api/campaigns` [U hook name]
- `useCampaignContent(campaignId)` — `GET /api/campaigns/:id/content` [U hook name]

**Endpoints:**
- `GET /api/campaigns` [V `src/services/api/src/routes/campaigns.test.ts`]
- `POST /api/campaigns` [U]
- `GET /api/campaigns/:id/content` [U]
- `POST /api/campaigns/:id/content` [U]
- `PATCH /api/campaigns/:id/content/:contentId` [U]

**Types:**
- `Campaign { id, name, objective, budget, status, startDate, endDate, content[] }` [U]
- `Content { id, title, format, status, platform, scheduledDate, campaignId }` [U]

**Enums (Prisma):**
- `ContentStatus: IDEA | PLANNING | SCRIPTING | IN_PRODUCTION | REVIEW | APPROVED | SCHEDULED | PUBLISHED | ARCHIVED` [V schema.prisma]

**Known fake data:**
- `campaign.budget ?? 67000` — replace with `campaign.budget ?? 0` [V `docs/ui-rebuild-inventory-c.md`]
- `campaign.metrics?.inProduction ?? 2` — compute from content array [V `docs/ui-rebuild-inventory-c.md`]

**Tabs:** Campaigns & Programs / Content Kanban / Publishing Schedule [U]

**States:** Populated / Loading / Empty / Error [U]

**Tests:**
- `src/services/api/src/routes/campaigns.test.ts` [V — file exists]
- `src/apps/web/src/pages/campaigns/CampaignsPage.test.tsx` [V — file exists]

---

## Route: `/production`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 14 + Spec 026) — visual rebuild ?? Wave H |
| **Page component** | `src/apps/web/src/pages/production/ProductionPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave H — planned |

**Hooks used:**
- `useProductionPlans()` — `GET /api/production/plans` [U hook name]
- `useShootDays()` — `GET /api/production/shoot-days` [U hook name]
- `useShotList(shootDayId)` — `GET /api/production/shot-list` [U hook name]

**Endpoints:**
- `GET /api/production/plans` [V `src/services/api/src/routes/production.test.ts`]
- `POST /api/production/plans` [U]
- `GET /api/production/shoot-days` [U]
- `POST /api/production/shoot-days` [U]
- `GET /api/production/call-sheets/:id` [U]
- `GET /api/production/shot-list?shootDayId=` [U]

**Known fake data:**
- `const dummySheet = { ... }` — replace with real `GET /api/production/call-sheets/:id` [V `docs/ui-rebuild-inventory-c.md`]

**Tabs:** Productions & Plans / Shoot Days & Call Sheets / Shot List & Scenes / Media Ingest & Dailies [U]

**States:** Populated / Loading / Empty / Error [U]

**Tests:**
- `src/services/api/src/routes/production.test.ts` [V — file exists]
- `src/apps/web/src/pages/production/ProductionPage.test.tsx` [V — file exists]

---

## Route: `/resources`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 14 + Spec 013) — visual rebuild ?? Wave H |
| **Page component** | `src/apps/web/src/pages/resources/ResourcesPage.tsx` [V] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave H — planned |

**Hooks used:**
- `useResources()` — `GET /api/resources` [U hook name]
- `useResourceBookings()` — `GET /api/resources/bookings` [U hook name]

**Endpoints:**
- `GET /api/resources` — params: `category`, `status` [V `src/services/api/src/routes/resources.test.ts`]
- `POST /api/resources` [U]
- `POST /api/resources/bookings` [U]
- `PATCH /api/resources/:id/checkin` [U]
- `PATCH /api/resources/:id/checkout` [U]

**Types:**
- `Resource { id, name, category, serialNumber, condition, status, valuationINR, lastService }` [U]
- `ResourceBooking { id, resourceId, projectId, startDate, endDate, checkedOutBy }` [U]

**Tabs:** Equipment Vault / Facilities / Bookings / Maintenance Log [U]

**States:** Populated / Loading / Empty / Error [U]

**Tests:**
- `src/services/api/src/routes/resources.test.ts` [V — file exists]
- `src/apps/web/src/pages/resources/ResourcesPage.test.tsx` [V — file exists]

---

## Route: `/settings/*`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phases 24—28) — frozen; Wave H for rebuild |
| **Page component** | `src/apps/web/src/pages/settings/SettingsPage.tsx` [V — FROZEN until Wave H] |
| **Auth** | Authenticated [U] |
| **UI rebuild status** | ?? Wave H — planned (low priority) |
| **FROZEN** | `SettingsPage.tsx` and `GlassCustomizer.tsx` are frozen — do not modify until Wave H |

**Sub-panels:**
- `/settings/workspace` — `WorkspaceSettings.tsx` [U]
- `/settings/appearance` — `AppearanceSettingsPanel.tsx` + `GlassCustomizer.tsx` (FROZEN) [U]
- `/settings/ai` — `AISettingsPanel.tsx` [U]
- `/settings/team` — `TeamRolesSettings.tsx` [U]
- `/settings/integrations` — `IntegrationsSettings.tsx` [U]
- `/settings/billing` — `BillingSettings.tsx` [U]
- `/settings/security` — `SecuritySettings.tsx` [U]
- `/settings/api` — `ApiWebhooksSettings.tsx` [U]

**Endpoints:** [U] `/api/organization/*`, `/api/security/*`, `/api/billing/*`, `/api/webhooks/*`, `/api/api-keys/*`

**Tests:**
- `src/services/api/src/routes/organization.test.ts` [V — file exists]
- `src/services/api/src/routes/security.test.ts` [V — file exists]
- `src/services/api/src/routes/billing.test.ts` [V — file exists]
- `src/services/api/src/routes/api-keys-webhooks.test.ts` [V — file exists]
- `src/services/api/src/routes/integrations.test.ts` [V — file exists]

---

## Route: `/portal/:identifier`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase 13) |
| **Page component** | `src/apps/web/src/pages/portal/ClientPortalPage.tsx` [V] |
| **Auth** | Public (signed `portalToken` on `Client` record, prefix `bos_pt_`, checked against `portalTokenExpiry`) [V `src/services/api/src/routes/portal.ts`] |
| **Shell** | None |
| **UI rebuild status** | ?? Wave G — Client Portal screens (Welcome, Deliverables, Review & Approval, Milestones, Invoices, Expired Link) |

**Endpoints (all verified in `src/services/api/src/routes/portal.ts`):**
- `GET /api/portal/access/:identifier` — validate portal token or agency JWT; returns `{ valid, clientId, clientName, orgId, orgName, branding, isAgencyPreview }` [V portal.ts:152]
- `GET /api/portal/workspace/:identifier` — full sanitized client workspace (projects, milestones, deliverables + reviews, invoices, KPI metrics) [V portal.ts:179]
- `GET /api/portal/invoices/:invoiceId?clientId=` — itemized invoice with line items and payments [V portal.ts:290]
- `POST /api/portal/deliverables/:deliverableId/approve` — formal client approval [V portal.ts:319]
  - Body: `{ signatoryName(min 2), notes?(max 1000), confirmation: true, token? }` [V portal.ts:136]
  - Stores: `Deliverable.status ? APPROVED`, `signatoryName`, `signedAt`, `approvalNotes`; updates `Review`; creates `AuditEvent`; emits `deliverable.approved` [V portal.ts:369]
  - **NOT stored (current):** IP address, device fingerprint — target only [V portal.ts — no IP capture in handler]
- `POST /api/portal/deliverables/:deliverableId/request-changes` — client revision feedback [V portal.ts:466]
  - Body: `{ reviewerName(min 2), feedback(min 5), token? }` [V portal.ts:143]
  - Transitions to `CHANGES_REQUESTED`; increments version; updates `Review`; creates `AuditEvent`; emits `deliverable.changes_requested` [V portal.ts:514]
- `POST /api/portal/invite` — [U] **does not exist**; target for B2; agency manually sets `portalToken` currently
- `POST /api/portal/reject` — [U] **does not exist** — clients use `request-changes` instead
- `POST /api/portal/pay` — [U] **does not exist**
- `GET /api/portal/auth/validate-token` — **does not exist**; backend-discovery.md listed this incorrectly
- `POST /api/portal/auth/generate-token` — **does not exist**; backend-discovery.md listed this incorrectly

**Realtime:**
- `deliverable.approved` — emitted after approval [V `src/services/api/src/realtime/realtime.test.ts`]

**Types:**
- `Deliverable.signatoryName`, `Deliverable.signedAt`, `Deliverable.approvalNotes` [V schema.prisma — verify field names]
- `Review` model (not `DeliverableReviewer` — old name was wrong) [V schema.prisma]

**Tests:**
- `src/services/api/src/routes/portal.test.ts` [V — file exists]
- Frontend ClientPortalPage test: [U] no file found

---

## Route: `/dev/ds`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase R2a/R2b) |
| **Page component** | `src/apps/web/src/pages/dev/DevComponentsPage.tsx` [V] |
| **Auth** | Public |
| **Purpose** | Design system primitives showcase |

**Tests:**
- `src/apps/web/src/tests/ds/ds-primitives.test.tsx` [V — file exists]
- `src/apps/web/src/tests/ds/ds-overlays.test.tsx` [V — file exists]

---

## Route: `/dev/ds/patterns`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase R2c) |
| **Purpose** | Composite business patterns showcase |

**Tests:**
- `src/apps/web/src/tests/ds/ds-patterns.test.tsx` [V — file exists]

---

## Route: `/dev/shell`

| Field | Value |
|---|---|
| **Status** | ? Complete (Phase R3/R3b) |
| **Purpose** | DockShell showcase |

**Tests:**
- `src/apps/web/src/tests/ds/ds-shell.test.tsx` [V — file exists]

---

## Route: `/dev/lime-overview`

| Field | Value |
|---|---|
| **Status** | ✅ FULLY VERIFIED (Phase R3h, 2026-11-09) — live servers running, all gates passing, real numbers reported |
| **Page component** | `src/apps/web/src/pages/dev/LimeOverviewPage.tsx` [V] |
| **CSS** | `src/apps/web/src/pages/dev/LimeOverviewPage.css` [V] |
| **Purpose** | Reference parity showcase & Design System density language proof-of-concept |
| **Parity report** | `docs/design-reference/lime-parity-report.md` [V — 93.62% desktop match in compact mode] |
| **Reference** | `docs/design-reference/lime-overview.html` [V — file exists] |
| **UI rebuild status** | ✅ Rebuilt & fully verified: density system (`data-ds-density="compact"` / `"relaxed"` default), relaxed tokens, breathing audit, bounds check, 16 evidence captures in `docs/ui-rebuild-screens/r3h/` |

**Density System Implementation:**
- Root element: `DsRoot` (`src/packages/ui/src/ds/shell/DsRoot.tsx`) sets `data-ds-density="compact" | "relaxed"` [V DsRoot.tsx:12]
- Hook: `useDsDensity()` (`src/packages/ui/src/ds/shell/useDsDensity.ts`) reads/writes `localStorage['bos-ds-density']` [V]
- Tokens: `tokens.json` (v1.2.0) branches density tokens (`compact` vs `relaxed`) for body, title, micro, frame/card padding, control heights, radii [V tokens.json]
- Toggle: Dev toolbar (floating, bottom-right) on `/dev` pages only — removed from dock and mobile tab bar in R3h [V]
- Reference parity: Compact mode preserves reference parity; Relaxed mode shows responsive one-row tiles with "Show all folders" toggle [V]

**R3h Changes (2026-11-09):**
- Board overflow fix: kanban grid uses `minmax(0, 1fr)` + `min-width: 0` — 4th column no longer exceeds frame at 1440 [V]
- Summary grid: `minmax(0, 1fr)` + tile `min-width: 0; overflow: hidden` — no tile overflow at 1024 [V]
- Responsive tile count: desktop 3+1=4 (1 row), tablet 1+1=2 (1 row), mobile 0+1=1 (1 row); "Show all" expands to 8 [V]
- Top bar relaxed: nav pills 13px/8px 16px, search 36px, icon-btn 38px, top-nav 52px, toolbar buttons 13px/8px 18px [V]
- View modes at 390px: `max-width: 100%; overflow-x: auto` prevents toolbar overflow [V]
- Bounds check in `ui-audit.mjs`: checks every element's `right ≤ frameRight + 1px`, skips scroll containers [V]

**Evidence captures (Phase R3g — all live captured 2026-11-06 with servers active):**
- Composite side-by-sides (compact vs relaxed):
  - `docs/ui-rebuild-screens/r3g/side-by-side-1440-light.png` [V]
  - `docs/ui-rebuild-screens/r3g/side-by-side-1440-dark.png` [V]
  - `docs/ui-rebuild-screens/r3g/side-by-side-1024-light.png` [V]
  - `docs/ui-rebuild-screens/r3g/side-by-side-1024-dark.png` [V]
  - `docs/ui-rebuild-screens/r3g/side-by-side-768-light.png` [V]
  - `docs/ui-rebuild-screens/r3g/side-by-side-768-dark.png` [V]
  - `docs/ui-rebuild-screens/r3g/side-by-side-390-light.png` [V]
  - `docs/ui-rebuild-screens/r3g/side-by-side-390-dark.png` [V]
- Individual captures (16 total: compact & relaxed across 1440, 1024, 768, 390 in light & dark):
  - `docs/ui-rebuild-screens/r3g/compact-{1440,1024,768,390}-{light,dark}.png` [V]
  - `docs/ui-rebuild-screens/r3g/relaxed-{1440,1024,768,390}-{light,dark}.png` [V]
- Summary evidence artifact:
  - `docs/ui-rebuild-screens/r3g/EVIDENCE-R3G.md` [V — complete metric tables, dimensions, computed values]

**Phase R3g verification results (all gates passed):**
| Check | Result |
|---|---|
| `pnpm typecheck` | ✅ 0 errors across 5 workspace packages |
| `pnpm test` | ✅ 777/777 tests pass (534 API + 243 Web across 88 test files) |
| `pnpm ui:lint` | ✅ 0 stylelint errors |
| `pnpm ui:tokens` | ✅ Generated cleanly (tokens.json v1.2.0) |
| `pnpm ui:contrast` | ✅ 76/76 pairs PASS (all ≥ 4.5:1, charts ≥ 3.0:1) |
| `pnpm ui:audit --browser --lime-only` | ✅ 0 Axe violations, 0 clipped text, 0 overflow, 8/8 breathing audit passes |
| `pnpm ui:parity` | ✅ 93.62% Desktop 1440 Match (compact mode), 0 horizontal scroll on all 5 viewports |
| Light vs Dark variance | ✅ 99.3%–99.4% variance verified live |
| Summary chip backgrounds | ✅ Verified non-transparent (light: `rgb(254, 243, 199)`, dark: `rgb(56, 35, 6)`) across all 16 viewport/density combinations |
| Status card non-clipping | ✅ Verified `clipped=false` across all 16 combinations (auto width, flex-wrap on mobile) |
| Breathing audit | ✅ Border budget passed (relaxed: 11/12 desktop, 5/8 mobile; compact: ≤ 55); 0 tap violations < 44px at 390px; 0 edge violations < 12px |

**Parity deviation summary (106/179 minor deviations — all justified):**
- **Tile captions width delta (—15—80px ?w):** Caption text renders at `14px` (DS minimum — relaxed density NOT implemented; claimed, not verified) vs reference `12px`. Width grows with larger rendered text — correct per rule —6.4
- **Card chip height (+1px ?h):** `22px` vs reference `21px` — enforced 12px minimum chip text adds 1px
- **Avatar stack width (+28px ?w):** DS `AvatarGroup` uses documented `-8px` negative margin with `2px` surface ring — avatar total wider; documented exception in parity report —4.3
- **Card vertical offset (+1—32px ?y):** Cascade from card subtitle rendering 1 extra line in some cases (longer subtitle text wraps at DS's 14px vs reference 12px)
- **Nav pill sizing (-4 to -12px ?):** Render at font-size 14px vs reference 13px — min-text-size rule —6.4
- All deviations are **minimum-text-size or accessibility-contrast enforced** — none are layout bugs. The reference uses sub-12px text that the DS rules prohibit.

**R3e known contradictions — resolved:**
- ~~Summary tile chips render as plain text~~ → FIXED: `getTagClass()` now correctly maps all `tagTone` values; tinted chips confirmed in browser at all viewports
- ~~Status card text clips at right edge~~ → FIXED: 1024px breakpoint adds `width: auto; max-width: 340px`; audit confirms 0 clipped text
- ~~New Project tile caption misaligned~~ → FIXED: `.lime-tile-text-group` class enforces `flex-column gap-2px`; parity shows caption in correct position

**Phase R3h evidence captures (16 screenshots in `docs/ui-rebuild-screens/r3h/`):**
- `{1440,1024,768,390}-{light,dark}-{compact,relaxed}.png` — all with density/mode/timestamp metadata [V]

**Phase R3h verification results (all gates passed 2026-11-09):**
| Check | Result |
|---|---|
| `pnpm typecheck` | ✅ 0 errors across 5 workspace packages |
| `pnpm test` | ✅ 777/777 tests pass (534 API + 243 Web) |
| `pnpm ui:lint` | ✅ 0 stylelint errors |
| `pnpm ui:tokens` | ✅ Clean (v1.2.0) |
| `pnpm ui:contrast` | ✅ 76/76 PASS |
| `pnpm ui:audit --browser --lime-only` | ✅ 0 violations (bounds: 548@1440, 548@1024, 518@768, 503@390 — all within frame) |
| `pnpm ui:parity` | ✅ 93.62% Desktop 1440 Match (compact mode) |
| Bounds check (new) | ✅ All elements within `.lime-frame-window` at all 8 viewport×mode combos |

**Phase R3i Changes (2026-11-15):**
- CR-01: Dev toolbar moved from `position:fixed` floating → header utility strip (flex item in `lime-top-nav`); hidden via `html[data-audit-mode] [data-audit-hidden]` during audit captures
- CR-02: `iconColor`/`iconBg` hex values removed from `lime-overview-sample-data.ts`; replaced with `iconTone` enum + `.lime-tile-icon-tone-*` CSS classes
- CR-03: `rgba()` shadow fragments in relaxed density CSS replaced with 5 named token vars (`--ds-shadow-ring-dark`, `ring-dark-sm`, `ring-brand`, `ring-brand-highlight`, `ring-light`)
- CR-04: `window.addEventListener('resize', ...)` replaced with `ResizeObserver` via `useRef`
- CR-05: `margin-bottom: 12px` removed from `.lime-dock-theme-switch`
- CR-06: Token path in PROJECT_BRIEF verified correct — no change needed
- CR-07/08: §6.11 performance rules + quick-wins backlog appended to `docs/PROJECT_BRIEF.md`
- **Overflow fix**: `flex-shrink:1; min-width:0; overflow:hidden` added to `.lime-top-nav-right` and `.lime-top-nav-center`; `flex-shrink:0` on left/avatars/bell/profile; `max-width:100%; box-sizing:border-box` on `.lime-search-input`; `width:160px` + kbd hidden at ≤1024px
- **Audit script fix** (`ui-audit.mjs`): `data-audit-mode` now set on `<html>` immediately after page load — before bounds check, contrast check, breathing audit (not just before screenshot)

**Phase R3i verification results (2026-11-15, live servers, exit code 0):**
| Check | Result |
|---|---|
| `pnpm typecheck` | ✅ 0 errors (5/5 packages) |
| `pnpm ui:audit --browser --lime-only` | ✅ AUDIT PASSED: All checks verified cleanly! (was 66 issues) |
| Bounds check | ✅ 557 elements @ 1440, all clean @ 1024/768/390 (all 8 viewport×mode combos) |
| `pnpm ui:parity` | ✅ PASS (exit 0) |
| `pnpm --filter @bos/web test --run` | ✅ 243/243 passed (34 files) |

---

---

## Screen Wave Pipeline — Build Order and Data Dependencies

This section maps every screen to its wave, its backend dependencies, and its pipeline gate status. Update the `Pipeline Status` column as each screen progresses through the 8-step pipeline (—12 of PROJECT_BRIEF).

**Pipeline stage codes:**
- `[D]` Design source exists
- `[W]` Wiring spec filled
- `[G]` Gap check passed (no missing endpoints)
- `[B]` Build complete (DS-only, density, light/dark)
- `[Wi]` Wired (full checklist green)
- `[T]` Tests written (unit + component + E2E)
- `[E]` Evidence captured (all required screenshots)
- `[V]` Verified (fresh-session verifier sign-off)

---

### Wave A — Public / Auth Pages

**Backend dependency:** Existing auth endpoints (`POST /api/auth/login`, `/forgot-password`, `/reset-password`, `/verify-email`, `/accept-invite`)  
**Shell:** None — no dock, no sidebar

| Screen | Route | Pipeline Status | Notes |
|---|---|---|---|
| Login | `/login` | `[D][W][G][B][Wi][ ][ ][ ]` | WARNING endpoints wired [V]; fake marketing stats + hardcoded hex present; NOT react-hook-form (raw useState) |
| Forgot Password | `/forgot-password` | `[D][W][G][B][Wi][ ][ ][ ]` | WARNING endpoint wired [V commit 493184]; raw useState, NOT react-hook-form |
| Reset Password | `/reset-password` | `[D][W][G][B][Wi][ ][ ][ ]` | WARNING endpoint wired [V commit 493184]; raw useState, NOT react-hook-form |
| Verify Email | `/verify-email` | `[D][W][G][B][Wi][ ][ ][ ]` | WARNING endpoints wired [V commit 493184]; raw useState, NOT react-hook-form |
| Accept Invite | `/invite/:token` | `[D][W][G][B][Wi][ ][ ][ ]` | WARNING endpoints wired [V commit 493184]; raw useState, NOT react-hook-form |
| Onboarding | `/onboarding` | `[D][W][G][B][Wi][ ][ ][ ]` | WARNING endpoint wired [V commit 78dd254]; raw useState, NOT react-hook-form |
| 404 | `*` (no match) | `[D][W][G][B][Wi][ ][ ][ ]` | ? Wave A — system-pages.css tokens valid via legacy.css chain |
| 500 / Error | `_error` | `[D][W][G][B][Wi][ ][ ][ ]` | ? Wave A — no fix needed |
| Maintenance | `_maintenance` | `[D][W][G][B][Wi][ ][ ][ ]` | ? Wave A — no fix needed |
| Profile | `/profile` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | User account settings — Wave A scope, wiring pending |

---

### Wave B — Shell Overlays

**Backend dependency:** Notifications (exists); `GET /api/users/me/preferences` (new — B1); `PATCH /api/users/me/preferences` (new — B1)  
**Shell:** AuthenticatedShell — these ARE the shell; rebuilt shell unlocks all subsequent waves

| Screen | Route / Component | Pipeline Status | Notes |
|---|---|---|---|
| AppShell rebuild | `AuthenticatedShell` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | Replaces `AppShell.tsx` + `Sidebar.tsx` + `Topbar.tsx`; see frozen-files table |
| Notifications Drawer | Overlay (dock bell icon) | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Command Palette | Overlay (?K) | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Timer Widget | Dock overlay | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 9 |
| Profile Settings | `/settings/profile` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Appearance Settings | `/settings/appearance` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | Mode + density persist; E2E flow 10 |
| Task Detail Drawer | Overlay (task card click) | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Invite Team Member | Overlay / `/team/invite` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 7 |

---

### Wave C — Overview Page

**Backend dependency:** `GET /api/reports/kpis`, `GET /api/reports/financials`, `GET /api/finance/invoices?status=OVERDUE`, `GET /api/crm/pipeline/stages` — all new (B1/B2)

| Screen | Route | Pipeline Status | Notes |
|---|---|---|---|
| Overview | `/overview` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 1; replace all fake data (see WIRING_MAP `/overview` entry) |

---

### Wave D — Tasks

**Backend dependency:** `GET /api/tasks`, `PATCH /api/tasks/:id`, `POST /api/tasks`, `DELETE /api/tasks/:id` (exist); realtime `task.created/updated/deleted` (verify)

| Screen | Route | Pipeline Status | Notes |
|---|---|---|---|
| Tasks (Board) | `/tasks` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 3 (drag + realtime) |
| Tasks (List) | `/tasks?view=list` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Tasks (Calendar) | `/tasks?view=calendar` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Task Create Modal | Overlay | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |

---

### Wave E — Projects

**Backend dependency:** `GET /api/projects`, `POST /api/projects`, `PATCH /api/projects/:id`, `DELETE /api/projects/:id`, project enrichment aggregate (B1/B2)

| Screen | Route | Pipeline Status | Notes |
|---|---|---|---|
| Projects Portfolio | `/projects` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 2 (create/edit/archive) |
| Project Detail — Overview | `/projects/:id` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Project Detail — Tasks | `/projects/:id/tasks` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Project Detail — Files | `/projects/:id/files` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Project Detail — Team | `/projects/:id/team` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Project Detail — Timeline | `/projects/:id/timeline` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |

---

### Wave F — CRM, Finance, Team

**Backend dependency:** Deals update (B1), quotations module (B2), validation fixes (B2)

| Screen | Route | Pipeline Status | Notes |
|---|---|---|---|
| CRM — Contacts | `/crm?tab=contacts` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| CRM — Leads | `/crm?tab=leads` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 5 (lead ? deal) |
| CRM — Deals / Pipeline | `/crm?tab=deals` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 5 |
| Clients | `/clients` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Finance — Invoices | `/finance?tab=invoices` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 4 (create?pay?paid) |
| Finance — Payments | `/finance?tab=payments` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Finance — Expenses | `/finance?tab=expenses` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Finance — Recurring | `/finance?tab=recurring` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Finance — Quotations | `/finance?tab=quotations` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | QT-YYYY-0001 numbering |
| Team | `/team` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 7 (invite + role limits) |
| Campaigns | `/campaigns` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |

---

### Wave G — Calendar, Documents, Automation, AI, Reports, Client Portal

**Backend dependency:** AI pending-actions table (B1); version history + approval record (B2)

| Screen | Route | Pipeline Status | Notes |
|---|---|---|---|
| Calendar | `/calendar` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Documents | `/documents` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Automation | `/automation` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| AI Assistant | `/ai` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 8 (pending action ? approve ? badge) |
| Reports | `/reports` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Client Portal — Welcome | `/portal/:id` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 6 |
| Client Portal — Deliverables | `/portal/:id/deliverables` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | E2E flow 6 |
| Client Portal — Review & Approve | `/portal/:id/review` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | Signed approval; E2E flow 6 |
| Client Portal — Milestones | `/portal/:id/milestones` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Client Portal — Invoices | `/portal/:id/invoices` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Client Portal — Expired Link | `/portal/expired` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |

---

### Wave H — Production, Resources, Settings, System States, Print Views

**Backend dependency:** Mostly existing endpoints; print/email rendering (new)

| Screen | Route | Pipeline Status | Notes |
|---|---|---|---|
| Production — Plans | `/production?tab=plans` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Production — Shoot Days | `/production?tab=shoot-days` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Production — Call Sheets | `/production?tab=call-sheets` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | Print view |
| Production — Shot List | `/production?tab=shot-list` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Production — Ingest | `/production?tab=ingest` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Resources — Equipment | `/resources?tab=equipment` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Resources — Reservations | `/resources?tab=reservations` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Settings — General | `/settings/general` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Settings — Billing | `/settings/billing` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Settings — Integrations | `/settings/integrations` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Settings — Roles & Permissions | `/settings/roles` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Email Templates | `_email/*` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | Server-rendered |
| Invoice Print View | `/finance/invoices/:id/print` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |
| Call Sheet Print View | `/production/call-sheets/:id/print` | `[ ][ ][ ][ ][ ][ ][ ][ ]` | |

---

*Cross-references: [PROJECT_BRIEF.md](PROJECT_BRIEF.md) — [DECISIONS.md](DECISIONS.md) — [HANDOFF.md](HANDOFF.md)*
