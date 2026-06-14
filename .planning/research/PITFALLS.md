# Pitfalls Research

**Domain:** Resource Capacity Planning / Sprint Allocation platform (Vue 3 micro-frontends + Node BFF + FastAPI + MySQL + Redis + Keycloak + GitLab sync)
**Researched:** 2026-06-14
**Confidence:** MEDIUM-HIGH (GitLab API behavior, Module Federation, and Keycloak/BFF findings verified against official docs and multiple sources; capacity-engine and reconciliation-gate pitfalls are derived from this project's own PRD logic plus general distributed-systems/cache literature — flagged LOW where noted)

## Critical Pitfalls

### Pitfall 1: GitLab webhooks don't carry enough data for reliable sync — polling-only or hybrid is required

**What goes wrong:**
The team builds the GitLab sync assuming webhooks are a complete real-time replacement for polling. GitLab issue webhook payloads historically do **not** reliably include label-change deltas (a long-standing GitLab limitation), and milestone webhook event coverage is narrower than expected (create/close/reopen/delete, not full state changes including date edits in all cases). Relying solely on webhooks means `role_type_id` (mapped from labels) and milestone date changes silently drift out of sync — a PM edits a label in GitLab, the platform never finds out, and the capacity matrix shows the wrong role bucket for weeks.

**Why it happens:**
Webhooks feel "real-time and efficient" so teams default to them, but GitLab's webhook payload schema is inconsistent across event types and GitLab versions, and self-hosted instances may have webhooks disabled entirely by security policy (outbound HTTP from GitLab to internal BFF often blocked by network/firewall rules).

**How to avoid:**
- Treat webhooks as a **freshness signal/trigger**, not a data source: on webhook receipt, enqueue a targeted re-fetch of that specific issue/milestone via the REST API (which has the authoritative current state).
- Always run a **periodic reconciliation poll** (e.g., every 15-30 min, using `updated_after` filters on issues/milestones) as the source of truth, independent of webhook delivery.
- Build the sync job to be idempotent and safe to run on a cron even if webhooks are never configured (org security policy may forbid GitLab → internal-network webhooks).
- Log and alert on "last successful sync" timestamps per project so a silently-broken webhook doesn't go unnoticed for weeks.

**Warning signs:**
- Capacity matrix shows a person under the wrong role for a task that was recently re-labeled in GitLab.
- "Last synced" timestamps per project diverge significantly across the 8 teams' GitLab projects.
- Webhook delivery logs in GitLab admin show repeated failures (firewall/DNS issues from self-hosted GitLab to BFF).

**Phase to address:**
GitLab Sync phase (early — this is foundational data ingestion). Build polling-based incremental sync first; treat webhooks as an optional optimization layer added later, never a hard dependency.

---

### Pitfall 2: Mapping `role_type_id` from GitLab labels is brittle and breaks reconciliation silently

**What goes wrong:**
The PRD's reconciliation math (`DEMANDA_CARGA_SPRINT` vs `Σ TASK_EFFORT.estimated_hours` grouped by `role_type_id`) depends entirely on every synced issue having a label that maps cleanly to one of the 5 `ROLE_TYPE` values (PO, Líder de Proyecto, Analista Funcional, Desarrollador, QA). In practice: issues get created without role labels, labels get renamed/retired in GitLab (e.g., `role::dev` → `role::backend`), multiple role labels get applied to one issue, or teams use inconsistent label naming conventions across the 8 different GitLab projects. Any of these silently drops the issue's hours from the reconciliation sum for that role — producing a deviation that looks like a real planning gap but is actually a data-mapping failure.

**Why it happens:**
Label taxonomies are owned by each team independently in GitLab (no central governance), and the mapping table (label string → `role_type_id`) is built once during initial integration and never revisited as teams' label conventions drift.

**How to avoid:**
- Build an explicit, **auditable label-mapping table** (label string per GitLab project → `role_type_id`), not a hardcoded convention assumption. Surface unmapped/ambiguous labels in a sync-health dashboard rather than silently dropping the issue's hours.
- For issues with zero or multiple role labels, fall back to the **assignee's current operational role** (`ASIGNACION_SPRINT_RECURSO` for that sprint) rather than discarding the effort — but flag these as "inferred role" so PMs can correct.
- Add a sync validation report: "N issues in Sprint X could not be mapped to a role — reconciliation excludes them" so the ±10% gate doesn't silently pass/fail on incomplete data.

**Warning signs:**
- Reconciliation totals per role consistently undercount compared to manually-counted GitLab issue totals for the same milestone.
- New GitLab projects (or teams) onboard with a different label scheme than the original pilot team.

**Phase to address:**
GitLab Sync phase. The label-mapping table and unmapped-issue reporting should be built alongside the initial sync, not retrofitted after reconciliation goes live — because the reconciliation gate (Pitfall 6) depends on this data being trustworthy.

---

### Pitfall 3: GitLab pagination + rate limiting causes incomplete or duplicated syncs at scale

**What goes wrong:**
With 8 teams × multiple projects × ongoing sprints, a full sync of issues can easily exceed GitLab's default page size (20 items/page, configurable up to 100). A naive sync that doesn't follow `Link` headers (or doesn't use keyset pagination) silently processes only the first page — missing most issues. Separately, GitLab.com enforces ~2,000 req/min per user; self-hosted instances may have tighter limits configured by org admins. A sync job that fires one request per issue (e.g., to fetch `/estimate` time stats individually) can blow through this limit during a full re-sync, get HTTP 429s, and — if `Retry-After` isn't honored — either crash or silently skip remaining items.

**Why it happens:**
Pagination and rate limits are invisible in small-scale dev/testing (one project, a handful of issues) and only manifest once all 8 teams' real GitLab data is synced — i.e., exactly when the platform goes live and stakes are highest.

**How to avoid:**
- Use `per_page=100` and follow pagination via `Link` headers (or `x-next-page` header) for every list endpoint (issues, milestones).
- Batch time-tracking data: GitLab's issue list endpoint can include `time_stats` in the response for many issues at once — avoid N+1 per-issue calls for `/estimate` data where possible.
- Implement exponential backoff honoring `Retry-After` on HTTP 429, with a circuit breaker that pauses the whole sync job (not just the current request) when rate-limited repeatedly.
- Sync incrementally using `updated_after`/`updated_before` filters scoped per project, rather than re-fetching everything every run.

**Warning signs:**
- Sync job duration grows linearly/superlinearly with number of teams onboarded.
- Some projects' issues never appear in the platform despite existing in GitLab (pagination cutoff).
- Intermittent sync failures correlating with sync job run times across multiple projects simultaneously.

**Phase to address:**
GitLab Sync phase. Build pagination-aware and rate-limit-aware sync from day one — retrofitting this after onboarding all 8 teams means re-validating every team's historical data.

---

### Pitfall 4: Module Federation shared-dependency version drift breaks the portal-shell at runtime, not build time

**What goes wrong:**
`portal-shell`, `micro-sprint-planning`, and `micro-resource-allocation` are separate Vite projects with independent `package.json` files. Over time, one remote bumps `vue`, `pinia`, or `vue-router` to a new minor/major version while the shell and the other remote stay on an older version. Module Federation's `shared` config does **not** fail the build when versions diverge — it either (a) loads duplicate instances of the library (breaking shared Pinia stores, breaking `provide`/`inject` across remote boundaries, breaking reactivity across micro-frontend boundaries), or (b) picks one version as a "singleton" and the other remote silently runs against an incompatible API, throwing cryptic runtime errors like "Cannot read property of undefined" deep in a component that looks fine in isolation.

**Why it happens:**
Each micro-frontend repo is developed and deployed independently (that's the point of MF), so there's no build-time gate forcing version alignment — the failure only appears when the shell loads the remote in an integrated environment, which may be staging or even production if integration testing is weak.

**How to avoid:**
- Pin exact versions (not ranges) for `vue`, `pinia`, `vue-router`, and any shared design-system/UI library across all three repos, and enforce via a shared lint/CI check (e.g., a script that diffs `package.json` versions of shared deps across the three repos and fails CI if they differ).
- Use `shared: { vue: { singleton: true, strictVersion: true, requiredVersion: '^3.4.0' } }` (and equivalent for pinia/vue-router) so version mismatches **fail loudly at runtime with a clear error** rather than silently double-loading.
- Add an integration smoke test that boots the shell against the actual deployed `remoteEntry.js` URLs of both remotes (not local dev builds) as part of CI/CD for any of the three repos.
- Document a "shared dependency bump" process: bumping Vue/Pinia in any one repo requires a coordinated PR across all three within the same release window.

**Warning signs:**
- Console warnings/errors mentioning "Multiple instances of Vue/Pinia detected" or `provide`/`inject` returning `undefined` only when running through the shell (works fine when running the remote standalone).
- Pinia store state in a remote appears disconnected from the shell's global store (auth/session state not visible inside the remote).
- Errors only reproduce in staging/integrated environment, never in isolated remote dev server.

**Phase to address:**
Micro-frontend architecture/scaffolding phase (early — set up the shared-version contract and CI guard before either remote (`micro-sprint-planning`, `micro-resource-allocation`) accumulates feature code). Re-verify at every phase that adds a new shared dependency (e.g., a charting library used by both remotes).

---

### Pitfall 5: BFF session/token refresh races leave users silently logged out or hitting 401s mid-drag-and-drop

**What goes wrong:**
The BFF holds the Keycloak access/refresh tokens server-side in the session and refreshes the access token transparently when it expires. Two failure modes are common: (1) **Concurrent request race** — the user has multiple tabs/parallel requests (e.g., the resource allocation matrix fires several API calls on load); if the access token expires between requests, multiple concurrent refresh attempts can race, with Keycloak potentially invalidating the refresh token after the first rotation (refresh token rotation), causing the second concurrent refresh to fail and the session to be killed even though the user is actively using the app. (2) **Failed-refresh silent hang** — if the refresh token itself has expired (user idle past SSO session max, or Keycloak realm session timeout), a failed refresh must trigger a clean re-auth redirect; if this isn't handled, the user gets a generic 401/500 mid-drag-and-drop, loses their in-progress allocation edit, with no clear "please log in again" message.

**Why it happens:**
The Authorization Code + PKCE + BFF pattern is well-documented for the happy path (single request, token refreshed transparently), but the **token-refresh mutex/lock** and **graceful re-auth on hard session expiry** are edge cases that don't appear in tutorials and only surface under real usage patterns (long-lived SPA sessions, multiple concurrent requests, users leaving a tab open overnight).

**How to avoid:**
- Implement a **per-session refresh mutex** in the BFF: if a refresh is already in-flight for a session, queue/await it rather than firing a second refresh (use a short-lived lock in Redis, since the BFF may be horizontally scaled).
- Distinguish in BFF middleware between "access token expired, refresh succeeded" (transparent retry) vs. "refresh token expired/invalid" (return a specific `401 SESSION_EXPIRED` the frontend recognizes and handles with a full redirect to Keycloak login, preserving the user's current route/unsaved-state warning).
- For the resource allocation matrix specifically: before a drag-and-drop save, do a lightweight session-liveness check (or rely on optimistic local state + retry-on-401-with-redirect) so an expired session doesn't silently eat an allocation edit.
- Since the BFF will be horizontally scaled (Node.js), use a **shared session store (Redis)** — not in-memory sessions — or sticky sessions at the load balancer; in-memory sessions on a multi-instance BFF cause random logouts when a request lands on a different instance than the one holding the session.

**Warning signs:**
- Users report being "randomly logged out" after long periods of activity, especially during interactive drag-and-drop sessions.
- Intermittent 401s that resolve on page refresh but corrupt in-progress UI state.
- BFF logs show multiple simultaneous refresh-token calls for the same session ID.

**Phase to address:**
Auth/BFF foundation phase (Keycloak integration). The refresh mutex and Redis-backed session store must be in place before the resource allocation matrix (long interactive sessions) is built, since that's where token-expiry-mid-interaction is most damaging.

---

### Pitfall 6: The ±10% reconciliation gate creates a workflow deadlock with no resolution path

**What goes wrong:**
The PRD defines a hard gate: a sprint cannot transition to "Iniciado" if any critical role's deviation between `DEMANDA_CARGA_SPRINT` and `Σ TASK_EFFORT.estimated_hours` exceeds ±10%. In practice this creates a **chicken-and-egg deadlock**: the PM sets demand before planning (Fase A), the team estimates tasks during planning (Fase B), and almost every real sprint will have *some* role outside ±10% on day one of planning (planning is iterative — task estimates change as the team discusses). If the gate is enforced rigidly with no override/escalation path, either (a) the sprint simply never starts ("Iniciado" status becomes a fiction everyone routes around by manually editing dates), or (b) PMs/teams learn to game it by padding/shrinking task estimates artificially to hit the band — defeating the entire purpose of the reconciliation feature (which was explicitly designed to *prevent* artificial padding/"colchones").

**Why it happens:**
The gate is specified as a binary blocker without a corresponding **resolution workflow** (who can override, under what justification, is it logged/audited) or **iteration loop** (re-run reconciliation after re-planning, see live deviation update as tasks are added/edited during planning, not just at the end).

**How to avoid:**
- Build the reconciliation view as a **live, continuously-updating widget during Sprint Planning** (Fase B), not a one-time gate check at the end — so the team sees the deviation shrink in real time as tasks are added/edited, and can course-correct collaboratively (cut scope, request demand adjustment) before reaching the gate.
- Provide a **deviation resolution path for the >10% case** that doesn't require gaming numbers: either (a) the PM adjusts `DEMANDA_CARGA_SPRINT` for that role with a logged reason ("scope changed during planning"), or (b) a designated role (Project Leader/PM) can record an **explicit override with justification**, captured for audit/retro — never a silent bypass.
- Make the gate evaluate **per role independently** (as specified) but show the PM/team exactly which role(s) and by how much *before* they attempt the transition — not as a rejection after clicking "Start Sprint".
- Consider whether the gate should apply only to "critical roles" configurable per project (PRD says "any critical role" — define what's critical and make it configurable, since a 10% QA deviation may be far less business-critical than a 10% Dev deviation).
- Track how often the override is used and for which roles — if it's used on >50% of sprints, the ±10% threshold or the gate's placement in the workflow needs revisiting (this is a tuning parameter, not gospel).

**Warning signs:**
- Sprints stuck in a pre-"Iniciado" status for days after the planning meeting ended.
- Pattern of task estimates being edited suspiciously close to the ±10% boundary right before sprint start (estimate-gaming).
- PMs requesting a "just start it anyway" manual DB/admin override outside the normal workflow — a sign the gate has no legitimate escape valve.

**Phase to address:**
Reconciliation/Sprint-lifecycle phase. This should be designed **alongside** the reconciliation view itself (not bolted on after), and the override/audit mechanism should ship in the same phase as the gate — never ship the gate without its resolution path, or teams will route around the entire feature.

---

### Pitfall 7: Net capacity formula double-counts or under-counts at sprint boundaries and across overlapping time periods

**What goes wrong:**
The formula `Capacidad Neta = Capacidad Estándar - Σ Horas de Ausencia - Σ Horas Asignadas` requires correctly intersecting three independent date ranges per person: the `TIME_PERIOD` (sprint, variable length), `PARTY_ABSENCE` records (arbitrary start/end datetimes, possibly partial-day), and `TASK_EFFORT`/`ASIGNACION_SPRINT_RECURSO` assignments. Common bugs: (1) an absence that **spans a sprint boundary** (starts in sprint N, ends in sprint N+1) gets counted in full against both sprints, or against neither, depending on whether the overlap-clamping logic uses inclusive/exclusive date comparisons consistently; (2) a person assigned across **multiple projects in the same sprint** (explicitly allowed — shared resource pool) has their assigned hours summed correctly per project but the *net capacity* check needs the **cross-project total**, which is easy to compute per-project and forget to aggregate globally; (3) `is_full_day=false` partial absences (e.g., "4 hours for a medical appointment") need to be converted to a fraction of the sprint's `working_hours_capacity`, and naive "count absence days × 8" logic breaks for sprints with non-standard daily capacity or weekends/holidays already excluded from `working_hours_capacity`.

**Why it happens:**
Date-range overlap math (`GREATEST(start1, start2)` / `LEAST(end1, end2)` clamping) is conceptually simple but easy to get subtly wrong with off-by-one errors (inclusive end dates vs. exclusive), and the "shared resource pool across projects" requirement means capacity can't be computed in a per-project silo — it requires a person-centric, cross-project aggregation that's easy to omit if the matrix is built project-first.

**How to avoid:**
- Write the overlap-clamping function **once**, centrally (in FastAPI, given MySQL 5.6 compatibility constraints), with explicit unit tests for: absence fully inside sprint, absence spanning sprint start, absence spanning sprint end, absence spanning the *entire* sprint and beyond, zero-length/same-day absences, and partial-day absences. Treat sprint date ranges as `[start_date, end_date]` inclusive and absences as `[start_datetime, end_datetime]` — document the convention once and apply it everywhere (capacity calc, reconciliation, carry-over).
- Compute **net capacity per person globally first** (across all their assignments in that sprint, regardless of project), then derive per-project views from that — never compute capacity independently per project and sum afterward, since that hides over-allocation that only appears in aggregate (the core value proposition of the whole platform).
- For partial-day absences, normalize to **hours**, not days, from the start: `hours_absent` directly subtracts from `working_hours_capacity`, with the date-range clamp only determining *which* sprint(s) the absence-hours apply to (and how it's split if it spans a boundary — likely needs a documented business rule, e.g., split proportionally by days-in-each-sprint, or assign entirely to the sprint containing the absence's start date — this should be an explicit product decision, not an implementation accident).
- Given the MySQL 5.6 constraint noted in PROJECT.md: do this aggregation in FastAPI/Python with well-tested pure functions, not in SQL window functions — but still write it as a single shared module, not duplicated per query.

**Warning signs:**
- Capacity matrix shows a person at >100% load in one sprint and 0% in the adjacent sprint when they took a vacation spanning the boundary (the absence got "lost" or double-counted).
- Sum of a person's load % across all their projects in a sprint doesn't match the "global" capacity indicator for that person.
- Red/yellow/gray thresholds (>110%, >95%, 0 capacity) flip inconsistently when the same data is viewed from different project filters.

**Phase to address:**
Net capacity engine phase — this is core, high-risk logic that the entire "core value" (red/yellow/gray over-allocation visibility) depends on. Build with a comprehensive unit-test suite for the date-overlap function *before* wiring it into the UI matrix. Re-test when carry-over (Pitfall 8) is added, since carry-over creates new cross-sprint `TASK_EFFORT` records that feed this same calculation.

---

### Pitfall 8: Redis cache invalidation for capacity data misses cross-entity dependencies, showing stale "available" capacity

**What goes wrong:**
Capacity/availability numbers depend on **at least three independently-mutable entities**: `PARTY_ABSENCE` (a person registers leave), `TASK_EFFORT`/`ASIGNACION_SPRINT_RECURSO` (a manager drags a new assignment), and `TIME_PERIOD`/sprint dates (a sprint's date range is edited, which changes which absences/assignments fall inside it). A cache key like `disponibilidad:sprint_X:party_Y` is correctly invalidated when `PARTY_ABSENCE` changes for party Y — but if a *sprint's date range* is edited (shifting which absences/weeks fall in-scope), **every cached capacity key for every person in that sprint** needs invalidation, and this fan-out is easy to miss when invalidation logic is written per-entity rather than per-dependency-graph. The result: a PM registers a vacation, sees the matrix update correctly (direct invalidation worked), but a *different* manager assigning a *different* person to a sprint whose dates were recently edited sees stale "40h available" when the real number (after the date shift) is different.

**Why it happens:**
Cache invalidation is naturally written reactively, one mutation endpoint at a time ("when absence is saved, delete this key") — the harder, less obvious case is mutations to *shared reference data* (sprint date ranges, `working_hours_capacity` changes to a `TIME_PERIOD`) that invalidate a *set* of keys across many people, which requires either a key-naming scheme that supports pattern-based deletion (`disponibilidad:sprint_X:*`) or a secondary index of "which cache keys depend on TIME_PERIOD X".

**How to avoid:**
- Key capacity cache entries by **sprint + person** (`capacity:sprint:{sprint_id}:party:{party_id}`) and, for any mutation to `TIME_PERIOD` (date range or `working_hours_capacity` change), invalidate via pattern (`DEL capacity:sprint:{sprint_id}:*` or use Redis `SCAN`+`UNLINK` for production safety vs. blocking `KEYS`).
- Given the "fast-changing capacity data" nature and the small org size (~60 people), strongly consider **short TTLs (1-5 min) as the primary safety net**, with proactive invalidation as an optimization — not the reverse. A 2-minute-stale capacity number is an acceptable tradeoff for a planning tool (vs. a financial/inventory system); a permanently-stale one due to a missed invalidation path is not.
- Apply the **double-delete pattern** for the direct-mutation case (absence/assignment changes): invalidate before the DB write commits and again after, to close the race window where a concurrent read repopulates the cache with pre-write data.
- Since the BFF (Node) and FastAPI both touch Redis, define **one service as the owner of capacity-cache invalidation** (likely FastAPI, since it owns the business logic/writes) to avoid two services with divergent invalidation logic for the same keys.
- Write an integration test: edit a sprint's end date to exclude a previously-in-range absence, then assert the capacity matrix for affected people reflects the new (higher) availability without a manual cache flush.

**Warning signs:**
- Capacity numbers correct immediately after a direct edit (absence/assignment) but wrong after editing sprint dates or `TIME_PERIOD` config, until TTL expiry.
- Two managers viewing the same person's capacity in the same sprint from different micro-frontends (`micro-sprint-planning` vs `micro-resource-allocation`) see different numbers.
- Support requests of the form "I fixed it but the dashboard still shows the old number" that resolve themselves after ~15-30 minutes (TTL expiry masking a missed invalidation).

**Phase to address:**
Net capacity engine / caching phase, after the core capacity calculation (Pitfall 7) is correct and tested without cache — add caching as a layer on top with its own invalidation test suite. Revisit when `TIME_PERIOD` editing (sprint date changes) ships, since that's the highest-fan-out invalidation case.

---

### Pitfall 9: Carry-over logic creates orphaned/duplicate TASK_EFFORT records and corrupts historical reporting if not transactional

**What goes wrong:**
At sprint close, the carry-over process must: (1) freeze `actual_hours` on the closing sprint's `TASK_EFFORT`, (2) compute `estimated - actual` remaining effort, (3) create a new `TASK_EFFORT` row in the next sprint for that remaining effort, and (4) flag it "Capacidad Bloqueada" if the assignee is absent in the new sprint. If this multi-step process isn't wrapped in a single DB transaction, a failure partway through (e.g., the new-sprint `TASK_EFFORT` insert fails due to a constraint violation) leaves the closing sprint's record frozen with no corresponding carry-over — the remaining hours simply vanish from all future capacity calculations, silently understating future load. Conversely, if the carry-over job is re-run (e.g., manually retried after a failure, or accidentally triggered twice for the same sprint close), it can create **duplicate** carry-over `TASK_EFFORT` rows in the next sprint, doubling the remaining effort and corrupting that sprint's reconciliation and capacity numbers.

**Why it happens:**
Sprint-close/carry-over is a batch operation touching many people's records at once, run infrequently (once per sprint per project), so it gets less test coverage than per-request CRUD endpoints — and idempotency ("what happens if this runs twice for the same sprint?") is rarely considered until it actually happens in production.

**How to avoid:**
- Wrap the entire carry-over operation for a sprint-close in a **single database transaction**; if any part fails, the whole sprint-close rolls back and the sprint remains in its prior state (not "closed with partial carry-over").
- Make carry-over **idempotent**: before creating a carry-over `TASK_EFFORT` row, check whether one already exists for that `(original_task_id, source_sprint_id, target_sprint_id)` tuple; if so, skip or update rather than insert again. Consider a unique constraint enforcing this at the DB level.
- Record the carry-over linkage explicitly (e.g., a `carried_over_from_task_effort_id` FK) so the lineage is traceable for audits and so the "Capacidad Bloqueada" flag can be re-evaluated if the assignee's absence status changes *after* carry-over ran.
- Since "Capacidad Bloqueada" depends on the assignee's absence status in the *target* sprint, and absences can be registered/changed after carry-over runs, decide whether this flag is computed **live** (derived at read-time from current absence data) vs. **frozen at carry-over time** — live is safer for correctness but means the carry-over record itself doesn't need updating later.

**Warning signs:**
- Sum of `estimated_hours` across all sprints for a task doesn't equal the task's total original estimate plus any explicit re-estimates (hours "disappear" or "duplicate" across sprint boundaries).
- Reconciliation for a newly-opened sprint shows unexpected demand from carry-over that doesn't match what the team planned.
- Re-running a sprint-close operation (e.g., after fixing an unrelated bug) produces different totals than the first run.

**Phase to address:**
Carry-over phase (explicitly confirmed in-scope for v1 per PROJECT.md). Build with transactional integrity and idempotency tests from the start — this is exactly the kind of batch logic that's "looks done" after a happy-path demo but fails under retry/partial-failure conditions that only show up weeks later at the first real sprint close.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Hardcode GitLab label → `role_type_id` mapping in code instead of a configurable table | Faster initial integration with pilot team | Breaks silently when other 7 teams' label conventions differ; requires redeploy to fix mapping | Never beyond the pilot-team spike — must be a DB-backed config before second team onboards |
| Compute capacity matrix without caching, query MySQL on every load | Simpler, avoids invalidation complexity entirely | At ~60 people × 8 teams × multiple sprints, repeated multi-join queries on every matrix view become the dominant latency cost | Acceptable for MVP/Phase 1 if query is well-indexed (PROJECT.md notes FK + date-field indexes); revisit once Redis caching is introduced |
| Use webhook-only sync (no polling fallback) to "feel real-time" faster | Less infra, feels snappier in demo | Silent data drift when webhooks fail/are blocked (common in corporate GitLab self-hosted setups) | Never as the sole mechanism — see Pitfall 1 |
| Skip the per-session refresh mutex in BFF, rely on Keycloak's default refresh token lifetime being "long enough" | Simpler BFF auth middleware initially | Intermittent random logouts under concurrent requests, worse as usage grows past pilot team | Acceptable only in single-user dev/testing; must be fixed before multi-team rollout |
| Treat the ±10% gate as purely a UI-level block with no audit trail for overrides | Faster to ship the gate | PMs find informal workarounds (DB edits, asking devs to "just flip the status"), eroding trust in the whole reconciliation feature | Never — build the override/audit path in the same phase as the gate |
| Compute "Capacidad Bloqueada" at carry-over time only (frozen), not live | Simpler carry-over logic | Flag becomes stale if absence is registered/cancelled after carry-over runs, misleading the Resource Manager | Acceptable for MVP if documented and re-synced on absence changes is added as fast-follow |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| GitLab REST API | Fetching `/estimate` time-tracking per-issue in a loop (N+1 requests) | Use list endpoints with `time_stats` included where supported; batch by project and `updated_after` filter |
| GitLab REST API | Assuming 20-item default page size won't matter at "small org" scale (8 teams, multiple projects each) | Always set `per_page=100` and follow `Link`/`x-next-page` headers; test against a project with >100 issues before go-live |
| GitLab Webhooks | Configuring webhooks pointed at internal BFF without verifying GitLab server can reach that network (common in self-hosted/corporate GitLab) | Verify network path first; design sync to function correctly with webhooks entirely absent (Pitfall 1) |
| Keycloak (BFF) | Storing BFF sessions in-memory on a Node process that will be horizontally scaled | Use Redis-backed session store from day one (also satisfies the project's existing Redis dependency) |
| Keycloak (BFF) | Not handling `invalid_grant`/refresh-token-expired distinctly from transient network errors during token refresh | Explicit error-type branching: refresh-token-expired → force re-auth redirect; network error → retry with backoff |
| NH/backoffice Feature Flag SDK | Evaluating flags via network call on every request in BFF/FastAPI | Cache flag state in Redis with short TTL or webhook-driven invalidation from backoffice, per the PRD's own recommendation |
| Module Federation remotes | Deploying a remote (`micro-sprint-planning`) independently without verifying the shell's `remotes` config URL still matches (especially across environments: dev/staging/prod use different `remoteEntry.js` URLs) | Externalize remote URLs via environment-specific config (not hardcoded in `vite.config.js`), and add a deploy-time smoke test that fetches each `remoteEntry.js` and checks shared-version compatibility |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Per-project capacity computation instead of person-centric global aggregation | Matrix loads slowly when a user is part of multiple projects' views simultaneously; over-allocation across projects not visible | Compute net capacity per-person globally once per sprint, derive per-project slices from that cached result | Noticeable once people are routinely shared across 2-3+ projects per sprint (explicitly the org's normal pattern) |
| Recomputing date-range overlaps (absence ∩ sprint) on every matrix render without caching | Matrix view latency grows with number of absence records and sprints | Cache the overlap result per (person, sprint) pair; invalidate on absence/sprint-date mutation (Pitfall 8) | Becomes noticeable once absence history accumulates across multiple years and sprints |
| Full GitLab re-sync (all issues, all projects) on every scheduled run instead of incremental `updated_after` sync | Sync job duration grows linearly with total historical issue count across all 8 teams, not just recent changes | Incremental sync using `updated_after` per project, with periodic (e.g., nightly/weekly) full reconciliation pass to catch missed deltas | Becomes painful once total issue count across 8 teams' projects reaches the low thousands |
| Blocking `KEYS` pattern scans in Redis for cross-entity cache invalidation (Pitfall 8) | Redis latency spikes during invalidation of sprint-wide cache keys | Use `SCAN`+`UNLINK` (non-blocking) or maintain a secondary index of dependent keys per `TIME_PERIOD` | Becomes a problem once Redis holds enough keys that `KEYS` scans take >milliseconds, blocking other clients |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Letting FastAPI trust a `party_id`/role claim passed directly from the BFF without it originating from the validated JWT | A compromised or buggy BFF call could let one user act as another (e.g., a Desarrollador editing another person's absence) | FastAPI derives identity/role solely from the JWT it validates via JWKS — never from a separate header/body field the BFF could set independently |
| GitLab Personal Access Token (PAT) for sync stored with overly broad scopes (e.g., `api` full access) and shared across all 8 teams' project syncs | A leaked token grants write access to all projects, far beyond "read issues/milestones" sync needs | Use a dedicated service account with minimal scopes (`read_api`), and prefer project/group access tokens scoped to only the projects being synced, rotated periodically |
| Feature-flag SDK initialized with user context (party_id, role) passed from frontend without server-side validation | A user could manipulate client-side flag evaluation context to unlock gated features (e.g., admin-only views) | Evaluate sensitive flags (anything gating data visibility, not just UI cosmetics) server-side (BFF/FastAPI) using the validated session's role, not client-supplied context |
| Module Federation remotes loaded from URLs that could be hijacked if remote hosting (CDN/BFF proxy) isn't access-controlled | A malicious actor controlling a remote's hosting could inject arbitrary JS into the portal-shell (supply-chain style attack within the org's own infra) | Serve `remoteEntry.js` and remote assets only through the BFF's reverse-proxy (as the PRD recommends) with the same auth/network boundary as other internal services — don't expose remotes on a public/unauthenticated CDN path |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Permissive absence-conflict policy (red warning, not blocked — per PROJECT.md decision) shown only as a subtle color change | Managers miss the warning during fast drag-and-drop, over-allocate absent staff without realizing | Make the warning an explicit, momentarily-blocking confirmation ("Carlos is on leave 3 of these 5 days — assign anyway?") on drop, not just a passive color cue |
| Reconciliation deviation shown only as a final pass/fail gate at sprint-start time | Team discovers the >10% deviation only when trying to start the sprint, after planning meeting already ended | Surface live running totals during Sprint Planning itself (Pitfall 6) so deviations are visible and addressable in the moment |
| Carry-over "Capacidad Bloqueada" flag shown without context on *why* (which absence, which dates) | Resource Manager sees a blocked task but must dig through absence records to understand why, and can't quickly find an alternative assignee | Show the blocking absence's date range and a one-click "suggest available person with matching role" inline with the flag |
| Cross-project shared resource pool view defaults to per-project filtering | A Resource Manager looking at one project doesn't see that the person they're about to assign is already at 100% on a *different* project this sprint | Default the allocation matrix to show each person's **global** load across all projects for the selected sprint, with per-project as a secondary filter — not the reverse |

## "Looks Done But Isn't" Checklist

- [ ] **GitLab sync:** Often missing pagination beyond page 1 and rate-limit/backoff handling — verify with a project that has >100 open issues and deliberately trigger a 429 in a test/staging GitLab instance.
- [ ] **Role mapping from labels:** Often missing handling for issues with zero, multiple, or renamed role labels — verify by syncing a project whose label taxonomy differs from the pilot team's.
- [ ] **Net capacity calculation:** Often missing correct handling of absences/sprints with non-aligned boundaries (absence spans sprint end/start) — verify with unit tests covering all boundary cases (see Pitfall 7), not just "absence fully inside sprint."
- [ ] **Redis cache invalidation:** Often missing invalidation fan-out when shared reference data changes (sprint dates, `working_hours_capacity`) — verify by editing a sprint's date range and confirming the matrix updates without waiting for TTL expiry.
- [ ] **±10% reconciliation gate:** Often missing the override/escalation path and audit log — verify a deliberately-out-of-tolerance sprint can be resolved (adjusted demand or logged override) without a manual DB edit.
- [ ] **Carry-over:** Often missing idempotency (re-run safety) and transactional rollback on partial failure — verify by simulating a failure mid-carry-over and confirming no orphaned/duplicate `TASK_EFFORT` rows.
- [ ] **BFF session management:** Often missing Redis-backed (vs. in-memory) sessions and a refresh mutex — verify by running 2+ BFF instances behind a load balancer and confirming sessions survive instance-routing changes.
- [ ] **Module Federation shared deps:** Often missing CI enforcement of version alignment across the three repos — verify by deliberately bumping Vue's version in one remote only and confirming CI fails (not just a runtime console warning).
- [ ] **Shared resource pool capacity:** Often missing global (cross-project) aggregation — verify a person assigned 60% on Project A and 60% on Project B in the same sprint shows 120% globally, not 60% in each project's isolated view.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|-----------------|
| GitLab label-mapping drift causing undercounted reconciliation (Pitfall 2) | MEDIUM | Build the unmapped-issue report retroactively, backfill the mapping table from observed label strings, re-run reconciliation calc for affected sprints (idempotent recompute, not re-sync) |
| Module Federation version mismatch shipped to production (Pitfall 4) | LOW-MEDIUM | Roll back the offending remote's deploy to the last compatible `remoteEntry.js`; align versions across repos in a coordinated hotfix release; add the CI guard retroactively |
| Stale Redis capacity cache after a missed invalidation path (Pitfall 8) | LOW | Flush the affected key pattern manually (`capacity:sprint:{id}:*`) as an immediate fix; add the missing invalidation trigger; reduce TTL temporarily as a safety net while the fix is validated |
| Duplicate carry-over `TASK_EFFORT` rows from a non-idempotent retry (Pitfall 9) | MEDIUM-HIGH | Requires a data-cleanup migration: identify duplicate `(original_task_id, source_sprint_id, target_sprint_id)` tuples, merge/delete duplicates, recompute affected sprints' reconciliation and capacity numbers; add the unique constraint to prevent recurrence |
| Reconciliation gate deadlock with no override path discovered post-launch (Pitfall 6) | MEDIUM | Ship the override/audit mechanism as a fast-follow patch; in the interim, a temporary admin-only "force transition" action with mandatory comment field can unblock teams without a full redesign |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|-------------------|--------------|
| Webhook-only sync drift (Pitfall 1) | GitLab Sync phase | Sync continues producing correct data with webhooks disabled entirely |
| Label-to-role mapping brittleness (Pitfall 2) | GitLab Sync phase | Unmapped-label report exists and is empty (or all flagged items reviewed) before reconciliation goes live |
| Pagination/rate-limit handling (Pitfall 3) | GitLab Sync phase | Sync test against a project with >100 issues completes correctly; simulated 429 is retried with backoff |
| Module Federation version drift (Pitfall 4) | Micro-frontend scaffolding phase | CI fails when shared dep versions diverge across the three repos; integration smoke test boots shell against deployed remotes |
| BFF/Keycloak refresh races and session storage (Pitfall 5) | Auth/BFF foundation phase | Multi-instance BFF test confirms sessions survive instance routing changes; concurrent-refresh test confirms no duplicate refresh calls |
| ±10% reconciliation gate deadlock (Pitfall 6) | Reconciliation/Sprint-lifecycle phase | A deliberately out-of-tolerance sprint can be resolved via documented override/adjustment path without manual DB intervention |
| Net capacity date-overlap math (Pitfall 7) | Net capacity engine phase | Unit test suite covers all absence/sprint boundary cases (inside, spanning start, spanning end, spanning both, zero-length, partial-day) |
| Redis cache invalidation fan-out (Pitfall 8) | Net capacity engine / caching phase | Editing a `TIME_PERIOD` date range invalidates all dependent capacity keys without waiting for TTL |
| Carry-over transactional integrity (Pitfall 9) | Carry-over phase | Idempotency test (run carry-over twice for same sprint, confirm no duplicates) and rollback test (simulated mid-operation failure leaves no orphaned records) |

## Sources

- [GitLab Issues API documentation](https://docs.gitlab.com/api/issues/) — pagination, time tracking fields, MEDIUM-HIGH confidence
- [GitLab User and IP rate limits](https://docs.gitlab.com/administration/settings/user_and_ip_rate_limits/) — 429/Retry-After behavior, HIGH confidence (official docs)
- [GitLab Webhooks documentation](https://docs.gitlab.com/user/project/integrations/webhooks/) — milestone/issue event coverage, HIGH confidence
- [GitLab FOSS issue #27428 — issue webhook payload missing label changes](https://gitlab.com/gitlab-org/gitlab-foss/-/work_items/27428) — MEDIUM confidence (long-standing community-reported gap)
- [GitLab FOSS issue #13323 — webhook on milestone status changes](https://gitlab.com/gitlab-org/gitlab-foss/-/issues/13323) — MEDIUM confidence
- [vite-plugin-federation GitHub (originjs)](https://github.com/originjs/vite-plugin-federation) — shared dependency configuration, MEDIUM-HIGH confidence
- [vite-plugin-federation issue #242 — shared libs problems](https://github.com/originjs/vite-plugin-federation/issues/242) — MEDIUM confidence (community-reported)
- [LogRocket — Solving micro-frontend challenges with Module Federation](https://blog.logrocket.com/solving-micro-frontend-challenges-module-federation/) — version mismatch/duplicate instance failure modes, MEDIUM confidence
- [Skycloak — Backend-for-Frontend (BFF) Pattern with Keycloak](https://skycloak.io/blog/keycloak-backend-for-frontend-bff-pattern/) — BFF session/token storage pattern, MEDIUM confidence
- [Keycloak GitHub issue #14568 — keycloak-js fails to logout after failed refresh](https://github.com/keycloak/keycloak/issues/14568) — MEDIUM confidence (confirms refresh-failure edge case is a real, recurring issue class)
- [Baeldung — OAuth2 BFF with Spring Cloud Gateway](https://www.baeldung.com/spring-cloud-gateway-bff-oauth2) — multi-instance session store guidance, MEDIUM confidence
- Cache invalidation race-condition patterns (double-delete, version tagging, short TTL) — MEDIUM confidence, general distributed-systems literature, applied here as LOW-confidence domain-specific extrapolation to this project's capacity-cache design (no project-specific source exists yet — flagged for validation during the caching phase)
- Reconciliation gate deadlock (Pitfall 6), carry-over transactionality (Pitfall 9), and net-capacity overlap math (Pitfall 7) analyses — derived directly from this project's own `reqspecs/PRD.md` business-rule descriptions; LOW-confidence as "common industry pitfalls" (no external source surveyed) but HIGH confidence as "this specific PRD's logic has this gap" based on direct reading of the spec

---
*Pitfalls research for: Resource Capacity Planning platform (Vue 3 MFE + Node BFF + FastAPI + MySQL + Redis + Keycloak + GitLab sync)*
*Researched: 2026-06-14*
