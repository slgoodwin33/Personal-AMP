# 01 — Architecture

## Architectural inversion from Beverly

Beverly: read-only lens over ArcGIS + OpenGov; no database of its own.
Here: **this system is the system of record.** Read-write. Owns its database
from day one. There is no external authority to defer to.

## System topology

```
                    ┌──────────────────────────┐
                    │        Web Client         │
                    │  React + MapLibre (2D)    │
                    │  CesiumJS / Three.js (3D) │
                    └────────────┬─────────────┘
                                 │ HTTPS / JSON
                    ┌────────────┴─────────────┐
                    │        API Layer          │
                    │     Python · FastAPI      │
                    └────────────┬─────────────┘
                                 │
        ┌────────────────┬──────┴───────┬────────────────┐
        │                │              │                │
┌───────┴──────┐ ┌──────┴─────┐ ┌──────┴──────┐ ┌───────┴───────┐
│  PostgreSQL   │ │   Object    │ │  Ingestion   │ │  Public data   │
│  + PostGIS    │ │   storage   │ │  (Phase 3)   │ │  (read-only)   │
│  system of    │ │  documents, │ │  MQTT / Home │ │  MassGIS,      │
│  record       │ │  photos,    │ │  Assistant,  │ │  parcels,      │
│               │ │  3D models  │ │  GPS, OBD-II │ │  flood zones   │
└───────────────┘ └────────────┘ └─────────────┘ └───────────────┘
```

## Stack decisions and rationale

| Layer | Choice | Why | Rejected alternative |
|-------|--------|-----|---------------------|
| Database | PostgreSQL + PostGIS | Spatial-native system of record; industry standard; the user's GIS skills transfer directly | SQLite/SpatiaLite (weaker spatial tooling, no concurrent services later) |
| API | Python + FastAPI | User's priority language; auto-generated OpenAPI docs help both human and coding agent; async-friendly for ingestion later | Node/Express (splits the codebase from user's Python focus) |
| 2D maps | MapLibre GL JS | Free, vector-tile native, slick; no ESRI licensing | Leaflet (fine, but raster-era); ArcGIS JS SDK (licensing, lock-in) |
| 3D | CesiumJS for geospatial 3D (terrain, property scale); Three.js for object-level models (the parameterized-house style work) | Each tool at its natural scale; both proven in prior projects | ESRI 3D scene layers (licensing) |
| Frontend | React + TypeScript | Largest ecosystem = best coding-agent performance; MapLibre/Cesium bindings mature | Svelte/Vue (fine tech, thinner agent training data and ecosystem) |
| Object storage | Local filesystem in V1, S3-compatible interface (MinIO) so cloud is a config change | Documents/photos/models don't belong in Postgres | Storing blobs in DB |
| Hosting | Single Docker Compose stack on one machine (home server or a $10–20/mo VPS); Tailscale for private remote access | One-command deploy; agent can manage it; no auth surface exposed to the public internet in V1 | Public SaaS-style deployment (unneeded, risky at N=1) |

## ESRI position (decided)

No ESRI dependency. No organizational credits, no personal license. The
capabilities that made ESRI appealing — 3D scenes, live data, IoT-connected
assets — are covered by CesiumJS + MapLibre + PostGIS + MQTT at zero
licensing cost. Public ESRI-hosted open data endpoints may still be *read*
where a public agency exposes them (they're just REST/GeoJSON), but nothing
in the product may *depend* on ESRI tooling.

## Live data / IoT (Phase 3 — designed for now, built later)

- **Home Assistant** is the ingestion hub for anything in or around the
  house (temps, sump, leak sensors, energy). The Hub subscribes to its MQTT
  bus / REST API; it never re-implements device drivers.
- **Vehicles:** OBD-II dongle or manual odometer entry. Odometer is the
  critical field — mileage-based Programs depend on it.
- **Marine:** NMEA 2000 gateway (engine hours, location) or manual entry.
  Engine hours drive marine maintenance Programs.
- **Trackers:** GPS/AirTag-class location for trailers and equipment.
- Architectural rule: **telemetry lands in its own time-series tables and
  is linked to assets — it never mutates asset records directly.**

## Public data enrichment (read-only, cached)

MassGIS parcels, LiDAR terrain, FEMA flood zones, town assessor data.
Fetched, cached locally, refreshed manually or on a slow schedule.
The product must function fully offline from these sources.

## Security posture (V1)

Private by default: the app is reachable only over Tailscale (or LAN).
Single-user session auth (one password) is sufficient in V1 because the
network layer is the perimeter. Backups: nightly `pg_dump` + object-storage
sync to a second location. **A personal system of record without backups is
a liability, not an asset — backups are a Phase 1 deliverable, not an
afterthought.**

## Non-goals in architecture

- No microservices. One API service until pain proves otherwise.
- No Kubernetes. Docker Compose is the ceiling.
- No custom auth/roles framework.
- No native mobile app in V1; responsive web + "add to home screen."
  (Fast mobile *entry* — log a maintenance event from the driveway — is a
  product requirement; a native app is not.)
