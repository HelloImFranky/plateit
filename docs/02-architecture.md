# 02 — Architecture

## Starting point

The repository today contains an Expo/React Native TypeScript scaffold:

- `expo` ~53, `expo-router` ~5, React 19, React Native 0.79
- `app/_layout.tsx` — a bare `<Stack />`
- `app/index.tsx` — a working camera screen that captures a photo and saves it to
  the device gallery via `expo-media-library`
- `expo-camera` and `expo-media-library` already in `dependencies`

There is no Python, no backend, no tests, no CI. The camera screen is the only
real code, and it is a reasonable starting point for the capture flow.

Three defects exist in the scaffold and are fixed in [Phase 0](./10-roadmap.md#phase-0--repository-hygiene):

1. `app.json` sets `icon` to
   `./assets/images/plateIt/assets/images/plateIt/assets/images/plate_with_the_word.png`
   — a triply-nested path that does not exist.
2. `app.json` also references `adaptive-icon.png`, `splash-icon.png`, and
   `favicon.png`. None of them exist; `assets/images/` contains only
   `plate_with_the_word.png`.
3. `package.json` declares `"reset-project": "node ./scripts/reset-project.js"`
   but there is no `scripts/` directory.

## Shape of the system

```
┌──────────────────────┐
│  Expo / React Native │  capture · review · recipes · pantry
│      (TypeScript)    │
└──────────┬───────────┘
           │ HTTPS (JSON) + SSE for job progress
           │
┌──────────▼───────────┐         ┌─────────────────┐
│   FastAPI (Python)   │────────▶│  Object storage │  fridge photos
│   ├ REST API         │ presign │  (S3 / R2)      │  short TTL
│   └ ARQ worker pool  │         └─────────────────┘
└──────┬────────┬──────┘
       │        │
       │        │  Anthropic API
       │        ├──────────────▶  claude-opus-5     (vision → inventory)
       │        └──────────────▶  claude-sonnet-5   (inventory → recipes)
       │
┌──────▼───────┐   ┌──────────┐
│  PostgreSQL  │   │  Redis   │  job queue + response cache
└──────────────┘   └──────────┘
```

## Why this shape

### Why a Python backend at all, rather than calling Anthropic from the app

Four reasons, in order of weight:

1. **The API key cannot ship in the client.** Anything bundled into a React
   Native app is extractable. A server is the only place a key can live.
2. **Cost control needs a chokepoint.** Quotas, per-user rate limits, response
   caching, and deduplication all need a place to sit that the user does not
   control.
3. **Scans are long-running.** A vision call with adaptive thinking over four
   high-resolution images can take 40 seconds. Mobile apps get backgrounded,
   networks drop, users lock their phones. The job has to survive that, which
   means it belongs on a server with a queue.
4. **Prompts and schemas need to ship independently of the app.** An App Store
   review cycle is days. A prompt fix should be minutes.

### Why FastAPI

Async-native (all our expensive work is I/O-bound on the Anthropic API), Pydantic
models double as both request validation and the JSON schemas we hand to the
model for structured outputs, and it generates an OpenAPI spec we can codegen the
client types from. The alternative worth considering is Litestar; the deciding
factor is ecosystem familiarity, not capability.

### Why PostgreSQL

The pantry is relational — users have items, items map to canonical foods, recipes
reference items. But detections and model responses are semi-structured, and JSONB
lets us store raw model output alongside normalised columns without a second
datastore. `pg_trgm` also gives us fuzzy matching on item names for the
reconciliation algorithm in [04](./04-data-model.md), for free.

### Why a job queue (ARQ) rather than FastAPI `BackgroundTasks`

`BackgroundTasks` runs in the request process and dies with it. A deploy mid-scan
loses the job with no record. ARQ is Redis-backed, async-native, and about 200
lines of configuration — considerably less machinery than Celery for the same
guarantee. Jobs are idempotent and keyed by scan ID so a retry cannot double-bill.

### Why object storage with presigned uploads

Photos should never transit the API process. The client asks for a presigned PUT,
uploads directly, and sends the backend only an opaque key. This keeps request
bodies small, keeps the API stateless, and makes the retention policy in
[08](./08-privacy-safety.md) a bucket lifecycle rule rather than application code.

## Repository layout

The repo becomes a two-app monorepo. The existing Expo project moves under
`apps/mobile/` in Phase 0.

```
plateit/
├── apps/
│   └── mobile/                  # the existing Expo app, relocated
│       ├── app/                 # expo-router routes
│       │   ├── _layout.tsx
│       │   ├── (tabs)/
│       │   │   ├── scan.tsx     # ← today's app/index.tsx, refactored
│       │   │   ├── pantry.tsx
│       │   │   └── recipes.tsx
│       │   ├── scan/[id].tsx    # review screen
│       │   └── recipe/[id].tsx
│       ├── src/
│       │   ├── api/             # generated client + TanStack Query hooks
│       │   ├── components/
│       │   ├── lib/             # image prep, storage, auth
│       │   └── theme/
│       ├── assets/
│       ├── app.json
│       └── package.json
│
├── services/
│   └── api/                     # the Python backend
│       ├── plateit/
│       │   ├── main.py          # FastAPI app factory
│       │   ├── config.py        # pydantic-settings
│       │   ├── routers/         # scans, pantry, recipes, prefs, shopping
│       │   ├── models/          # SQLAlchemy ORM
│       │   ├── schemas/         # Pydantic — request/response AND model schemas
│       │   ├── ai/
│       │   │   ├── client.py    # Anthropic client, retries, usage logging
│       │   │   ├── vision.py    # stage 1: photos → inventory
│       │   │   ├── recipes.py   # stage 2: inventory → dishes
│       │   │   ├── prompts/     # versioned prompt text, one file per version
│       │   │   └── tools.py     # the inspect_region tool implementation
│       │   ├── services/        # reconciliation, expiry, allergens, quotas
│       │   ├── workers/         # ARQ task definitions
│       │   └── storage.py       # presigned URLs, lifecycle
│       ├── alembic/
│       ├── tests/
│       └── pyproject.toml
│
├── eval/                        # the labelled fridge-photo eval harness
│   ├── dataset/                 # photos + ground-truth JSON (git-lfs)
│   ├── run.py
│   └── report.py
│
├── docs/                        # you are here
└── .github/workflows/
```

## Technology choices

### Backend

| Concern | Choice | Note |
|---|---|---|
| Language | Python 3.12 | Matches the stated intent for the AI layer |
| Framework | FastAPI + uvicorn | Async, Pydantic, OpenAPI generation |
| ORM / migrations | SQLAlchemy 2.0 (async) + Alembic | |
| Validation | Pydantic v2 | Same models feed structured-output schemas |
| Queue | ARQ + Redis | Async-native, minimal |
| AI SDK | `anthropic` (official Python SDK) | Never raw HTTP — see [03](./03-ai-pipeline.md) |
| Storage | S3-compatible (Cloudflare R2 or AWS S3) | Presigned PUT/GET |
| Auth | Sign in with Apple + Google, verified server-side; JWT sessions | Phase 3 |
| Config | pydantic-settings, env vars | No secrets in the repo |
| Lint / format | ruff | |
| Types | mypy strict on `plateit/ai/` and `plateit/services/` | The parts where a type error costs money |
| Tests | pytest, pytest-asyncio, respx | Anthropic calls always mocked in unit tests |

### Client

| Concern | Choice | Note |
|---|---|---|
| Framework | Expo SDK 53, React Native 0.79, React 19 | Already present |
| Routing | expo-router 5 | Already present; `typedRoutes` already enabled |
| Server state | TanStack Query v5 | Polling, retries, cache invalidation |
| Local state | Zustand | Small; capture flow only |
| Image prep | `expo-image-manipulator` | **New dependency** — resize + re-encode |
| Secure storage | `expo-secure-store` | Session tokens |
| Camera | `expo-camera` | Already present |
| API types | Generated from the backend OpenAPI spec | One source of truth |
| Build / release | EAS Build + EAS Submit | |

Note that `expo-media-library` is currently used to save every capture to the
user's gallery. That behaviour is wrong for this product — see
[06 — Mobile client](./06-client.md#capture) — and the dependency is likely to be
dropped.

## Environments

Three: `local` (docker-compose with Postgres, Redis, and MinIO), `staging`
(deployed from `main`, points at a separate Anthropic workspace so eval spend is
isolated from production spend), and `production`.

Two configuration values are worth calling out because they are the ones people
get wrong: `ANTHROPIC_API_KEY` must be workspace-scoped per environment so that
cost dashboards separate cleanly, and photo buckets must be region-pinned to
match the stated data-residency promise in [08](./08-privacy-safety.md).

## Deployment

Backend containerised and deployed to any container host (Fly.io, Railway, ECS —
this is not a load-bearing choice at v1 volumes). Two process types from one
image: `web` (uvicorn) and `worker` (ARQ). Postgres and Redis managed. Photos in
R2 or S3 with a lifecycle rule that expires objects after the retention window.

Migrations run as a release-phase command, not on worker boot, so that a
scaled-out worker pool cannot race on Alembic.

## Non-goals for the architecture

- **No microservices.** One API service and one worker pool. The vision and
  recipe stages are functions, not services.
- **No self-hosted model serving.** We are buying frontier vision quality; that
  is the entire premise.
- **No GraphQL.** The client's data needs are a handful of well-known shapes.
- **No realtime sync engine.** One user, one device at a time, in practice.
