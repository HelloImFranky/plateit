# 04 — Data Model

PostgreSQL. SQLAlchemy 2.0 async ORM, Alembic migrations. IDs are UUIDv7 (time
sortable, no coordination). All timestamps `timestamptz`, always UTC.

## Entity overview

```
users ──┬── preferences (1:1)
        ├── devices (1:N)
        ├── scans (1:N) ── detections (1:N)
        ├── pantry_items (1:N)
        ├── recipes (1:N) ── recipe_ingredients (1:N)
        ├── cook_events (1:N)
        └── shopping_list_items (1:N)

canonical_items ── referenced by detections, pantry_items,
                   recipe_ingredients, shopping_list_items
```

`canonical_items` is the spine. Everything that names a food points at it, which
is what makes "do I have this?" a join rather than a string comparison.

---

## Tables

### `users`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `created_at` | timestamptz | |
| `auth_provider` | text | `apple` \| `google` \| `anonymous` |
| `provider_subject` | text | Stable subject from the ID token; unique per provider |
| `email` | text, nullable | Apple relay addresses are common; do not assume presence |
| `tier` | text | `free` \| `plus` |
| `deleted_at` | timestamptz, nullable | Soft delete; hard purge job runs 30 days later |

Phase 1 and 2 run on anonymous device-scoped users so the loop is testable before
auth exists. Phase 3 adds a one-time upgrade path that attaches an anonymous
user's pantry to a real identity — losing a user's first pantry at sign-up is an
avoidable and very annoying bug.

### `preferences`

| Column | Type | Notes |
|---|---|---|
| `user_id` | uuid | PK, FK → users |
| `diets` | text[] | `vegetarian`, `vegan`, `pescatarian`, `halal`, `kosher`, ... |
| `allergens` | text[] | Canonical allergen keys — see [08](./08-privacy-safety.md) |
| `dislikes` | text[] | Canonical item names to avoid |
| `preferred_cuisines` | text[] | |
| `skill_level` | text | `beginner` \| `intermediate` \| `confident` |
| `household_size` | int | Default servings |
| `unit_system` | text | `metric` \| `imperial` |
| `max_missing_ingredients` | int | Default 2 |
| `default_time_limit_minutes` | int | Default 45 |

### `canonical_items`

The reference table of foods. Seeded from a curated list of roughly 1,200 common
household ingredients; grows as unmatched `canonical_name` values arrive from the
vision model and get promoted by the weekly reconciliation job.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `name` | text | Unique, lowercase, singular — `milk`, `scallion`, `chicken thigh` |
| `category` | text | |
| `aliases` | text[] | `green onion`, `spring onion` → `scallion` |
| `typical_shelf_life_days` | int, nullable | Refrigerated, from opening or purchase |
| `shelf_life_basis` | text | `purchase` \| `opening` \| `none` |
| `allergens` | text[] | Deterministic allergen mapping — **not** model-derived |
| `is_pantry_staple` | bool | Salt, oil, flour — assumed present unless told otherwise |
| `default_unit` | text | |

Indexes: unique on `name`; GIN on `aliases`; GIN trigram on `name` for fuzzy
matching in reconciliation.

`allergens` here is the load-bearing safety column. It is human-curated and never
written by a model. See [08](./08-privacy-safety.md).

### `scans`

One row per capture session.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `user_id` | uuid | FK |
| `created_at` | timestamptz | |
| `status` | text | `queued` \| `analysing` \| `review` \| `confirmed` \| `failed` |
| `photo_keys` | text[] | Object-storage keys, 1–4 |
| `photo_phashes` | text[] | Perceptual hashes, for the dedup cache |
| `model` | text | e.g. `claude-opus-5` |
| `prompt_version` | text | e.g. `vision_v3` |
| `effort` | text | |
| `usage` | jsonb | Full usage object, all four token fields |
| `cost_micros` | bigint | Computed at write time; rates change, records shouldn't |
| `latency_ms` | int | |
| `stop_reason` | text | |
| `error` | text, nullable | |
| `raw_response` | jsonb, nullable | Retained 14 days for debugging, then nulled |
| `confirmed_at` | timestamptz, nullable | |

