# Roadmap: PPM — Resource Capacity Planning Platform

## Overview

The platform is built as a vertical-slice MVP: each phase ships an end-to-end capability a real user
can exercise, while still respecting the data dependencies that drive the underlying architecture
(auth/shell before any UI, GitLab sync before reconciliation and the capacity matrix, a working
planning cycle before carry-over automation makes sense). Phase 1 stands up the authenticated
micro-frontend shell so a user can log in and see the application skeleton. Phase 2 makes that shell
useful by pulling real sprint/task data from GitLab. Phase 3 lets PMs declare demand and reconciles it
against bottom-up estimates with the ±10% gate. Phase 4 delivers the platform's core value — the
Resource Manager's capacity matrix, absences, shared resource pool, and time-bound operational roles.
Phase 5 closes the loop with automated sprint-to-sprint carry-over once a full planning cycle exists to
carry over from.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Platform Foundation — Auth & Micro-Frontend Shell** - Users authenticate via Keycloak SSO and land in a portal-shell that loads the sprint-planning and resource-allocation micro-frontends with feature flags wired in
- [ ] **Phase 2: GitLab Sync — Sprints & Tasks** - Real sprints (GitLab milestones) and tasks (GitLab issues + `/estimate`) appear in the platform as `TIME_PERIOD` and `TASK_EFFORT` records
- [ ] **Phase 3: Sprint Planning & Reconciliation** - PM/PO can declare top-down hour demand per role and see it reconciled against bottom-up task estimates, with a ±10% gate blocking sprint start
- [ ] **Phase 4: Resource Allocation & Capacity Matrix** - Resource Managers can register absences and see/manage each person's real net capacity vs. assigned load across all teams/projects via a drag-and-drop matrix
- [ ] **Phase 5: Sprint Close & Carry-Over** - At sprint close, unfinished effort automatically migrates to the next sprint, flagged "Capacidad Bloqueada" if the assignee is absent

## Phase Details

### Phase 1: Platform Foundation — Auth & Micro-Frontend Shell
**Goal**: A user can log in once via the organization's Keycloak SSO and land in a working portal-shell that hosts the sprint-planning and resource-allocation micro-frontends, with feature flags controlling visibility
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: PLAT-01, PLAT-02, PLAT-03
**Success Criteria** (what must be TRUE):
  1. User can log in via Keycloak (Authorization Code + PKCE) and reach the portal-shell without ever seeing an access/refresh token in the browser
  2. User session persists across page reloads via an HTTP-only, Secure, SameSite=Strict cookie managed by the BFF
  3. Portal-shell loads `micro-sprint-planning` at `/sprints` and `micro-resource-allocation` at `/recursos` as Module Federation remotes, sharing a single Pinia instance
  4. A feature flag resolved from the NH/backoffice SDK (mirrored into Redis) can show/hide a section of the UI without a rebuild
  5. User can log out and the session/cookie is invalidated
**Plans**: TBD
**UI hint**: yes

### Phase 2: GitLab Sync — Sprints & Tasks
**Goal**: The platform's data model is populated with real sprint and task data pulled from GitLab, so every downstream planning/allocation feature operates on real records instead of fixtures
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: GLAB-01, GLAB-02
**Success Criteria** (what must be TRUE):
  1. Each GitLab milestone with registered start/end dates appears in the platform as a `TIME_PERIOD` of type SPRINT with matching dates (variable length, not hardcoded to 3 weeks)
  2. Each GitLab issue with an `/estimate` value appears as a `TASK_EFFORT` row with `estimated_hours` populated and `role_type_id` mapped from its labels/assignee role
  3. Re-running the sync does not create duplicate `TIME_PERIOD`/`TASK_EFFORT` rows (idempotent upsert) — running it twice in a row leaves record counts unchanged
  4. A user (e.g., Resource Manager) can trigger a manual "Sync now" action from the BFF and see newly synced sprints/tasks reflected in the platform
  5. Issues whose labels don't map to a known `ROLE_TYPE` are surfaced in an unmapped-issue report rather than silently dropped
