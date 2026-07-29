# 06 — Mobile Client

Expo SDK 53 / React Native 0.79 / React 19 / expo-router 5. TypeScript strict.
The existing scaffold is the starting point; this document describes what it
becomes.

## What exists today

`app/index.tsx` is a single-file camera screen: it requests camera and media
permissions, renders a `CameraView` with flip / shutter / close controls, captures
a photo with `takePictureAsync()`, and writes it to the device gallery with
`MediaLibrary.createAssetAsync()`.

It is a reasonable proof that the camera works. Three things change:

1. **It stops saving to the gallery.** Writing every fridge photo into the user's
   camera roll is surprising, clutters their library, and needs a permission we
   otherwise don't require. The photo goes to our upload URL and stays out of the
   gallery. `expo-media-library` is likely removed entirely — if it stays, it is
   for an explicit "save this photo" affordance, not the default path.
2. **It gains image preparation.** Resize to ≤2576px long edge, JPEG q≈0.8, strip
   EXIF. Requires adding `expo-image-manipulator`.
3. **It becomes multi-shot.** Up to four photos in one session, with a filmstrip
   of what you've taken and per-shot delete.

## Navigation

```
app/
├── _layout.tsx                 Root stack; auth gate; providers
├── (onboarding)/
│   ├── welcome.tsx
│   ├── permissions.tsx         Camera rationale before the OS prompt
│   └── preferences.tsx         Diet, allergens, household size
├── (tabs)/
│   ├── _layout.tsx             Bottom tabs
│   ├── scan.tsx                ← today's app/index.tsx, refactored
│   ├── pantry.tsx
│   ├── recipes.tsx
│   └── settings.tsx
├── scan/
│   ├── [id]/analysing.tsx      SSE progress
│   └── [id]/review.tsx         The correction screen
├── recipe/[id].tsx
└── shopping-list.tsx
```

Note that `typedRoutes` is already enabled in `app.json`, so route params are
typechecked for free.

## State management

| Concern | Tool | Why |
|---|---|---|
| Server data | TanStack Query v5 | Polling, retry, cache invalidation, optimistic updates |
| Capture session | Zustand | Photos in flight, upload progress — ephemeral, never persisted |
| Preferences cache | TanStack Query + MMKV persister | Available offline for read |
| Session tokens | `expo-secure-store` | Keychain / Keystore, not AsyncStorage |

API types are generated from the backend's OpenAPI spec into `src/api/types.ts`
by a `pnpm codegen` script. Hand-written duplicates of server types are how
client and server drift.

## Screens

### Capture (`(tabs)/scan.tsx`)

The refactor of the existing screen.

- Full-bleed `CameraView` with a **framing guide**: a translucent rectangle plus
  the hint "Stand back far enough to see a whole shelf." Bad framing is the
  single largest driver of poor recall, and it is cheap to fix here rather than
  expensively in the model.
- Shutter, flip, flash, close.
- **Filmstrip** along the bottom of captured shots (max 4), each tappable to
  delete.
- Suggested sequence, shown as a coach-mark on first use: main compartment →
  door → crisper drawer.
- On "Analyse": for each photo, `manipulateAsync` (resize + compress) → `POST
  /v1/uploads` → direct PUT to storage → collect keys → `POST /v1/scans` → route
  to `scan/[id]/analysing`.
- Uploads run in parallel with a combined progress indicator.
- If a photo is over 8 MB after compression, compress again at lower quality
  before failing.

**Permissions.** The current screen requests camera and media-library permissions
together, up front. Only camera is needed. The `(onboarding)/permissions.tsx`
screen explains *why* before triggering the OS dialog — a pre-prompt materially
improves grant rates, and a denied camera permission is unrecoverable without a
trip to Settings.

### Analysing (`scan/[id]/analysing.tsx`)

Consumes `GET /v1/scans/{id}/events` over SSE.

- A calm progress animation over the user's own photo — not a spinner.
- Live status text from the stream: "Reading labels…", "Taking a closer look at
  the door shelf…", "Found 12 items so far".
- Falls back to polling `GET /v1/scans/{id}` every 2s if the SSE connection
  drops.
- Cancellable. Cancelling marks the scan abandoned server-side so the job stops.
- If it exceeds 60s, offer "keep waiting" or "notify me when it's done" — the
  latter needs push, which lands in Phase 4.

### Review (`scan/[id]/review.tsx`)

The most important screen in the app, and the one that most determines whether
the pantry is trustworthy.

- Items grouped by category, each row: name, quantity, confidence indicator.
- Confidence is shown as a subtle three-state dot (high / medium / low), not a
  raw percentage. "0.73" means nothing to a user; a yellow dot means "glance at
  this one".
