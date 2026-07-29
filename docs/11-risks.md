# 11 — Risks & Open Questions

## Risks

Ordered by expected impact. Each has a mitigation that is somewhere in the plan,
and a trigger that tells us it is happening.

---

### R1 — Vision accuracy is not good enough to be useful

**Likelihood: medium. Impact: fatal.**

Real fridges are packed, badly lit, and full of opaque containers. If recall
lands at 0.6, the review screen becomes data entry and the product has no reason
to exist.

*Mitigations:* the eval harness exists before the model choice is locked
([09](./09-evaluation.md)); `inspect_region` gives the model a way to resolve
ambiguity rather than guess; multi-photo capture attacks occlusion directly;
capture-quality guidance in the UI attacks the largest single cause of poor
recall before the model ever sees the image; `capture_feedback` turns invisible
coverage failures into a visible prompt for another photo.

*Trigger:* eval F1 below 0.80 after Sweeps 1–5.

*Response:* prompt iteration and capture-guidance work, in that order. Not a
fourth model — the sweep will already have told us that the model is not the
binding constraint. Phase 1 has two weeks of slack budgeted for exactly this.

---

### R2 — Unit economics don't work

**Likelihood: medium-high. Impact: high.**

At roughly $0.21–0.24 per loop, a heavy free user costs ~$2.26/month and the
proposed Plus cap of 150 scans costs ~$29/month to serve. See
[07](./07-cost-and-caching.md#cost-per-user-per-month).

*Mitigations:* four caching layers, of which the recipe result cache is expected
to eliminate the majority of Stage 2 calls; quotas enforced before any model call;
the effort sweep, which is the largest single cost lever; the Batch API for
everything asynchronous.

*Trigger:* measured cost per loop above $0.30, or top-decile users above $5/month.

*Response:* lower the free tier, raise Plus pricing, or lower the Plus cap — see
**Q1** below. The decision is deliberately deferred until Phase 7, when there is
real usage data, but it must not be deferred past launch.

---

### R3 — Pantry reconciliation drifts and users stop trusting it

**Likelihood: medium-high. Impact: high.**

Absence from a photo is ambiguous. Over-aggressive consumption marking deletes
real food; under-aggressive marking means the pantry only grows and eventually
becomes fiction.

*Mitigations:* the two-consecutive-miss rule; region awareness, so an unphotographed
shelf produces no miss at all; cook events explaining disappearance; `user_locked`
protecting manual edits; every automatic change surfaced with one-tap undo; a
per-item "always keep this" flag for cupboard staples.

*Trigger:* undo rate on auto-consumed items above 15%, or median pantry size
drifting steadily upward across a cohort.

*Response:* raise the miss threshold and lean harder on region awareness. If the
drift is upward rather than downward, the fix is a periodic "still got these?"
review prompt rather than more aggressive automation.

---

### R4 — Latency makes the loop feel broken

**Likelihood: medium. Impact: medium.**

A vision call with adaptive thinking over four high-res photos plus tool calls can
take 40+ seconds. Above roughly 40 seconds of blank screen, people put the phone
down and don't come back.

*Mitigations:* streaming with genuine progress events, including
`inspecting_region` reasons, which converts dead time into visible work; a lower
effort level if the sweep permits it; a suggestion of three photos rather than
four; a "notify me when done" escape hatch from Phase 4.

*Trigger:* p95 above 60s, or abandonment on the analysing screen above 10%.

---

### R5 — An allergen filter failure harms someone

**Likelihood: low. Impact: severe.**

The worst outcome this product can produce.

*Mitigations:* the deterministic server-side filter is the authority, never the
model ([08](./08-privacy-safety.md#allergens)); fail-closed on unresolvable
ingredients; the adversarial test suite as a Phase 5 exit criterion; the
non-dismissible label-checking notice; weekly review of unresolved-ingredient
logs; human-curated `canonical_items.allergens` that no model writes to.

*Trigger:* any single instance, ever. This is not a metric with a threshold.

*Response:* disable recipe generation for affected users immediately, root-cause,
and treat the resolver gap as a P0.

---

### R6 — The API key leaks or costs spike from abuse

**Likelihood: low-medium. Impact: high.**

*Mitigations:* the key never leaves the server; per-user and per-IP rate limits;
quotas checked before any model call; presigned uploads that are single-use,
size-capped, and prefixed per user; a daily spend alert at 1.5× the trailing
7-day mean; workspace-scoped keys per environment.

*Trigger:* daily spend anomaly, or an unusual scan rate from a single account.

---

### R7 — Model behaviour changes underneath us

**Likelihood: medium. Impact: medium.**

Prompts tuned against one model version can behave differently after an upgrade,
often subtly — a change in verbosity or in how literally an instruction is taken
can move recall without breaking anything visibly.

*Mitigations:* model IDs are configuration, not code; prompts are versioned and
never edited in place; the eval harness reruns on any model or prompt change and
gates the merge; every request logs its model and prompt version so a regression
can be attributed rather than guessed at.

*Trigger:* nightly eval F1 drops more than 0.03 with no code change.

---

### R8 — Users abandon after the first scan

**Likelihood: medium. Impact: high.**

The first scan is a novelty. The second is the product. If nobody returns, none
of the pantry machinery matters.

*Mitigations:* the pantry gets better on the second scan by design — reconciliation
means less review work each time; expiry notifications supply a reason to return
that isn't a habit we have to build; the "uses up your cilantro" badge makes the
app feel like it is paying attention.

*Trigger:* week-2 return rate below 15%.

*Response:* a retention problem, not an accuracy problem. Investigate before
building more features.

---

### R9 — `inspect_region` doesn't work as designed

**Likelihood: low-medium. Impact: low.**

The design assumes image blocks inside `tool_result` content behave correctly end
to end.

*Mitigation:* it is an explicit spike in the first days of Phase 1, not an
assumption carried to week four. Fallback is overlapping-quadrant tiling — more
expensive, less targeted, functionally equivalent.

---

### R10 — App Store rejection

**Likelihood: low. Impact: medium (schedule).**

*Mitigations:* in-app account deletion exists in the API contract from Phase 3;
privacy nutrition labels prepared in Phase 8; permission rationale before the OS
prompt; legal review of the food-safety and allergen language scheduled rather
than assumed.

---

## Open questions

Decisions that need making, with a recommendation and a deadline. Each is
deliberately deferred to the point where there is information to decide with —
but none is deferred past the point where it becomes expensive.

### Q1 — Pricing and tier limits

**Decide by: Phase 7.**

Free at 10 scans/month costs up to ~$2.26 to serve. Plus at 150 scans/month costs
up to ~$29. Neither number works as stated.

*Recommendation:* free at **5 scans/month** (~$1.15 worst case, likely ~$0.40
realised), Plus at **$9.99/month for 40 scans** (~$8 worst case, and realised
usage will be well under the cap for almost everyone). Revisit both once Phase 7
has three months of real distribution data rather than worst-case arithmetic.

### Q2 — Which vision model actually ships

**Decide by: end of Phase 1, from Sweep 1.**

*Recommendation:* start on `claude-opus-5` as the default because the accuracy of
everything downstream depends on this stage, and switch to `claude-sonnet-5` if
its F1 lands within 0.02. The decision rule is written down in
[09](./09-evaluation.md#sweep-1--model) precisely so it cannot be rationalised
after the numbers arrive.

### Q3 — Does `inspect_region` earn its cost

**Decide by: end of Phase 1, from Sweep 3.**

*Recommendation:* build it, measure it, and cut it if it does not improve recall
on the packed and dim subsets. It is roughly $0.03 per scan, or ~15% of the
vision stage. The sweep is designed to be able to say no.

### Q4 — Anonymous-first or auth-first

**Decide by: Phase 3.**

*Recommendation:* anonymous-first. Requiring a signup before someone has seen the
app do its one impressive thing is a large, avoidable funnel loss. The cost is the
migration path in Phase 3, which is a known and bounded piece of work.

### Q5 — Shared household pantries

**Decide by: Phase 9, on demand.**

*Recommendation:* defer. It is a genuine feature request but it forces a
permissions and conflict-resolution model that is disproportionate before there
is evidence people want it. Watch for it in support requests.

### Q6 — Photo retention default

**Decide by: Phase 8, with legal review.**

*Recommendation:* 7 days, user-configurable 1–30. Long enough for the bounding-box
overlay and a support round-trip, short enough to be defensible. Zero retention
is available to anyone who wants it via the 1-day setting.

### Q7 — Where does the backend run

**Decide by: Phase 1.**

*Recommendation:* Fly.io for the container workloads plus a managed Postgres and
Redis, with photos in Cloudflare R2 for its zero egress fees. Not load-bearing at
v1 volumes — the containerised deployment makes this reversible, which is the
point.

### Q8 — Does recipe generation need its own review step

**Decide by: Phase 2 user testing.**

*Recommendation:* no. Recipes are suggestions, not state — a bad one is ignored
at zero cost, unlike a bad pantry entry which corrupts everything downstream.
Adding a second confirmation screen to a loop that already has one would be
friction without a corresponding gain in correctness.
