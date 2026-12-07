# ADR-0001: free_bike_status is aggregated to H3 resolution 8 cells; storage is one append-only Parquet part file per snapshot inside daily partitions

_Recorded 20261001-212257 by the NIGHTSHIFT planner._

## Context
G1 requires free_bike_status to be aggregated on the fly to counts per grid cell, either H3 resolution 8 or a 500 m grid, with an ADR picking which. The constraints allow h3 or shapely only if G1/G2 need them. Bike ids must never reach disk. Parquet files cannot be appended to in place, yet G1 requires append-only daily files that survive restarts without duplicates, and one day must stay under 50 MB.

## Decision
Use H3 resolution 8 (about 0.74 km² hexagons, edge about 460 m) through the h3 v4 package. A metric 500 m grid would need a projection to ETRS89/UTM33 (pyproj) or a hand-rolled approximation. H3 ids are stable strings that DuckDB and web map libraries handle directly, and G2 can map cells to Ortsteile through their centroids. The aggregation runs in memory and emits only (cell, vehicle_type_id, at_station, counts), never bike_id or per-bike coordinates. Storage layout is {BIKES_DATA_DIR}/{source}/{dataset}/date=YYYY-MM-DD/part-HHMMSS.parquet, with dates in UTC. Each poll writes one new file atomically (temp file + os.replace) and never rewrites an existing one. Dedupe is keyed on (source, dataset, snapshot_ts = feed last_updated). Outages and collector downtime are written to a separate gaps dataset. Assumptions recorded: the first planning batch adds no new milestones because M1–M5 cover the work. The upstream NYC move is filed under G5/M5 because the README credit is part of the public release.

## Consequences
h3 becomes a runtime dependency (justified under G1). Cells are not exactly 500 m, which the methodology page must explain (G4). Each source writes up to about 720 small files per dataset per day. DuckDB reads them with hive partitioning, and a later idle task may add compaction of closed days if file counts become a problem. The storage-budget test (T-0010) checks the 50 MB/day limit against this layout. If h3 cannot be installed, T-0005 reports blocked instead of switching grids silently.
