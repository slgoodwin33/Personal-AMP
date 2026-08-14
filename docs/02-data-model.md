# 02 — Data Model

This is the load-bearing document. The AI layer, the maps, the Programs
engine, and the document vault all sit on this schema. Change carefully.

## Core insight

Beverly's hierarchy (Systems → Asset Classes → Asset Profiles) survives, but
personal assets add three things municipal assets don't have:
**containment** (the generator lives in the barn; the outboard is on the
boat), **lifecycle/ownership economics** (purchase, insurance, warranty,
resale, disposal), and **documents as first-class objects**.

## Entity overview

```
system ─┬─< asset_class ─┬─< asset ─┬─< maintenance_event
        │                │          ├─< document (also attaches to events)
        │                │          ├─< asset_value (valuation history)
        │                │          ├─< telemetry_* (Phase 3)
        │                │          └─── parent_asset (containment, self-ref)
        │                │
        └────────────────┴─< program ─< program_task ──> asset
                                     └─< task_completion ──> maintenance_event
location (place) ──< asset.location_id        (assets live AT places)
asset.geom                                    (or have their own geometry)
```

## Tables (V1)

### `system`
Top-level navigation grouping. Seed set (editable, not hardcoded):
**Property & Land · Home Systems · Vehicles · Marine · Equipment & Tools ·
Electronics · Collections/Valuables**.
Columns: `id, name, slug, icon, sort_order, description`.

### `asset_class`
Template within a system: e.g., Home Systems → {HVAC, Plumbing, Electrical,
Roof, Appliances}. Carries a JSONB `attribute_schema` defining
class-specific fields (a vehicle has VIN/odometer; a roof has material/
install year). This keeps one `asset` table instead of a table per class.
Columns: `id, system_id, name, slug, icon, attribute_schema JSONB`.

### `asset`
The center of the universe.
```sql
id              uuid pk
asset_class_id  fk
name            text            -- "2019 F-150", "Well Pump", "Back 40"
status          enum            -- active | in_storage | loaned_out |
                                --   listed_for_sale | sold | retired
parent_asset_id uuid null       -- containment: outboard -> boat
location_id     fk null         -- the place it normally lives
geom            geometry null   -- point/polygon when it has its own
                                --   footprint (land, house, dock)
attributes      jsonb           -- validated against class attribute_schema
acquired_on     date null
acquired_price  numeric null
acquired_from   text null
serial_no       text null
vin_hin         text null
warranty_until  date null
insurance_policy text null
model_3d_key    text null       -- object-storage key for Three.js model
photo_key       text null       -- hero photo
notes           text
created_at / updated_at
```
Rules: an asset has `geom` **or** inherits location from `location_id`
**or** from its parent chain — resolution order: own geom → location →
parent's resolved location. Never duplicate coordinates.

### `location`
Named places, spatial: Home Parcel, House, Barn, Garage Bay 2, Marina Slip,
Storage Unit. `id, name, kind, geom, parent_location_id, notes`.
Locations nest (Garage ⊂ House Parcel).

### `maintenance_event`
The unified history log — the timeline on every Asset Profile.
```sql
id, asset_id, occurred_on, kind enum(service | repair | inspection |
  upgrade | incident | purchase | sale | registration | note),
title, description, cost numeric null, performed_by text null,
odometer_or_hours numeric null, program_task_id fk null,
created_at
```
Design rule: **one table for all history.** Purchases, repairs, and notes
are all events. The profile timeline is a single query.

### `program` and `program_task`
Programs are the scheduling engine (the biggest divergence from Beverly,
where Programs were read-only views into OpenGov).
```sql
program: id, system_id null, name, description, active bool
program_task: id, program_id, asset_id, title,
  cadence_kind enum(interval_days | interval_months | fixed_annual_date |
    usage_delta | one_time),
  cadence_value jsonb,        -- {months: 6} or {month: 10, day: 15}
                              --   or {odometer_miles: 5000}
  next_due date null,         -- materialized for fast "what's due" queries
  next_due_usage numeric null,
  grace_days int default 14,
  last_completed_event_id fk null
```
Completing a task creates a `maintenance_event` and rolls `next_due`
forward. Seed Programs: Vehicle Service (per vehicle), HVAC Rhythm,
Marine Season (winterize/de-winterize), Legal & Paper (registrations,
inspections, insurance renewals), Property Season (gutters, septic, chimney).

### `document`
First-class vault object, attachable to an asset, an event, or both.
```sql
id, title, kind enum(manual | receipt | title | insurance | warranty |
  permit | photo | survey | other),
storage_key, mime, asset_id null, maintenance_event_id null,
issued_on date null, expires_on date null, extracted_text text null,
created_at
```
`extracted_text` (OCR/PDF text, populated async) is deliberately here from
V1 — it is what makes documents searchable now and AI-retrievable in
Phase 4 without a schema change.

### `asset_value`
Sparse valuation history for insurance/resale: `id, asset_id, valued_on,
value, basis enum(purchase | appraisal | estimate | insured | sold)`.

## Telemetry (Phase 3, schema reserved)
`telemetry_reading (asset_id, ts, metric, value, unit)` — TimescaleDB
hypertable or plain partitioned table; decide at Phase 3. Odometer/engine
hours snapshots also land here and feed `usage_delta` Programs.

## Spatial conventions
- SRID 4326 storage, EPSG:3857 for display; PostGIS handles transforms.
- Parcel/flood/terrain public data cached in `ref_*` tables, never joined
  as live dependencies.

## What we deliberately did NOT model
- Budgeting/accounts. `cost` on events and `asset_value` are the entire
  financial footprint.
- Multi-user ownership/permissions.
- Work orders as separate objects — at N=1, a due Program task IS the work
  order. Resist recreating OpenGov.