**Plans**: TBD

### Phase 3: Sprint Planning & Reconciliation
**Goal**: A PM/PO can declare how many hours per role a sprint needs, and a Resource Manager can see in real time how that demand compares to what the technical team has actually estimated — with a hard gate preventing sprint start on large deviations
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: PLAN-01, PLAN-02, PLAN-03
**Success Criteria** (what must be TRUE):
  1. PM/PO can record, for a given project + sprint, the number of hours demanded per role (`DEMANDA_CARGA_SPRINT`) before/during sprint planning
  2. Resource Manager can view a reconciliation dashboard comparing declared demand vs. `Σ TASK_EFFORT.estimated_hours` per requirement + role, showing a deviation percentage that updates live as estimates change
  3. Attempting to transition a sprint to "Iniciado" is blocked with a clear message if any role's deviation exceeds ±10%
  4. Once all roles are within ±10% (or demand/estimates are adjusted to bring them within range), the sprint can transition to "Iniciado" successfully
**Plans**: TBD
**UI hint**: yes

### Phase 4: Resource Allocation & Capacity Matrix
**Goal**: A Resource Manager can see, at any moment, each person's real net capacity vs. assigned load per sprint across all teams/projects, register absences, and manage allocations via drag-and-drop — delivering the platform's core value
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: ABSC-01, ABSC-02, ALOC-01, ALOC-02, ALOC-03, ALOC-04, ALOC-05
**Success Criteria** (what must be TRUE):
  1. A person or their manager can register an absence (`PARTY_ABSENCE`) with a date range and, for partial days, the specific hours absent
  2. The system computes each person's net capacity per sprint as `Capacidad Estándar - Σ Horas de Ausencia - Σ Horas Asignadas`, correctly pro-rating partial-week absences by date-range overlap
  3. Resource Manager can view a capacity matrix (people × sprints/projects) where each cell's load % drives a red (>110%), yellow (>95%), or gray (0 capacity / on leave) indicator
  4. Resource Manager can drag-and-drop a person's allocation to assign or move them across sprints/projects, and the matrix updates the load % and color immediately
  5. Assigning a person during a registered absence shows a red warning but still allows saving (permissive policy)
  6. The same person can appear allocated across multiple projects/teams within the same sprint, visible together in one shared-pool view spanning all 8 teams
  7. A person's operational role for a given sprint/project assignment (`ASIGNACION_SPRINT_RECURSO.role_type_id`) can be set independently of their structural `PARTY_ROLE`, is time-bound, and does not alter past sprints' historical records
**Plans**: TBD
**UI hint**: yes

### Phase 5: Sprint Close & Carry-Over
**Goal**: When a sprint closes, unfinished work automatically and reliably carries forward to the next sprint without manual re-entry, accounting for the assignee's availability in the new sprint
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: PLAN-04
**Success Criteria** (what must be TRUE):
  1. Closing a sprint freezes each `TASK_EFFORT.actual_hours` value (no further edits possible) — preserving historical velocity data
  2. Remaining effort (`estimated_hours - actual_hours`) for incomplete tasks is automatically created as a new `TASK_EFFORT` row on the next sprint, linked back to the original via lineage
  3. Re-running or retrying the close operation does not create duplicate carried-over `TASK_EFFORT` rows (idempotent, transactional)
  4. If the assignee of carried-over effort is absent during the next sprint, the new `TASK_EFFORT` row is flagged "Capacidad Bloqueada" and visible as such in the resource allocation matrix
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Platform Foundation — Auth & Micro-Frontend Shell | 0/TBD | Not started | - |
| 2. GitLab Sync — Sprints & Tasks | 0/TBD | Not started | - |
| 3. Sprint Planning & Reconciliation | 0/TBD | Not started | - |
| 4. Resource Allocation & Capacity Matrix | 0/TBD | Not started | - |
| 5. Sprint Close & Carry-Over | 0/TBD | Not started | - |
