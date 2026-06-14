# Feature Research

**Domain:** Resource Capacity Planning / Team Allocation Platform (internal, Scrum + GitLab-sourced)
**Researched:** 2026-06-14
**Confidence:** MEDIUM (ecosystem patterns verified across multiple commercial tools; specific PRD mechanics — demand/estimate reconciliation gate, carry-over automation, role-history time-travel — are LOW-confidence as standard SaaS features but HIGH-confidence as sound, internally-derived requirements)

## Feature Landscape

This product sits at the intersection of two established categories:

1. **Resource/capacity scheduling tools** (Float, Resource Guru, Runn, Mosaic, Forecast.app, Productive, Saviom) — mature SaaS category, well-understood feature set around the capacity matrix, heatmaps, absence management, and shared resource pools.
2. **Agile delivery tools with capacity awareness** (Jira capacity planning, Azure DevOps sprint capacity, GitLab iterations) — lighter-weight, points/hours-per-sprint capacity views tied directly to backlog items.

This project is a custom hybrid: it takes the **capacity-matrix UX of category 1** and grafts it onto **GitLab as the system of record for category 2's sprint/task data**, adding a **demand-vs-estimate reconciliation gate** that neither category typically implements as a hard, blocking control. This hybrid nature means most of the matrix/absence/allocation mechanics are table stakes (well-trodden by Float/Resource Guru/Runn), while the GitLab-sourced reconciliation gate and carry-over automation are closer to bespoke — they exist conceptually in PPM tools (Meisterplan, Mosaic budgeting) but are rarely wired this tightly to a live issue tracker.

## Table Stakes (Users Expect These)

Features users assume exist in any resource-capacity tool. Missing these makes the product feel broken or unusable for its stated purpose.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Capacity matrix (people × time period grid) | Core UX of every tool in this category (Float, Resource Guru, Runn, Saviom) — the canonical "who's working on what, when" view | MEDIUM | People-as-rows × sprints/weeks-as-columns is the standard layout; PRD's matrix follows this pattern exactly |
| Drag-and-drop allocation | Float and Resource Guru both lead marketing with this; it's the expected interaction model for moving work between people/periods | MEDIUM-HIGH | Vue 3 drag-and-drop with Pinia state sync across micro-frontend boundary adds complexity beyond a typical SPA |
| Over/under-allocation visual indicators (color coding) | Both Float and Resource Guru use color-coded heatmaps as the primary signal; "see overload at a glance" is the #1 value prop of this category | LOW-MEDIUM | Red/yellow/gray thresholds (>110%/>95%/0 capacity) match common heatmap conventions; mostly a CSS/computed-property concern once load% is computed |
| Per-person load percentage (assigned / available) | Universal metric — "utilization %" is the standard unit across Float, Resource Guru, Runn, Mosaic | LOW | Simple ratio once net capacity and assigned hours are computed |
| Absence/vacation/time-off tracking | Resource Guru, Toggl, Kelloo all treat this as foundational — "capacity minus absence" is the standard formula across the industry | MEDIUM | Date-range based; PRD's `PARTY_ABSENCE` with optional partial-day hours matches Kelloo/Resource Guru patterns |
| Absence reduces available capacity automatically | Standard formula across every tool researched: `capacity = contracted hours - absences - existing assignments` | MEDIUM | Requires date-range overlap logic between absence periods and sprint/week periods — flagged in PRD as needing FastAPI-side computation if MySQL 5.6 |
| Visual indication of unavailable people (grayed out / blocked) | Float and Resource Guru both shade unavailable slots; prevents planners from attempting impossible assignments | LOW | Gray indicator in PRD's red/yellow/gray scheme covers this |
| Shared resource pool across projects/teams | Standard in multi-project tools (Meisterplan resource pools, MS Project shared pools, Productive) — essential whenever people work across more than one project | MEDIUM-HIGH | Org explicitly shares ~60 people across 8 teams; this is core, not optional |
| Person detail / workload view (all assignments across projects for one person) | Implicit requirement of shared pools — a planner must see a person's total commitment, not just per-project | MEDIUM | Drives the over-allocation calc; without this, the matrix can't show true load% |
| Role-based capacity view (capacity/demand broken down by role: Dev, QA, Analyst, PO, Lead) | Forecast/Mosaic-style role-based planning; matches org's `ROLE_TYPE` catalog | MEDIUM | Central to both the demand declaration and reconciliation views |
| Sprint/period definition with variable date ranges | GitLab milestones already have flexible dates; any capacity tool must follow the period definition, not impose a fixed cadence | LOW-MEDIUM | `TIME_PERIOD` entity with per-sprint start/end already designed for this |
| Read-only sync from external system of record (GitLab) | Common pattern — many capacity tools integrate with Jira/Asana/GitHub for task data rather than duplicating entry | MEDIUM-HIGH | One-directional GitLab → platform; complexity is in mapping milestones→sprints and issues→tasks reliably, handling re-sync/updates |
| Filter/search by team, project, role, person | Universal table-stakes UX for any matrix with 60+ rows | LOW-MEDIUM | Needed once data volume exceeds ~15-20 people on screen |