- Items with confidence between 0.5 and 0.7 sit in a collapsed **"Not sure about
  these"** section, unchecked by default. Opt-in rather than opt-out.
- Tapping a row with a `bbox` opens the source photo with the region highlighted.
  This is the single feature that converts scepticism into trust — the user can
  *see* what the model saw. It is also why the vision schema carries pixel
  coordinates.
- Swipe to delete; tap to edit name, quantity, unit.
- **"Add something we missed"** is prominent, not buried. The model cannot see
  the freezer or the back of the shelf, and pretending otherwise is worse than
  admitting it.
- Items already in the pantry are visually distinct from new ones.
- `capture_feedback` from the model appears as a dismissible banner: "The crisper
  drawer isn't visible — want to add a photo?"
- Confirm → `POST /v1/scans/{id}/confirm` → pantry, with a toast summarising the
  delta and any auto-consumed items (with undo).

### Pantry (`(tabs)/pantry.tsx`)

- Default sort by expiry, soonest first. Expiring-soon items pinned to the top
  with a warm accent — never a red alarm, because these are estimates.
- Every estimated date carries a small "est." marker with a tap-through
  explanation.
- Section headers by category; search; filter by expiring.
- Swipe actions: consumed, discarded, edit.
- Empty state routes to the camera.

### Recipes (`(tabs)/recipes.tsx`, `recipe/[id].tsx`)

- Cards showing title, image-free but typographically strong, time, difficulty,
  and a prominent **"7 of 8 ingredients"** chip.
- "Uses up your cilantro" badge when `uses_expiring` is non-empty — this is the
  feature that makes the app feel like it is paying attention.
- Filters: meal type, time limit, max missing.
- "Show me different ones" passes `exclude_recipe_ids`.
- Detail screen: ingredients split into **Have** and **Need**, steps as a
  checklist with a keep-awake toggle while cooking, "Add missing to shopping
  list", and "I cooked this".
- "I cooked this" opens a sheet pre-filled with the consumed quantities so the
  user confirms rather than guesses.

### Settings

Preferences (diet, allergens, dislikes, cuisines, skill, household size, units),
photo retention window, account, usage/quota display, sign out, delete account.

## Design direction

Deliberately specified, because unspecified design defaults to a generic look.

- **Palette.** Cool neutral base (near-white in light, deep slate in dark) with a
  single warm accent — a saturated persimmon — reserved for expiry and primary
  actions. The existing screen's `#e0f7fa` / `#4fc3f7` sky-blue is a scaffold
  default and reads clinical rather than appetising; it goes.
- **Type.** A humanist sans for UI, and a distinctive display face for recipe
  titles. Avoid Inter/Roboto/system defaults for headings — the app should not
  look like every other app. `SpaceMono-Regular.ttf` is currently the only bundled
  font and is a template leftover; it is replaced.
- **Motion.** Reanimated 3 for the capture shutter, the filmstrip, and the
  analysing screen. Restrained everywhere else.
- **Dark mode.** Required, not optional — people photograph fridges in dim
  kitchens at night. `userInterfaceStyle` is already `automatic` in `app.json`.
- **Accessibility.** Dynamic Type honoured, minimum 4.5:1 contrast, all
  interactive elements ≥44pt, VoiceOver labels on every camera control. The
  existing shutter button has no accessible label beyond `accessibilityLabel`
  — that stays and extends to the rest.

## Offline behaviour

Read-only degradation, stated honestly:

- Pantry and saved recipes read from the persisted query cache.
- Capture is disabled with an explicit "PlateIt needs a connection to analyse
  photos" message rather than a silent failure.
- Shopping-list checkboxes queue locally and sync on reconnect — it is the one
  interaction that plausibly happens in a supermarket with bad signal.

## Testing

| Layer | Tool |
|---|---|
| Units (image prep, reconciliation display logic) | Vitest |
| Components | React Native Testing Library |
| E2E on device | Maestro — capture → review → recipes on a seeded backend |
| Type safety | `tsc --noEmit` in CI, strict mode |
| Lint | `expo lint` (eslint-config-expo, already configured) |

## Build and release

EAS Build with three profiles (`development`, `preview`, `production`) and EAS
Submit for both stores. `expo-updates` for OTA JS patches, which matters because
prompt-adjacent client copy and ranking display tweaks should not need a review
cycle.

Store requirements to prepare in Phase 8: privacy nutrition labels covering
camera and photo data, an account-deletion path reachable in-app (already in the
API contract), and a public privacy policy URL.
