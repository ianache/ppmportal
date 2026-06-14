# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository currently contains only the specification (`reqspecs/PRD.md`, the consolidated spec, and
`reqspecs/PRD_v1.md`, the raw design conversation it was distilled from). **No application code exists yet.**
There are no build, lint, or test commands to run. When implementation begins, this file should be updated with
the actual commands for each monorepo package described below.

Read `reqspecs/PRD.md` before starting any implementation work — it is the source of truth for the data model,
business rules, and architecture. `reqspecs/PRD_v1.md` is historical context only; prefer `PRD.md` when the two
disagree.

## What this platform is

A **Resource Capacity Planning** platform that combines Scrum sprint planning with top-down resource-hour demand
planning, so that sprint commitments are checked against real team capacity (accounting for absences/vacations)
and historical cost.

## Repository organization (monorepo)

The solution is planned as a monorepo with these components:

1. **portal-shell** — Host/Shell for Vue 3 Micro Frontends. Owns global navigation, Keycloak auth integration,
   and injects the shared Pinia instance and the NH feature-flag SDK into the remotes.
2. **micro-sprint-planning** — Micro frontend for sprint backlog/planning: task breakdown with effort estimation
   per role, and the top-down vs. bottom-up deviation reconciliation view. Lazy-loaded via Module Federation at
   `/sprints`.
3. **micro-resource-allocation** — Micro frontend for the weekly resource allocation matrix, over-allocation
   alerts, shared resource pools, and the absence/vacation calendar. Lazy-loaded via Module Federation at
   `/recursos`.
4. **micro-financial-control** — Micro frontend for historical hourly cost rates, budget projections, and ROI.
   Its entire bundle is gated by a feature flag — if disabled, the Shell does not even download it.
5. **bff-api-gateway** — Node.js (Express/NestJS) Backend-for-Frontend. Single point of contact for the frontend.
6. **ppm-backend** — Python/FastAPI microservice containing the core business logic and data persistence.

Frontends use **Vue 3 (Composition API) + Pinia**, federated via **Vite + `@originjs/vite-plugin-federation`**,
with `vue`/`pinia`/`vue-router` marked as `shared` to avoid duplication.

## Architecture (high level)

```
Vue 3 Micro Frontends (portal-shell + 3 remotes)
        |  HTTP + secure cookies
BFF / API Gateway (Node.js)  <-- session storage, request orchestration/aggregation
        |  Authorization: Bearer <JWT>            <-> Redis (feature flags, catalog cache)
   ppm-backend (FastAPI)  <-- business logic, availability/capacity engine
        |  SQLAlchemy (async)
   MySQL 5.6+/8.0 (InnoDB)
```

- **Auth**: Authorization Code Flow + PKCE via **Keycloak**, fully handled by the BFF. Tokens (Access/Refresh)
  never reach the browser — the BFF holds them in an `HTTP-Only`, `Secure`, `SameSite=Strict` session cookie and
  forwards `Authorization: Bearer <JWT>` to FastAPI. FastAPI validates JWTs locally via Keycloak's JWKS endpoint
  (no DB round-trip per request).
- **Caching (Redis)**, cache-aside / lazy-loading:
  - Static catalogs (`ROLE_TYPE`, `REASON_TYPE`, `ORGANIZATION` structure): TTL ~24h.
  - Computed capacity/availability matrices per sprint: TTL ~15–30 min, **plus event-driven invalidation** — any
    mutating endpoint (absence change, new assignment, etc.) must delete the affected
    `capacidad:sprint:{sprint_id}:party:{party_id}` key(s) before returning `200`.
  - Feature flags from the NH/backoffice SDK are mirrored into Redis and injected into the initial Pinia payload
    so flag checks in the UI are zero-latency.
- **MySQL version sensitivity**: if deployed on 5.6 (no CTEs/window functions), the multi-week
  availability/deviation calculations must be done in FastAPI/Python rather than SQL; on 8.0, prefer CTEs/window
  functions. Always index FKs and date range columns (`from_date`, `thru_date`, `start_datetime`, `end_datetime`)
  used in availability lookups. Connections must use `utf8mb4`.

