# Requirements: PPM — Resource Capacity Planning Platform

**Defined:** 2026-06-14
**Core Value:** A Resource Manager can see, at any moment, each person's real net capacity vs. assigned load per sprint across all teams/projects — with red/yellow/gray over-allocation signals — so over-commitment is visible before it becomes a crisis.

## v1 Requirements

### GitLab Integration

- [ ] **GLAB-01**: Sprints are synced from GitLab milestones into `TIME_PERIOD` (type SPRINT), preserving each milestone's registered start/end dates (variable length, default ~3 weeks)
- [ ] **GLAB-02**: Tasks are synced from GitLab issues into `TASK_EFFORT`, with `estimated_hours` from the issue's `/estimate` time-tracking value and `role_type_id` mapped from issue labels/assignee role

### Capacity & Demand Planning

- [ ] **PLAN-01**: PM/PO can declare top-down demand (`DEMANDA_CARGA_SPRINT`) — hours requested per role, per project + sprint — before/at sprint planning
- [ ] **PLAN-02**: Resource Manager can view a reconciliation comparing `DEMANDA_CARGA_SPRINT` vs. `Σ TASK_EFFORT.estimated_hours` per requirement + role, showing deviation %
- [ ] **PLAN-03**: A sprint cannot transition to "Iniciado" if any role's deviation between demanded and planned hours exceeds ±10% (hard gate)
- [ ] **PLAN-04**: At sprint close, `actual_hours` are frozen and remaining effort (`estimated - actual`) is automatically migrated to the next sprint's `TASK_EFFORT`, flagged "Capacidad Bloqueada" if the assignee is absent in the new sprint

### Absence Management

- [ ] **ABSC-01**: People/managers can register `PARTY_ABSENCE` (vacations, medical leave, etc.) with date ranges and optional partial-day hours
- [ ] **ABSC-02**: Assigning someone during a registered absence shows a red warning but does not block saving the assignment (permissive conflict policy)

### Resource Allocation

- [ ] **ALOC-01**: System computes each person's net capacity per sprint as `Capacidad Estándar - Σ Horas de Ausencia - Σ Horas Asignadas`
- [ ] **ALOC-02**: Resource Manager can view a capacity matrix (people × sprints/projects) showing load % with red (>110%), yellow (>95%), and gray (0 capacity / on leave) indicators
- [ ] **ALOC-03**: Resource Manager can drag-and-drop to assign or move a person's allocation across sprints/projects
- [ ] **ALOC-04**: Any person can be allocated across multiple projects/teams within the same sprint, visible in a single shared-pool view across all 8 teams
- [ ] **ALOC-05**: A person's operational role for a given sprint/project assignment (`ASIGNACION_SPRINT_RECURSO`) can differ from their structural `PARTY_ROLE`, is time-bound, and does not rewrite historical reports

### Platform

- [ ] **PLAT-01**: User authenticates via Keycloak SSO (Authorization Code + PKCE handled by the BFF); tokens never reach the browser
- [ ] **PLAT-02**: Features can be gated via the NH/backoffice feature-flag JS SDK, wired into the BFF and Pinia
- [ ] **PLAT-03**: Application is built as micro-frontends — a `portal-shell` host (auth + feature flags + shared Pinia) loading `micro-sprint-planning` and `micro-resource-allocation` as Module Federation remotes

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Carry-Over Enhancements

- **CARY-01**: When "Capacidad Bloqueada" triggers on carry-over, suggest reassignment targets instead of just flagging

### Allocation UX

- **ALOC-06**: Advanced filtering/saved views on the capacity matrix (by team, role, project combinations)

### Notifications

- **NOTF-01**: Notify (email/Slack) when the reconciliation gate blocks a sprint, or when someone becomes over-allocated

### Reporting

- **RPRT-01**: Historical reporting/trend views (utilization over time, deviation trends across sprints)

## Out of Scope

| Feature | Reason |
|---------|--------|
| Cost/hourly-rate tracking & financial dashboards (`PARTY_RATE`, budget/ROI) | Explicitly excluded by the org for v1; not needed for this internal use case |
| `micro-financial-control` micro-frontend | Excluded — the financial module it would serve is out of scope |
| Two-way GitLab sync (writing assignments/hours back to GitLab) | v1 is import-only; write-back risks conflicting with GitLab's own time-tracking data |
| Mobile app | Web-first; responsive web is sufficient |
| AI-driven auto-assignment suggestions | Adds complexity/trust issues without addressing the core need (visibility, not automation) |
| Real-time collaborative editing (multi-user live cursors) | High engineering cost for a tool used by a handful of Resource Managers; optimistic locking is sufficient |
| Skills/competency matrix beyond the 5-role catalog | The 5-role `ROLE_TYPE` catalog is intentional and sufficient for v1 |
| Absence approval workflows (pending → approved) | Permissive model already implies absences are informational, not gated |
| Scenario planning / "what-if" sandboxes | Strategic-planning feature, out of scope for an operational visibility tool |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| GLAB-01 | Phase 2 | Pending |
| GLAB-02 | Phase 2 | Pending |
| PLAN-01 | Phase 3 | Pending |
| PLAN-02 | Phase 3 | Pending |
| PLAN-03 | Phase 3 | Pending |
| PLAN-04 | Phase 5 | Pending |
| ABSC-01 | Phase 4 | Pending |
| ABSC-02 | Phase 4 | Pending |
| ALOC-01 | Phase 4 | Pending |
| ALOC-02 | Phase 4 | Pending |
| ALOC-03 | Phase 4 | Pending |
| ALOC-04 | Phase 4 | Pending |
| ALOC-05 | Phase 4 | Pending |
| PLAT-01 | Phase 1 | Pending |
| PLAT-02 | Phase 1 | Pending |
| PLAT-03 | Phase 1 | Pending |

**Coverage:**
- v1 requirements: 16 total
- Mapped to phases: 16
- Unmapped: 0 ✓

---
*Requirements defined: 2026-06-14*
*Last updated: 2026-06-14 after roadmap creation*
