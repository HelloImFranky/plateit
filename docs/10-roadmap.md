# 10 — Roadmap

Nine phases. Estimates are engineer-weeks for a small team (1–2 engineers plus
part-time design), and they are ranges because the vision-accuracy work in
Phase 1 has real variance.

Total to a submittable v1.0: roughly **17–24 engineer-weeks**.

| Phase | Deliverable | Estimate |
|---|---|---|
| 0 | Repository hygiene and scaffolding | 1 week |
| 1 | Vision → inventory (the hard half of the loop) | 4–6 weeks |
| 2 | Inventory → recipes | 2–3 weeks |
| 3 | Accounts and persistent pantry | 2–3 weeks |
| 4 | Pantry over time: expiry, notifications, cook-to-decrement | 2–3 weeks |
| 5 | Preferences, dietary filtering, allergens | 1.5–2 weeks |
| 6 | Shopping list | 1 week |
| 7 | Cost, performance and quality hardening | 2–3 weeks |
| 8 | Launch preparation | 1.5–2 weeks |
| 9 | Post-launch: measure, tune, decide what's next | ongoing |

Phases 1 and 2 together produce a demonstrable product. Phases 3–6 make it worth
keeping. Phase 7 makes it affordable.

---

## Phase 0 — Repository hygiene

**One week. Do this first; it is small and everything else sits on it.**

Three defects exist in the current scaffold and are fixed here:

1. **`app.json` icon path is broken.** It reads
   `./assets/images/plateIt/assets/images/plateIt/assets/images/plate_with_the_word.png`
   — a triply-nested path that resolves to nothing. The correct path is
   `./assets/images/plate_with_the_word.png`.
2. **Three referenced assets do not exist.** `adaptive-icon.png`,
   `splash-icon.png`, and `favicon.png` are all referenced from `app.json`;
   `assets/images/` contains only `plate_with_the_word.png`. Either generate them
   from the existing logo or remove the references. Leaving them is a build
   failure waiting for the first EAS build.
3. **`package.json` references a script that isn't there.**
   `"reset-project": "node ./scripts/reset-project.js"` — there is no `scripts/`
   directory. Remove the entry.

Also in this phase:

