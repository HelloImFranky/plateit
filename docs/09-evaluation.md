# 09 — Evaluation

The brief said "the best vision model". That is a claim, and claims need
evidence. This document describes how we measure it rather than assert it.

The eval harness is not a nice-to-have that arrives after launch. It is built in
**Phase 1, before the model choice is finalised**, because every later
decision — which model, which effort level, whether `inspect_region` earns its
cost, whether three photos beat two — is a question this harness answers and
nothing else can.

---

## The dataset

**Target: 120 labelled fridge photo sets.** Sixty are enough to start; the harness
runs from the first ten.

Each entry is a set of 1–4 photos of one fridge, plus a ground-truth JSON file
listing every item actually present — established by a human physically checking
the fridge at capture time, not by looking at the photos.

That distinction is the whole point. Labelling from the photo measures "did the
model see what a human can see in this image". Labelling from the fridge measures
"did the model tell the user what is in their fridge", which is the actual
product question and the one that exposes occlusion failures.

### Composition

Deliberately spread across the conditions that break things:

| Dimension | Spread |
|---|---|
| Fullness | sparse (< 10 items) · typical (10–25) · packed (25+) |
| Lighting | good interior light · dim · harsh flash · door shadow |
| Organisation | tidy · realistic clutter · items stacked and occluding |
| Containers | original packaging · unlabelled tubs · foil-wrapped · opaque |
| Cuisine and region | varied, so the canonical vocabulary is not anglocentric |
| Angle count | 1, 2, 3, and 4-photo sets of the same fridge |

The 1/2/3/4-photo sets of the *same* fridge are what make the "how many photos
should we recommend" question answerable rather than a guess.

### Ground-truth format

```json
{
  "set_id": "fridge_042",
  "photos": ["fridge_042_a.jpg", "fridge_042_b.jpg"],
  "capture_notes": "dim, packed, second photo is the door",
  "items": [
    { "canonical_name": "milk", "display_name": "Whole milk, half gallon",
      "quantity": 0.5, "unit": "gallon", "category": "dairy",
      "visible_in": [0], "occluded": false },
    { "canonical_name": "peas", "display_name": "Frozen peas",
      "quantity": 1, "unit": "bag", "category": "frozen",
      "visible_in": [], "occluded": true }
  ]
}
```

`visible_in: []` marks items that are genuinely not visible in any photo. These
are excluded from recall scoring — we do not penalise a model for failing to see
through a door — but they are counted separately as **coverage loss**, which is
the number that tells us whether the capture guidance needs work.

### Sourcing and consent

Recruited from the team, friends, and a small paid panel. Written consent to use
the photos for internal model evaluation, with an explicit note that photos are
not used for model training. Faces and identifying documents are blurred before
the photo enters the set. The dataset lives in git-lfs in a **private** repo and
is never bundled into the app or committed to the public history.

---

## Metrics

### Vision stage

Item matching between prediction and ground truth is by `canonical_name`
equality, falling back to alias-table lookup, falling back to a trigram
similarity above 0.85. Matching is bipartite and greedy by similarity — an
imperfect but stable rule, and consistency across runs matters more than
sophistication here.

| Metric | Definition | Target |
|---|---|---|
| **Recall** | matched ÷ (ground-truth items visible in at least one photo) | ≥ 0.80 |
| **Precision** | matched ÷ predicted | ≥ 0.90 |
| **F1** | harmonic mean | ≥ 0.85 |
| **Quantity MAE** | mean absolute error on quantity, for matched countable items | ≤ 1.0 |
| **Category accuracy** | correct category ÷ matched | ≥ 0.95 |
| **Hallucination rate** | predicted items matching nothing ÷ predicted | ≤ 0.05 |
| **Coverage loss** | ground-truth items visible in no photo ÷ all ground-truth | tracked, informs capture UX |
| **Confidence calibration** | Brier score, plus a reliability curve per confidence band | monotonic bands |
| **Schema validity** | responses parsing against the Pydantic model | 1.00 |
| **p50 / p95 latency** | wall clock per set | ≤ 25s / ≤ 60s |
| **Cost per set** | computed from returned `usage` | tracked |

Precision is targeted higher than recall on purpose, and the scoring reflects the
product principle: a hallucinated item is worse than a missed one, because it
breaks trust in everything else on the list.

**Calibration deserves its own treatment.** Bucket every prediction by reported
confidence (0.5–0.6, 0.6–0.7, … 0.9–1.0) and compute observed precision within
each bucket. If the 0.9+ bucket is only 70% precise, the confidence rubric in the
prompt is wrong and the review screen's three-state dot is lying to users. This
is measured every run and is a release gate.

### Recipe stage

Harder to score automatically, so it is scored in two parts.

**Deterministic checks** (must pass 100%, these are correctness not quality):

- Every ingredient marked `have: true` resolves to an item actually in the input
  pantry