## Differentiators (Competitive Advantage)

Features that set this product apart from generic resource-planning SaaS — directly aligned with the Core Value (visibility into real net capacity vs. assigned load, with deviation surfaced before it becomes a crisis).

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Top-down demand vs. bottom-up task-estimate reconciliation view | No mainstream capacity tool (Float/Resource Guru/Runn) ties a macro hour-demand declaration to a live sum of issue-tracker estimates per role; this closes the gap between "what PM asked for" and "what the team actually planned" | HIGH | Requires aggregation of `TASK_EFFORT.estimated_hours` grouped by `requirement_id` + `role_type_id`, compared against `DEMANDA_CARGA_SPRINT`; deviation % computed per role |
| ±10% reconciliation gate blocking sprint start | This is a genuinely novel control — PPM tools like Meisterplan support budget variance reporting, but a hard *gate* preventing a sprint transition based on demand-vs-estimate deviation is rare and is the project's signature governance feature | MEDIUM-HIGH | Needs a sprint state machine (e.g., "Planificación" → "Iniciado") with a validation step; must surface *which* role/requirement is out of tolerance, not just block silently |
| Sprint-to-sprint carry-over automation (estimated minus actual → next sprint) | Generic tools leave carry-over as a manual re-scheduling exercise; automating `remaining = estimated - actual` migration to the next sprint's `TASK_EFFORT`, with "Capacidad Bloqueada" flags when the assignee is absent, is a meaningful workflow accelerator | HIGH | Touches multiple entities at sprint close: freeze `actual_hours`, create new `TASK_EFFORT` rows in next sprint, cross-check against `PARTY_ABSENCE` for the new period, flag conflicts |
| GitLab-sourced sprints and tasks feeding the capacity matrix directly | Most capacity tools require manual project/task setup (Float, Resource Guru); sourcing sprints from GitLab milestones and tasks from issues + `/estimate` removes duplicate data entry entirely — a real efficiency win for teams already living in GitLab | MEDIUM-HIGH | Sync reliability (handling edits/deletions in GitLab after import, mapping issue labels → `role_type_id`) is the main risk area |
| Time-bound operational role per sprint/project (`ASIGNACION_SPRINT_RECURSO`) separate from structural `PARTY_ROLE` | Generic tools assign one role per person; this model lets someone be a Developer on Project A this sprint and a Functional Analyst on Project B next sprint, without rewriting history — directly serves the matrixed-org reality described in context | MEDIUM | Requires UI to surface "act as role X for this assignment" at allocation time; reporting must always resolve role via the time-bound assignment, never the structural role |
| Cross-team, cross-project unified capacity view (all 8 teams in one matrix) | Most tools scope a "workspace" per team/account; a single pane showing all 60 people across 8 teams/projects simultaneously is what makes shared-pool over-allocation visible — this is the actual "crisis prevention" mechanism | MEDIUM | Mostly a filtering/aggregation UI concern once the data model supports cross-project assignment, but matrix performance with 60 people × 8 projects × N sprints needs attention |
| Permissive absence conflict (red warning, not a block) | Deliberate UX choice — most tools (per org's stated preference) either silently allow or hard-block; an explicit "warn but allow" pattern matches real-world flexibility (someone covering during their own PTO) | LOW | Already decided; just needs consistent application across allocation entry points |

## Anti-Features (Commonly Requested, Often Problematic — for THIS project)

Features that are standard in the broader category but explicitly excluded or risky for this internal tool's scope.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|------------------|-------------|
| Cost/rate tracking, budget & ROI dashboards (`PARTY_RATE`) | Almost every commercial tool (Float, Mosaic, Forecast, Runn) bundles "billable rate × hours = project cost" as a headline feature; stakeholders often assume it's included | Org has explicitly excluded financial tracking from v1; adding `PARTY_RATE`, currency, and budget projections expands the data model, UI, and the entire `micro-financial-control` micro-frontend for no validated need | Keep `PARTY_ROLE`/`ASIGNACION_SPRINT_RECURSO` cost-free; if ever needed, add as an isolated, feature-flagged module later — do not retrofit into core entities |
| Two-way GitLab sync (writing assignments/hours back to issues) | Natural "why not just push it back" request once people see the matrix — feels like it'd keep GitLab and the platform "in sync" | Writing back introduces conflict resolution (who wins when GitLab issue changes after platform edits?), rate-limiting/webhook complexity, and risk of corrupting GitLab's own time-tracking data that teams rely on daily | v1 is import-only (GitLab → platform); if write-back is needed later, scope it as a separate, opt-in sync direction with explicit conflict rules |
| Real-time collaborative editing of the matrix (multi-user live cursors, operational-transform) | "Looks impressive" / common ask once multiple Resource Managers use the tool simultaneously | High engineering cost (websockets, conflict resolution) for a tool used by a handful of Resource Managers across 8 teams — contention is rare and a simple optimistic-lock + refresh is sufficient | Standard request/response with optimistic UI updates + a "data changed, refresh?" notice on save conflicts |
| Automated AI-driven resource suggestions ("auto-assign best person for this task") | Increasingly common marketing feature in Runn/Mosaic-tier tools, and tempting given the role/skill data already modeled | For a 60-person org with known roles and an existing planning process, an opaque suggestion engine adds complexity and trust issues without addressing the actual pain point (visibility, not decision automation) | Surface the data clearly (who's available, who's at what role) and let humans decide; revisit only if manual allocation proves to be a bottleneck after v1 |
| Mobile-native app | Resource Guru, Float, and most competitors offer mobile apps for "quick approve PTO on the go" | Explicitly out of scope per PROJECT.md (web-first); building/maintaining a mobile app doubles UI surface for a tool used by Resource Managers and PMs at desks | Responsive web UI is sufficient; absence approval (if added later) can be a simple mobile-web form |
| Granular skills/competency matrix (tagging people with specific skills beyond role) | Saviom, Productive, and enterprise tools support detailed skill-based search ("find me a React + AWS certified dev") | Org's role catalog is already coarse (5 roles) and intentional for v1; adding a skills taxonomy is a separate modeling effort with its own maintenance burden (who keeps skills current?) | `ROLE_TYPE` (5 roles) is sufficient for v1; if skill-based search becomes a real need, add as an additive tag field later, not a blocking dependency |
| Approval workflows for absence requests (pending → approved states) | Resource Guru and most HR-adjacent tools gate absences behind manager approval | Adds a state machine and notification requirements not requested by the org; the permissive-conflict decision already implies absences are informational, not gated | `PARTY_ABSENCE` records are entered directly (self-service or by manager) and immediately affect capacity; if approval workflow is needed later, it's additive (a status field + filter on "confirmed" absences) |
| Scenario planning / "what-if" sandboxes (duplicate plan, compare scenarios) | Runn and Mosaic both differentiate on multi-scenario forecasting for strategic planning | This is a strategic/financial planning feature aimed at portfolio-level decisions; this tool's core value is *operational* (current-sprint visibility), not strategic scenario comparison | Defer entirely; if requested later, it's a v2+ feature built on top of a stable single-timeline data model |

## Feature Dependencies

```
GitLab Sync (milestones → TIME_PERIOD/SPRINT, issues → TASK_EFFORT)
    └──requires──> Role mapping from issue labels/assignee → ROLE_TYPE
                       └──requires──> ROLE_TYPE catalog seeded (5 roles)

Capacity Matrix (people × sprints, load %, red/yellow/gray)
    └──requires──> Net Capacity Engine (standard - absences - assigned)
                       └──requires──> Absence Management (PARTY_ABSENCE + date-range overlap)
                       └──requires──> TIME_PERIOD definitions (from GitLab sync or manual)
    └──requires──> ASIGNACION_SPRINT_RECURSO (time-bound role/assignment records)

Drag-and-Drop Allocation
    └──requires──> Capacity Matrix (rendering target)
    └──requires──> ASIGNACION_SPRINT_RECURSO (write target for new assignments)

Top-Down Demand Declaration (DEMANDA_CARGA_SPRINT)
    └──requires──> ROLE_TYPE catalog
    └──requires──> Project/Sprint structure (from GitLab sync)

Reconciliation View (Demand vs. Σ TASK_EFFORT.estimated_hours)
    └──requires──> Top-Down Demand Declaration
    └──requires──> GitLab Sync (TASK_EFFORT populated from issues)

±10% Reconciliation Gate (blocks sprint "Iniciado" transition)
    └──requires──> Reconciliation View
    └──requires──> Sprint state machine (status field + transition rules)

Sprint Carry-Over (estimated - actual → next sprint TASK_EFFORT)
    └──requires──> GitLab Sync (actual_hours from /estimate time-tracking, if available)
    └──requires──> Absence Management (to flag "Capacidad Bloqueada" for absent assignees in next sprint)
    └──requires──> TIME_PERIOD sequencing (knowing "next sprint" per project)

Shared Resource Pool / Cross-Team Matrix
    └──requires──> Capacity Matrix
    └──requires──> ASIGNACION_SPRINT_RECURSO spanning multiple projects per person

Role History (ASIGNACION_SPRINT_RECURSO time-bound roles) ──enhances──> Reconciliation View, Carry-Over, Reporting
    (enables accurate historical role attribution without rewriting PARTY_ROLE)

Permissive Absence Warning (red, non-blocking) ──enhances──> Drag-and-Drop Allocation
    (does not gate save; purely a visual signal layered on the matrix)
```

### Dependency Notes

- **Capacity Matrix requires Net Capacity Engine, which requires Absence Management:** the matrix's headline number (net capacity per person per sprint) cannot be computed without absence data first being modeled and queryable by date-range overlap with `TIME_PERIOD`. This places absence management *before or alongside* the matrix in any phased build, not after.
- **Reconciliation Gate requires Reconciliation View, which requires GitLab Sync populating `TASK_EFFORT`:** the gate is a thin validation layer on top of a comparison that itself depends on real task-estimate data flowing from GitLab. Building the gate before GitLab sync is feasible only with manually-entered task estimates as a stopgap — likely not worth the throwaway effort.
- **Carry-Over requires GitLab Sync for `actual_hours`:** if GitLab's `/estimate`/time-tracking doesn't reliably surface "actual hours worked" per issue (this needs verification against GitLab's actual time-tracking API — `/spend` vs `/estimate`), carry-over math (`estimated - actual`) may need to fall back to estimated-only, or require manual actuals entry. **This is a phase-specific research flag.**
- **Shared Resource Pool conflicts with naive per-project matrices:** if the matrix is built scoped to a single project first, retrofitting cross-project aggregation later requires recomputing load% across all of a person's assignments — better to design the data queries cross-project from the start even if the UI initially renders one project at a time.
- **Role History (`ASIGNACION_SPRINT_RECURSO`) enhances but does not block** the matrix — a simpler v1 could default operational role = structural `PARTY_ROLE` and layer time-bound overrides later. However, since the PRD treats this as core, it should be in the data model from day one to avoid a painful migration.
- **Drag-and-Drop and Permissive Absence Warning are UI-layer concerns** that can be sequenced after the underlying read/write APIs for `ASIGNACION_SPRINT_RECURSO` and `PARTY_ABSENCE` exist — the interaction can start as a simpler form/modal and be upgraded to drag-and-drop without changing the data layer.

## MVP Definition

### Launch With (v1)

Per PROJECT.md, all of these are already committed "Active" requirements — but within v1, sequencing matters:

- [ ] GitLab sync: milestones → `TIME_PERIOD`/SPRINT — foundational, everything else depends on real sprint data
- [ ] GitLab sync: issues → `TASK_EFFORT` with `estimated_hours` and role mapping — foundational for both the matrix and reconciliation
- [ ] Absence management (`PARTY_ABSENCE`) — required before net capacity can be computed correctly
- [ ] Net capacity engine — the core calculation underpinning the matrix's value
- [ ] Resource allocation matrix with red/yellow/gray indicators — the core value proposition (visible, real-time over-allocation)
- [ ] Drag-and-drop allocation — primary interaction for the matrix to be usable, not just a report
- [ ] Shared resource pool / cross-project view — without this, over-allocation across teams (the actual crisis pattern) is invisible
- [ ] Top-down demand declaration (`DEMANDA_CARGA_SPRINT`) — required input for reconciliation
- [ ] Reconciliation view (demand vs. task-estimate sums) — the "auditor" function that's central to the org's planning discipline
- [ ] ±10% reconciliation gate — the governance control the org specifically asked for
- [ ] Role history (`ASIGNACION_SPRINT_RECURSO`) — must be in the data model from day one to avoid migration pain, even if the UI for overriding roles is simple initially
- [ ] Carry-over automation — confirmed core, not deferrable per Key Decisions

### Add After Validation (v1.x)

- [ ] Richer carry-over UX (suggesting reassignment targets when "Capacidad Bloqueada" triggers, rather than just flagging) — add once basic carry-over flagging is validated as useful
- [ ] Advanced filtering/saved views on the matrix (by team, role, project combinations) — add once real usage reveals which filter combinations matter
- [ ] Notifications (e.g., email/Slack when reconciliation gate blocks a sprint, or when someone becomes over-allocated) — add once the matrix itself proves the core loop works; notification fatigue is a real risk if added too early
- [ ] Historical reporting/trend views (utilization over time, deviation trends across sprints) — valuable but not needed to validate the day-to-day allocation workflow

### Future Consideration (v2+)

- [ ] Cost/rate tracking and financial control module (`PARTY_RATE`, budget projections) — explicitly excluded; revisit only if org changes its v1 decision
- [ ] Two-way GitLab sync — defer until import-only sync is proven reliable and a concrete write-back need is identified
- [ ] Skills/competency-based search beyond the 5-role catalog — defer until role-based allocation proves insufficient
- [ ] Absence approval workflows — defer; current permissive model is sufficient until org reports a need for gating
- [ ] Scenario planning / what-if sandboxes — strategic-planning feature, out of scope for an operational visibility tool
- [ ] Mobile app — explicitly out of scope; responsive web is sufficient

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| GitLab sync (milestones + issues) | HIGH | HIGH | P1 |
| Absence management + net capacity engine | HIGH | MEDIUM | P1 |
| Capacity matrix with red/yellow/gray | HIGH | MEDIUM | P1 |
| Drag-and-drop allocation | HIGH | HIGH | P1 |
| Shared resource pool / cross-team matrix | HIGH | MEDIUM | P1 |
| Top-down demand declaration | HIGH | LOW-MEDIUM | P1 |
| Reconciliation view (demand vs. estimates) | HIGH | MEDIUM | P1 |
| ±10% reconciliation gate | HIGH | MEDIUM | P1 |
| Role history (`ASIGNACION_SPRINT_RECURSO`) | MEDIUM | MEDIUM | P1 (data model), P2 (UI override) |
| Carry-over automation | HIGH | HIGH | P1 |
| Permissive absence warning (red, non-blocking) | MEDIUM | LOW | P1 |
| Advanced filters/saved views | MEDIUM | LOW-MEDIUM | P2 |
| Notifications (gate blocked, over-allocation alerts) | MEDIUM | MEDIUM | P2 |
| Historical reporting/trend views | MEDIUM | MEDIUM | P2 |
| Cost/rate tracking | LOW (excluded) | HIGH | P3 (deferred indefinitely) |
| Two-way GitLab sync | LOW | HIGH | P3 |
| Scenario planning | LOW | HIGH | P3 |

**Priority key:**
- P1: Must have for launch (matches PROJECT.md "Active" requirements)
- P2: Should have, add when possible
- P3: Nice to have, future consideration (mostly anti-features for this project)

## Competitor Feature Analysis

| Feature | Float | Resource Guru | Runn / Mosaic | Our Approach |
|---------|-------|----------------|----------------|--------------|
| Capacity matrix / heatmap | Color-coded drag-and-drop allocations, hour/% views | Heatmaps for over/under-utilization, color-coded by activity | Allocations matrix by capability, "bench" view of free people | Same visual language (red/yellow/gray) but driven by net-capacity formula incorporating GitLab-sourced task effort, not manually entered allocations |
| Absence/leave management | Time off integrated into scheduling | Clear leave management; part-time, vacations, sick days reflected | Time-off tracked in capacity calc | `PARTY_ABSENCE` with date ranges + partial-day hours; permissive conflict warnings (not auto-block, unlike some clash-management features) |
| Task/project source of truth | Native task creation in-app | Native project/booking creation | Native project setup | GitLab is system of record — sprints from milestones, tasks from issues + `/estimate`; platform never originates task data |
| Demand vs. estimate reconciliation | Not a standard feature | Not a standard feature | Mosaic supports top-down/bottom-up *budgeting*, but not a hard estimate-vs-demand gate | Custom: `DEMANDA_CARGA_SPRINT` vs Σ `TASK_EFFORT.estimated_hours` per role, with ±10% blocking gate on sprint start — this is the project's differentiator |
| Carry-over of unfinished work | Manual re-scheduling | Manual re-scheduling | Not automated as "remaining effort → next period" | Automated: freeze `actual_hours`, migrate `estimated - actual` to next sprint's `TASK_EFFORT`, flag "Capacidad Bloqueada" if assignee absent |
| Shared resource pool across projects | Yes (core to multi-project agencies) | Yes (clash management across bookings) | Yes (allocations matrix by capability) | Yes — ~60 people across 8 teams, single unified matrix; no per-team data silos |
| Role-based planning | Limited (mostly person-based) | Limited | Capability/role-based allocations matrix | Central: `ROLE_TYPE` catalog (5 roles) drives both demand declaration and reconciliation |
| Cost/rate tracking | Yes (billable rates, cost vs revenue) | Yes | Yes (core to Mosaic) | Explicitly excluded from v1 |

## Sources

- [Resource Guru vs Float: 2025 comparison](https://resourceguruapp.com/blog/software-reviews/resource-guru-vs-float) — MEDIUM confidence, vendor-adjacent comparison site
- [Runn vs Float: Compare the Best in Resource & Capacity Planning](https://www.runn.io/blog/runn-vs-float) — MEDIUM confidence, vendor blog
- [7 capacity planning tools and software compared](https://www.float.com/resources/capacity-planning-software) — MEDIUM confidence, vendor blog
- [Ultimate Guide To Resource Capacity Planning - Kelloo](https://www.kelloo.com/ultimate-guide-to-resource-capacity-planning/) — MEDIUM confidence, vendor guide, confirms net-capacity formula pattern (contracted hours - absences - overheads)
- [Resource capacity planning: 2026 guide - Resource Guru](https://resourceguruapp.com/blog/resource-management/resource-capacity-planning-guide) — MEDIUM confidence
- [Resource scheduling software built for flexibility - Resource Guru](https://resourceguruapp.com/features/resource-scheduling-software) — MEDIUM confidence, confirms heatmap + drag-and-drop pattern
- [GitLab Project Management: Features, Agile Workflows](https://everhour.com/blog/gitlab-project-management/) — MEDIUM confidence, confirms milestones-as-sprints pattern
- [Milestones project management guidelines - GitLab Handbook](https://handbook.gitlab.com/handbook/marketing/project-management-guidelines/milestones/) — HIGH confidence, official GitLab source
- [3 strategies to deal with Sprint carry over work - ScrumMastered](https://scrummastered.com/blog/3-strategies-to-deal-with-sprint-carry-over/) — LOW-MEDIUM confidence, community blog, confirms carry-over is typically manual in standard Scrum tooling (supports differentiator claim)
- [What is Resource Forecasting? - Mosaic](https://www.mosaicapp.com/glossary/resource-forecasting) — MEDIUM confidence, vendor glossary
- [Resource Pool - Roles - Meisterplan Help Center](https://help.meisterplan.com/hc/en-us/articles/115003798153-Resource-Pool-Roles) — MEDIUM confidence, official vendor docs, confirms role-based shared pool pattern
- `.planning/PROJECT.md` and `reqspecs/PRD.md` (internal) — HIGH confidence for project-specific requirements, business rules, and data model decisions

---
*Feature research for: Resource Capacity Planning Platform (internal Scrum/GitLab-integrated)*
*Researched: 2026-06-14*
