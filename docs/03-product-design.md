# 03 — Product Design

## Information architecture

```
Home ("The Property")
 ├── Map (2D default · 3D toggle)
 ├── Systems ──> Asset Class ──> ASSET PROFILE   ← the heart
 ├── Programs ──> Program detail ──> task ──> Asset Profile
 ├── Documents (vault, cross-cutting)
 └── Search (global, always one keystroke away: "/")
```
Every path terminates at an Asset Profile. Consistency is a feature: every
Asset Class list, every profile, every Program uses the same templates.

## Homepage — "The Property"

Not a dashboard. Three calm zones, in order:

1. **The map hero.** The property, live, beautiful — pins for assets with
   locations. This is the "walking the property" moment and the product's
   identity. One click into full Map view.
2. **Needs attention.** Only Program tasks that are due/overdue and
   documents expiring soon (registration, insurance). If nothing is due,
   this section says so in one quiet line — absence of alarm is a feature.
3. **Systems.** The card grid (Property & Land, Home Systems, Vehicles,
   Marine, Equipment, Electronics, Collections) with a count and a
   last-touched whisper each. Entry points to exploration, not stat blocks.

## Asset Profile (the core template)

Single template, all classes, sections in fixed order. Class-specific
fields render from `attribute_schema` — no per-class page designs.

1. **Header** — hero photo, name, class, status chip, location breadcrumb
   ("Barn · Home Parcel"), containment chain if any ("on: Boston Whaler").
2. **Overview** — the question this page answers first: *is this asset okay
   and what does it need next?* Next due task, last service, age, warranty
   state. Four facts, not forty.
3. **Spatial context** — embedded map (2D; 3D where a model exists).
   Personal GIS Intelligence, computed: what's stored nearby, which zone/
   parcel/flood facts apply (property-scale assets), distance from house.
4. **Timeline** — the unified `maintenance_event` stream, newest first,
   costs inline, receipts attached. This is the institutional memory.
5. **Documents** — the vault filtered to this asset. Manual, title,
   receipts, warranty. Upload lands here directly.
6. **Details** — full attribute set, containment children ("contains:
   trolling motor, 2 batteries"), valuation history.
7. **Raw data** — collapsed JSON/record view. Nothing hidden, per Beverly.

## Quick capture (hard requirement)

A global "+" available on every screen, optimized for mobile web:
**Log event → pick asset (recent-first) → kind → cost/photo optional →
done.** Under 30 seconds, under 10 taps. Receipt photo at capture time,
OCR later. If quick capture is slow, the system dies of starvation —
treat its latency as a P0 bug class.

## Map view

- 2D MapLibre default: basemap + parcel overlay + asset pins clustered by
  location. Click pin → profile peek card → full profile.
- Layer toggles: flood zone, terrain hillshade, locations, asset classes.
- **3D toggle:** Cesium terrain at property scale; assets with
  `model_3d_key` render their Three.js models at object scale from the
  profile page. 3D is progressive enhancement — every workflow must work
  in 2D. (3D is where prior LiDAR-terrain and parameterized-house work
  gets reused.)

## Programs view

- List grouped by system; each Program shows next due, streak/last
  completed, and its assets.
- Program detail: task table (asset · cadence · last done · next due),
  a season timeline strip, and one-tap "mark done" that opens quick
  capture pre-filled.
- Completing a task writes the maintenance_event and rolls the schedule —
  the user never manages two records.

## Documents view

Vault, cross-cutting: filter by kind/asset/expiry. "Expiring soon" is the
default sort — the vault's job is preventing missed renewals and winning
insurance arguments. Full-text search over `extracted_text`.

## Search

Global, instant, "/" anywhere. Searches assets, events, documents
(including OCR text). Result rows deep-link to profile sections.

## Visual language

Calm inheritance from Beverly: whitespace, restrained palette (one accent
color per... no — one accent color, period), no gauges, no confetti.
Typography-led hierarchy. Photography (asset hero shots) supplies the
warmth so the UI doesn't have to. Empty states are invitations
("Add the tractor"), never scolding. Status chips use words, not
traffic-light color alone.

## Anti-features (protected list)

- No dashboard widgets/KPI tiles on the homepage.
- No gamification, streaks-as-pressure, or nag notifications. One digest
  (weekly email or on-open summary) covers everything due.
- No per-class custom page layouts.
- No editing raw JSON in the UI; attributes edit through generated forms.
