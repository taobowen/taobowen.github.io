---
title: Onwater Guide
description: From official Ontario GIS to a time-aware plan on the boat
category: General
order: 1
createDate: 2026-09-09
updateDate: 2026-09-09
---

# About

> **Onwater Guide** turns official Ontario lake GIS into an executable, time-stamped fishing route — then stays with you on the boat. I ingest paginated government ArcGIS data into **PostGIS**, extract bathymetric structure with contour-topology algorithms, precompute an immutable **spatial planning snapshot**, and run **time-aware beam search** over weather windows and realistic boat travel. An LLM writes strategy preferences. It **never picks coordinates**. The Expo app executes the plan offline-first.
>
> Two plan modes, same spatial engine: **Standard** (deterministic GIS structure) and **AI-Enhanced** (hybrid GIS + vision, only when that product snapshot is ready).

![About](./about.png)

# Why

> Reading a bathymetry chart is slow. Combining it with weather windows, launch choice, boat range, and regulations is slower. Most fishing apps stop at a pin on a map.
>
> The hard problem is a **systems** problem: Simcoe-scale geometry, jobs that cannot sit on a 2 GB API, and a session that must keep working when the lake has no signal. This is not a CRUD wrapper around a chat model.

# Data workflow

> Official Ontario GIS in, an executable route out. Heavy lake work (import, structure, snapshot) runs on demand; Generate Plan and the session stay on the always-on API.
>
> **Spring Boot** + **PostGIS**, Expo and Next.js on the same Cognito pool. Workers are `ecs:RunTask`, not a second service.

![Workflow](./workflow.png)

# Tech Detail

> **Flow:** Ontario LIO → import worker → canonical PostGIS → process worker (GIS / optional Vision → Hybrid) → spatial snapshot → Generate Plan → Expo guided session.

## Official GIS ingest

> **15+** Ontario LIO dataset types (bathymetry, shoreline, access, species, FMZ, …) via paginated ArcGIS REST. Raw pages land in S3 with **SHA-256 manifests**; canonical rows live in PostGIS (SRID 4326, GIST indexes).
>
> Lake identity uses a **0.05°** envelope around the catalog centroid — a 0.2° window returns thousands of waterbodies and can miss the target polygon. Access points associate only if they sit inside the boundary or within **300 m** in a projected metric CRS. Bbox hits that fail association stay raw.

## Structure — GIS, then optional vision

> Contour-topology extractors, not a fabricated slope raster on sparse soundings:
>
> - **HUMP / BASIN** — nested closed contours (local high vs local deep)
> - **DROP_OFF** — nearby contours with tight spacing and steep gradient
> - **FLAT / POINT / ISLAND_EDGE** — low-gradient interiors, shoreline prominence, island buffers
>
> Each feature type replaces independently. A failed FLAT does not wipe a good HUMP. The lake can finish **PARTIAL**.
>
> **Hybrid** renders a georeferenced bathymetric PNG from *our* PostGIS vectors, sends it to GPT Vision, affine-transforms pixel JSON to EPSG:4326, and merges only after parent GIS/VISION run IDs are pinned. Provenance-invalid rows are not product-ready. Generate Plan never auto-runs processing.

## Spatial snapshots — the 265-second defect

> On Rice Lake GIS, Generate Plan rebuilt targets, zones, and A* on every request: **~265 s total, ~257 s in route search**. The fix is architectural, not a tighter loop.
>
> A **SpatialPlanningSnapshot** is built once (RUNNING → nav tiles → targets → PhysicalZones → portals → READY). Generate loads that row by id. Missing READY → `SPATIAL_SNAPSHOT_NOT_READY`.
>
> PhysicalZones are coherence-constrained clusters on a shared metric raster — water-path diameter, coverage density, STRtree neighbor discovery so pair checks stay ≪ n². The navigation raster samples water/island conservatively; in-memory A* does not cut diagonal corners. GIS/HYBRID process awaits snapshot READY on the **same worker**. A later admin rebuild recomputes products from current features and algorithm versions. It is not “reload S3.”

## Time-aware planning and ops

> Strategy (LLM) records pipeline + analysis version. Coarse PostGIS candidate queries avoid loading every Simcoe feature. Hard filters use **authoritative regulation geometry** — catalogue `rawText` is never parsed as a polygon. Ranking is deterministic. A **beam search** jointly chooses sequence, arrival instants, dwell, optional WAIT, and return against persisted weather — no live forecast call at Generate time.
>
> Admin import / process / snapshot return **202 + jobId**. The API inserts QUEUED, then `RunTask`. Workers claim atomically, heartbeat, commit SUCCEEDED/FAILED, then exit. The worker security group and its RDS 5432 ingress live in **ApiStack**, so the usual CI deploy applies them. ALB idle timeout stays **15 minutes** until a representative Simcoe Generate Plan is measured.

# Tradeoffs

> **Public-IP Fargate instead of NAT** — an MVP cost choice, not a hardened private-subnet design. Always-on cost is ALB + one small API task + Single-AZ RDS; workers bill only while they run.
>
> **Not certified marine navigation.** Boat reachability is a geodesic × detour × land-crossing heuristic. Regulations coverage is partial. Fishing quality is not field-validated. Those limits stay in the product copy because hiding them would be the junior move.

# Release

[Onwater Guide](https://onwaterguide.taobowen.com) · [TestFlight](https://testflight.apple.com/join/KeG13Rqh)
