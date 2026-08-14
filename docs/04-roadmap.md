# 04 — Roadmap

Phases are sized for **agent-driven development**: each phase is a set of
outcomes a coding agent can implement against these docs, with the owner
acting as product director and tester — not as the primary programmer.
Rule: a phase is not done until the owner uses it for two real weeks.

## Phase 0 — Foundation (repo + rails)
- Git repository, Docker Compose (Postgres/PostGIS, API, web, MinIO),
  CLAUDE.md, these docs, nightly backup job.
- FastAPI skeleton with OpenAPI docs; React shell with routing and the
  visual language tokens.
- Exit test: `docker compose up` gives a running empty app; backup restores.

## Phase 1 — System of record (the MVP that matters)
- Schema from 02-data-model.md (minus telemetry).
- CRUD for systems/classes/assets/locations via generated forms from
  `attribute_schema`.
- Asset Profile v1: header, overview, timeline, details, raw data.
- Quick capture. Global search (DB text, no OCR yet).
- Seed the real household: property, house, vehicles, boat, major
  equipment. **Data entry of the actual estate is a Phase 1 deliverable** —
  it is the only honest test of the schema and capture UX.
- Exit test: 90%+ of significant assets entered; "when did we service X"
  answerable.

## Phase 2 — Spatial + Programs + Documents (the product's identity)
- MapLibre map view, location management, parcel overlay (MassGIS cached),
  profile embedded maps, homepage map hero.
- Programs engine: cadences, next-due materialization, mark-done flow,
  Legal & Paper program with document-expiry integration.
- Document vault with OCR/text extraction and expiring-soon surface.
- Exit test: one full seasonal cycle item (e.g., winterization) executed
  through a Program; a receipt found via OCR search.

## Phase 3 — Live data + 3D (the slick layer)
- Cesium 3D property scene (LiDAR terrain reuse); Three.js object models
  on profiles (house model reuse).
- Telemetry ingestion: Home Assistant/MQTT bridge; odometer/engine-hour
  feeds driving usage-based Program tasks; tracker locations on the map.
- Exit test: an oil-change task triggers from real mileage; 3D toggle
  demos end-to-end.

## Phase 4 — The personal AI layer (last, by design)
- Retrieval over the corpus the earlier phases created: structured asset
  records + event timeline + OCR'd documents.
- Conversational surface ("what does the tractor need before winter?",
  "total spent on the boat since 2024?") — answers grounded in retrieved
  records with links back to profiles/documents, never free recall.
- Feasible precisely because Phases 1–2 forced clean structure and
  `extracted_text` existed from day one.

## Sequencing rationale
Record system before maps (data before display), maps+programs before
telemetry (identity before automation), AI dead last (it is only as good
as the corpus). Any proposal to reorder must answer: what does the later
phase lose by going earlier?

## Standing risks
- **Starvation risk** (biggest): entry friction kills personal tools.
  Mitigation: quick capture is P0; Phase 1 includes real data entry.
- **Scope gravity toward SaaS-ware** (auth, roles, tenants). Mitigation:
  anti-features list; N=1 posture in 00-vision.md.
- **3D as procrastination.** Mitigation: 3D is Phase 3 and demo-gated,
  never a dependency of daily workflows.
