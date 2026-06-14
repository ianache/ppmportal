# Architecture Research

**Domain:** Internal Resource Capacity Planning platform (Scrum-integrated, GitLab-sourced)
**Researched:** 2026-06-14
**Confidence:** HIGH (architecture is largely locked by `reqspecs/PRD.md` and `PROJECT.md`; this document
verifies the locked choices against current ecosystem practice and resolves the open questions about
component boundaries, data flow, and build order)

## Standard Architecture

### System Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              BROWSER (Vue 3)                              │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                         portal-shell (Host)                         │  │
│  │  - Keycloak session bootstrap (via BFF)                              │  │
│  │  - NH/backoffice feature-flag SDK init                               │  │
│  │  - Global Pinia: useAuthStore, useFeatureFlagsStore                  │  │
│  │  - Layout (nav, routing), loads remoteEntry.js for each remote       │  │
│  └───────────────┬───────────────────────────────┬──────────────────────┘  │
│                  │ Module Federation remote        │ Module Federation     │
│                  ▼                                  ▼ remote                │
│  ┌──────────────────────────────┐   ┌─────────────────────────────────┐  │
│  │ micro-sprint-planning         │   │ micro-resource-allocation       │  │
│  │ - Sprint backlog / tasks      │   │ - Capacity matrix (drag/drop)   │  │
│  │ - Demand vs. task reconciliation│  │ - Absences, allocations         │  │
│  │ - Local Pinia store           │   │ - Local Pinia store              │  │
│  └────────────────┬───────────────┘   └─────────────┬───────────────────┘  │
└───────────────────┼─────────────────────────────────┼──────────────────────┘
                     │  HTTPS (cookie: session_id)     │
                     ▼                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                     BFF / API GATEWAY (Node.js, Express/NestJS)           │
