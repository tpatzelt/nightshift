# ADR-0013: Fix quadratic Storage.write dedupe (G1, T-0038), then rework parked T-0010 as builder T-0039 plus budget test T-0040

_Recorded 20261003-035034 by the NIGHTSHIFT planner._

## Context
G1's done criteria are covered by T-0020 to T-0037. Checked against the code: no-bike_id-on-disk test, restart, gap and backoff tests, and Dott parametrization across the collector suites. The suite is green offline (185 passed). G3 is blocked on parked T-0010, which timed out twice. The planner measured Storage.write in a scratch copy: every write calls existing_snapshots, which re-reads every part file in the UTC day partition. 100 one-file station_status writes took 35 s and 200 took 142 s, so cost is quadratic. A 28-day x 96-snapshot synthetic build would take on the order of 15 minutes, and a 720-snapshot real-scale budget day around 30 minutes. In production, the per-write cost grows to several seconds by the end of each day.

## Decision
(1) T-0038 (G1/M1): Storage.write detects duplicates by checking the deterministic destination filename, which already encodes snapshot_ts or (feed, gap_start) at microsecond precision, and raises DuplicateSnapshotError. The os.link race still raises SnapshotFileCollisionError. existing_snapshots, latest_snapshot and latest_gap_end are unchanged for resume. (2) Rework parked T-0010 as T-0039 (builder, scripted constants, station_areas.parquet, session fixture) and T-0040 (real-scale 50 MB budget test only). (3) T-0012 now depends on T-0039. Order: T-0038, T-0039, T-0012, T-0040, T-0013 to T-0016.

## Consequences
Writes become O(1) per snapshot, which unblocks synthetic builds and removes the end-of-day slowdown in the homelab collector. Assumptions: (a) part files are created only by Storage.write, so a duplicate key always maps to the same filename. A manually renamed file would escape the check, which is acceptable. (b) The budget threshold is read conservatively as 50,000,000 bytes. (c) The rain/dry and cold/warm metric and all G2 tasks (Bright Sky, Bezirk/Ortsteil GeoJSON) are still unscheduled and come in a later batch, once the G3 foundation lands. (d) Moving upstream NYC files into upstream-nyc/ and the README credit are not yet scheduled. They will be planned with G5/README work as charter-required housekeeping, not as a new goal.