- [ ] Restructure into the monorepo layout from [02](./02-architecture.md#repository-layout): move the Expo app to `apps/mobile/`
- [ ] Scaffold `services/api/` — FastAPI, pyproject, ruff, mypy, pytest
- [ ] `docker-compose.yml` for local Postgres, Redis, and MinIO
- [ ] Alembic initialised with an empty baseline migration
- [ ] GitHub Actions: lint, typecheck, and test both apps on every PR
- [ ] `.env.example` for both apps; confirm `.gitignore` covers `.env*` (it currently covers `.env*.local` only — widen it)
- [ ] `CONTRIBUTING.md` and a rewritten root `README.md`

**Exit criteria:** both apps build clean from a fresh clone, CI is green, `expo start` runs, and `uvicorn` serves a `/health` endpoint.

---

## Phase 1 — Vision → inventory

**4–6 weeks. The riskiest phase; everything downstream depends on its accuracy.**

Backend:

- [ ] Object storage with presigned uploads (`POST /v1/uploads`)
- [ ] Anonymous device-scoped auth (`POST /v1/auth/anonymous`) — real auth waits for Phase 3
- [ ] `scans` and `detections` tables and migrations
- [ ] ARQ worker with an idempotent, retry-safe scan job
- [ ] **Spike: image blocks inside `tool_result`.** Confirm end to end with the Python SDK before committing to the `inspect_region` design. This gates the design and should be done in the first days, not week four. Fallback if it does not work: overlapping-quadrant tiling.
- [ ] `plateit/ai/client.py` — SDK wrapper with typed exception chain, retries, usage logging
- [ ] `plateit/ai/vision.py` — the Stage 1 pipeline
- [ ] `plateit/ai/tools.py` — `inspect_region` with crop, resize, and the 6-call cap
- [ ] Vision system prompt v1, versioned in `prompts/`
- [ ] `FridgeInventory` Pydantic schema and structured-output wiring
- [ ] `stop_reason` handling — refusal, `max_tokens`, schema failure
- [ ] SSE progress endpoint
- [ ] `usage_events` ledger and cost computation
- [ ] `canonical_items` seed data — ~1,200 common ingredients with categories, aliases, shelf lives, and **human-curated allergens**

Evaluation (**runs in parallel from week one, not at the end**):

- [ ] Collect and label 60 fridge photo sets, growing toward 120
- [ ] `eval/run.py` and `eval/report.py`
- [ ] Sweeps 1–5 from [09](./09-evaluation.md#the-sweeps)
- [ ] **Decide the vision model and effort level from the data**
- [ ] Wire the 10-set smoke subset into CI

Client:

- [ ] Refactor `app/index.tsx` into `(tabs)/scan.tsx`: multi-shot, filmstrip, framing guide
- [ ] Add `expo-image-manipulator`; implement resize / compress / EXIF strip
- [ ] Remove the gallery-write behaviour and, with it, `expo-media-library`
- [ ] Onboarding permission rationale screen before the OS camera prompt
- [ ] Upload orchestration with combined progress
- [ ] Analysing screen consuming SSE, with polling fallback
- [ ] Review screen — grouping, confidence dots, edit, delete, manual add
- [ ] Bounding-box overlay on the source photo
- [ ] Generated API types from the OpenAPI spec

**Exit criteria:** a user photographs a fridge and sees an accurate, correctable
list. Eval F1 ≥ 0.85 on the labelled set, with confidence bands monotonic in
observed precision. Measured cost per scan is inside 1.5× of the estimate in
[07](./07-cost-and-caching.md).

---

## Phase 2 — Inventory → recipes

**2–3 weeks. The payoff phase — this is where it stops being a novelty.**

- [ ] `recipes` and `recipe_ingredients` tables
- [ ] `plateit/ai/recipes.py` — Stage 2 on `claude-sonnet-5`
- [ ] Recipe system prompt v1, **written long enough to exceed the 1024-token cache minimum** (see [07](./07-cost-and-caching.md#layer-3--prompt-caching-reduces-the-cost-of-calls-we-do-make))
- [ ] `RecipeSuggestions` schema and structured-output wiring
- [ ] Prompt-cache breakpoint on the system prompt, plus the cache-read assertion and alert
- [ ] Recipe result cache keyed on canonical item IDs (Layer 2)
- [ ] Deterministic re-ranking
- [ ] `POST /v1/recipes/generate` and the job-status endpoint
- [ ] Recipe list and detail screens
- [ ] Have / Need ingredient split and the "n of m" chip
- [ ] "Show me different ones"
- [ ] Recipe eval: deterministic checks plus the first human rating round

**Exit criteria:** the full loop works end to end. Recipes only use pantry items
plus at most two staples. Cache read ratio above 80% on the recipe stage.

---

## Phase 3 — Accounts and persistent pantry

**2–3 weeks.**

- [ ] Sign in with Apple and Google; server-side ID token verification against provider JWKS
- [ ] JWT sessions with rotating refresh tokens
- [ ] **Anonymous-to-authenticated migration** — the anonymous user's pantry attaches to the new account. Do not skip this; silently losing a user's first pantry at signup is exactly the bug that loses the user.
- [ ] `pantry_items` table and `POST /v1/scans/{id}/confirm`
- [ ] **The reconciliation algorithm** ([04](./04-data-model.md#pantry-reconciliation)) — the two-miss rule, region awareness, cook-event explanation, `user_locked` protection
- [ ] Auto-consumed items surfaced with one-tap undo
- [ ] Pantry tab: list, search, filter, swipe actions, manual add/edit
- [ ] `DELETE /v1/auth/me` with soft delete and a 30-day purge job
- [ ] `GET /v1/me/export`
- [ ] Query-layer `user_id` scoping, with tests that prove cross-user reads fail

**Exit criteria:** a user scans, signs in, scans again a week later, and the
pantry correctly reflects both. No cross-user data access is reachable.

---

## Phase 4 — Pantry over time

**2–3 weeks.**

- [ ] Expiry estimation from the shelf-life table plus visible freshness
- [ ] "Use these first" ordering and pantry pinning
- [ ] `prioritise_expiring` wired into recipe generation, and the `uses_expiring` badge
- [ ] `cook_events` and `POST /v1/recipes/{id}/cook`
- [ ] Cook sheet with pre-filled, user-adjustable consumed quantities
- [ ] Pantry decrement on cook, feeding back into reconciliation
- [ ] Push notifications (`expo-notifications`): expiry warnings, batched daily, never more than one per day
- [ ] Notification preferences, including full opt-out
- [ ] Nightly expiry-risk job via the **Batch API**
- [ ] All estimate labelling and copy calibration from [08](./08-privacy-safety.md#food-safety)

**Exit criteria:** the pantry stays accurate across scan-cook-scan cycles.
Notifications are useful and rare.

---

## Phase 5 — Preferences and allergens

**1.5–2 weeks. Highest-stakes correctness work in the product.**

- [ ] `preferences` table and endpoints
- [ ] Onboarding preferences flow
- [ ] Preferences injected into the recipe prompt
- [ ] **Deterministic server-side allergen filter** — resolve every ingredient to a canonical item, drop any recipe touching a user allergen
- [ ] **Fail closed:** an unresolvable ingredient is unsafe when allergens are set
- [ ] Honest empty state when filtering removes everything
- [ ] Non-dismissible label-checking notice on recipes for users with allergens
- [ ] Unresolved-ingredient logging and the weekly curation review
- [ ] Cache invalidation on preference change
- [ ] **Adversarial test suite:** for each allergen class, assert that no recipe containing it ever reaches a user who declared it

**Exit criteria:** the adversarial suite passes at 100%, and resolver coverage on
the eval set is measured and above 98%.

---

## Phase 6 — Shopping list

**1 week.**

- [ ] `shopping_list_items` table and endpoints
- [ ] "Add missing ingredients" from a recipe
- [ ] Shopping list screen: grouped by category, check off, clear checked
- [ ] Optional pantry add on check-off
- [ ] Offline check-off with sync on reconnect
- [ ] Quantity consolidation across recipes ("2 limes" not "1 lime, 1 lime")

---

## Phase 7 — Hardening

**2–3 weeks.**

- [ ] Photo pHash deduplication (Layer 1)
- [ ] Quota enforcement middleware, with cache hits exempt
- [ ] Tier limits, and the **Plus pricing decision** from [11](./11-risks.md)
- [ ] Full cost dashboard and the alert set from [07](./07-cost-and-caching.md#observability)
- [ ] Weekly canonical-item normalisation on `claude-haiku-4-5` via the Batch API, with human-approved merges
- [ ] Production feedback loop: correction metrics, opt-in dataset donation
- [ ] Latency work — parallel uploads, streaming tuning, connection reuse
- [ ] Load test at 10× expected launch traffic
- [ ] Error budget, alerting, and on-call runbook
- [ ] Second human rating round on recipes; prompt v2 for both stages if warranted

---

## Phase 8 — Launch

**1.5–2 weeks.**

- [ ] Design polish pass, empty states, error states, loading states
- [ ] Accessibility audit: VoiceOver, Dynamic Type, contrast
- [ ] Privacy policy and terms; legal review of the food-safety and allergen language
- [ ] App Store and Play privacy nutrition labels
- [ ] Store listings, screenshots, preview video
- [ ] EAS production build and submission
- [ ] TestFlight and Play internal testing with ~50 external users
- [ ] Support inbox and FAQ
- [ ] Analytics: funnel instrumentation for the loop-completion metric
- [ ] Staged rollout

---

## Phase 9 — Post-launch

Ongoing. In rough priority order once real data exists:

- Tune the free-tier limit against observed usage rather than the worst case
- Grow the eval set from donated corrections; retarget prompt work at the highest-correction categories
- Re-run the model sweep — the frontier moves, and the harness makes re-deciding cheap
- Evaluate the deferred features from [01](./01-product.md#explicitly-out-of-scope) against actual demand: barcode scanning, shared household pantries, meal planning
- Waste reporting ("you wasted 30% less food this month") — the feature most likely to make this habitual rather than occasional

---

## Sequencing notes

**What must be serial:** Phase 0 gates everything. Phase 1 gates Phase 2 — there
are no recipes without an inventory. Phase 3 gates Phases 4–6, since all of them
need a persistent pantry.

**What can run in parallel:** eval dataset collection starts on day one of Phase 1
and runs alongside the engineering. Design work for Phases 2–6 runs a phase
ahead. The `canonical_items` seed data — including the allergen curation, which is
slow, human, and on the critical path for Phase 5 — should start during Phase 1
and not be discovered late.

**Where the risk actually is:** Phase 1's accuracy targets. If F1 lands below 0.80
after the sweeps, the response is prompt iteration and better capture guidance,
not a fourth model. Budget an extra two weeks there rather than compressing
Phase 7, which is what keeps the product affordable.