- No recipe contains an ingredient in the user's allergen list, after the
  server-side filter
- No recipe exceeds `max_missing_ingredients`
- `dietary_tags` are consistent with the ingredient list (no recipe tagged
  `vegan` containing butter)
- All required schema fields present and well-formed
- Step count ≥ 3 and each step is a complete instruction, not a fragment

**Human rating**, on a rotating sample of 40 recipes per prompt version, 1–5 on:
appetising, plausible, correctly scoped to the stated time, and instructions
actually followable by someone at the stated skill level. Two raters, and
disagreements above one point are discussed rather than averaged.

An **LLM-as-judge** pass on the full set is a useful cheap proxy for the human
rating and is used for regression detection between human review cycles. It is
never the release gate on its own — a judge model scoring a sibling model's
output has correlated blind spots.

---

## The sweeps

The harness runs a matrix. This is what turns "the best vision model" into a
defended choice.

### Sweep 1 — model

`claude-opus-5` versus `claude-sonnet-5`, everything else held constant.

Both are in the high-resolution vision tier. Sonnet 5 is ~40% cheaper on both
input and output. The decision rule is stated in advance so we cannot rationalise
after seeing the numbers:

> If Sonnet 5's F1 is within **0.02** of Opus 5's, ship Sonnet 5 for the vision
> stage. Otherwise ship Opus 5.

A 2-point F1 gap is roughly one item in fifty on a typical fridge. Below that,
the cost difference wins.

### Sweep 2 — effort

`low` / `medium` / `high` / `xhigh` on whichever model wins Sweep 1.

Output tokens dominate vision cost, so this is the largest cost lever available.
Opus 5 performs unusually well at `low` and `medium` — often exceeding the higher
settings of previous generations — so this sweep is genuinely open. Rule:

> Ship the lowest effort level whose F1 is within **0.02** of the best observed.

`max_tokens` must be raised to 64000 with streaming for the `xhigh` arm, or that
arm truncates and scores falsely low. This is an easy way to run a sweep that
produces a confidently wrong answer.

### Sweep 3 — `inspect_region`

Tool enabled versus disabled. Measures whether the tool earns its ~$0.03 per
scan, and whether the 6-call cap is the right number. Reported as F1 gain per
dollar.

If the tool does not measurably improve recall on the packed and dim subsets —
the cases it exists for — it should be cut. That is the outcome we test for, not
against.

### Sweep 4 — crop resolution

1024px versus 1568px versus 2576px on the returned crops. Determines whether the
1568px cap in [03](./03-ai-pipeline.md#the-inspect_region-tool) is right or
merely plausible.

### Sweep 5 — photo count

1, 2, 3, and 4 photos of the same fridge. Produces the recall-versus-cost curve
that sets the capture UI's recommendation. The expectation is diminishing returns
after three; the sweep confirms or refutes it.

### Sweep 6 — prompt version

Every prompt change reruns the full set before it ships. A prompt edit is a model
change with the same blast radius, and it deserves the same gate.

---

## Running it

```bash
python eval/run.py --model claude-opus-5 --effort high --tool-enabled \
                   --dataset eval/dataset --out results/opus5_high.json
python eval/report.py results/*.json --compare --markdown
```

Design notes:

- Runs submit through the **Message Batches API at 50% off** where latency does
  not matter. Halving the cost of a full sweep is what makes running it on every
  prompt change affordable rather than a quarterly event.
- Results are committed as JSON, so regressions are visible in a diff.
- `report.py` emits a markdown comparison table suitable for pasting into a PR.
- Every run records model, effort, prompt version, tool config, dataset revision,
  and total cost. A result without its configuration is not a result.

## CI integration

- A **10-set smoke subset** runs on every PR that touches `plateit/ai/`. Fast,
  cheap, catches schema breakage and gross regressions.
- The **full set** runs nightly on `main` and on demand.
- A PR that drops smoke-subset F1 by more than 0.03 fails and requires an explicit
  override with a written justification in the PR description.

---

## The production feedback loop

The eval set is static and will drift from reality. The corrections users make on
the review screen are a live, growing, perfectly labelled signal — and they cost
nothing to collect.

`detections.user_action` and `detections.user_corrected_to` (see
[04](./04-data-model.md#detections)) record every accept, edit, reject, and
manual add. From Phase 7:

- **Weekly production metrics.** Rejection rate as a proxy for precision, manual
  add rate as a proxy for recall, edit rate per item category. These track the
  eval numbers; a divergence means the eval set has drifted from real fridges.
- **Dataset growth.** Users can opt in to donating a corrected scan to the eval
  set. Opt-in, never opt-out, with the photo retained under a separate consent
  and a separate retention rule.
- **Failure mining.** Item categories with the highest correction rates get
  targeted eval sets and targeted prompt work. If everyone edits the model's
  yoghurt quantities, that is a fixable, specific problem.

This is the mechanism that makes the product get better after launch rather than
merely staying the same.
