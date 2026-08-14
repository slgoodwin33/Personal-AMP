# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state of the repository

This repo currently holds **design documentation only** — there is no
application code yet. Phase 0 (Foundation: Docker Compose skeleton, FastAPI
scaffold, React shell) has not been started. Do not assume any build/lint/
test tooling exists until you have checked for it; if you are asked to bring
up the stack and it isn't there yet, that means you are starting Phase 0 (see
`docs/04-roadmap.md`).

Once code exists, the intended one-command way to run the whole stack is
`docker compose up` (this is a hard requirement, not a suggestion — see
Hard rules below).

## Read `/docs` before building anything

`/docs` is the authoritative specification. It is the load-bearing part of
this repository — read the relevant file(s) before writing code, and when
code and docs disagree, **the docs win**: either fix the code or update the
doc in the same change, with a clear explanation of why.

| File | Owns | Changes |
|------|------|---------|
| `docs/00-vision.md` | What the product is/is not, who it serves, design philosophy | Rarely |
| `docs/01-architecture.md` | Tech stack, system topology, hosting, integrations | Occasionally |
| `docs/02-data-model.md` | Database schema, entities, relationships | Carefully — everything depends on it |
| `docs/03-product-design.md` | Views, page flow, the Asset Profile template, Programs | Frequently during design phase |
| `docs/04-roadmap.md` | Build phases, what is in/out of each phase — **build only the current phase** | At phase boundaries |

The workflow this repo assumes: design decisions happen in conversation and
get written into `/docs` (never left only in chat); implementation happens
through a coding agent working from `/docs`; Google Drive may hold a mirrored
reading copy of these docs, but the Git repo is the source of truth.

## Architecture (from `docs/01-architecture.md`)

This is an inversion of the "Beverly" municipal predecessor project: Beverly
was a read-only lens over ArcGIS/OpenGov with no database of its own. This
system **is the system of record** — read-write, owns its Postgres database
from day one, no external authority to defer to.

```
Web Client (React + MapLibre 2D, CesiumJS/Three.js 3D)
        │ HTTPS / JSON
API Layer (Python · FastAPI)
        │
 ┌──────┼───────────────┬────────────────┐
 PostgreSQL+PostGIS   Object storage   Ingestion (Phase 3: MQTT/Home
 (system of record)   (MinIO: docs,    Assistant, GPS, OBD-II)   Public data
                        photos, models)                          (MassGIS, read-only)
```

- **Database**: PostgreSQL + PostGIS — spatial-native system of record.
- **API**: Python + FastAPI, auto-generated OpenAPI docs.
- **2D maps**: MapLibre GL JS (vector tiles, no ESRI licensing).
- **3D**: CesiumJS for property/terrain scale, Three.js for object-level
  models — each tool at its natural scale.
- **Frontend**: React + TypeScript.
- **Object storage**: local filesystem in V1, S3-compatible (MinIO) so cloud
  is a config change later — never store blobs in Postgres.
- **Hosting**: single Docker Compose stack, Tailscale for private remote
  access. No microservices, no Kubernetes, no custom auth/roles framework.
- **Telemetry rule**: readings land in their own time-series tables and link
  to assets — telemetry never mutates asset records directly.

### Data model (from `docs/02-data-model.md`)

```
system ─┬─< asset_class ─┬─< asset ─┬─< maintenance_event
        │                │          ├─< document (also attaches to events)
        │                │          ├─< asset_value (valuation history)
        │                │          ├─< telemetry_* (Phase 3)
        │                │          └─── parent_asset (containment, self-ref)
        │                │
        └────────────────┴─< program ─< program_task ──> asset
                                     └─< task_completion ──> maintenance_event
location (place) ──< asset.location_id
```

Key design rules baked into the schema:
- One `asset` table for every asset class; class-specific fields live in
  `asset_class.attribute_schema` (JSONB), not in per-class tables.
- One `maintenance_event` table is the entire history log for every asset
  (purchases, repairs, inspections, notes — all events, one timeline query).
- An asset's location resolves in order: own `geom` → `location_id` →
  parent asset's resolved location. Never duplicate coordinates.
- `document.extracted_text` exists from V1 so OCR/PDF text is searchable now
  and retrievable by the Phase 4 AI layer without a future schema change.

### Product structure (from `docs/03-product-design.md`)

Every navigation path (map pin, search result, alert) terminates at the
**Asset Profile** — the one template used for every asset class, with
sections in a fixed order (Header → Overview → Spatial context → Timeline →
Documents → Details → Raw data). Class-specific fields render from
`attribute_schema`; there are no per-class page designs.

## Hard rules

1. One Asset Profile template for all asset classes. No per-class pages.
2. All asset history is `maintenance_event`. Never add parallel history
   tables.
3. Quick capture flow (log a maintenance event) must stay under 10
   interactions. Treat regressions in that flow as bugs, not polish items.
4. No ESRI dependencies. No new external SaaS dependencies without an
   explicit decision recorded in `docs/01-architecture.md`.
5. Respect the anti-features list in `docs/03-product-design.md` (no
   dashboard widgets/KPI tiles, no gamification/nag notifications, no
   per-class layouts, no raw-JSON editing in the UI).
6. Every schema migration ships with a backup-restore check.
7. Keep the whole stack runnable with `docker compose up`.
8. Build only the current roadmap phase (`docs/04-roadmap.md`) — do not
   pull work forward from a later phase (e.g. no 3D/telemetry work before
   Phase 3, no AI-layer work before Phase 4).

## Working style with this owner

The owner is the product director, not the primary programmer: explain
decisions in plain language, prefer working software over clever software,
and never assume the owner will debug output by hand.

- Small, reviewable increments; each ends in something clickable.
- Plain-language summaries of what changed and why, plus exactly how to
  test it in the browser.
- If a requirement in `/docs` seems wrong or ambiguous, stop and say so —
  challenge is valued over silent agreement.
