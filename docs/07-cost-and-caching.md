# 07 — Cost & Caching

Every completed loop makes two model calls, one of which is expensive. This
document works out what that costs and what keeps it down. The numbers here are
estimates built from published token rates and reasonable assumptions about
prompt and response sizes — they are for architectural decision-making, and they
are replaced by measured values as soon as Phase 1 is running.

## Rates

| Model | Input / MTok | Output / MTok |
|---|---|---|
| `claude-opus-5` | $5.00 | $25.00 |
| `claude-sonnet-5` | $3.00 (intro $2.00 through 2026-08-31) | $15.00 (intro $10.00) |
| `claude-haiku-4-5` | $1.00 | $5.00 |

Modifiers that matter:

- **Cache read: ~0.1×** the base input rate.
- **Cache write: 1.25×** for the default 5-minute TTL, **2×** for the 1-hour TTL.
- **Message Batches API: 50% off** everything, for anything not latency-sensitive.
- A high-resolution image is up to **~4784 visual tokens** at 2576px on the long
  edge.

## Cost of one vision scan

Assumptions: two photos, ~1500-token system prompt, ~250-token tool definition,
two `inspect_region` crops at the 1568px cap, ~20 items detected, adaptive
thinking on at `effort: "high"`.

| Component | Tokens | Rate | Cost |
|---|---:|---|---:|
| Photos (2 × 4784) | 9,568 | $5/M | $0.0478 |
| Crops (2 × ~1600) | 3,200 | $5/M | $0.0160 |
| User instructions | 200 | $5/M | $0.0010 |
| System + tools (cache **read**) | 1,750 | $0.50/M | $0.0009 |
| Output: thinking + inventory JSON | ~4,000 | $25/M | $0.1000 |
| **Total, steady state** | | | **~$0.166** |

The first call of each 5-minute window pays a cache *write* on the 1,750-token
prefix instead — about $0.011 rather than $0.0009. Immaterial.

Two observations that should shape where effort goes:

1. **Output dominates.** Thinking plus JSON is ~60% of the cost. This is why the
   `effort` sweep in [09 — Evaluation](./09-evaluation.md) matters more than any
   input-side optimisation, and why Opus 5's unusually strong performance at
   `low`/`medium` is worth testing rather than assuming.
2. **Crops are the controllable input cost.** Capping crop resolution at 1568px
   rather than 2576px saves ~$0.03 per scan at two crops. The 6-call ceiling
   bounds the worst case at ~$0.06 of crops.

A three-photo scan adds ~$0.024. Four photos, ~$0.048.

## Cost of one recipe generation

Assumptions: ~1800-token cached system prompt, ~850 tokens of inventory and
preferences, five recipes out, `effort: "medium"`.

| Component | Tokens | Intro rate | Cost | Standard rate | Cost |
|---|---:|---|---:|---|---:|
| System (cache read) | 1,800 | $0.20/M | $0.0004 | $0.30/M | $0.0005 |
| Inventory + prefs | 850 | $2/M | $0.0017 | $3/M | $0.0026 |
| Output: thinking + recipes | ~4,500 | $10/M | $0.0450 | $15/M | $0.0675 |
| **Total** | | | **~$0.047** | | **~$0.071** |

Running this stage on `claude-opus-5` instead would cost roughly **$0.12** —
about 2.5× — for a task that is text generation over a short structured list.
That gap is the entire justification for using a second, different model, and it
compounds because users generate recipes far more often than they scan.

## Cost of a full loop

| | Introductory | Standard |
|---|---:|---:|
| Vision scan | $0.166 | $0.166 |
| Recipe generation | $0.047 | $0.071 |
| **Total** | **~$0.21** | **~$0.24** |