### `detections`

The model's raw output for a scan, before user correction. Kept separately from
`pantry_items` on purpose: this is the immutable record of what the model said,
and the diff between it and what the user confirmed is our free, continuously
growing eval signal.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `scan_id` | uuid | FK |
| `canonical_item_id` | uuid, nullable | Null when the name matched nothing known |
| `raw_canonical_name` | text | Exactly what the model emitted |
| `display_name` | text | |
| `category` | text | |
| `quantity` | numeric, nullable | |
| `unit` | text | |
| `container` | text | |
| `confidence` | numeric | 0–1 |
| `freshness` | text | |
| `freshness_evidence` | text, nullable | |
| `photo_index` | int | |
| `bbox` | jsonb, nullable | `{x, y, width, height}` in original pixels |
| `occluded` | bool | |
| `user_action` | text | `accepted` \| `edited` \| `rejected` \| `pending` |
| `user_corrected_to` | jsonb, nullable | The corrected values, when edited |

`user_action` and `user_corrected_to` are the product's most valuable dataset.
Every correction is a labelled example. Phase 7 feeds them back into the eval set.

### `pantry_items`

The user's live inventory. This is state, not a log.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `user_id` | uuid | FK |
| `canonical_item_id` | uuid | FK |
| `display_name` | text | Preserves brand/size for the UI |
| `quantity` | numeric, nullable | |
| `unit` | text | |
| `state` | text | `active` \| `consumed` \| `discarded` |
| `source` | text | `scan` \| `manual` \| `shopping_list` |
| `first_seen_at` | timestamptz | Drives expiry estimation |
| `last_seen_at` | timestamptz | Drives absence detection |
| `missed_scan_count` | int | Consecutive scans where this was absent |
| `estimated_expiry` | date, nullable | |
| `expiry_source` | text | `shelf_life_table` \| `visible_freshness` \| `user` |
| `user_locked` | bool | User edited it; reconciliation must not overwrite |
| `state_changed_at` | timestamptz | |

Partial index on `(user_id)` where `state = 'active'` — that predicate is in
essentially every read query.

`user_locked` deserves emphasis: when a user manually corrects a quantity, an
automated snapshot must never silently overwrite it. Losing a user's edit is the
fastest way to make them stop trusting the pantry.

### `recipes` and `recipe_ingredients`

Generated recipes are persisted so they can be revisited, favourited, and cooked
later.

`recipes`: `id`, `user_id` (nullable — global cached recipes have none),
`title`, `summary`, `cuisine`, `servings`, `prep_minutes`, `cook_minutes`,
`difficulty`, `steps` (jsonb array), `dietary_tags`, `allergen_warnings`,
`source_model`, `prompt_version`, `cache_key`, `created_at`, `favourited_at`.

`recipe_ingredients`: `id`, `recipe_id`, `canonical_item_id`, `display_name`,
`quantity`, `unit`, `substitutable_with` (text[]).

`cache_key` is a hash of `(sorted canonical item IDs, dietary prefs, meal type,
constraints, prompt version)`. Identical inputs return persisted recipes without
a model call — see [07](./07-cost-and-caching.md).

### `cook_events`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `user_id` | uuid | FK |
| `recipe_id` | uuid | FK |
| `cooked_at` | timestamptz | |
| `servings_made` | int | |
| `consumed_items` | jsonb | `[{pantry_item_id, quantity_used, fully_consumed}]` |
| `rating` | int, nullable | 1–5, optional |

Drives pantry decrement, "cook again" suggestions, and — usefully —
reconciliation, since an item consumed by cooking should not count as a
reconciliation miss.

### `shopping_list_items`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `user_id` | uuid | FK |
| `canonical_item_id` | uuid | FK |
| `display_name` | text | |
| `quantity` | numeric, nullable | |
| `unit` | text | |
| `source_recipe_id` | uuid, nullable | |
| `checked` | bool | |
| `created_at`, `checked_at` | timestamptz | |

