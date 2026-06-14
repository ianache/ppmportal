# Project Research Summary

**Project:** PPM — Resource Capacity Planning / Sprint Allocation Platform
**Domain:** Internal Resource Capacity Planning & Team Allocation (Scrum + GitLab-integrated, Vue 3 micro-frontends)
**Researched:** 2026-06-14
**Confidence:** MEDIUM-HIGH

## Executive Summary

This is a custom internal platform that hybridizes two established product categories: the **capacity-matrix UX of commercial resource-scheduling tools** (Float, Resource Guru, Runn — people-as-rows × sprints-as-columns, red/yellow/gray over-allocation heatmaps, drag-and-drop) and the **sprint/task data model of GitLab-integrated agile tools**, with GitLab as the read-only system of record for sprints (milestones) and tasks (issues + `/estimate`). On top of this well-trodden foundation, the platform adds a genuinely novel governance control: a **top-down demand vs. bottom-up task-estimate reconciliation view with a ±10% gate** blocking sprint start, plus **automated sprint-to-sprint carry-over** of unfinished work. The matrix/absence/allocation mechanics are table stakes with abundant prior art; the reconciliation gate and carry-over automation are largely bespoke and require careful workflow design (especially an override/audit path, or teams will route around the gate).

The recommended approach follows the architecture already locked in `reqspecs/PRD.md`: Vue 3.5 micro-frontends (`portal-shell` host + `micro-sprint-planning` + `micro-resource-allocation` remotes via Module Federation), a thin Node.js BFF owning the OAuth2/PKCE + session lifecycle with Keycloak, a stateless FastAPI core backend (SQLModel/SQLAlchemy 2.0 + Alembic) as the single owner of business logic (capacity formula, reconciliation, carry-over, GitLab sync), MySQL 8.0 (preferred) as the system of record, and Redis for caching and BFF sessions. GitLab sync runs entirely in FastAPI, triggered by the BFF (cron + manual button) — never duplicated in Node. Build order should follow data dependencies: schema + auth foundation, then GitLab sync (the upstream data source for everything else), then the portal shell, then sprint-planning/reconciliation, then the resource-allocation matrix, then carry-over.

The dominant risks cluster into three groups: (1) **GitLab sync fragility** — pagination/rate-limits, brittle label→role mapping, and unreliable webhooks all silently corrupt the reconciliation math if not built polling-first and idempotent from day one; (2) **Module Federation operational risk** — shared-dependency version drift between the shell and two remotes causes runtime-only failures that need CI guards from the scaffolding phase; (3) **core business-logic correctness** — the net capacity date-overlap formula, Redis cache invalidation fan-out, and carry-over transactionality are all "looks done but isn't" traps that need dedicated unit/integration test suites before being wired into UI. The ±10% reconciliation gate must ship with its override/audit path in the same phase as the gate itself, or the entire feature will be bypassed informally.

## Key Findings

### Recommended Stack

The stack is largely confirmed/locked by the PRD and verified against current (2026) ecosystem state. Frontend: **Vue 3.5.x** (not 3.6 preview) + **Vite 7.x** (fallback to 6.4.x if the federation plugin lags) + **Pinia 2.x/3.x** + **@originjs/vite-plugin-federation 1.4.x** (highest-risk piece of the stack — budget extra time for shell/remote scaffolding) + **vue-draggable-plus** for drag-and-drop (not `vuedraggable`, which is Vue-2-only/EOL). BFF: **Node.js 22 LTS** + thin **Express** + `openid-client` (OIDC PKCE) + `express-session`/`connect-redis` + `node-redis`. Backend: **FastAPI 0.126+** (Pydantic v1 dropped entirely — must use v2 syntax) + **Pydantic 2.7+** + **SQLModel** (validate Joined Table Inheritance for PARTY/PERSON/ORGANIZATION in a Phase 1 spike; fall back to raw SQLAlchemy 2.0 for that hierarchy if awkward) + **Alembic 1.18.x**. Data: **MySQL 8.0** (strongly preferred over 5.6 — enables CTEs/window functions for capacity rollups; push hard to confirm 8.0 availability early) + **Redis 7.x**. Integration: **python-gitlab 8.4.x REST client** (not the experimental GraphQL client) run as a background job, **PyJWT + PyJWKClient** for JWT/JWKS validation (never `python-jose` — abandoned, CVE-2024-33663).

