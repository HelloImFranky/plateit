# PlateIt — Planning Documents

PlateIt turns a photo of your fridge into a list of what you have, and then into
dishes you can actually cook tonight.

These documents are the complete plan for building it. They were written against
the repository as it stood at commit `082afde`, which contained an Expo/React
Native camera scaffold and nothing else.

## Read in this order

| # | Document | What it answers |
|---|----------|-----------------|
| 01 | [Product](./01-product.md) | What are we building, for whom, and what are we deliberately not building |
| 02 | [Architecture](./02-architecture.md) | System shape, repo layout, technology choices and why |
| 03 | [AI pipeline](./03-ai-pipeline.md) | Which models, which prompts, which schemas — the heart of the product |
| 04 | [Data model](./04-data-model.md) | Database schema and the pantry reconciliation algorithm |
| 05 | [API contract](./05-api.md) | HTTP surface between client and backend |
| 06 | [Mobile client](./06-client.md) | Screens, navigation, state, capture UX |
| 07 | [Cost & caching](./07-cost-and-caching.md) | What a scan costs and the four layers that keep it down |
| 08 | [Privacy & safety](./08-privacy-safety.md) | Photo handling, allergens, food-safety claims |
| 09 | [Evaluation](./09-evaluation.md) | How we prove a model choice rather than assert it |
| 10 | [Roadmap](./10-roadmap.md) | Phases, tasks, sequencing, estimates |
| 11 | [Risks & open questions](./11-risks.md) | What could sink this, and what still needs a decision |

## The one-paragraph summary

A user photographs their fridge from one to four angles. The Expo client
downsizes each photo to 2576px on the long edge, strips EXIF, and uploads it to
object storage via a presigned URL. A Python/FastAPI backend enqueues a scan
job. The job sends the photos to **Claude Opus 5** — the strongest vision model
available and the one in the high-resolution tier — with a strict JSON schema and
a region-inspection tool, and gets back a structured inventory: item, category,
quantity, container, confidence, visible freshness cues. The user reviews and
corrects that list, which commits it to a persistent pantry. Recipe generation is
a **second, cheaper model** — **Claude Sonnet 5** — because it is a text task over
a short structured list, and because the culinary system prompt is stable enough
to sit behind a prompt-cache breakpoint. Recipes come back as structured objects
that reference pantry item IDs, so the UI can show "you have 7 of 8 ingredients"
and the missing one goes straight to a shopping list.

Two model families, chosen for different reasons, measured against a labelled
eval set rather than assumed.

## Status

Planning only. No application code has been written against this plan yet.
[Roadmap → Phase 0](./10-roadmap.md#phase-0--repository-hygiene) is the first
executable work item, and it starts by fixing three defects that already exist in
the scaffold.
