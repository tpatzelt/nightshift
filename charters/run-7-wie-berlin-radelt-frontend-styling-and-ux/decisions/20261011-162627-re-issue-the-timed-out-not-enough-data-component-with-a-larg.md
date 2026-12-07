# Re-issue the timed-out not-enough-data component with a larger budget, share built sites across tests, and plan G4 in three steps

_Recorded 20261011-162627 by the NIGHTSHIFT planner._

## Context
T-0017 (the G3 not-enough-data component) timed out twice at 60 minutes with 0 turns, and its saved commits remain. Workers report that the site tests take about 16 minutes of the 20-minute suite, because several test files rebuild the site in function-scoped fixtures. G4 had no tasks. ns-screenshot cannot block network requests, so a plain screenshot of map.html would fetch OpenStreetMap tiles, which the charter forbids. T-0002, T-0009, T-0011 and T-0019 stay parked because T-0012, T-0020 and T-0013 completed their work.

## Decision
T-0025 continues T-0017's saved commits with a 100-minute budget and narrowed notes. T-0024 then moves the default empty-data and synthetic site builds into session fixtures in tests/conftest.py, without changing or removing any assertion. It cites G3/M3. Assumption: test-runtime work that keeps the required both-states page tests within worker budgets serves the charter's constraints under G3 and is not a new goal. G4 is split into three tasks in charter priority order, after G3 and G5: a no-JS server-rendered default (T-0026), then JS interaction and the URL hash (T-0027), then binned markers with a legend and accessible names (T-0028). Map screenshots use a copy of the page with Leaflet stripped, so no tile request is made.

## Consequences
T-0018 now waits for T-0025, so the two do not conflict in index.html. Later tasks should finish faster once T-0024 lands. G4's JS behaviour (hash round-trip, marker names) is pinned by static tests and by screenshots of controls only, because the charter forbids requiring a browser in tests and contacting the tile server. Marker color tokens added in T-0028 must also be covered by the G5 contrast test (T-0023). If T-0023 lands first, T-0028 must extend it.