**Core technologies:**
- Vue 3.5 + Vite 7 + Module Federation — micro-frontend shell/remotes per PRD architecture, already justified by existing Keycloak/NH SDK integration patterns
- FastAPI + SQLModel + Alembic + MySQL 8.0 — stateless business-logic core and persistence for the UDM data model
- Node BFF (Express) + Redis-backed sessions — token-handler pattern, OAuth2 PKCE with Keycloak, never exposes tokens to browser
- Redis — cache-aside for capacity matrix/catalogs + BFF session store + feature-flag cache
- python-gitlab (REST) — sync engine for milestones→sprints and issues→task effort, run as a background job, never request-time

### Expected Features

This product sits between commercial resource-scheduling SaaS (Float/Resource Guru/Runn) and agile delivery tools (Jira/GitLab capacity). Most matrix/absence/allocation mechanics are table stakes; the demand-vs-estimate reconciliation gate and carry-over automation are the project's signature differentiators with no direct SaaS precedent.

**Must have (table stakes):**
- Capacity matrix (people × sprint/time-period grid) with red/yellow/gray over-allocation indicators
- Drag-and-drop allocation
- Absence/vacation tracking that automatically reduces available capacity (date-range overlap)
- Per-person load % and shared resource pool / cross-team unified view (60 people × 8 teams)
- Role-based capacity (5-role `ROLE_TYPE` catalog) and read-only GitLab sync (milestones→sprints, issues→task effort)
- Filter/search by team, project, role, person

**Should have (differentiators — all confirmed P1/core for v1):**
- Top-down demand declaration (`DEMANDA_CARGA_SPRINT`) vs. bottom-up `Σ TASK_EFFORT.estimated_hours` reconciliation view, grouped by role
- ±10% reconciliation gate blocking sprint "Iniciado" transition (must ship with override/audit path)
- Sprint-to-sprint carry-over automation (`estimated - actual` → next sprint, with "Capacidad Bloqueada" flag on absence conflicts)
- Time-bound operational role per assignment (`ASIGNACION_SPRINT_RECURSO`) distinct from structural `PARTY_ROLE`
- Permissive (warn, non-blocking) absence conflict UX

**Defer (v2+):**
- Cost/rate tracking, budget/ROI dashboards (`PARTY_RATE`) — explicitly excluded from v1
- Two-way GitLab sync, skills/competency matrix beyond 5 roles, absence approval workflows, scenario planning/what-if sandboxes, mobile app, AI-driven auto-assignment

### Architecture Approach

The architecture is largely locked by `reqspecs/PRD.md`: a Vue 3 Module Federation host (`portal-shell`) loading two remotes (`micro-sprint-planning`, `micro-resource-allocation`), fronted by a thin Node BFF that owns the entire OAuth2/PKCE+session lifecycle with Keycloak (token-handler pattern — tokens never reach the browser), reverse-proxying both `/api/*` to FastAPI and `/micros/*` remote bundle assets. FastAPI is the single owner of all business logic and persistence — UDM data model (PARTY/PERSON/ORGANIZATION via Joined Table Inheritance, TIME_PERIOD, TASK_EFFORT, PARTY_ABSENCE, DEMANDA_CARGA_SPRINT, ASIGNACION_SPRINT_RECURSO), the net-capacity formula, reconciliation engine, carry-over logic, and the GitLab sync job itself (BFF only triggers it — never duplicates the import logic). Redis provides cache-aside for the capacity matrix (keyed by sprint+person, 15-30 min TTL with synchronous invalidation on mutation) and catalogs (24h TTL).