Against the $0.25 target in [01 — Product](./01-product.md#success-metrics), that
is inside the line but with no slack. The caching layers below are not an
optimisation to do later; they are what makes the unit economics work at all.

## Cost per user per month

Worst case, at the tier limits in [05 — API](./05-api.md#rate-limits-and-quotas):

| Tier | Scans | Recipe gens | Assumed cache miss rate | Monthly cost |
|---|---:|---:|---:|---:|
| `free` | 10 | 40 | 30% | ~$2.26 |
| `plus` | 150 | ~200 | 30% | ~$29.20 |

**Both of these need attention before launch, and the plan says so rather than
burying it.**

- A free user who maxes out costs ~$2.26/month. That is survivable only if a
  minority max out — realistically most free users scan two or three times a
  month, landing nearer $0.50. Instrument this in Phase 1 and revisit the free
  limit with real data before it becomes an unpleasant surprise.
- The `plus` cap of 150 scans is unpriceable at ~$29/month of cost. Either the
  cap comes down to ~40 scans (~$8/month of cost, priceable at $9.99) or Plus is
  priced well above $30. **This is an open decision** — see
  [11 — Risks & open questions](./11-risks.md).

---

## The four caching layers

Each catches a different kind of repetition. Together they should take the
effective cost per active user well below the raw per-loop figure.

### Layer 1 — Photo deduplication (avoids the vision call entirely)

The client computes a perceptual hash of each prepared photo and sends it with
`POST /v1/scans`. If every hash in a submission matches a scan by the same user
within the last 6 hours, the stored detections are returned immediately with
`cached: true` and **no model call is made**.

Catches: accidental double-taps, retry after a network failure, a user
re-analysing without changing anything. Small but free.

Hamming distance threshold of 5 on a 64-bit pHash, tuned so that a genuinely
re-photographed fridge with one item moved does *not* hit the cache.

### Layer 2 — Recipe result cache (avoids the recipe call)

Cache key:

```
sha256(sorted(pantry canonical_item_ids)
       + sorted(diets) + sorted(allergens) + sorted(dislikes)
       + meal_type + max_missing + time_limit
       + recipe_prompt_version)
```

Stored in Postgres with a 7-day TTL. Deliberately keyed on **canonical item IDs,
not quantities** — going from 6 eggs to 4 eggs does not change what you can cook,
and treating it as a different pantry would throw away nearly every hit.

This is the highest-value layer. A user who opens the recipes tab three times in
an evening pays for one generation. Expected hit rate in steady state: 60–75%.

Invalidated by: a confirmed scan that changes the pantry's canonical item set, a
preferences change, or a prompt version bump.

### Layer 3 — Prompt caching (reduces the cost of calls we do make)

Covered in detail in [03 — AI pipeline](./03-ai-pipeline.md#prompt-caching-design).
The essentials:

- Both system prompts sit behind a `cache_control` breakpoint.
- Minimum cacheable prefix is **512 tokens on Opus 5** and **1024 on Sonnet 5**.
  A prompt below the threshold silently does not cache — no error, just
  `cache_creation_input_tokens: 0` forever. Both our prompts are written to
  comfortably exceed it.
- Nothing volatile goes in the prefix. No timestamps, no user IDs, no
  `datetime.now()`. Tools and JSON serialise deterministically.
- **Verification is mandatory, not optional.** Log
  `usage.cache_read_input_tokens` on every call. An alert fires if the rolling
  hourly cache-read ratio drops below 50%. Silent cache invalidation is the most
  common way this goes wrong, and its only symptom is the bill.

Note when reading usage: `input_tokens` is the **uncached remainder only**. Total
prompt size is `input_tokens + cache_creation_input_tokens +
cache_read_input_tokens`. Dashboards that use `input_tokens` alone under-report
prompt size and make caching look broken when it is working.

### Layer 4 — Batch API for anything asynchronous

50% off, up to 24-hour turnaround. Everything that does not block a user goes
here:

- Weekly canonical-item normalisation on `claude-haiku-4-5` (see
  [03 — Stage 3](./03-ai-pipeline.md#stage-3-optional-phase-7--normalisation-backfill))
- Nightly expiry-risk summaries that feed push notifications
- Weekly meal plans (a Phase 7+ feature)
- Eval harness runs — the full labelled set through the Batch API costs half as
  much as interactive calls, which materially changes how often we can afford to
  re-run it

---

## Non-caching cost controls

**Quotas.** Enforced in middleware against `usage_events`, before any model call.
Cache hits do not count — the cost-saving path and the generous-feeling path are
the same path, which is a happy alignment worth preserving.

**Effort tuning.** The single largest lever on the vision stage, because output
tokens dominate. The eval sweep tests `low` / `medium` / `high` / `xhigh` and
ships the lowest setting that holds recall. On Opus 5 specifically, lower effort
settings perform unusually well — assuming `xhigh` is better would be both
expensive and possibly wrong.

**Never disable thinking as a cost measure.** On Opus 5, `thinking: {"type":
"disabled"}` risks tool calls being emitted as plain text — the call silently
never runs, the turn still reports success, and in a tool-dependent stage like
ours that is a correctness bug that costs a whole scan. It can also leak internal
tags into output. Lower `effort` is the correct lever and gets most of the
saving.

**Right-sized `max_tokens`.** Undersizing truncates mid-JSON and wastes the
entire call. Oversizing costs nothing by itself, since billing is on tokens
actually produced. Err generous. Remember that on Opus 5 `max_tokens` caps
thinking *and* response text together.

**Photo count guidance.** Each additional photo is ~$0.024. The capture UI
suggests three (compartment, door, drawer) rather than encouraging four — the
marginal recall gain from a fourth angle is small, and the eval set measures
exactly this trade-off.

---

## Observability

Every model call writes a `usage_events` row (see
[04 — Data model](./04-data-model.md#usage_events)) with all four token counts,
model, prompt version, effort, latency, `stop_reason`, and a cost computed at
write time from a versioned rate table. Cost is stored, not derived at read time,
so that a future price change does not rewrite history.

Dashboards:

| Metric | Alert threshold |
|---|---|
| Cost per completed loop, p50 / p95 | p95 > $0.40 |
| Cache read ratio, per stage | < 50% hourly |
| Recipe cache hit rate | < 50% over 24h |
| Scan p50 / p95 latency | p95 > 60s |
| `stop_reason` distribution | any `refusal` or `max_tokens` > 1% |
| Spend per user, top decile | manual review weekly |
| Daily spend | > 1.5× trailing 7-day mean |

The `stop_reason` distribution alert is worth calling out: a rise in
`max_tokens` means the schema or prompt has grown past its budget and scans are
being silently wasted, which shows up as cost long before it shows up as a bug
report.