When an item is checked off, it optionally creates a `pantry_items` row with
`source = 'shopping_list'` — so the pantry stays current between scans.

### `usage_events`

Append-only cost ledger. One row per model call, written even for failures.

`id`, `user_id`, `kind` (`vision` \| `recipes` \| `normalisation`), `model`,
`prompt_version`, `input_tokens`, `output_tokens`, `cache_read_input_tokens`,
`cache_creation_input_tokens`, `cost_micros`, `latency_ms`, `stop_reason`,
`created_at`.

This is the table quotas and cost dashboards read from. Cost is computed at write
time from a rate table so historical records stay accurate when prices change.

---

## Pantry reconciliation

The genuinely hard algorithm in this product.

**The problem.** Each scan is a *snapshot*, not a diff. The camera sees what is
visible now. Absence from a photo is ambiguous: the item may be gone, or behind
the orange juice, or in the drawer the user didn't photograph. Treating every
absence as consumption deletes real food; treating no absence as consumption
means the pantry only ever grows.

**The algorithm**, run when a user confirms a scan:

```
For each confirmed detection D:
    Find candidate matches among the user's active pantry_items:
      1. exact canonical_item_id match                        → strong
      2. canonical name in the item's aliases                 → strong
      3. trigram similarity on display_name > 0.6 within the
         same canonical_item_id                               → weak, used to
                                                                pick between
                                                                multiple matches

    If a match is found:
        last_seen_at   = now
        missed_scan_count = 0
        quantity       = D.quantity, unless user_locked
        freshness/expiry refreshed from visible evidence
    Else:
        Insert a new pantry_item (state=active, first_seen_at=now)

For each active pantry_item P not matched by this scan:
    If P was consumed by a cook_event since P.last_seen_at:
        state = consumed              # explained; not a miss
    Else if P's canonical item is a pantry staple (oil, condiments):
        leave active                  # these live in cupboards and door shelves
    Else if any photo covered P's last known bbox region:
        missed_scan_count += 1        # we actually looked there
    Else:
        leave unchanged               # we didn't look; absence proves nothing

    If missed_scan_count >= 2:
        state = consumed
        # surfaced in the UI as "we think you finished this" with one-tap undo
```

Four properties this design is buying:

1. **Absence needs corroboration.** Two consecutive misses, not one. A single bad
   camera angle cannot wipe the pantry.
2. **Region awareness.** If no photo covered the shelf where the milk was, we
   don't count a miss at all. This requires storing `bbox` on detections, which is
   why the vision schema carries it.
3. **Cooking explains disappearance.** An item used by a `cook_event` transitions
   to `consumed` cleanly rather than through the miss counter.
4. **Reversibility.** Every automatic state change is undoable in one tap, and
   `user_locked` items are never touched.

**Known limitation, stated plainly:** opaque containers and freezer drawers will
be wrong. The mitigation is the manual-add path in the review screen and a
per-item "always keep this in my pantry" flag, not a cleverer algorithm.

---

## Expiry estimation

```
estimated_expiry = first_seen_at + canonical_items.typical_shelf_life_days
```

adjusted by visible freshness evidence from the vision pass:

| `freshness` | Adjustment |
|---|---|
| `fresh` | none |
| `aging` | remaining shelf life × 0.5 |
| `spoiled` | expiry = today; flagged for immediate review |
| `unknown` | none |

A user-set expiry always wins and sets `expiry_source = 'user'`.

These are estimates and are labelled as such in the UI, without exception. See
[08 — Privacy & safety](./08-privacy-safety.md#food-safety).

---

## Retention

| Data | Retention |
|---|---|
| Fridge photos | 7 days default, user-configurable 1–30 days; bucket lifecycle rule |
| `scans.raw_response` | 14 days, then nulled |
| `detections` | Kept — small, and it is the eval dataset |
| `pantry_items` | Life of the account |
| `usage_events` | 24 months, for cost analysis |
| Deleted accounts | Soft-deleted immediately, hard-purged after 30 days |
