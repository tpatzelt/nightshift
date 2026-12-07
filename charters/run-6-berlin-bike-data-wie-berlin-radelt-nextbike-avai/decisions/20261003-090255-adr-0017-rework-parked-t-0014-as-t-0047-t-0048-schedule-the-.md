# ADR-0017: rework parked T-0014 as T-0047/T-0048, schedule the weather metric T-0049 and an offline polygon mapper T-0050

_Recorded 20261003-090255 by the NIGHTSHIFT planner._

## Context
T-0014 (empty station minutes) was parked after two attempts that both hit the 60-turn limit. It bundled duration capping, gap exclusion, a window filter and the 8:00 headline. T-0015 and T-0016 are ready with similar complexity. T-0045 is done, so the rain/cold metric that ADR-0003 and ADR-0015 deferred is now unblocked. Fetching the G2 polygons is still blocked by the egress rule.

## Decision
Split T-0014 into T-0047 (all-day ranking by station and Ortsteil) and T-0048 (window filter and morning_shortage headline), each with a budget of 80 turns and 60 minutes. Raise T-0015 to the same budget. Add T-0049 for rainy vs dry and cold vs warm availability grouped by local hour, with thresholds of 0.1 mm precipitation and 10 °C. Add T-0050 (G2), a stdlib point-in-polygon mapper that writes station_areas.parquet and is tested on in-test polygons. Order: T-0047, T-0048, T-0015, T-0016, T-0049, T-0050, following G3 > G2.

## Consequences
Once these are done, every G3 metric has a task. Assumptions: the rain threshold of 0.1 mm/h and the cold threshold of 10 °C are planner choices the charter does not specify. They are module constants, and the methodology page must state them. The weather metric groups by local hour so the daily rhythm does not confound the rain effect. T-0050 avoids shapely to keep dependencies minimal. Still open: the real Berlin Bezirk/Ortsteil GeoJSON and data/SOURCES.md need a human. The upstream NYC move to upstream-nyc/ and the README credit are not yet scheduled. T-0014 stays parked and superseded.
