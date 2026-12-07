# ADR-0020: rework blocked T-0055 as T-0057 with all fixture facts inline and the fallback test required, then add the morning-shortage article section T-0058

_Recorded 20261003-153548 by the NIGHTSHIFT planner._

## Context
T-0055 (daily footprint, the last G3 metric with no code) was parked after attempt 2. The worker reported blocked with no recorded reason. In attempt 1 the reviewer judged the implementation correct but asked for a LATE-id test of the earliest-row vehicle_types fallback and a corrected docstring. Earlier footprint attempts went wrong around reading tests/synthetic.py. I checked the repo: synthetic_data_dir is 28 days from 2026-10-12 with 30 stations and n_bikes=None, so expected_totals(30, None) is 52 e-bikes, 232 pedal bikes and 0 free-floating. analysis.db.connect is per source, which makes the reviewer's multi-source concern moot. The G4 backlog (T-0053, T-0054, T-0056) is ready. G2's Berlin polygons and data/SOURCES.md are still blocked, because Berlin open data hosts are outside the allowed egress.

## Decision
Add T-0057 as a fresh rework of T-0055. Every fixture fact is stated in its notes, so the worker does not have to derive them. The LATE-id fallback test and a four-way mutation check are required. A blocked report must name the tool, path and error. Rank it first (G3 > G4). Add T-0058, the 8:00 morning-shortage headline and top empty stations as a bar chart with a table fallback, which depends on T-0056. Order: T-0057, T-0053, T-0054, T-0056, T-0058. T-0055 stays parked as superseded.

## Consequences
Once T-0057 passes, every G3 metric has code and tests. The article gains the charter's headline finding. Still unscheduled: the remaining article charts (flow, weather, footprint), the interactive map, the move of the upstream NYC files into upstream-nyc/ with a README credit, and all of G5. Still needing a human: the Berlin Bezirk/Ortsteil GeoJSON, data/SOURCES.md and the G2 every-station-maps test. Assumptions: the reason for T-0055's attempt-2 block is unknown, so this rework guards against a tool block rather than a code problem. A top-10 bar chart is an acceptable presentation of the station ranking. The headline percentage rounding is left to the worker as long as the test uses the same rounding.