## Data model (UDM-based)

The model strictly separates a person's **immutable identity** from their **time-bound operational/financial
assignments**, so changing someone's role or rate today never rewrites historical reports.

- **`PARTY`** — base identity entity (UUID) for every actor.
- **`PERSON`** / **`ORGANIZATION`** — Joined-Table-Inheritance extensions of `PARTY` (their PK is also an FK to
  `PARTY.id`). `PERSON` holds only invariant personal data (name, institutional email) — never a hardcoded role.
- **`ROLE_TYPE`** — master catalog of roles (`Product Owner`, `Líder de Proyecto`, `Analista Funcional`,
  `Desarrollador`, `QA`, ...).
- **`PARTY_ROLE`** — fixed structural role assignment for a `PARTY` (e.g., this person *is* an Analista
  Funcional).
- **`PRODUCT_PROJECT`** — products/projects, each belonging to an `ORGANIZATION`, with `product_owner_id` /
  `project_leader_id` FKs into `PARTY` (business rule: must hold an appropriate structural role).
- **`TIME_PERIOD`** — master calendar-breaking catalog: `period_type` (`SEMANA`, `SPRINT`, `MES`), `start_date`,
  `end_date`, `working_hours_capacity` (e.g. 40h).
- **`DEMANDA_CARGA_SPRINT`** — top-down hour demand: *Project X + Sprint Y needs N hours of Role Z*, keyed by
  `requirement_id` + `role_type_id`.
- **`TASK_EFFORT`** — bottom-up technical effort: `task_id`, `sprint_id` (a `TIME_PERIOD` of type SPRINT),
  `party_id`, `estimated_hours`, `actual_hours`. A task can have multiple `TASK_EFFORT` rows if split across
  people or re-estimated mid-sprint.
- **`ASIGNACION_SPRINT_RECURSO`** — a person's time-bound participation: `party_id`, `sprint_id`, `project_id`,
  `role_type_id` (their **operational** role for this sprint, which may differ from their structural
  `PARTY_ROLE`), `horas_disponibles`.
- **`PARTY_RATE`** — historical hourly cost: `party_id`, `role_type_id`, `hourly_cost`, `currency`, `from_date`,
  `thru_date` (NULL = currently active). The same person can have different rates per operational role.
- **`PARTY_ABSENCE`** — absence/vacation records: `party_id`, `reason_type_id`, `start_datetime`, `end_datetime`,
  `is_full_day`, `hours_absent` (for partial absences). Cross-referenced against `TIME_PERIOD` to compute real
  capacity.

## Core business rules / formulas

These rules are the "why" behind most of the data model and must hold across the BFF/backend split:

- **Net capacity formula** (computed per resource, per sprint/week):
  `Capacidad Neta = Capacidad Estándar del Periodo - Σ(Horas de Ausencia) - Σ(Horas Asignadas Pre-existentes)`
  - Absences are matched to a `TIME_PERIOD` by date-range overlap, not by whole-period membership — a partial-week
    vacation reduces capacity proportionally.
- **Load percentage**: `(Horas asignadas / Capacidad disponible) x 100`. UI semantics: `>95%` = yellow (high
  load), `>110%` = red (critical overload), `capacity_available == 0` = gray (not assignable).
- **Top-down vs. bottom-up reconciliation**: `DEMANDA_CARGA_SPRINT` (macro, by PM) vs. `Σ TASK_EFFORT.estimated_hours`
  (micro, by tech team), joined on `requirement_id` + `role_type_id`. **Hard gate: a sprint cannot transition to
  "Iniciado" if any critical role has a deviation greater than ±10%** between demanded and planned hours.
- **Rate selection**: a `PARTY_RATE` row applies to a sprint's cost calculation when the sprint's date range falls
  within `[from_date, thru_date)` (or `thru_date IS NULL` for the currently active rate). Never retroactively
  recompute past sprints when a rate changes.
- **Carry-over at sprint close**: `actual_hours` is frozen on the closing sprint (preserves historical velocity).
  Remaining effort (`estimated_hours - actual_hours`) becomes a new `TASK_EFFORT` row on the next sprint, possibly
  reassigned to a different `party_id`. If the original resource is absent in the new sprint, flag the carried
  effort as "Capacidad Bloqueada" and suggest reassignment to someone with positive net capacity.