**Major components:**
1. **portal-shell** — Module Federation host: auth bootstrap via BFF, global Pinia (`useAuthStore`, `useFeatureFlagsStore`), layout/nav, loads remote `remoteEntry.js` bundles
2. **micro-sprint-planning** — demand declaration, reconciliation dashboard, sprint "Iniciar" gate UI
3. **micro-resource-allocation** — capacity matrix (drag-and-drop), absence calendar, allocation CRUD
4. **bff-node** — OAuth2/PKCE session owner, reverse proxy to FastAPI and remote assets, GitLab sync trigger (cron + manual button), feature-flag evaluation
5. **backend-fastapi** — stateless REST API, UDM persistence (SQLModel/SQLAlchemy + Alembic), capacity/reconciliation/carry-over services, GitLab sync execution, Redis cache-aside, JWT/JWKS validation

### Critical Pitfalls

1. **GitLab webhook-only sync drift** — webhooks don't reliably carry label changes or full milestone state; build polling-based incremental sync (`updated_after`, idempotent upserts) as the source of truth from day one, treat webhooks as an optional freshness signal only.
2. **Brittle label→role mapping breaks reconciliation silently** — build an explicit, auditable label-mapping table per GitLab project with an unmapped-issue health report; fall back to assignee's operational role rather than silently dropping hours.
3. **Module Federation shared-dependency version drift** — pin exact versions of vue/pinia/vue-router across all three repos, enforce via CI diff check, use `strictVersion: true` so mismatches fail loudly, add integration smoke tests against deployed `remoteEntry.js` URLs.
4. **±10% reconciliation gate creates a workflow deadlock** — must ship as a live, continuously-updating widget during Sprint Planning (not a one-time end gate) plus a logged override/demand-adjustment path in the same phase as the gate, or teams will route around it via DB edits or estimate-gaming.
5. **Net capacity date-overlap math + cache invalidation fan-out** — write the absence/sprint overlap-clamping function once centrally with comprehensive boundary unit tests (spans start/end/entire sprint, partial-day), compute capacity person-centric/global-first (not per-project), and invalidate Redis by pattern (`capacity:sprint:{id}:*`) when `TIME_PERIOD` reference data changes, not just on direct mutations.

## Implications for Roadmap

