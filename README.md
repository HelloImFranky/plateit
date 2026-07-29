# PlateIt 🍽️

Photograph your fridge. See what's in it. Cook something with it.

PlateIt uses a frontier vision model to identify everything in a photo of your
fridge, keeps a pantry that stays accurate across scans, and suggests dishes you
can actually make with what you have — not what a recipe site wishes you had.

---

## Status: planning complete, implementation not started

This repository currently contains an Expo/React Native camera scaffold and a
**complete build plan**. No backend exists yet.

**→ Start with [`docs/`](./docs/README.md).**

| Document | Covers |
|---|---|
| [01 — Product](./docs/01-product.md) | What we're building, for whom, and what we're deliberately not building |
| [02 — Architecture](./docs/02-architecture.md) | System shape, repo layout, technology choices |
| [03 — AI pipeline](./docs/03-ai-pipeline.md) | Models, prompts, schemas, tools — the heart of the product |
| [04 — Data model](./docs/04-data-model.md) | Schema and the pantry reconciliation algorithm |
| [05 — API contract](./docs/05-api.md) | HTTP surface between client and backend |
| [06 — Mobile client](./docs/06-client.md) | Screens, navigation, state, capture UX |
| [07 — Cost & caching](./docs/07-cost-and-caching.md) | What a scan costs and the four layers that keep it down |
| [08 — Privacy & safety](./docs/08-privacy-safety.md) | Photo handling, allergens, food-safety claims |
| [09 — Evaluation](./docs/09-evaluation.md) | How the model choice gets proven rather than asserted |
| [10 — Roadmap](./docs/10-roadmap.md) | Nine phases, ~17–24 engineer-weeks to v1.0 |
| [11 — Risks](./docs/11-risks.md) | What could sink this, and the decisions still open |

---

## How it works

```
   📸  capture          Up to 4 photos, resized to 2576px, EXIF stripped on device
        ↓
   👁️  identify         claude-opus-5 → structured inventory, with a region-zoom
                        tool so it can read labels it can't quite make out
        ↓
   ✏️  review           You correct it. Confidence is shown, not hidden.
        ↓
   🥘  cook             claude-sonnet-5 → dishes constrained to what you have
        ↓
   📦  pantry           Persists, reconciles across scans, estimates expiry
```

Two models, chosen for different reasons: the best available vision model where
accuracy determines whether the product works at all, and a cheaper, faster model
for the text task of turning a list into recipes. Both choices are settled by a
labelled eval set rather than assumed — see
[09 — Evaluation](./docs/09-evaluation.md).

## Planned stack

| Layer | Technology |
|---|---|
| Mobile | Expo SDK 53 · React Native 0.79 · React 19 · expo-router · TypeScript |
| Backend | Python 3.12 · FastAPI · SQLAlchemy 2.0 · Alembic · ARQ |
| Data | PostgreSQL · Redis · S3-compatible object storage |
| AI | Anthropic API — `claude-opus-5` (vision), `claude-sonnet-5` (recipes) |

## What's here today

```
app/
├── _layout.tsx      bare expo-router stack
└── index.tsx        working camera screen — captures a photo, saves to gallery
assets/
docs/                ← the plan
```

The camera screen is a reasonable starting point for the capture flow. It gets
refactored in [Phase 1](./docs/10-roadmap.md#phase-1--vision--inventory):
multi-shot capture, on-device resizing, EXIF stripping, and upload instead of a
gallery write.

## Running the scaffold

```bash
npm install
npx expo start
```

Note that [Phase 0](./docs/10-roadmap.md#phase-0--repository-hygiene) fixes three
existing defects before anything else: a broken icon path in `app.json`, three
referenced asset files that don't exist, and a `package.json` script pointing at a
missing file.

## Contributing

Not yet open for contributions. Once Phase 0 lands, `CONTRIBUTING.md` will
describe the setup.