- **Resource search for demand fulfillment**: when filling a role's demanded hours, default to people whose
  *current structural role* (`PARTY_ROLE`) matches; optionally allow picking "anyone" and forcing an operational
  role for that sprint via `ASIGNACION_SPRINT_RECURSO.role_type_id`.

## Feature flagging (NH/backoffice SDK)

A proprietary JS SDK (`@tu-organizacion/nh-javascript-sdk`) is used both server-side (BFF, to gate routes/avoid
shipping gated bundles) and client-side (Pinia `useFeatureFlagsStore`, to gate UI sections — e.g. financial cost
views). Flags are mirrored into Redis from the NH/backoffice console and resolved once at session
handshake/hydration time, not per-render.

<!-- GSD:project-start source:PROJECT.md -->
## Project

**PPM — Resource Capacity Planning Platform**

An internal Resource Capacity Planning platform for an organization with ~60 people across 8 teams, who
currently run their Scrum process in GitLab. The platform syncs sprints (GitLab milestones) and tasks (GitLab
issues, with effort from GitLab's `/estimate` time tracking) on top of which Project/Product Managers declare
top-down hour demand by role per sprint. The system reconciles that demand against the bottom-up task estimates,
and gives Resource Managers a drag-and-drop weekly/sprint capacity matrix showing each person's real net
capacity (after absences and existing assignments) vs. their assigned load — surfacing over-allocation in real
time across all 8 teams' projects.

**Core Value:** A Resource Manager can see, at any moment, each person's real net capacity vs. assigned load per sprint across
all teams/projects — with red/yellow/gray over-allocation signals — so over-commitment is visible before it
becomes a crisis.

### Constraints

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
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Recommended Stack
### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Vue 3 | 3.5.x (3.6 in preview, not GA) | Frontend reactivity/UI framework for all micro-frontends + shell | 3.5 is current stable; Composition API is the framework-recommended default since the 3.x migration guide. Do not target 3.6 yet — it's a preview ("Vapor Mode" reactivity rewrite), not production-ready as of mid-2026. |
| Vite | 7.3.x (security patches also backported to 6.4.x) | Build tool / dev server for shell + all remotes | Vite 7 is current stable (Dec 2025). If any federation plugin you pick lags behind Vite 7, pin to Vite 6.4.x (still patched) rather than fighting plugin compatibility — do NOT use Vite 5 or earlier for a greenfield 2026 project. |
| Pinia | 2.x (3.x if Vue 3.5+ only) | State management, shared across shell + remotes via Module Federation `shared` | De facto standard for Vue 3 (Vuex is legacy/maintenance-only). Confirmed in PRD architecture — correct choice. |
| @originjs/vite-plugin-federation | 1.4.x (latest 1.x) | Module Federation for Vue 3 micro-frontends (shell + `micro-sprint-planning` + `micro-resource-allocation`) | **See "What NOT to Use" and risk flag below — this is the highest-risk piece of the stack.** It is the most battle-tested Vite federation plugin and works for this use case, but has known issues with shared-dependency duplication, dev-mode 504 errors, and infinite-reload loops when `singleton: true` is misconfigured. Budget extra time in the phase that sets up the shell/remote scaffolding. |
| Node.js | 22.x LTS | BFF runtime | Current Active LTS in 2026 (20.x enters maintenance). Use 22.x for new projects to get the longest support runway. |
| Express | 4.x (or 5.x if stable in your toolchain) | BFF web framework | PRD proposes Express/NestJS. For a BFF whose job is auth-session-proxy + asset routing for Module Federation `remoteEntry.js` files + thin caching layer, Express (or Fastify) kept thin is the right call — NestJS is justified only if the BFF grows significant independent business logic. See rationale below. |
| FastAPI | 0.12x.x (0.126+ as of Dec 2025) | Core backend API, business logic, UDM persistence | Current stable. FastAPI 0.126 dropped Pydantic v1 support entirely — pin `pydantic>=2.7`. This is a clean break from older tutorials still showing Pydantic v1 syntax (`.dict()`, `class Config`, etc.) — make sure any generated code uses v2 syntax (`.model_dump()`, `model_config`). |
| Pydantic | 2.7+ (2.x latest) | Data validation, request/response schemas | Required by current FastAPI. Rust-core `pydantic-core` gives 5-50x validation speedup vs v1 — relevant for the capacity-matrix endpoints that may serialize large nested structures (60 people x 8 teams x multiple sprints). |
| SQLAlchemy | 2.0.x (latest 2.0 line) | ORM core, used directly or via SQLModel | 2.0 is the modern API (typed `Mapped[...]`, async-first). Do not write new code against the 1.x "legacy" query API. |
| SQLModel | 0.0.2x (latest, e.g. 0.0.24+) | Pydantic+SQLAlchemy unified models for UDM entities | Created by the FastAPI author specifically to avoid duplicating Pydantic schema + SQLAlchemy model for every entity (PARTY, PERSON, TASK_EFFORT, etc.). Given the UDM has ~10 closely related entities with Joined Table Inheritance, SQLModel reduces boilerplate significantly. **Caveat (see Pitfalls/risk below):** SQLModel's relationship/inheritance ergonomics are less mature than raw SQLAlchemy for Joined Table Inheritance — validate this specific pattern early (Phase 1 spike) before committing all UDM models to SQLModel. |
| Alembic | 1.18.x (latest) | Schema migrations | Current stable, fully supports SQLAlchemy 2.0 typed models and has an async template. Mandatory for an evolving UDM schema — confirmed correct in PRD. |
| MySQL | 8.0.x (latest 8.0 point release; consider MySQL 8.4 LTS if infra allows) | Primary relational datastore | PRD already flags 8.0 as strongly preferred over 5.6 for CTEs/window functions needed by the capacity-matrix queries (multi-week availability rollups). **Recommendation: push hard for 8.0 minimum — do not build the v1 capacity engine assuming 5.6.** If 8.0 is confirmed available, this removes an entire class of "compute in Python instead of SQL" workarounds the PRD describes as a fallback. |
| Redis | 7.x | Caching (catalogs, capacity-matrix snapshots, feature-flag state), session-adjunct store | Standard choice, correct in PRD. Use for: (1) BFF session/feature-flag cache, (2) FastAPI cache-aside for capacity matrix and catalogs (ROLE_TYPE, REASON_TYPE), with event-based invalidation on PARTY_ABSENCE / TASK_EFFORT writes as the PRD describes. |
| Keycloak | Match org's existing deployed version (24.x+ recommended) | SSO / IdP | Already deployed per project context — use as-is. Authorization Code + PKCE via BFF is correct and current best practice (no implicit flow, no tokens in browser). |
### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `python-gitlab` | 8.4.x (latest) | GitLab REST API client from FastAPI/Python worker for milestone + issue + time-tracking sync | **Primary recommendation for the GitLab sync job.** Use the REST client (`gl.projects.get(id).milestones.list()`, `issue.attributes['time_stats']`) — it is mature, actively maintained (releases as recently as May 2026), handles pagination, retries, and rate-limiting natively. Access `time_stats.time_estimate` / `time_stats.total_time_spent` for the `/estimate` data feeding `TASK_EFFORT.estimated_hours`. |
| `python-gitlab` GraphQL client (same package) | bundled in 8.4.x | Optional — bulk/nested queries (e.g., milestone + all issues + time stats in one round trip) | The bundled GraphQL client is explicitly marked **experimental**: no pagination, no rate-limit handling, no complex retries. Use REST for the production sync job; only reach for GraphQL opportunistically for one-off exploratory queries or to reduce request count for very large milestones, and wrap it with your own pagination/retry logic if you do. |
| `httpx` | 0.27+ | Underlying async HTTP client if you build a custom thin GitLab client instead of python-gitlab | Only if python-gitlab's sync-only REST client becomes a bottleneck for an async FastAPI worker — `python-gitlab` is sync (uses `requests`); for an async ingestion pipeline either run it in a thread pool (`run_in_threadpool` / Celery worker) or write a minimal async client with `httpx` for just the milestones+issues+time_stats endpoints. **Recommendation: start with sync python-gitlab in a background task/worker (not in the request path) — don't prematurely build an async GitLab client.** |
| `PyJWT` (with `PyJWKClient`) | 2.9+ | Local JWT validation against Keycloak JWKS in FastAPI | **Use this, not `python-jose`.** `python-jose` is effectively abandoned (no updates since 2021, CVE-2024-33663 algorithm-confusion vuln, broken on Python ≥3.10 in some paths) — yet it's still what many FastAPI tutorials show. `PyJWKClient` fetches and caches Keycloak's JWKS endpoint keys (1hr cache, auto key-rotation refresh) and validates signatures locally with zero per-request round-trip to Keycloak. |
| `python-keycloak` | latest (4.x) | Optional — admin-API operations (e.g., looking up Keycloak user/group metadata to map to PARTY/PERSON), NOT for per-request token validation | Use only if you need to call Keycloak's admin REST API (e.g., syncing user lists into PARTY/PERSON). For request-time JWT validation, PyJWT+JWKS is lighter and avoids a heavier dependency. |
| `openid-client` (Node) | 5.x / 6.x | OIDC Authorization Code + PKCE flow handling in the BFF | The standard, spec-certified OpenID Connect relying-party library for Node — handles PKCE, token exchange, refresh, discovery against Keycloak's `.well-known` endpoint. Pair with `express-session` + a Redis session store (`connect-redis`) for the HTTP-only cookie session described in the PRD. |
| `connect-redis` + `express-session` | latest | Server-side session storage for BFF (stores Keycloak tokens, never sent to browser) | Implements exactly the "session_id cookie, tokens stay server-side" pattern from the PRD. Redis-backed sessions also let you scale the BFF horizontally (multiple Node instances sharing session state). |
| `redis` (Python, `redis.asyncio`) | 5.x | Async Redis client in FastAPI | `aioredis` is deprecated/merged into `redis-py` — do not add `aioredis` as a separate dependency. `redis.asyncio` (built into `redis-py` ≥4.2) is the current async API. |
| `node-redis` (`redis` npm package) | 4.x | Redis client in the Node BFF | Redis now recommends `node-redis` over `ioredis` for new projects (ioredis is in maintenance mode per Redis's official migration docs), though `ioredis` remains widely used and is fine if your team has existing familiarity. For a greenfield BFF, `node-redis` v4 (promise-based, TypeScript-first) is the more future-proof pick. |
| `pymysql` + `cryptography` | latest | MySQL driver for SQLAlchemy | `cryptography` package is required alongside `pymysql` to support MySQL 8's default `caching_sha2_password` auth plugin — a common "works on 5.7, breaks on 8.0" gotcha if omitted. |
| `celery` or `arq` (or FastAPI `BackgroundTasks` for v1 simplicity) | latest | Scheduled/async GitLab sync jobs | The GitLab milestone+issue+time-tracking import should run as a periodic background job, not inline with user requests. For v1 simplicity with the existing Redis dependency, `arq` (Redis-based, asyncio-native, lightweight) is a good fit; `celery` if the org already has Celery infrastructure. Avoid building this sync as a synchronous API call triggered by the frontend. |
| `Vuetify` or `PrimeVue` (or Tailwind + headless components) | latest 3.x-compatible | UI component library for the capacity matrix / drag-and-drop grid | PRD mentions Vuetify/Tailwind as options. For a drag-and-drop weekly capacity matrix, pair whichever component library you choose with a dedicated drag-and-drop library (see below) — general UI kits don't provide grid drag-and-drop out of the box. |
| `vue-draggable-plus` (or `@formkit/drag-and-drop`) | latest | Drag-and-drop interactions for the resource allocation matrix | `vuedraggable` (Sortable.js Vue 2 wrapper) is EOL for Vue 3 — use `vue-draggable-plus` (actively maintained Vue 3 port of SortableJS) or `@formkit/drag-and-drop` (framework-agnostic, smaller, actively maintained in 2025-2026). Verify against your actual matrix interaction design (cell-to-cell drag vs. card reordering) before locking this in — flag for phase-specific research. |
### Development Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| `uv` or `poetry` | Python dependency management for FastAPI backend | `uv` has become the fast, modern standard for Python project/dependency management in 2025-2026; `poetry` remains a safe, well-understood alternative. Either is fine — avoid bare `pip` + `requirements.txt` for a greenfield project of this size. |
| `pnpm` | Node package manager for BFF + all Vue micro-frontends | Workspace support is ideal for a multi-package repo (shell + 2 remotes + BFF), with efficient disk usage via content-addressable store — important when 3+ Vue apps share `vue`/`pinia`/`vue-router` as Module Federation `shared` deps. |
| `ruff` | Python linting + formatting (replaces flake8/black/isort) | Standard 2025-2026 choice — single fast tool, used widely in FastAPI projects. |
| `ESLint` + `Prettier` (flat config) | JS/TS linting for Vue/Node | Use ESLint flat config format (`eslint.config.js`) — the old `.eslintrc` format is deprecated as of ESLint 9. |
| Docker Compose | Local dev orchestration (MySQL, Redis, Keycloak, BFF, FastAPI, 3x Vite dev servers) | Given the number of moving pieces (shell + 2 remotes + BFF + FastAPI + MySQL + Redis + Keycloak), a docker-compose dev environment from day one avoids "works on my machine" drift across the team. |
## Installation
# Python backend (FastAPI core)
# Node BFF
# Vue micro-frontends (shell + each remote)
# Drag-and-drop for resource allocation matrix
## Alternatives Considered
| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|--------------------------|
| `@originjs/vite-plugin-federation` | `@module-federation/vite` | Use if you're willing to adopt the broader `@module-federation/*` runtime ecosystem (runtime plugins, manifest-based loading, better resilience tooling) and can tolerate being on a less battle-tested-with-Vue path. Re-evaluate at project start — this space is moving fast and `@module-federation/vite` may have matured further by implementation time. |
| `@originjs/vite-plugin-federation` | Single Vue app with route-based code-splitting (no Module Federation) | If, after a Phase 0 spike, Module Federation's shared-dependency complexity proves too costly for a 2-remote setup, a monolithic SPA with lazy-loaded route chunks delivers ~80% of the "independent deploy" benefit with none of the federation runtime risk. Given Keycloak+NH SDK are "already deployed and usable from day one" and the org wants MFE from v1, this is a fallback only if Phase 0 spike fails — flag for phase-specific research. |
| SQLModel for all UDM entities | Raw SQLAlchemy 2.0 declarative models + separate Pydantic schemas | If the Joined Table Inheritance pattern (PARTY → PERSON/ORGANIZATION) proves awkward in SQLModel during a Phase 1 spike, fall back to raw SQLAlchemy for the inheritance hierarchy specifically, keeping SQLModel for simpler flat entities (TASK_EFFORT, PARTY_ABSENCE, DEMANDA_CARGA_SPRINT). Mixing is fine — SQLModel models ARE SQLAlchemy models. |
| Express (thin) for BFF | NestJS | If the BFF is expected to grow substantial independent business logic beyond auth-proxy/session/asset-routing (e.g., complex feature-flag rule evaluation, multi-service orchestration across more than 2 backends), NestJS's structure (DI, modules, guards) pays off. For the scope described (Keycloak session + NH SDK + Module Federation asset proxy + thin pass-through to FastAPI), Express stays simpler. |
| python-gitlab REST client | Direct `httpx` calls to GitLab REST/GraphQL | If you need very specific GraphQL queries (e.g., one query fetching a milestone + all its issues + time_stats + assignee in a single round trip for performance) and are willing to own pagination/retry logic yourself. Start with python-gitlab REST; revisit only if sync performance against GitLab's rate limits becomes a measured problem. |
| `node-redis` (BFF) | `ioredis` | If the team already has ioredis expertise/existing code, or needs Redis Cluster support that node-redis historically lagged on. Both are acceptable; this is a low-stakes choice. |
| MySQL 8.0 | MySQL 5.6/5.7 compatibility mode | Only if organizational infrastructure absolutely cannot provide 8.0 — in that case, follow the PRD's fallback of computing multi-week availability rollups in FastAPI/Python instead of SQL CTEs/window functions, and avoid `DATETIME` fractional-second precision assumptions below 5.6.4. |
## What NOT to Use
| Avoid | Why | Use Instead |
|-------|-----|--------------|
| `python-jose` for JWT/JWKS validation | Unmaintained since 2021, CVE-2024-33663 (algorithm confusion), broken dependency chain on modern Python — yet still the library shown in FastAPI's own older security tutorial | `PyJWT` with `PyJWKClient` for local JWKS validation |
| Pydantic v1 syntax/idioms (`.dict()`, `class Config:`, `parse_obj`) | FastAPI 0.126+ dropped Pydantic v1 entirely; v1 patterns will not work and AI-generated code/tutorials frequently default to v1 syntax from training data | Pydantic v2 syntax (`.model_dump()`, `model_config = ConfigDict(...)`, `model_validate()`) |
| `aioredis` (standalone package) | Deprecated and merged into `redis-py` as of `redis>=4.2` — installing it separately creates a dead/conflicting dependency | `redis.asyncio` (built into `redis-py`) |
| `vuedraggable` (Vue 2 / Sortable.js wrapper) | EOL for Vue 3, relies on Vue 2 reactivity internals | `vue-draggable-plus` or `@formkit/drag-and-drop` |
| Vuex | Superseded by Pinia; Vue core team has recommended Pinia as the default store since early Vue 3 era | Pinia (already correctly chosen in PRD) |
| ESLint `.eslintrc*` legacy config format | Deprecated as of ESLint 9 (still works with a compat shim, but new projects should not start here) | ESLint flat config (`eslint.config.js`) |
| Building the GitLab sync as a synchronous request-time API call | GitLab API calls for 8 teams' milestones+issues+time_stats will be slow and rate-limit-sensitive; doing this inline with a user's HTTP request creates timeouts and a poor UX | Background job (Celery/arq) on a schedule (e.g., every N minutes) or triggered async, writing into the platform's own tables, which the API then reads from |
| python-gitlab's GraphQL client as the primary sync mechanism | Explicitly marked experimental by the maintainers — no pagination, no rate-limit handling, no complex retry support | python-gitlab's REST client (`milestones.list()`, `issues.list()`, `issue.attributes['time_stats']`), which is mature and handles pagination/retries natively |
| Vue 3.6 (Vapor Mode) for v1 | Still in preview/non-GA as of mid-2026 — using a non-stable reactivity rewrite for a business-critical internal tool is an unnecessary risk | Vue 3.5.x stable |
## Stack Patterns by Variant
- Pin Vite to 6.4.x (still receiving security patches) where plugin compatibility is more proven, rather than fighting Vite 7 + federation plugin edge cases
- Because: the org's priority is a working internal tool, not bleeding-edge tooling — a one-minor-version-older but stable combination is preferable
- Add explicit backoff/retry tuning to python-gitlab's session config and consider increasing the sync interval (e.g., hourly instead of every 5 minutes) for the 8-teams-wide milestone+issue+time_stats pull
- Because: 8 teams x multiple projects x milestones x issues can multiply into hundreds of API calls per sync cycle
- Build the multi-week net-capacity calculation (`Capacidad Neta = Capacidad Estándar - Σ Ausencias - Σ Asignadas`) as SQL using CTEs/window functions for the `PROJECT_CAPACITY_MATRIX` view
- Because: pushes aggregation to the database, keeps FastAPI stateless/lightweight, and avoids loading large datasets into Python memory for in-app computation
- Compute the multi-week availability/deviation rollups in FastAPI (Python) using simple per-period queries + in-memory aggregation
- Because: 5.6/5.7 lacks CTEs and window functions; pushing this logic to SQL would require unmaintainable nested subqueries
## Version Compatibility
| Package A | Compatible With | Notes |
|-----------|------------------|-------|
| `fastapi>=0.126` | `pydantic>=2.7` | Hard requirement — FastAPI 0.126 dropped Pydantic v1 support entirely. Verify any code-generation templates/snippets use v2 syntax. |
| `sqlmodel` (latest 0.0.2x) | `sqlalchemy 2.0.x` + `pydantic 2.x` | SQLModel sits on top of both; pin SQLAlchemy 2.0 explicitly to avoid SQLModel pulling in an older transitive SQLAlchemy. |
| `pymysql` | MySQL 8.0 `caching_sha2_password` | Requires the `cryptography` package installed alongside `pymysql`, or connections to MySQL 8.0 with default auth plugin will fail. |
| `@originjs/vite-plugin-federation` | Vite 5.x / early 6.x (verify against Vite 7 before committing) | This plugin's compatibility with Vite 7 should be explicitly verified in a Phase 0 spike before locking the Vite version — if incompatible, fall back to Vite 6.4.x (security-patched). |
| `python-gitlab 8.4.x` | GitLab API v4 (REST), GitLab 15+ self-managed or gitlab.com | Confirm the org's self-managed GitLab version supports the milestone/issue/time_stats fields used — `time_stats.time_estimate` and `total_time_spent` have been stable in the REST API for many versions, low risk. |
| `arq` | `redis>=4.2` (async) | Both rely on `redis.asyncio` — no separate `aioredis` needed. |
| `vue 3.5.x` | `pinia 2.x/3.x`, `vue-router 4.x`, `vite 7.x` | Standard current-generation Vue ecosystem combination; all actively co-maintained. |
## Sources
- [@originjs/vite-plugin-federation npm/GitHub](https://github.com/originjs/vite-plugin-federation) — MEDIUM confidence, status/maintenance and known issue patterns (issue trackers #446, #242, #643)
- [@module-federation/vite npm](https://www.npmjs.com/package/@module-federation/vite) — MEDIUM confidence, alternative federation tooling
- [FastAPI Release Notes / tiangolo.com](https://fastapi.tiangolo.com/release-notes/) — referenced via search; FastAPI 0.126 Pydantic v2-only requirement, MEDIUM-HIGH confidence (multiple sources agree)
- [FastAPI discussion #9587 on python-jose](https://github.com/fastapi/fastapi/discussions/9587) — HIGH confidence, confirms python-jose abandonment within FastAPI's own community
- [CVE-2024-33663 (python-jose)](https://www.sentinelone.com/vulnerability-database/cve-2024-33663/) — HIGH confidence, official CVE record
- [python-gitlab PyPI / GitHub / ReadTheDocs](https://python-gitlab.readthedocs.io/en/stable/) — HIGH confidence (official docs), version 8.4.0, GraphQL client marked experimental in official docs
- [GitLab Milestones API docs](https://docs.gitlab.com/api/milestones/) — HIGH confidence, official docs, `start_date`/`due_date` fields confirmed
- [GitLab Time Tracking docs](https://docs.gitlab.com/) — MEDIUM-HIGH confidence, `/estimate` quick action and `time_stats.time_estimate` API field
- [Redis node-redis migration docs](https://redis.io/docs/latest/develop/clients/nodejs/migration/) — HIGH confidence, official Redis docs recommending node-redis over ioredis for new projects
- [redis-py / redis.asyncio official docs](https://redis.io/docs/latest/integrate/redis-py/) — HIGH confidence, aioredis deprecation/merge confirmed
- [Alembic releases (GitHub)](https://github.com/sqlalchemy/alembic/releases) — MEDIUM confidence, version 1.18.x and SQLAlchemy 2.0 support
- [SQLModel release notes / PyPI](https://sqlmodel.tiangolo.com/release-notes/) — MEDIUM confidence, version 0.0.38 and Pydantic v2 support
- [Vite Releases](https://vite.dev/releases) — HIGH confidence, official docs, Vite 7.3 current stable, 6.4 security-patched
- [Vue School 2025 in review](https://vueschool.io/articles/news/vue-js-2025-in-review-and-a-peek-into-2026/) — MEDIUM confidence, Vue 3.5 stable / 3.6 preview status
- WebSearch (NestJS vs Express BFF 2025 comparisons, multiple sources) — MEDIUM confidence, general consensus that thin BFFs favor Express/Fastify over NestJS
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
