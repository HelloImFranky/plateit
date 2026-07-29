# 01 — Product Definition

## The problem

People throw away food they forgot they had, and order takeout while holding the
ingredients for a decent meal. The friction is not cooking skill — it is
*inventory awareness*. Nobody maintains a pantry spreadsheet. But everybody can
point a camera at a shelf.

## The product

**PlateIt** is a mobile app with one core loop:

```
   photograph the fridge
          ↓
   see what's in it, as a list
          ↓
   get dishes you can cook with it
          ↓
   cook one; the pantry updates
```

Everything else in this plan exists to make that loop faster, cheaper, or more
accurate on the second run than the first.

## Target user

Primary: a household cook, 25–45, who shops weekly, cooks 3–5 dinners a week, and
already owns a smartphone with a decent camera. They are not tracking macros and
not running a restaurant. They want the answer to "what's for dinner" in under a
minute.

Secondary (later phases): someone actively trying to reduce food waste, who cares
about the expiry-tracking and "use this first" features more than the recipes.

## The core loop, in detail

1. **Capture.** The user opens the app, taps the shutter. A framing overlay
   suggests standing back far enough to get a whole shelf. They can take up to
   four photos — typically main compartment, door, crisper drawer. There is no
   requirement to move items around.
2. **Identify.** The photos go to a vision model. Within roughly 15–40 seconds the
   user sees a list: `Whole milk · half gallon · 80% confidence`, `Eggs · ~6
   remaining · 92%`, `Cilantro · one bunch, wilting · 71%`.
3. **Review.** This screen is non-negotiable. The user can delete a wrong item,
   fix a quantity, add something the camera couldn't see (frozen peas in the
   drawer, the spice rack). Corrections are the training signal for our own eval
   set and the safeguard against silently wrong state.
4. **Cook.** The confirmed list produces 3–6 dish suggestions, ranked by how few
   ingredients are missing and how soon something will spoil. Each dish shows
   have/missing ingredients, time, difficulty, and steps.
5. **Consume.** Tapping "I cooked this" decrements the pantry. Missing
   ingredients can be pushed to a shopping list.

## What "done" looks like for v1

A user can complete the loop end to end, twice, a week apart, and the second scan
correctly recognises that the milk from last week is still there and the cilantro
is gone.

## Scope

### In scope for v1.0 (Phases 0–4)

- Multi-photo capture with on-device downsizing
- Vision-based item identification with confidence scores
- User review and correction of the detected inventory
- Persistent pantry that survives across scans and reconciles snapshots
- Recipe generation constrained to what is actually in the pantry
- Cook-to-decrement
- Estimated expiry dates and "use these first" ordering
- Accounts, so the pantry follows the user across devices

### In scope for v1.1 (Phases 5–7)

- Dietary preferences, allergens, dislikes
- Deterministic server-side allergen filtering
- Shopping list generation from missing ingredients
- Cost controls: quotas, tiering, caching hardening
- Push notifications for expiring items

### Explicitly out of scope

These are cut deliberately, not forgotten:

- **Barcode scanning.** It works, but it solves a different problem (packaged
  goods you're actively holding) and it makes the vision path feel optional. Post
  v1.1 at the earliest.
- **Nutrition tracking / calorie logging.** Different product, different
  regulatory posture, different user.
- **Grocery delivery integration.** Partnership-shaped, not engineering-shaped.
- **Social features.** No feeds, no sharing, no following.
- **Web app.** The camera is the product. Mobile only.
- **Offline mode.** Both models are network calls. The app degrades to
  "read-only pantry" without connectivity, and says so.
- **Multi-user households.** One account, one pantry, in v1. Shared pantries are
  a real feature request but they force a permissions model we shouldn't pay for
  yet.

## Success metrics

| Metric | Target at v1.0 | Why it matters |
|---|---|---|
| Item recall (detected ÷ actually present) | ≥ 0.80 on the eval set | The list feels complete |
| Item precision (correct ÷ detected) | ≥ 0.90 on the eval set | Wrong items destroy trust faster than missing ones |
| Median edits per review screen | ≤ 2 | Proxy for whether review is a formality or a chore |
| Scan → inventory p50 latency | ≤ 25s | Above ~40s people put the phone down |
| Cost per completed loop | ≤ $0.25 | See [07 — Cost & caching](./07-cost-and-caching.md) |
| Loop completion rate (capture → recipe viewed) | ≥ 60% | The funnel actually works |
| Week-2 return rate | ≥ 25% | The pantry is worth keeping |

Precision is weighted above recall on purpose. A user who sees an item that isn't
there concludes the app is guessing. A user who has to add one forgotten jar
concludes the app is helpful but imperfect.

## Product principles

1. **The review screen is a feature, not an apology.** We tell the user up front
   that the camera can't see behind the orange juice. Confidence scores are
   shown, not hidden.
2. **Never assert food safety.** We estimate freshness. We say "estimated". See
   [08 — Privacy & safety](./08-privacy-safety.md).
3. **Recipes must be cookable tonight.** A recipe requiring four things the user
   doesn't have is a shopping list, not a suggestion. Default ceiling: two missing
   ingredients, and they must be pantry staples.
4. **Every model call is measured.** Token usage, latency, and cost are logged per
   request with a prompt version attached. Model changes are decided on eval
   data, never on vibes.