│  - OAuth2 Authorization Code + PKCE w/ Keycloak                            │
│  - Session store (Redis): access/refresh tokens, never sent to browser    │
│  - Reverse proxy: /api/* → FastAPI (attaches Bearer token)                │
│  - Reverse proxy: /micros/* → remoteEntry.js bundles (asset serving)      │
│  - NH/backoffice SDK (server-side flag evaluation, Redis-cached)           │
│  - GitLab sync trigger endpoint (manual "Sync now") + scheduler            │
└───────────────────┬─────────────────────────────────┬──────────────────────┘
                     │ Bearer JWT (validated via JWKS)  │ enqueue/trigger
                     ▼                                  ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                     CORE BACKEND (FastAPI, Python)                        │
│  - Stateless REST API: /sprints, /tasks, /demand, /absences, /allocations  │
│  - GitLab Sync Service: pulls milestones + issues + /estimate via          │
│    python-gitlab, maps → TIME_PERIOD / TASK_EFFORT                         │
│  - Capacity Matrix Service: net capacity formula, reconciliation engine    │
│  - JWT validation (JWKS from Keycloak, cached at startup + on rotation)    │
│  - SQLAlchemy/SQLModel ORM, Alembic migrations                             │
└───────┬───────────────────────────────────┬──────────────────────────────┘
        │                                    │ cache-aside
        ▼                                    ▼
┌───────────────────────┐         ┌──────────────────────────┐
│   MySQL 5.6+/8.0       │         │        Redis              │
│  PARTY/PERSON/ORG       │◄───────│  - Catalogs (24h TTL)     │
│  TIME_PERIOD            │ write- │  - Capacity matrix         │
│  TASK_EFFORT            │ through│    (15-30 min TTL)         │
│  PARTY_ABSENCE          │ on     │  - GitLab sync job status   │
│  DEMANDA_CARGA_SPRINT   │ mutate │  - Feature flags (BFF)      │
│  ASIGNACION_SPRINT_REC. │        │  - BFF session store        │
└───────────────────────┘         └──────────────────────────┘
        ▲
        │ GitLab REST API (read-only, v1)
        │ python-gitlab client, scheduled + on-demand
┌───────┴───────────────────────────────────────────────────────────────────┐
│                              GitLab (system of record)                    │
│  Milestones (sprints) · Issues (tasks) · /estimate time tracking labels   │
└──────────────────────────────────────────────────────────────────────────┘
                                                          ┌───────────────┐
                                                          │  Keycloak      │
                                                          │  (org SSO)     │
                                                          └───────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|-------------------------|
| **portal-shell** | Auth bootstrap (delegates to BFF), global layout/nav, feature-flag init, global Pinia (`useAuthStore`, `useFeatureFlagsStore`), Module Federation host that loads remotes at runtime | Vue 3 + Vite + `@module-federation/vite` (or `@originjs/vite-plugin-federation`), Vue Router lazy-loading remote routes |
| **micro-sprint-planning** | Sprint backlog view, task creation with effort/role, demand declaration (`DEMANDA_CARGA_SPRINT`), demand-vs-task reconciliation dashboard, sprint "Iniciar" gate UI | Vue 3 remote, exposes route-level components, own local Pinia store for planning state |
| **micro-resource-allocation** | Capacity matrix (drag-and-drop), absence calendar, allocation CRUD, over-allocation indicators | Vue 3 remote, exposes route-level components, own local Pinia store for matrix/grid state |
| **BFF / API Gateway** | Single point of contact for the browser; owns the OAuth2/PKCE flow and session lifecycle; reverse-proxies API calls to FastAPI with Bearer token attached; serves/proxies `remoteEntry.js` bundles to avoid CORS sprawl; evaluates NH/backoffice flags server-side; hosts the GitLab sync **trigger** (cron + manual button) | Node.js (Express or NestJS) + `express-session`/`connect-redis` for session store, `ioredis` or `redis` client |
| **FastAPI core backend** | All business logic and persistence: UDM data model, capacity formula, reconciliation engine, carry-over logic, **GitLab sync execution** (the actual import job), Redis cache-aside for computed views | FastAPI + SQLAlchemy/SQLModel + Alembic, `python-gitlab` client, JWT validation via JWKS (`python-jose` / `PyJWT`) |
| **MySQL** | System of record for all UDM entities (PARTY family, TIME_PERIOD, TASK_EFFORT, PARTY_ABSENCE, DEMANDA_CARGA_SPRINT, ASIGNACION_SPRINT_RECURSO) | MySQL 8.0 preferred (5.6 compatible if forced); InnoDB, indexed FKs and date ranges |
| **Redis** | Cache-aside for computed/aggregated reads (capacity matrix, catalogs), BFF session store, feature-flag cache, GitLab sync job status/lock | Single Redis instance, separate logical DB indices or key prefixes per concern |
| **Keycloak** | Identity provider; issues JWTs via Authorization Code + PKCE to the BFF | Existing org infrastructure — integration only, no new deployment |
| **GitLab** | System of record for sprints (milestones) and tasks (issues + `/estimate`); read-only source for this platform in v1 | REST API v4, accessed via `python-gitlab` from FastAPI |

## Recommended Project Structure

```
ppm/
├── portal-shell/                  # Vue 3 host application
│   ├── src/
│   │   ├── stores/                # useAuthStore, useFeatureFlagsStore (global Pinia)
│   │   ├── router/                # routes that lazy-import remote modules
│   │   ├── layouts/                # Navbar, Sidebar, AppShell
│   │   └── main.ts
│   └── vite.config.ts             # Module Federation host config
├── micro-sprint-planning/         # Vue 3 remote — demand + reconciliation
│   ├── src/
│   │   ├── views/                 # SprintPlanningPage, ReconciliationDashboard
│   │   ├── stores/                 # local Pinia: planning state
│   │   ├── api/                    # BFF API client calls (axios/fetch)
│   │   └── components/
│   └── vite.config.ts             # Module Federation remote config (exposes views)
├── micro-resource-allocation/     # Vue 3 remote — capacity matrix
│   ├── src/
│   │   ├── views/                 # CapacityMatrixPage, AbsenceCalendar
│   │   ├── stores/                  # local Pinia: matrix/grid state
│   │   ├── api/
│   │   └── components/             # drag-and-drop grid cells
│   └── vite.config.ts
├── bff-node/                       # Node.js BFF / API gateway
│   ├── src/
│   │   ├── auth/                   # Keycloak OAuth2/PKCE flow, session middleware
│   │   ├── proxy/                  # /api/* → FastAPI, /micros/* → remote bundles
│   │   ├── flags/                  # NH/backoffice SDK wiring, Redis cache
│   │   ├── sync/                   # GitLab sync trigger endpoint + scheduler hook
│   │   └── server.ts
│   └── package.json
└── backend-fastapi/                # FastAPI core backend
    ├── app/
    │   ├── models/                 # SQLAlchemy/SQLModel: PARTY, PERSON, ORGANIZATION,
    │   │                            #   TIME_PERIOD, TASK_EFFORT, PARTY_ABSENCE,
    │   │                            #   DEMANDA_CARGA_SPRINT, ASIGNACION_SPRINT_RECURSO
    │   ├── schemas/                # Pydantic request/response models
    │   ├── routers/                # /sprints, /tasks, /demand, /absences, /allocations,
    │   │                            #   /capacity-matrix, /sync (GitLab)
    │   ├── services/
    │   │   ├── gitlab_sync.py      # import job: milestones → TIME_PERIOD, issues → TASK_EFFORT
    │   │   ├── capacity.py         # net capacity formula + matrix aggregation
    │   │   ├── reconciliation.py   # demand vs. task-effort deviation + ±10% gate
    │   │   └── carryover.py        # sprint-close carry-over logic
    │   ├── cache/                  # Redis cache-aside helpers (get/set/invalidate)
    │   ├── auth/                   # JWKS fetch + JWT validation dependency
    │   ├── db/                     # session factory, Alembic env
    │   └── main.py
    ├── alembic/                     # migrations
    └── pyproject.toml
```

### Structure Rationale

- **Three separate frontend packages (portal-shell + 2 remotes):** Module Federation requires each
  remote to be independently buildable and servable (own `vite.config.ts`, own `remoteEntry.js`). Keeping
  them as siblings (mono-repo or separate repos) lets each ship independently once the platform is live,
  but for v1 a single mono-repo with three workspaces is simplest to develop and deploy together.
- **`backend-fastapi/app/services/`:** Business logic (sync, capacity, reconciliation, carry-over) is
  isolated from `routers/` (HTTP layer) and `models/` (persistence layer) — this is the layer the PRD's
  "capacity formula" and "reconciliation engine" live in, and it's the layer that gets unit-tested
  independently of the API/DB.
- **`bff-node/src/sync/`:** The BFF owns *triggering* sync (cron schedule + manual "Sync now" button
  exposed to the UI), but does not execute the GitLab import itself — see Data Flow section below for
  why this split matters.
- **`backend-fastapi/app/cache/`:** Centralizing Redis cache-aside helpers (get-or-compute, invalidate-by-key)
  avoids each service reimplementing TTL/invalidation logic — critical given the matrix and sync both
  touch the same cached capacity data.

## Architectural Patterns

### Pattern 1: Module Federation Host/Remote with Shared Pinia Bootstrap

**What:** portal-shell is the Module Federation "host"; `micro-sprint-planning` and
`micro-resource-allocation` are "remotes" that expose route-level Vue components via `remoteEntry.js`.
The shell initializes global Pinia stores (auth, feature flags) before mounting remotes; remotes register
their own local Pinia stores for internal state (e.g., the drag-and-drop matrix grid state) that the shell
never needs to know about.

**When to use:** When two or more frontend domains need independent deploy cadence and isolated internal
state, but share session/auth/layout — exactly this project's situation (sprint planning vs. resource
allocation are different team concerns).

**Trade-offs:**
- Pro: Each micro-frontend can be built, tested, and (eventually) deployed independently.
- Pro: Shared Vue/Pinia/Vue Router instances (via `shared: [...]`) avoid duplicate framework bundles.
- Con: Adds build/deploy complexity for a v1 with only 3 frontend packages and likely 1 dev team — the
  PRD justifies this because the architecture is *locked* (existing Keycloak + NH SDK integration
  patterns assume this shell model), not because scale demands it yet.
- Con: Version skew between host's shared deps and remote's shared deps must be actively managed
  (`shared` config with matching version ranges).

**Example:**
```javascript
// micro-resource-allocation/vite.config.ts
import federation from '@originjs/vite-plugin-federation'
// or: import { federation } from '@module-federation/vite'

export default defineConfig({
  plugins: [
    vue(),
    federation({
      name: 'micro_resource_allocation',
      filename: 'remoteEntry.js',
      exposes: {
        './CapacityMatrixPage': './src/views/CapacityMatrixPage.vue',
        './AbsenceCalendar': './src/views/AbsenceCalendar.vue'
      },
      shared: ['vue', 'pinia', 'vue-router']
    })
  ]
})
```

**Plugin choice note (MEDIUM confidence, verify at implementation):** Two Vite Module Federation plugins
exist — `@originjs/vite-plugin-federation` (mature, Webpack-MF-compatible, stable for "build once, serve
static remotes" setups) and `@module-federation/vite` (official adapter, runtime aligned with
`@module-federation/runtime@2.4.0`, more active development). For a v1 where remotes are built and served
as static bundles behind the BFF (not hot-reloaded cross-remote in dev), `@originjs/vite-plugin-federation`
is the lower-risk choice and is what the PRD's example config uses. If the team anticipates needing
runtime remote updates without rebuilding the host, evaluate `@module-federation/vite` before locking in.

### Pattern 2: BFF as Reverse Proxy + Session Owner (Token Handler Pattern)

**What:** The BFF performs the Authorization Code + PKCE exchange with Keycloak, stores the access/refresh
tokens server-side (Redis-backed session, not in a JWT-in-cookie), and gives the browser only an
HTTP-only, Secure, SameSite=Strict session cookie. Every `/api/*` call from a micro-frontend goes to the
BFF, which resolves the session → attaches `Authorization: Bearer <access_token>` → proxies to FastAPI.

**When to use:** Whenever an SPA/micro-frontend needs to call a backend API but must not handle OAuth
tokens directly (XSS mitigation) — this is the locked pattern per `PROJECT.md` and is current best
practice (verified against 2025-2026 BFF/Keycloak writeups).

**Trade-offs:**
- Pro: Tokens never reach the browser; refresh-token rotation is entirely server-side.
- Pro: FastAPI stays stateless — it only validates JWT signatures via JWKS, no session lookups.
- Con: BFF becomes a single point of failure for all traffic and must scale horizontally with sticky
  sessions or a shared session store (Redis) — already in the stack, so this is a non-issue here.

**Example:**
```python
# backend-fastapi/app/auth/jwt.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from .jwks import verify_token  # fetches/caches Keycloak JWKS, verifies signature+claims

security = HTTPBearer()

def get_current_user(creds: HTTPAuthorizationCredentials = Depends(security)) -> dict:
    payload = verify_token(creds.credentials)
    if not payload:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid or expired token")
    return payload  # maps to PARTY/PERSON via payload['sub'] or preferred_username
```

### Pattern 3: GitLab Sync as a FastAPI-Owned, BFF-Triggered Background Job

**What:** The GitLab import logic (calling GitLab REST API for milestones + issues + `/estimate`, mapping
to `TIME_PERIOD`/`TASK_EFFORT`, upserting into MySQL, invalidating affected Redis cache keys) lives
entirely in FastAPI as a service module (`services/gitlab_sync.py`) with its own router endpoint
(`POST /api/v1/sync/gitlab`). The BFF does **not** call GitLab directly — it only exposes a "Sync now"
button that calls this FastAPI endpoint, and/or runs a scheduler (cron) that calls the same endpoint
periodically.

**When to use:** Any time business logic that touches the domain data model (writes to UDM tables,
triggers cache invalidation, must respect the same validation rules as user-driven mutations) needs to run
on a schedule — keep it in the service that owns the data model and cache, not in the gateway layer.

**Trade-offs:**
- Pro: Single source of truth for "how GitLab data becomes TIME_PERIOD/TASK_EFFORT" — the same mapping
  code path whether triggered by cron or by a manual button, no duplicated logic between Node and Python.
- Pro: FastAPI already owns SQLAlchemy models, Alembic migrations, and Redis cache helpers — sync reuses
  all of it directly (no second DB client in Node).
- Pro: `python-gitlab` is a mature, well-maintained client library — no need for a second GitLab client
  implementation in Node.
- Con: Long-running syncs (60 people, 8 teams worth of issues) block a FastAPI worker unless run as a
  background task (`BackgroundTasks`, or a separate worker process via Celery/RQ/APScheduler if sync time
  grows). For v1 scale (8 projects, dozens of milestones/issues), a synchronous endpoint with a
  reasonable timeout, or `BackgroundTasks` + a `sync_status` table/Redis key for polling, is sufficient —
  do not introduce a message queue unless sync duration becomes a measured problem.

**Example (trigger from BFF, execution in FastAPI):**
```javascript
// bff-node/src/sync/routes.ts
router.post('/api/sync/gitlab', requireAuth, async (req, res) => {
  const resp = await fastapiClient.post('/api/v1/sync/gitlab', {}, {
    headers: { Authorization: `Bearer ${req.session.accessToken}` }
  })
  res.json(resp.data) // { status: 'started' | 'completed', job_id, summary }
})

// Scheduled trigger (node-cron) — same endpoint, service-account token
cron.schedule('0 6 * * *', () => triggerGitlabSync())
```

```python
# backend-fastapi/app/routers/sync.py
@router.post("/sync/gitlab")
async def sync_gitlab(
    background_tasks: BackgroundTasks,
    user: dict = Depends(get_current_user),
    db: Session = Depends(get_db),
):
    job_id = await gitlab_sync.start(db, background_tasks)
    return {"status": "started", "job_id": job_id}
```

## Data Flow

### GitLab Sync Flow

```
[Cron in BFF, or "Sync now" button in micro-sprint-planning]
    ↓ POST /api/sync/gitlab  (BFF attaches Bearer token)
[BFF] → proxies → [FastAPI: POST /api/v1/sync/gitlab]
    ↓
[gitlab_sync service]
    ├─ python-gitlab: list project milestones (active + recently closed)
    │     → upsert TIME_PERIOD (type=SPRINT, start_date/end_date from milestone dates)
    ├─ python-gitlab: list issues for each milestone
    │     → for each issue: read /estimate (time_stats.time_estimate),
    │       map role_type_id from labels/assignee
    │     → upsert TASK_EFFORT (task_id, sprint_id=TIME_PERIOD.id, party_id, estimated_hours)
    ├─ write all changes to MySQL within a transaction (per project or per milestone batch)
    └─ on success: invalidate Redis keys for affected sprints
          - capacity_matrix:{sprint_id}:*
          - reconciliation:{sprint_id}:*
    ↓
[FastAPI responds] { status, imported_counts, errors }
    ↓
[BFF] → returns to caller (button click shows toast; cron logs result)
```

**Where it lives:** FastAPI (not BFF) — see Pattern 3. **Trigger:** dual — (1) a scheduled job (cron in BFF
or APScheduler inside FastAPI itself — either is acceptable, but if FastAPI already needs
`BackgroundTasks`/APScheduler for the import, co-locating the schedule there avoids a cross-service cron
dependency), and (2) a manual "Sync now" affordance surfaced in `micro-sprint-planning` for PMs who need
fresh data before a planning session. **Idempotency:** sync must be an upsert keyed on GitLab IDs
(`milestone.id`, `issue.id`) so repeated runs don't duplicate `TIME_PERIOD`/`TASK_EFFORT` rows.

### Capacity Matrix Computation + Cache Flow

```
[micro-resource-allocation requests matrix for sprint X]
    ↓ GET /api/capacity-matrix?sprint_id=X
[BFF] → proxies → [FastAPI: GET /api/v1/capacity-matrix?sprint_id=X]
    ↓
[capacity service: cache-aside]
    ├─ Redis GET capacity_matrix:{sprint_id}
    │     HIT  → return cached JSON directly
    │     MISS ↓
    ├─ Query MySQL:
    │     - TIME_PERIOD.working_hours_capacity for sprint X
    │     - SUM(PARTY_ABSENCE hours) per party, date-range overlap with sprint X
    │     - SUM(TASK_EFFORT.estimated_hours) per party for sprint X (existing assignments)
    │     - ASIGNACION_SPRINT_RECURSO for role-in-sprint context
    ├─ Compute per person:
    │     capacidad_neta = capacidad_estandar - horas_ausencia - horas_asignadas
    │     load_pct = horas_asignadas / capacidad_neta * 100
    │     status = red(>110%) | yellow(>95%) | gray(0 capacity) | normal
    ├─ Redis SET capacity_matrix:{sprint_id} = <result>, TTL 15-30 min
    └─ return JSON
    ↓
[micro-resource-allocation renders grid; drag-drop triggers mutations]
```

### Cache Invalidation Flow (on mutation)

```
[User action: register PARTY_ABSENCE | create/update TASK_EFFORT assignment | save allocation]
    ↓ POST/PUT/DELETE via BFF → FastAPI
[FastAPI router]
    ├─ Validate + write to MySQL (transaction)
    ├─ Invalidate Redis keys BEFORE returning 200:
    │     - capacity_matrix:{affected_sprint_id}
    │     - reconciliation:{affected_sprint_id} (if TASK_EFFORT changed)
    └─ return 200
    ↓
[Frontend refetches matrix on next view/poll] → Redis MISS → recompute → fresh data
```

**Cache key design:** scope keys by `sprint_id` (not by individual `party_id`) for the matrix, since the
matrix is consumed as a whole grid per sprint — invalidating one person's data invalidates the whole
sprint's matrix cache. This is simpler and acceptable given matrix recompute cost is bounded (≤60 people ×
1 sprint). Catalogs (`ROLE_TYPE`, `REASON_TYPE`, organization structure) get a separate long-TTL
(24h) cache namespace, invalidated only on catalog admin changes (rare).

### Reconciliation Flow (Demand vs. Task Effort)

```
[PM declares DEMANDA_CARGA_SPRINT (hours per role per project per sprint)]
    ↓ via micro-sprint-planning → BFF → FastAPI POST /api/v1/demand
[Sprint Planning: team creates TASK_EFFORT entries with role_type_id + estimated_hours]
    ↓ via micro-sprint-planning → BFF → FastAPI POST/PUT /api/v1/tasks/.../effort

[FastAPI reconciliation service, on-demand or cached]
    ├─ Redis GET reconciliation:{sprint_id}
    │     MISS → SUM(TASK_EFFORT.estimated_hours) GROUP BY requirement_id, role_type_id
    │           vs. DEMANDA_CARGA_SPRINT.horas_solicitadas for same grouping
    │     → deviation_pct = (planned - demanded) / demanded * 100
    │     → SET Redis, short TTL
    └─ GET /api/v1/reconciliation?sprint_id=X → returns per-role deviation table

[Sprint "Iniciar" transition attempt]
    ↓ POST /api/v1/sprints/{id}/start
[FastAPI gate check]
    ├─ recompute/read reconciliation for sprint
    ├─ if any CRITICAL role |deviation| > 10% → 409 Conflict, block transition
    └─ else → update TIME_PERIOD/sprint status → 200
```

### State Management (Frontend)

```
[portal-shell: useAuthStore, useFeatureFlagsStore]   ← bootstrapped once at app init
    ↓ exposed to remotes via shared Pinia instance (shared: ['pinia'])
[micro-sprint-planning: local store]   — planning/reconciliation UI state, not shared
[micro-resource-allocation: local store] — matrix grid state (drag/drop in-progress), not shared
```

Cross-micro-frontend communication, if ever needed (e.g., resource-allocation needs to know which sprint
is "active" from sprint-planning's context), should go through the **shell's shared Pinia store** or via
URL query params/route state — never direct remote-to-remote imports, which would create a hidden coupling
that breaks independent deployability.

### Key Data Flows

1. **GitLab → MySQL (sync):** One-directional, FastAPI-executed, BFF-triggered (cron + manual). Populates
   `TIME_PERIOD` (sprints) and `TASK_EFFORT` (tasks with estimates). This is upstream of everything else —
   no sprint/task data exists until this runs at least once per project.
2. **MySQL → Redis → Frontend (matrix read):** Cache-aside, FastAPI-computed, 15-30 min TTL, invalidated
   on any mutation affecting the sprint (absences, task effort, allocations).
3. **Frontend → FastAPI → MySQL (mutations):** Absences, demand declarations, allocations, carry-over
   actions — all writes go through FastAPI via the BFF, synchronously invalidating relevant cache keys.
4. **Keycloak → BFF → FastAPI (auth):** One-directional trust chain — Keycloak issues tokens to BFF only;
   FastAPI never talks to Keycloak directly except to fetch/cache JWKS public keys at startup (and
   re-fetch on verification failure to handle key rotation).

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|---------------------------|
| ~60 users / 8 teams (this project's actual scale) | Single instance of each component (BFF, FastAPI, MySQL, Redis) is more than sufficient. No queue, no Celery, no Kubernetes needed. Synchronous GitLab sync with `BackgroundTasks` is fine. |
| Hypothetical growth to 500+ users / 30+ teams | FastAPI horizontal scaling is trivial (stateless). BFF needs shared session store (Redis — already present) to scale horizontally. GitLab sync may need to move from `BackgroundTasks` to a proper job queue (APScheduler → Celery/RQ) if import time exceeds request timeouts. |
| Hypothetical multi-org (1M+ rows in TASK_EFFORT/PARTY_ABSENCE) | Capacity matrix queries need materialized aggregation (a real `PROJECT_CAPACITY_MATRIX` table refreshed by the sync/mutation triggers rather than computed-on-read) — at that point Redis cache-aside alone won't be enough and MySQL 8.0 window functions become valuable, reinforcing the PRD's "avoid 5.6 if possible" recommendation. |

### Scaling Priorities

1. **First (theoretical) bottleneck:** Capacity matrix computation cost grows with
   `people × sprints × absences × task_effort_rows`. At 60 people this is negligible (sub-second even
   uncached); the Redis cache-aside layer exists primarily to avoid redundant computation under concurrent
   UI refreshes, not because raw computation is expensive at this scale.
2. **Second (theoretical) bottleneck:** GitLab API call volume during sync — 8 projects × N milestones ×
   M issues. GitLab self-managed webhook rate limits (5 req/min/hook) make **polling via REST on a
   schedule** the right v1 choice over webhooks; webhooks could be added later as a push-based
   invalidation trigger but are not required for v1's scale.

## Anti-Patterns

### Anti-Pattern 1: GitLab Sync Logic Duplicated in BFF and FastAPI

**What people do:** Implement the GitLab API calls and milestone/issue mapping in the Node BFF (since
Node has good GitLab SDKs too), then separately have FastAPI consume "already mapped" data, or worse, have
both services independently call GitLab.

**Why it's wrong:** Creates two sources of truth for "how a GitLab milestone becomes a TIME_PERIOD" — any
change to the mapping (new label convention, new role mapping rule) must be made twice. It also means the
BFF needs direct MySQL/SQLAlchemy access or a second API surface in FastAPI just to receive pre-mapped
data, duplicating the persistence layer.

**Do this instead:** GitLab sync is 100% owned by FastAPI (Pattern 3). The BFF's role is purely "trigger"
(expose a button/cron that calls FastAPI's sync endpoint).

### Anti-Pattern 2: Remote-to-Remote Direct Imports in Module Federation

**What people do:** Have `micro-resource-allocation` directly import a component or store from
`micro-sprint-planning` (or vice versa) because "they're related features."

**Why it's wrong:** Creates a hidden build-time/runtime dependency between two supposedly independent
remotes, defeating the purpose of Module Federation (independent deploy) and making the dependency graph
implicit and fragile — a change in one remote's internals can silently break the other.

**Instead:** Share only through the host's global Pinia store (auth, feature flags, selected
sprint/context) or via the BFF's API layer (both remotes fetch the same `/api/v1/sprints/{id}` resource
independently). If true UI composition is needed (e.g., resource-allocation needs to render a
sprint-planning widget), expose it as a third, smaller shared remote — don't cross-import.

### Anti-Pattern 3: Computing Capacity Matrix Entirely Client-Side from Raw Tables

**What people do:** Have the BFF or frontend fetch raw `TASK_EFFORT`, `PARTY_ABSENCE`, and `TIME_PERIOD`
rows and compute the net-capacity formula and load percentages in JavaScript.

**Why it's wrong:** Duplicates business logic that must also exist server-side for the reconciliation gate
and carry-over logic (both of which run server-side regardless). Leads to drift between what the UI shows
and what the gate enforces — a classic "the UI says 95% but the gate blocked at 112%" bug.

**Instead:** FastAPI's `capacity` service is the single source of truth for the formula
(`capacidad_neta = capacidad_estandar - horas_ausencia - horas_asignadas` and `load_pct`). The frontend
only renders pre-computed, cached results from `/api/v1/capacity-matrix`.

### Anti-Pattern 4: Treating MySQL 5.6 Compatibility as "Free" Until It Isn't

**What people do:** Write FastAPI queries using CTEs/window functions during early development (assuming
MySQL 8.0), then discover late that the target environment is pinned to 5.6, requiring a rewrite of the
capacity/reconciliation aggregation logic.

**Why it's wrong:** The PRD explicitly flags this — multi-week availability/deviation logic written with
8.0-only SQL becomes a rewrite if the deployment target turns out to be 5.6.

**Instead:** Confirm the actual MySQL version available in the target environment *before* building the
capacity/reconciliation services (Phase 1, alongside data model setup). If 5.6 compatibility is required,
build the aggregation logic in FastAPI/Python from the start (simple per-sprint queries + in-memory
aggregation across `TIME_PERIOD` ranges), not as MySQL CTEs.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|----------------------|-------|
| GitLab (self-managed, REST API v4) | FastAPI → `python-gitlab` client, scheduled poll + manual trigger, read-only | Webhooks rate-limited to 5 req/min/hook on self-managed — polling on a schedule (e.g., every few hours, or on-demand) is the pragmatic v1 choice. Must be idempotent (upsert by GitLab `id`). |
| Keycloak (existing org SSO) | BFF → Authorization Code + PKCE; FastAPI → JWKS fetch/cache for local JWT validation | Already deployed — no new Keycloak realm/client setup beyond registering the BFF as a confidential client and configuring redirect URIs. |
| NH/backoffice feature-flag SDK | BFF (server-side eval, Redis-cached) + portal-shell (client-side via Pinia store, hydrated from BFF) | Already deployed — wire into BFF first (Phase 0/1 infra), then portal-shell consumes the hydrated flag payload. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|----------------|-------|
| portal-shell ↔ micro-sprint-planning / micro-resource-allocation | Module Federation (`remoteEntry.js` loaded at runtime, shared Vue/Pinia/Router) | Shell never reaches into remote internals beyond exposed components; remotes never import each other directly. |
| Frontend (any) ↔ BFF | HTTPS + session cookie (HTTP-only, Secure, SameSite=Strict) | All `/api/*` calls go through the BFF; no micro-frontend calls FastAPI directly. |
| BFF ↔ FastAPI | HTTP, internal network, Bearer JWT attached by BFF | FastAPI trusts any request bearing a valid Keycloak-signed JWT; it does not need to know about BFF sessions. |
| BFF ↔ GitLab sync trigger | BFF exposes `/api/sync/gitlab` which proxies to FastAPI's sync endpoint; BFF cron calls the same route | Sync *logic* never runs in BFF — see Pattern 3 and Anti-Pattern 1. |
| FastAPI ↔ MySQL | SQLAlchemy/SQLModel ORM, Alembic migrations | UDM Joined Table Inheritance for PARTY/PERSON/ORGANIZATION — index all FKs and date-range columns (`from_date`/`thru_date`, absence start/end). |
| FastAPI ↔ Redis | Cache-aside helpers in `app/cache/`, key-prefixed by concern (`capacity_matrix:`, `reconciliation:`, `catalog:`) | Invalidation is synchronous and happens inside the same request that performs the mutating write, before responding 200. |

## Suggested Build Order

This section directly informs roadmap phase structure. Dependencies are based on what data must exist
before a UI/feature can be meaningfully built or tested.

1. **Foundation: Data model + auth plumbing (no UI yet)**
   - UDM schema in MySQL (PARTY/PERSON/ORGANIZATION via Joined Table Inheritance, TIME_PERIOD,
     ROLE_TYPE, REASON_TYPE catalogs) + Alembic migrations
   - FastAPI skeleton with JWKS-based JWT validation (confirm Keycloak client registration)
   - BFF skeleton with Authorization Code + PKCE flow, Redis session store
   - **Why first:** Every other component depends on this schema existing and auth working end-to-end.
     Confirm MySQL version (5.6 vs 8.0) here — it determines how aggregation logic is written everywhere
     downstream (Anti-Pattern 4).

2. **GitLab sync (data ingestion, still no primary UI)**
   - FastAPI `gitlab_sync` service: milestones → TIME_PERIOD, issues + `/estimate` → TASK_EFFORT
   - BFF trigger endpoint + manual "Sync now" affordance (can be a bare button before the full UI exists)
   - **Why second:** The capacity matrix and reconciliation views are meaningless without real
     TIME_PERIOD/TASK_EFFORT data. Building this early also surfaces GitLab data-quality issues (missing
     estimates, label conventions for role mapping) before UI work depends on clean data.

3. **portal-shell scaffold (Module Federation host)**
   - Keycloak login flow wired end-to-end through the BFF
   - NH/backoffice SDK integration, global Pinia (`useAuthStore`, `useFeatureFlagsStore`)
   - Empty shell that can load remote stubs
   - **Why third:** Both micro-frontends depend on the shell for auth context and flag state — building
     remotes before the shell means mocking auth, which is wasted work.

4. **micro-sprint-planning: demand declaration + reconciliation**
   - PM demand declaration UI (`DEMANDA_CARGA_SPRINT`)
   - Reconciliation dashboard (demand vs. task-effort deviation table)
   - Sprint "Iniciar" gate (±10% block)
   - **Why fourth:** Depends on TIME_PERIOD/TASK_EFFORT existing (step 2) and the shell (step 3). This
     also exercises the FastAPI reconciliation service and cache invalidation patterns that the matrix
     (step 5) will reuse.

5. **micro-resource-allocation: absences + capacity matrix**
   - PARTY_ABSENCE registration UI
   - Capacity matrix (drag-and-drop), net capacity formula, Redis cache-aside, red/yellow/gray indicators
   - **Why fifth:** This is the project's core value proposition, but it is the most computationally
     dependent component — it needs TIME_PERIOD (step 2), PARTY_ABSENCE (built here but the schema came
     from step 1), TASK_EFFORT/ASIGNACION_SPRINT_RECURSO (steps 2 and 4's allocation data), and the
     cache-aside pattern proven out in step 4's reconciliation cache.

6. **Carry-over + role history refinements**
   - Sprint-close carry-over automation (freeze `actual_hours`, migrate remaining estimate)
   - ASIGNACION_SPRINT_RECURSO time-bound role history surfaced in UI
   - **Why last:** Carry-over is a derived workflow that only makes sense once at least one full
     sprint cycle (planning → allocation → close) has working data flowing through steps 2-5. It's also
     the feature most likely to need real usage feedback before finalizing UX (e.g., how carry-over
     interacts with the absence-driven "Capacidad Bloqueada" flag).

**Critical path dependency chain:** Data model + auth (1) → GitLab sync (2) → [shell (3) can proceed in
parallel with 1-2] → sprint planning/reconciliation (4) → resource allocation matrix (5) → carry-over (6).
Steps 1 and 2 are non-negotiable prerequisites for any meaningful UI work — this matches the
`milestone_context`'s framing that "data model + GitLab sync must precede the matrix UI."

## Sources

- `reqspecs/PRD.md` (primary architectural spec — HIGH confidence, this is the project's own locked
  design document)
- `.planning/PROJECT.md` (locked constraints and key decisions — HIGH confidence)
- [Backend-for-Frontend (BFF) Pattern with Keycloak](https://skycloak.io/blog/keycloak-backend-for-frontend-bff-pattern/) — MEDIUM confidence, confirms token-handler/session-store pattern is current (2025-2026)
- [The BFF Pattern with FastAPI: Backend-for-Frontend](https://hamedbouare.me/en/blog/pattern-bff/) — MEDIUM confidence, confirms FastAPI-side JWKS validation pattern
- [vite-plugin-federation COMPARISON.md](https://github.com/jskits/vite-plugin-federation/blob/main/COMPARISON.md) and [module-federation/vite#4](https://github.com/module-federation/vite/issues/4) — MEDIUM confidence, confirms `@originjs/vite-plugin-federation` vs `@module-federation/vite` trade-off for static-remote setups
- [GitLab Project Webhooks API rate limits](https://docs.gitlab.com/api/project_webhooks/) — MEDIUM confidence, confirms 5 req/min/hook limit on self-managed, supporting the "poll on schedule" recommendation over webhooks for v1
- [GitLab Milestones API](https://docs.gitlab.com/api/milestones/) / [Issues API](https://docs.gitlab.com/api/issues/) — HIGH confidence (official docs), confirms milestone/issue/`/estimate` fields used for TIME_PERIOD/TASK_EFFORT mapping

---
*Architecture research for: Resource Capacity Planning platform (Vue 3 micro-frontends + Node BFF + FastAPI + MySQL + Redis + Keycloak + GitLab sync)*
*Researched: 2026-06-14*