Based on combined research (architecture's "Suggested Build Order" is the primary driver, cross-checked against feature dependencies and pitfall placement):

### Phase 1: Foundation — Data Model + Auth Plumbing
**Rationale:** Every other component depends on the UDM schema existing and end-to-end auth working. MySQL version (5.6 vs 8.0) must be confirmed here since it determines how all downstream aggregation logic is written.
**Delivers:** UDM schema in MySQL (PARTY/PERSON/ORGANIZATION via Joined Table Inheritance, TIME_PERIOD, ROLE_TYPE/REASON_TYPE catalogs) + Alembic migrations; FastAPI skeleton with JWKS-based JWT validation; BFF skeleton with Authorization Code + PKCE + Redis session store.
**Addresses:** Underlying data model for all P1 features in FEATURES.md
**Avoids:** Pitfall 4 (set up shared-version CI contract before remotes exist), Pitfall 5 (Redis-backed sessions + refresh mutex from day one), Anti-Pattern 4 (confirm MySQL version before writing aggregation logic)

### Phase 2: GitLab Sync (Data Ingestion)
**Rationale:** The capacity matrix and reconciliation views are meaningless without real `TIME_PERIOD`/`TASK_EFFORT` data; building this early surfaces label/estimate data-quality issues before UI work depends on clean data.
**Delivers:** FastAPI `gitlab_sync` service (milestones→TIME_PERIOD, issues+`/estimate`→TASK_EFFORT, idempotent upserts), label→role_type_id mapping table with unmapped-issue reporting, BFF trigger endpoint + manual "Sync now" button.
**Uses:** python-gitlab 8.4.x REST client, pagination (`per_page=100` + Link headers), `updated_after` incremental sync, exponential backoff on 429
**Implements:** Pattern 3 (GitLab sync as FastAPI-owned, BFF-triggered background job)
**Avoids:** Pitfalls 1, 2, 3 (webhook drift, label mapping brittleness, pagination/rate-limit handling) — all flagged as "must be foundational, not retrofitted"

### Phase 3: Portal Shell Scaffold (Module Federation Host)
**Rationale:** Both micro-frontends depend on the shell for auth context and feature-flag state; building remotes before the shell means mocking auth — wasted work. Can proceed partially in parallel with Phase 2.
**Delivers:** Keycloak login flow wired end-to-end through the BFF; NH/backoffice feature-flag SDK integration; global Pinia (`useAuthStore`, `useFeatureFlagsStore`); empty shell loading remote stubs.
**Uses:** Vue 3.5 + Vite 7 + @originjs/vite-plugin-federation, `shared: ['vue','pinia','vue-router']` with `strictVersion: true`
**Implements:** Pattern 1 (Module Federation host/remote with shared Pinia bootstrap), Pattern 2 (BFF token-handler pattern)

### Phase 4: Sprint Planning — Demand Declaration + Reconciliation
**Rationale:** Depends on TIME_PERIOD/TASK_EFFORT existing (Phase 2) and the shell (Phase 3). Exercises the FastAPI reconciliation service and cache-invalidation patterns that the matrix (Phase 5) will reuse.
**Delivers:** PM demand declaration UI (`DEMANDA_CARGA_SPRINT`); live, continuously-updating reconciliation dashboard (demand vs. task-effort deviation by role); sprint "Iniciar" ±10% gate **with override/audit path shipped in the same phase**.
**Addresses:** Top-down demand declaration, reconciliation view, ±10% reconciliation gate (FEATURES.md P1 differentiators)
**Avoids:** Pitfall 6 (reconciliation gate deadlock) — design the live widget and override mechanism together, never ship the gate alone

### Phase 5: Resource Allocation — Absences + Capacity Matrix
**Rationale:** This is the project's core value proposition but the most computationally dependent component — needs TIME_PERIOD (Phase 2), PARTY_ABSENCE schema (Phase 1), TASK_EFFORT/ASIGNACION_SPRINT_RECURSO (Phases 2 & 4), and the cache-aside pattern proven in Phase 4's reconciliation cache.
**Delivers:** PARTY_ABSENCE registration UI; capacity matrix (drag-and-drop via vue-draggable-plus); net capacity formula service with comprehensive date-overlap unit tests; Redis cache-aside with pattern-based invalidation; red/yellow/gray indicators; cross-project global aggregation (not per-project silos).
**Addresses:** Capacity matrix, drag-and-drop allocation, shared resource pool/cross-team view, absence management, net capacity engine (FEATURES.md P1 table stakes + differentiators)
**Avoids:** Pitfall 7 (net capacity date-overlap bugs), Pitfall 8 (cache invalidation fan-out), Anti-Pattern 3 (client-side capacity computation)

### Phase 6: Carry-Over + Role History Refinements
**Rationale:** Carry-over is a derived workflow that only makes sense once at least one full sprint cycle (planning → allocation → close) has working data flowing through Phases 2-5. It's also the feature most likely to need real usage feedback before finalizing UX.
**Delivers:** Sprint-close carry-over automation (freeze `actual_hours`, migrate `estimated - actual` to next sprint's TASK_EFFORT, transactional + idempotent with `carried_over_from_task_effort_id` lineage); "Capacidad Bloqueada" flagging against next-sprint absences; ASIGNACION_SPRINT_RECURSO time-bound role history surfaced in UI.
**Addresses:** Sprint carry-over automation, role history (FEATURES.md P1 differentiators)
**Avoids:** Pitfall 9 (carry-over transactional integrity / duplicate TASK_EFFORT rows) — single-transaction sprint-close, idempotency checks before insert, unique constraint on the carry-over tuple

### Phase Ordering Rationale

- **Data dependencies dominate ordering:** GitLab sync (Phase 2) must precede any feature that consumes TIME_PERIOD/TASK_EFFORT (reconciliation in Phase 4, matrix in Phase 5, carry-over in Phase 6) — this matches both ARCHITECTURE.md's "Suggested Build Order" and FEATURES.md's dependency graph (Capacity Matrix requires Net Capacity Engine requires Absence Management; Reconciliation Gate requires Reconciliation View requires GitLab Sync).
- **Auth/shell (Phases 1 & 3) gate all UI work:** building either micro-frontend before the shell/auth exists means mocking Keycloak — wasted effort given the BFF token-handler pattern is locked architecture.
- **Reconciliation before matrix (Phase 4 before 5):** Phase 4 proves out the FastAPI service-layer pattern (cache-aside, invalidation) that Phase 5's more complex, higher-fan-out capacity cache reuses — de-risks the harder caching problem (Pitfall 8) by validating the simpler one first.
- **Carry-over last (Phase 6):** explicitly sequenced after a full planning→allocation→close cycle exists, both because it's a derived workflow and because Pitfall 9's transactional/idempotency requirements are easier to test against real data from Phases 2-5.
- **Pitfall placement is front-loaded for sync and MFE infrastructure:** Pitfalls 1-4 (GitLab sync fragility, MF version drift) are all flagged "must be foundational, not retrofitted" — this pushed GitLab sync and MFE scaffolding into Phases 2-3, ahead of any feature UI.

### Research Flags

Needs research (during `/gsd:plan-phase --research-phase <N>`):
- **Phase 2 (GitLab Sync):** Verify the org's self-managed GitLab version's `/estimate` vs `/spend` time-tracking fields actually surface "actual hours worked" (needed for carry-over math in Phase 6) — flagged as unresolved in FEATURES.md dependency notes. Also verify rate-limit configuration on the self-managed instance.
- **Phase 3 (Portal Shell / MFE Scaffolding):** Verify `@originjs/vite-plugin-federation` compatibility with Vite 7 before locking versions (Phase 0 spike per STACK.md); confirm choice vs. `@module-federation/vite`.
- **Phase 1 (Foundation):** Confirm MySQL 8.0 vs 5.6 availability — determines whether Phases 4-5's aggregation logic uses SQL CTEs/window functions or FastAPI/Python in-memory aggregation (Anti-Pattern 4). Also spike SQLModel's Joined Table Inheritance ergonomics for PARTY/PERSON/ORGANIZATION before committing all UDM models to it.
- **Phase 4 (Reconciliation Gate):** The override/audit workflow design (who can override, escalation path) needs product/UX input beyond what research can resolve — flag for requirements definition.
- **Phase 5 (Drag-and-drop UX):** Verify `vue-draggable-plus` vs `@formkit/drag-and-drop` against the actual matrix interaction design (cell-to-cell drag vs. card reordering).

Phases with standard, well-documented patterns (skip research-phase):
- **Phase 1 (Auth/BFF token-handler pattern):** BFF+Keycloak PKCE pattern is current best practice with multiple corroborating sources.
- **Phase 6 (Carry-over transactional patterns):** Standard transactional/idempotency engineering practices apply; the business logic itself is internally-derived (PRD) but the implementation patterns (single transaction, unique constraints, lineage FK) are standard.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM-HIGH | Core framework versions (Vue 3.5, Vite 7, FastAPI 0.126+, Pydantic 2.7+) verified via official release notes/docs. Module Federation plugin choice and SQLModel JTI ergonomics are MEDIUM — flagged for Phase 0/1 spikes. |
| Features | MEDIUM | Table-stakes matrix/absence/heatmap features verified across multiple commercial tool comparisons (MEDIUM-confidence vendor blogs). The reconciliation gate and carry-over automation are LOW-confidence as "standard SaaS features" (no precedent found) but HIGH-confidence as sound, internally-derived requirements directly from PROJECT.md/PRD. |
| Architecture | HIGH | Architecture is largely locked by `reqspecs/PRD.md` and `PROJECT.md` — this research verifies locked choices against current ecosystem practice (BFF pattern, MF patterns) rather than proposing alternatives from scratch. |
| Pitfalls | MEDIUM-HIGH | GitLab API behavior, Module Federation version-drift, and Keycloak/BFF refresh-race pitfalls are verified against official docs and multiple community sources. Capacity-engine, reconciliation-gate, and carry-over pitfalls are derived directly from this project's own PRD logic — LOW confidence as "industry pitfalls" but HIGH confidence as "this PRD's specific design has this gap." |

**Overall confidence:** MEDIUM-HIGH

### Gaps to Address

- **MySQL version (5.6 vs 8.0):** Must be confirmed in Phase 1 before any aggregation logic (capacity, reconciliation) is written — this is the single highest-leverage unknown affecting implementation approach across multiple phases.
- **GitLab `/estimate` vs `/spend` actual-hours availability:** Carry-over math (`estimated - actual`) depends on this; needs verification against the org's actual self-managed GitLab instance during Phase 2.
- **Module Federation plugin choice (`@originjs/vite-plugin-federation` vs `@module-federation/vite`):** Needs a Phase 0/3 spike against Vite 7 before locking in; PRD's example config uses the originjs plugin but compatibility with Vite 7 is unverified.
- **SQLModel Joined Table Inheritance ergonomics:** Needs a Phase 1 spike for PARTY→PERSON/ORGANIZATION before committing all ~10 UDM entities to SQLModel; fallback is mixing raw SQLAlchemy for the inheritance hierarchy with SQLModel for flat entities.
- **Reconciliation gate override/audit workflow design:** Research surfaced the *need* for this (Pitfall 6) but the specific workflow (who can override, what justification, how it's surfaced) requires product decision-making, not just research — flag for requirements definition before Phase 4 planning.
- **GitLab label taxonomy across 8 teams:** No central governance exists; the label→role_type_id mapping table's initial population will require a discovery pass across all 8 teams' GitLab projects during Phase 2, not just the pilot team.

## Sources

### Primary (HIGH confidence)
- `reqspecs/PRD.md` and `.planning/PROJECT.md` (internal) — locked architecture, business rules, data model decisions
- FastAPI discussion #9587 on python-jose — python-jose abandonment
- CVE-2024-33663 (python-jose)
- python-gitlab official docs — REST client maturity, GraphQL marked experimental
- GitLab Milestones API / Issues API
- GitLab User and IP rate limits docs
- GitLab Webhooks documentation
- Redis node-redis migration docs and redis-py docs
- Vite Releases

### Secondary (MEDIUM confidence)
- @originjs/vite-plugin-federation GitHub and @module-federation/vite — federation plugin comparison
- Vue School 2025 in review — Vue 3.5/3.6 status
- Skycloak — BFF Pattern with Keycloak, and FastAPI BFF pattern
- GitLab FOSS issue #27428 — webhook label-change gap
- LogRocket — Module Federation challenges
- Float/Resource Guru/Runn/Mosaic vendor comparisons — table-stakes feature verification across capacity-planning category

### Tertiary (LOW confidence)
- Reconciliation gate deadlock (Pitfall 6), carry-over transactionality (Pitfall 9), net-capacity overlap math (Pitfall 7) — derived directly from this project's PRD logic; no external precedent surveyed, flagged for validation during implementation
- Cache invalidation race-condition patterns — general distributed-systems literature, applied as domain-specific extrapolation, flagged for validation during caching phase

---
*Research completed: 2026-06-14*
*Ready for roadmap: yes*
