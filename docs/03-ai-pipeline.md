# 03 — AI Pipeline

This is the core of the product. Two stages, two different models, chosen for
different reasons.

| Stage | Job | Model | Why this one |
|---|---|---|---|
| 1 | Photos → structured inventory | `claude-opus-5` | Strongest vision available; high-resolution tier; the accuracy of everything downstream depends on it |
| 2 | Inventory → dishes | `claude-sonnet-5` | A text task over a short list; near-Opus quality at lower cost; highly cacheable prompt |
| 3 *(optional, Phase 7)* | Name normalisation backfill | `claude-haiku-4-5` | Batch reconciliation of messy historical names; cheapest tier is sufficient |

Prices below are Anthropic first-party API rates per million tokens:

| Model | Input | Output | Context |
|---|---|---|---|
| `claude-opus-5` | $5.00 | $25.00 | 1M |
| `claude-sonnet-5` | $3.00 ($2.00 introductory through 2026-08-31) | $15.00 ($10.00 intro) | 1M |
| `claude-haiku-4-5` | $1.00 | $5.00 | 200K |

---

## Stage 1 — Vision identification

### Model choice: `claude-opus-5`

The user asked for "the best vision model". Concretely, Opus 5 is the right call
because:

- It sits in the **high-resolution vision tier**: images up to **2576 pixels on
  the long edge**, consuming up to **~4784 visual tokens** per image. The
  predecessor generations capped at 1568px. Reading a nutrition label or a
  half-obscured brand name across a shelf is exactly the task that resolution
  buys.
- Returned coordinates map **1:1 to actual image pixels** — no scale-factor
  arithmetic. This matters the moment we draw bounding boxes over the user's
  photo on the review screen.
- It supports **structured outputs**, so the inventory comes back schema-valid
  rather than as prose we regex.
- Adaptive thinking is **on by default**, which helps on the genuinely hard part
  of this task: counting partially occluded objects and reasoning about what a
  container probably holds.

`claude-sonnet-5` is also in the high-resolution tier and is a legitimate
candidate — it is roughly 40% cheaper on input and 40% cheaper on output. **We do
not assume Opus wins.** [09 — Evaluation](./09-evaluation.md) specifies the
labelled eval set that decides it, and the pipeline is written so the model ID is
a config value. If Sonnet 5 comes within a couple of points of recall on the eval
set, the economics say ship Sonnet.

### Image preparation (client side)

Done on-device with `expo-image-manipulator`, before upload:

1. Resize so the long edge is **at most 2576px**. Do not go below this for the
   identify pass — fidelity is the whole point, and downsizing to save tokens is
   a false economy when a misread label costs a wrong pantry entry.
2. Re-encode as JPEG at quality ~0.8.
3. Strip EXIF, including GPS. A fridge photo carries a home address otherwise.

Result: roughly 300–600 KB per photo, ~4784 visual tokens each.

### Multi-photo handling

Up to four photos go into a **single request** as multiple image blocks in one
user message. This is deliberate rather than one-call-per-photo:

- The model can deduplicate across angles ("the milk on the door in photo 2 is
  the milk visible at the edge of photo 1").
- One reasoning pass produces one coherent inventory, instead of three lists we
  then have to merge with heuristics.
- It is cheaper — one system prompt, one thinking budget.

The cost is a bigger single request (up to ~19K visual tokens) and a longer
latency tail. Both are acceptable; the request is streamed.

### The `inspect_region` tool

The single highest-leverage design decision in this stage. Rather than raising
thinking effort and hoping, we **give the model the ability to look closer** —
tool use is a markedly more cost-effective lever than reasoning depth on
vision tasks.

```python
{
    "name": "inspect_region",
    "description": (
        "Crop and magnify a rectangular region of one of the fridge photos. "
        "Call this whenever a label is too small to read, an item is partially "
        "occluded, or you need to count objects in a cluster. Coordinates are "
        "in pixels of the original image."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "photo_index": {"type": "integer", "description": "0-based index into the photos provided"},
            "x": {"type": "integer"},
            "y": {"type": "integer"},
            "width": {"type": "integer"},
            "height": {"type": "integer"},
            "reason": {"type": "string", "description": "What you are trying to resolve"},
        },
        "required": ["photo_index", "x", "y", "width", "height", "reason"],
        "additionalProperties": False,
    },
    "strict": True,
}
```

The backend holds the full-resolution original, crops the requested rectangle,
upscales it to **at most 1568px on the long edge** (~1600 visual tokens), and
returns it as an **image block in the tool result**. The model gets a genuine
zoom, not a re-description.

That 1568px cap is deliberate and is the main lever on this stage's variable
cost. Upscaling crops to the full 2576px budget would cost ~4784 tokens each —
three times as much — for a magnified region that rarely needs the extra pixels.
Tune it against the eval set rather than by intuition.

Further guardrails: maximum 6 `inspect_region` calls per scan (enforced by the
loop, not by prompting), minimum crop 64×64px, and coordinates clamped to image
bounds. The call cap is a cost control as much as a termination guarantee.

> **Spike required in Phase 1:** confirm image blocks inside `tool_result` content
> behave as expected end to end with the current Python SDK before committing to
> this design. The fallback, if it does not, is a pre-pass that tiles each photo
> into overlapping quadrants and sends the tiles alongside the full frame — more
> expensive and less targeted, but functionally equivalent.

### Output schema

Enforced with structured outputs — `output_config={"format": {"type":
"json_schema", "schema": ...}}` — so the response is schema-valid or it fails
loudly.

```python
class DetectedItem(BaseModel):
    display_name: str          # "Great Value 2% Milk, half gallon"
    canonical_name: str        # "milk"  — lowercase, singular, unbranded
    category: Category         # dairy | produce | meat | condiment | beverage | ...
    quantity: float | None     # null when genuinely unknowable
    unit: Unit                 # count | g | kg | ml | l | bunch | package | partial
    container: Container       # carton | jar | bag | loose | takeout_box | ...
    confidence: float          # 0.0–1.0, calibrated: see below
    freshness: Freshness       # fresh | aging | spoiled | unknown
    freshness_evidence: str | None   # "leaves are yellowing at the tips"
    photo_index: int
    bbox: BoundingBox | None   # pixel coords in the original image
    occluded: bool             # partially hidden by another item

class FridgeInventory(BaseModel):
    items: list[DetectedItem]
    unreadable_regions: list[str]   # "back of the middle shelf is fully blocked"
    capture_feedback: str | None    # "The crisper drawer isn't visible — consider a second photo"
```

Two schema decisions worth defending:

- **`canonical_name` alongside `display_name`.** The model does the normalisation
  in the same pass, which avoids a third API call purely to turn "Great Value 2%
  Milk" into "milk". Canonical names are what the pantry reconciler matches on.
- **`unreadable_regions` and `capture_feedback`.** Making the model report what
  it *couldn't* see turns an invisible failure into a visible, actionable one.
  The review screen surfaces `capture_feedback` as a prompt to take another shot.

Note that JSON Schema support has real limits: `additionalProperties: false` is
required on every object, and numeric constraints like `minimum`/`maximum` are not
enforced server-side. Confidence is bounded to 0–1 by Pydantic validation on our
side, not by the schema.

### Confidence calibration

Raw model confidence is not calibrated out of the box, and we should not pretend
otherwise. The prompt defines the scale explicitly and concretely:

- **0.9–1.0** — label is legible or the item is unmistakable and fully visible
- **0.7–0.9** — recognised by shape/colour/context, label not readable
- **0.5–0.7** — probable from context, significantly occluded
- **< 0.5** — do not report it at all

Items below 0.5 are dropped by the model. Items between 0.5 and 0.7 are surfaced
in the review screen under a collapsed "Not sure about these" section, unchecked
by default. Phase 9 of the eval harness measures whether the buckets actually
correspond to observed accuracy and adjusts the prompt's definitions until they
do.

### Request parameters

```python
response = await client.messages.create(
    model=settings.VISION_MODEL,             # "claude-opus-5"
    max_tokens=16000,
    system=[{"type": "text", "text": VISION_SYSTEM_PROMPT,
             "cache_control": {"type": "ephemeral"}}],
    output_config={
        "format": {"type": "json_schema", "schema": FridgeInventory.model_json_schema()},
        "effort": "high",
    },
    tools=[INSPECT_REGION_TOOL],
    messages=[{"role": "user", "content": [*image_blocks, {"type": "text", "text": user_instructions}]}],
)
```

Notes on each choice:

- **`max_tokens=16000`.** On Opus 5, `max_tokens` caps thinking *plus* response
  text together. A 40-item inventory is a few thousand output tokens; the rest is
  headroom for reasoning. Undersizing this truncates mid-JSON and wastes the whole
  call. If we ever raise effort to `xhigh`, this goes to 64000 and the request must
  stream.
- **`effort: "high"`.** The API default. Opus 5 performs unusually well at `low`
  and `medium`, so the eval harness sweeps all of `low`/`medium`/`high`/`xhigh`
  and we ship whichever holds recall at the lowest cost. Do not assume higher is
  better; on this model it frequently is not.
- **Thinking is left at its default** (on, adaptive). We do *not* pass
  `thinking: {"type": "disabled"}`. Disabling thinking on Opus 5 has two documented
  failure modes — tool calls occasionally get written as plain text instead of
  structured `tool_use` blocks (the call silently never runs, and the turn still
  "succeeds"), and internal tags can leak into the visible response. Given that
  this stage depends on a tool, that risk is unacceptable. Lower `effort` is the
  correct cost lever, not disabled thinking.
- **`cache_control` on the system prompt.** The vision system prompt is long
  (schema guidance, confidence rubric, category taxonomy, capture-quality
  heuristics) and identical across every user. Opus 5's minimum cacheable prefix
  is **512 tokens**, which our prompt comfortably exceeds. Cache reads cost ~0.1×.

### Streaming and progress

The request is streamed. The client gets a live progress feed over SSE:

```
uploading → analysing → inspecting a region (2/6) → 14 items found → done
```

Anything above roughly 15 seconds of blank screen reads as a hang. Streaming
`inspect_region` calls as visible progress events turns dead time into evidence
of work.

### Failure handling

- **`stop_reason == "refusal"`.** Check this *before* reading `response.content`.
  A refusal returns HTTP 200 with empty or partial content; code that indexes
  `content[0]` unconditionally crashes. Food photos are not a risk domain, but a
  photo that catches a person in the fridge door's reflection could conceivably
  trip a classifier. The user-facing behaviour is "we couldn't process that
  photo, try another angle" — never a 500.
- **`stop_reason == "max_tokens"`.** Retry once with `max_tokens` doubled and
  streaming enabled. Log it; repeated occurrences mean the schema or prompt is
  too verbose.
- **Rate limits and 5xx.** The SDK retries with backoff by default. The ARQ job
  retries up to 3 times with jitter on top of that, then marks the scan `failed`
  with a user-visible message.
- **Schema validation failure.** Should be impossible with structured outputs,
  but Pydantic still validates on receipt. On failure, log the raw response and
  fail the scan rather than committing partial garbage to the pantry.

---

## Stage 2 — Recipe generation

### Model choice: `claude-sonnet-5`

A different model, and for a reason rather than for novelty:

- **This is not a vision task.** The input is a JSON list of 10–40 items plus a
  short preferences object. Paying Opus rates for text generation over a small
  structured input is waste.
- Sonnet 5 reaches near-Opus quality on general generation, at $3/$15 versus
  $5/$25 — and $2/$10 during the introductory period through 2026-08-31.
- The output is long relative to the input (4–6 full recipes with steps), and
  output tokens are where the money is. A 40% cut on output rate is the single
  biggest cost lever in the pipeline.
- The system prompt is **completely stable** across users, so prompt caching
  works exceptionally well here.

**Escalation path:** a "chef mode" that runs the same prompt on `claude-opus-5`
for users with tight simultaneous constraints (strict allergen set + macro targets
+ a specific cuisine). Gated behind the paid tier. Same prompt, same schema, one
config value.

### Prompt caching design

This is where the caching plan actually pays. Caching is a **prefix match** —
render order is `tools` → `system` → `messages`, and any byte change anywhere in
the prefix invalidates everything after it. So the layout is deliberate:

```
┌─ system (cached, breakpoint here) ────────────────────────┐
│  • Role and culinary standards                            │
│  • Output schema guidance and hard rules                  │
│  • Substitution rules and pantry-staple definitions       │
│  • Technique guidance by cuisine                          │
│  • Worked examples of good and bad suggestions            │
│    → deliberately written to exceed 1024 tokens           │
└───────────────────────────────────────────────────────────┘
┌─ messages (never cached — varies every request) ──────────┐
│  • The pantry inventory JSON                              │
│  • Dietary preferences, allergens, dislikes               │
│  • Meal type, time limit, max missing ingredients         │
│  • Items expiring soonest, flagged "use these first"      │
└───────────────────────────────────────────────────────────┘
```

Sonnet 5's minimum cacheable prefix is **1024 tokens**. A short system prompt
silently fails to cache — no error, just `cache_creation_input_tokens: 0`. This
is a real trap, and it inverts the usual instinct to keep prompts terse: here,
writing a *substantial* system prompt is what makes it cacheable at all. The
culinary guidance is genuinely useful content, so this costs us nothing.

Three rules protect the cache, and they are worth writing into the code review
checklist:

1. **Never interpolate anything volatile into the system prompt** — no
   timestamps, no user ID, no "today is Tuesday". A `datetime.now()` in the system
   prompt invalidates the cache on every single request.
2. **Serialise tools and JSON deterministically** — `sort_keys=True`, no set
   iteration.
3. **Assert the cache is working.** Log `usage.cache_read_input_tokens` on every
   call and alert if it is zero across repeated requests. Silent cache
   invalidation is the single most common way this goes wrong and it produces no
   error, only a bill.

Default TTL is 5 minutes, which breaks even at two requests. If traffic proves
bursty enough that gaps routinely exceed 5 minutes, switch the recipe system
prompt to `ttl: "1h"` — but note the write cost doubles (2× rather than 1.25×),
so it needs at least three reads to pay off.

### Output schema

```python
class RecipeIngredient(BaseModel):
    canonical_name: str
    display_name: str
    quantity: float | None
    unit: Unit
    have: bool                 # already in the pantry?
    pantry_item_id: str | None # set when have=True — links UI to real state
    substitutable_with: list[str]

class Recipe(BaseModel):
    title: str
    summary: str               # one sentence, appetite-forward
    cuisine: str
    servings: int
    prep_minutes: int
    cook_minutes: int
    difficulty: Difficulty     # easy | medium | hard
    ingredients: list[RecipeIngredient]
    steps: list[str]
    uses_expiring: list[str]   # canonical names this dish helps use up
    dietary_tags: list[str]    # vegetarian | vegan | gluten_free | dairy_free | ...
    allergen_warnings: list[str]

class RecipeSuggestions(BaseModel):
    recipes: list[Recipe]
    notes: str | None          # "Adding one onion would unlock four more dishes"
```

The `pantry_item_id` link is what makes the UI good: "You have 7 of 8
ingredients" is computed from real state, not from string matching a recipe blob.

### Ranking

The model is asked to rank, and the backend re-ranks deterministically because
ranking is a business rule, not a language task:

```
score = 3.0 × (expiring items used)
      - 2.0 × (missing ingredients)
      + 1.0 × (dietary preference match)
      - 0.5 × (total minutes ÷ 30)
      - 1.5 × (difficulty above the user's stated skill level)
```

Weights are starting values, tuned against user behaviour once there is any.

### Request parameters

```python
response = await client.messages.create(
    model=settings.RECIPE_MODEL,             # "claude-sonnet-5"
    max_tokens=16000,
    system=[{"type": "text", "text": RECIPE_SYSTEM_PROMPT,
             "cache_control": {"type": "ephemeral"}}],
    output_config={
        "format": {"type": "json_schema", "schema": RecipeSuggestions.model_json_schema()},
        "effort": "medium",
    },
    messages=[{"role": "user", "content": build_inventory_message(pantry, prefs, request)}],
)
```

`effort: "medium"` is the starting point — recipe generation is closer to
"generate well-structured content from a clear brief" than to "reason through a
hard problem", and Sonnet 5 at `medium` is comparable to the previous generation
at `high`. The eval sweep confirms or moves it.

---

## Stage 3 (optional, Phase 7) — Normalisation backfill

Stage 1 emits `canonical_name` inline, so there is no per-scan third call. But
over months, canonical names drift: `scallion`, `green onion`, and `spring onion`
end up as three entries for one ingredient.

The fix is a weekly reconciliation job over the `canonical_items` table using
`claude-haiku-4-5` — the cheapest tier is entirely sufficient for "are these two
strings the same food?" — submitted through the **Message Batches API at 50% off**
since nothing about it is latency-sensitive. Merges are proposed, not applied;
a human approves the merge list before it runs.

---

## Cross-cutting engineering rules

### Always use the official SDK

All calls go through the `anthropic` Python SDK, never raw `httpx`. The SDK
handles retries on 429/5xx, connection errors, and streaming reassembly. Mixing
raw HTTP into a Python project to "keep it light" means reimplementing all of it
badly.

### Typed exceptions, caught as a chain

Not one broad `except APIStatusError`. Most-specific-first, because retryable and
non-retryable failures need different handling:

```python
try:
    response = await client.messages.create(...)
except anthropic.NotFoundError:        # bad model ID — config error, page someone
    ...
except anthropic.RateLimitError:       # back off, retry
    ...
except anthropic.APIStatusError as e:  # other non-2xx
    ...
except anthropic.APIConnectionError:   # network, before a response
    ...
```

### Prompt versioning

Every prompt lives in `plateit/ai/prompts/` as a versioned module
(`vision_v3.py`), and every request logs the version alongside its usage. When
recall drops, we need to know which prompt produced which result. Prompts are
never edited in place — a change is a new version.

### Usage logging

Every call writes a row: model, prompt version, `input_tokens`,
`output_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`,
latency, `stop_reason`, and computed cost. Note that `input_tokens` is the
*uncached remainder only* — total prompt size is the sum of all three input
fields. Getting this wrong makes cost dashboards read low and cache hit rates
read as failures. See [07 — Cost & caching](./07-cost-and-caching.md).

### Model IDs are configuration

`VISION_MODEL` and `RECIPE_MODEL` are environment variables with the values above
as defaults. Swapping a model for an eval run, or rolling back a regression, must
not require a deploy.
