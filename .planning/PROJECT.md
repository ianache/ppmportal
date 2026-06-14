# PPM — Resource Capacity Planning Platform

## What This Is

An internal Resource Capacity Planning platform for an organization with ~60 people across 8 teams, who
currently run their Scrum process in GitLab. The platform syncs sprints (GitLab milestones) and tasks (GitLab
issues, with effort from GitLab's `/estimate` time tracking) on top of which Project/Product Managers declare
top-down hour demand by role per sprint. The system reconciles that demand against the bottom-up task estimates,
and gives Resource Managers a drag-and-drop weekly/sprint capacity matrix showing each person's real net
capacity (after absences and existing assignments) vs. their assigned load — surfacing over-allocation in real
time across all 8 teams' projects.

## Core Value

A Resource Manager can see, at any moment, each person's real net capacity vs. assigned load per sprint across
all teams/projects — with red/yellow/gray over-allocation signals — so over-commitment is visible before it
becomes a crisis.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] GitLab sync: import sprints as `TIME_PERIOD` (type SPRINT) from GitLab milestones (variable length, driven
      by each milestone's registered start/end dates)
- [ ] GitLab sync: import tasks as `TASK_EFFORT` from GitLab issues, with `estimated_hours` from the issue's
      `/estimate` time-tracking value and `role_type_id` mapped from issue labels/assignee role
- [ ] Top-down demand declaration: PM/PO records `DEMANDA_CARGA_SPRINT` (hours requested per role) per
      project + sprint, before/at sprint planning
- [ ] Reconciliation view: compare `DEMANDA_CARGA_SPRINT` vs. `Σ TASK_EFFORT.estimated_hours` per requirement +
      role, showing deviation and status
- [ ] Reconciliation gate: block a sprint's transition to "Iniciado" if any critical role's deviation exceeds
      ±10% between demanded and planned hours
- [ ] Absence management: people/managers register `PARTY_ABSENCE` (vacations, medical leave, etc.) with date
      ranges and optional partial-day hours
- [ ] Net capacity engine: compute `Capacidad Neta = Capacidad Estándar - Σ Horas de Ausencia - Σ Horas
      Asignadas` per person per sprint/week
- [ ] Resource allocation matrix: drag-and-drop UI showing people vs. sprints/projects, with load % and
      red (>110%), yellow (>95%), gray (0 capacity / on leave) indicators
- [ ] Shared resource pool: any person can be allocated across multiple projects/teams within the same sprint
- [ ] Carry-over: at sprint close, freeze `actual_hours`, migrate remaining estimated effort
      (`estimated - actual`) to the next sprint's `TASK_EFFORT`, flagged "Capacidad Bloqueada" if the assignee
      is absent in the new sprint
- [ ] Role history: time-bound `ASIGNACION_SPRINT_RECURSO` so a person's operational role can differ from their
      structural `PARTY_ROLE` per sprint/project, without rewriting historical reports
- [ ] Auth: Keycloak SSO (Authorization Code + PKCE via BFF), tokens never reach the browser
- [ ] Feature flagging: NH/backoffice JS SDK wired into BFF + Pinia for gating features
- [ ] Micro-frontend architecture: portal-shell host + `micro-sprint-planning` and `micro-resource-allocation`
      remotes via Module Federation/Vite

### Out of Scope

- Cost/hourly-rate tracking and financial control module (`PARTY_RATE`, budget projections, ROI) — explicitly
  excluded by the org; not needed for this use case
- `micro-financial-control` micro frontend — excluded, since the financial module it serves is out of scope
- Two-way GitLab sync (writing assignments/hours back to GitLab) — v1 only imports sprints/issues from GitLab
- Mobile app — web-first

## Context

- **Organization**: ~60 people across 8 teams, sharing one resource pool — people are commonly assigned across
  multiple projects/teams over time, not siloed per team
- **Current tooling**: GitLab is the system of record for sprints (as milestones) and tasks (as issues); effort
  estimates live in GitLab's native time-tracking (`/estimate`)
- **Sprint cadence**: variable, driven by each sprint's registered start/end dates (commonly ~3 weeks, but not
  fixed — `TIME_PERIOD` must support per-sprint date ranges)
- **Roles** (`ROLE_TYPE` catalog): Product Owner, Líder de Proyecto, Analista Funcional, Desarrollador, QA — this
  covers the org's needs for v1
- **Existing infrastructure available now**: Keycloak (org SSO) and the NH/backoffice feature-flag JS SDK are
  both already deployed and usable from day one
- **Vacation conflict policy**: permissive — assigning someone who is absent shows a red warning but does not
  block saving the assignment
- This repo (`reqspecs/PRD.md`, `PRD_v1.md`) contains a detailed architectural/functional spec produced through
  an earlier design conversation — treat it as the primary technical reference for data model (UDM: PARTY /
  PERSON / ORGANIZATION / PARTY_ROLE / TIME_PERIOD / TASK_EFFORT / ASIGNACION_SPRINT_RECURSO / PARTY_ABSENCE /
  DEMANDA_CARGA_SPRINT) and architecture (Vue 3 + Pinia micro-frontends, Node BFF, FastAPI, MySQL, Redis,
  Keycloak)

## Constraints

- **Tech stack**: Vue 3 (Composition API) + Pinia for frontend micro-frontends (Vite + Module Federation); Node.js
  (Express/NestJS) BFF/API gateway; FastAPI (Python) core backend with SQLAlchemy/SQLModel; MySQL 5.6+/8.0
  (InnoDB); Redis for caching — per `reqspecs/PRD.md`
- **Auth**: Keycloak via Authorization Code Flow + PKCE, session handled entirely by the BFF (HTTP-only, Secure,
  SameSite=Strict cookie); FastAPI validates JWTs locally via JWKS
- **Data model**: UDM-based, separating immutable identity (`PARTY`/`PERSON`/`ORGANIZATION` via Joined Table
  Inheritance) from time-bound operational assignments (`ASIGNACION_SPRINT_RECURSO`), so role/assignment changes
  never rewrite historical reports
- **Integration**: GitLab is the source of truth for sprints (milestones) and tasks (issues + `/estimate`);
  initial import direction is GitLab → platform only
- **Architecture**: Micro-frontends from v1 — portal-shell (Keycloak + NH SDK + shared Pinia) hosting
  `micro-sprint-planning` and `micro-resource-allocation` as remotes
- **MySQL version sensitivity**: if 5.6, compute multi-week availability/deviation logic in FastAPI rather than
  relying on CTEs/window functions (8.0-only)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Cost/financial tracking excluded from v1 (and `micro-financial-control` dropped) | Org decision — not needed for this internal use case | — Pending |
| Vacation conflicts = permissive red warning, not a hard block | User preference — favors flexibility over rigidity | — Pending |
| ±10% demand-vs-task reconciliation deviation is a hard gate on starting a sprint | Matches PRD's quality-lock business rule; confirmed for v1 | — Pending |
| GitLab is source of truth for sprints/tasks; import milestones + issues + `/estimate` | Avoids duplicate data entry; all 8 teams already work in GitLab | — Pending |
| Micro-frontend architecture (portal-shell + 2 remotes) from v1, Keycloak + NH SDK wired in from day one | Both pieces of infrastructure already exist and are available; matches PRD | — Pending |
| Carry-over automation included in v1 | Confirmed core to the allocation workflow, not deferrable | — Pending |
| Resource allocation matrix uses drag-and-drop interaction | Matches PRD recommendation; confirmed | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-14 after initialization*
