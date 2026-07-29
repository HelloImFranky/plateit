# 08 — Privacy & Safety

Three areas where getting it wrong is not a bug but a harm: photos of people's
homes, allergens, and food-safety claims.

---

## Photo privacy

A fridge photo is more personal than it looks. It can capture a kitchen, a
person's reflection in the door, medication, a child's drawing on the door, a
household's dietary and religious practices, and — via EXIF GPS — a home address.

### What we do

| Control | Where | Detail |
|---|---|---|
| Strip EXIF | Client, before upload | Including GPS, device serial, timestamps. Non-negotiable and happens before the bytes leave the phone. |
| Direct-to-storage upload | Client → object storage | Presigned, single-use, 5-minute expiry. Photos never transit the API process or its logs. |
| Encryption at rest | Storage | Bucket-level, provider-managed. |
| Short retention | Bucket lifecycle | Default **7 days**. User-configurable 1–30 days in Settings. |
| No gallery writes | Client | The current scaffold saves every capture to the camera roll via `expo-media-library`. That behaviour is removed — see [06](./06-client.md#capture). |
| Region pinning | Storage config | Bucket region matches the stated residency for the user's market. |
| Deletion on request | API | `DELETE /v1/auth/me` soft-deletes immediately; hard purge including all photos within 30 days. |
| Not used for training | Contractual + config | Anthropic API traffic is not used to train models; we state this plainly in the privacy policy rather than leaving users to assume. |

### Retention is 7 days, and here is why not zero

Photos are needed after the scan completes for exactly two reasons: the review
screen's bounding-box overlay ("show me where you saw that"), and debugging a
user-reported bad scan. Both are worth days, not months. Seven days covers a
weekly shopping cycle and a support round-trip; anything longer is hoarding.

Users who want zero retention can set 1 day. The bounding-box feature degrades
gracefully when the photo is gone — the row simply stops being tappable.

### What we do not do

- No face detection, and no attempt to identify people. If a person appears in a
  photo, they are irrelevant to the task and we neither process nor store
  anything about them beyond the photo itself, which expires.
- No location capture, at all. There is no product reason for it.
- No third-party analytics SDKs with access to photo data. Analytics are
  first-party and event-based; a photo key is never an event property.
- No sharing of photos or inventory with advertisers or data brokers. Ever.

### Model provider handling

Photos are sent to the Anthropic API for inference. This is disclosed explicitly
in the privacy policy and in the onboarding permission rationale — burying a
third-party processor in a policy nobody reads is the kind of thing that is
technically compliant and substantively dishonest.

---

## Allergens

**This is the highest-stakes correctness problem in the product**, and it is
explicitly *not* delegated to a language model.

### The rule

> A recipe's allergen safety is determined by a deterministic server-side filter
> against a human-curated allergen table. Model output is never the authority.

### How it works

1. `canonical_items.allergens` is a human-curated `text[]` column. Every canonical
   item is mapped to the standard allergen classes — milk, eggs, fish, crustacean
   shellfish, tree nuts, peanuts, wheat, soybeans, sesame, plus gluten, mustard,
   celery, lupin, and sulphites for markets that require them. This column is
   never written by a model.
2. The recipe prompt is told the user's allergens and asked to avoid them. This
   is a first line of defence and a quality improvement, not a guarantee.
3. **Every returned recipe is then filtered server-side.** Each ingredient is
   resolved to a `canonical_item_id`; if any resolved item carries an allergen in
   the user's list, the recipe is dropped before it ever reaches the client.
4. An ingredient that **cannot be resolved** to a known canonical item is treated
   as unsafe when the user has any allergen set. The recipe is dropped. Failing
   closed on an unknown ingredient is the only defensible default.
5. If filtering removes every recipe, the response says so honestly and offers to
   regenerate with a broader prompt — it never returns a thin list without
   explanation.

### What we still tell the user

Even with all of the above, the UI carries a persistent, non-dismissible line on
any recipe shown to a user with allergens configured:

> Always check ingredient labels yourself. PlateIt can misidentify items in a
> photo and cannot detect cross-contamination or trace ingredients.

This is true, and it is the honest framing. A photo of a jar cannot tell you what
is in the jar. Cross-contamination is invisible to a camera. We are a
convenience tool, not a medical device, and we say so where it matters rather
than only in a terms document.

### Ingredient resolution coverage

The failure mode that matters is silently mis-resolving an ingredient rather than
failing to resolve it. Mitigation: the allergen filter logs every unresolved
ingredient name, and those logs are reviewed weekly as part of the canonical-item
curation work. Coverage of the resolver on the eval set is a tracked metric, not
an assumption.

---

## Food safety

### The rule

> PlateIt estimates freshness. It never certifies safety.

Every expiry date in the product is an **estimate** derived from a typical
shelf-life table plus whatever the camera could see. A camera cannot detect
listeria, a broken cold chain, or a jar that was left out overnight last Tuesday.

### How this shows up in the product

- Every estimated date carries a visible **"est."** marker with a tap-through
  explanation of how it was calculated.
- Expiring items use a warm accent colour, never a red alarm state. Red implies
  authority we do not have.
- Copy is calibrated: **"Likely to be past its best"**, not "Expired". **"Use
  soon"**, not "Unsafe".
- When the vision model reports `freshness: "spoiled"`, the item is flagged for
  the user's attention with the model's `freshness_evidence` quoted verbatim
  ("leaves are yellowing at the tips") — evidence, so the user can judge, rather
  than a verdict.
- Onboarding includes one plain sentence: *"PlateIt's dates are estimates. Trust
  your eyes and nose."*
- No claims about safety, health outcomes, or nutrition adequacy anywhere in the
  product surface.

### Categories we are deliberately conservative about

Raw meat, poultry, fish, and prepared leftovers get shorter default shelf lives
than a general table would suggest, and their `expiry_source` is always shown.
Being early and wrong about chicken costs a user one portion; being late and
wrong costs considerably more.

---

## Model refusals and unexpected content

The vision model may return `stop_reason: "refusal"` — a successful HTTP 200 with
empty or partial content. Fridge photos are not a risk domain, but a photo that
captures something unexpected in a reflection could plausibly trip a classifier.

Handling:

- Code checks `stop_reason` **before** reading `response.content`. Indexing
  `content[0]` unconditionally crashes on a refusal.
- The user sees "We couldn't process that photo — try a different angle." Never a
  stack trace, never a 500, and never an implication that they did something
  wrong.
- Refusals are logged with the `stop_details` category (never with the photo) and
  the rate is alerted on. A sustained non-zero refusal rate on food photos would
  indicate something is wrong with our pipeline, not with the user.

---

## Security

- **Auth.** Apple and Google ID tokens verified server-side against the
  provider's JWKS — issuer, audience, expiry, and signature all checked. Short-
  lived access tokens, rotating refresh tokens.
- **Transport.** TLS everywhere. Certificate pinning on the mobile client for the
  API host.
- **Secrets.** Environment variables from the platform's secret store. Never in
  the repository, never in the client bundle. `ANTHROPIC_API_KEY` is
  workspace-scoped per environment so a staging leak cannot spend production
  budget.
- **Authorisation.** Every pantry, scan, recipe, and shopping-list query is
  scoped by `user_id` at the query layer, not by a check in the route handler.
  The most likely serious bug in an app like this is one user reading another's
  data through a guessable ID; scoping at the query level is what prevents it.
- **Presigned URLs.** Single-use, 5-minute expiry, content-type and size
  constrained, keyed under a per-user prefix.
- **Rate limiting.** Per-user and per-IP, on both the API and the upload
  endpoint.
- **Dependencies.** Dependabot plus `pip-audit` and `npm audit` in CI.

---

## Compliance posture

Not legal advice, and legal review is a Phase 8 gate. The engineering
prerequisites:

- **GDPR / UK GDPR.** Lawful basis is contract performance. Data export
  (`GET /v1/me/export`) and erasure (`DELETE /v1/auth/me`) both exist in the API.
  Anthropic is a named sub-processor.
- **CCPA / CPRA.** We sell no data; the deletion path is the same one.
- **COPPA.** 13+ age gate at signup. The product has no reason to attract
  children and no features aimed at them.
- **App Store / Play.** Privacy nutrition labels declaring camera and photo data
  collection, an in-app account deletion path reachable in three taps, and a
  public privacy policy URL. All three are prerequisites for submission.
