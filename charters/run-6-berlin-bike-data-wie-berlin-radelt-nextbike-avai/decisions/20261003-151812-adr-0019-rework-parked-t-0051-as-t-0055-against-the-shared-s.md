# ADR-0019: rework parked T-0051 as T-0055 against the shared synthetic fixture, put it ahead of G4, and add the first article chart T-0056

_Recorded 20261003-151812 by the NIGHTSHIFT planner._

## Context
T-0051 (daily footprint, the last G3 metric with no code) was parked after attempt 2. The reviewer judged the implementation correct, but the test swapped the shared synthetic_data_dir for a private dataset, so the DST day and the gap-day exclusion went untested. The worker also used cat after the Read tool was blocked, and assumed without checking that free-floating bikes are all pedal. tests/synthetic.py actually splits them into ebike and pedal. The G4 skeleton (T-0053) and the methodology page (T-0054) are ready. G2's real Berlin polygons and data/SOURCES.md are still blocked by the egress rule.

## Decision
Add T-0055, a rework of T-0051 that makes the shared-fixture assertions (expected_totals(30, None), 2026-10-14 absent, 2026-10-25 present and not double-counted) explicit requirements, states the true free-floating split, and tells the worker to stop and report blocked rather than switch tools. Order by G3 > G4: T-0055, T-0053, T-0054, then T-0056. T-0056 is the first article chart, citywide availability by hour as plain SVG with a table fallback and an accessibility test, and it depends on T-0053. T-0051 stays parked as superseded.

## Consequences
Once T-0055 is done, every G3 metric has code and tests. G4 gets a reusable chart-plus-fallback pattern for the remaining charts (empty minutes, flow, weather, footprint) and the interactive map, which are not scheduled yet. Still needing a human: the Berlin Bezirk/Ortsteil GeoJSON, data/SOURCES.md and the G2 every-station-maps test. Not yet scheduled: the move of the upstream NYC files into upstream-nyc/ with a README credit, and all of G5. Assumptions: inline SVG without JS is enough for the first chart (the charter allows plain SVG), and the 7x24 table is an acceptable fallback.
