# ADR-0018: rework parked T-0016 as T-0051, wire Bright Sky into a CLI (T-0052), start G4 with a site skeleton (T-0053) and a methodology page (T-0054)

_Recorded 20261003-131943 by the NIGHTSHIFT planner._

## Context
G1's definition of done is covered by finished tasks: fixture writes, the restart and outage tests, the bike_id tests in test_cells.py, and Dott running the same suites (T-0033 to T-0037). For G3, availability, empty minutes, morning shortage and net flow are done. T-0049 (rain/cold) is ready. Footprint T-0016 was parked because in attempt 2 nothing tested the free-floating path. For G2, the parser, client, cache, DST join and point-in-polygon mapper are done, but nothing invokes WeatherCache, and the real Berlin Bezirk/Ortsteil GeoJSON cannot be fetched: the charter allows live calls only to the two GBFS hosts and api.brightsky.dev. G4 and G5 have no code. The backlog had only one task left.

## Decision
Add T-0051, a complete rework of T-0016 that carries both reviewer fixes as requirements (an ASOF vehicle-type join, plus exact free-floating assertions that must fail against the known-bad variants). Add T-0052 (G2), a `weather` CLI subcommand around WeatherCache.collect_missing with bounded retry rounds. Add T-0053 (G4), a jinja2 site skeleton with viewport, theme tokens, a legal footer and an HTML-structure test. Add T-0054 (G4), a methodology page backed by a single DATA_SOURCES list. Order: T-0049, T-0051, T-0052, T-0053, T-0054, following G3 > G2 > G4. T-0016 stays parked as superseded.

## Consequences
With T-0051 every G3 metric has a task, apart from the 13/14-day guard tests, which already exist in test_analysis_guard.py. The nightly rebuild can fetch weather. G4 work now runs on synthetic data while G3 finishes. Still blocked and needing a human: the real Berlin Bezirk/Ortsteil GeoJSON, data/SOURCES.md, and the G2 test that maps every fixture station to exactly one polygon, because fetching Berlin open data is outside the allowed egress hosts. Not yet scheduled: the article charts, the interactive map, the move of the upstream NYC files into upstream-nyc/ with a README credit, and all of G5. Assumptions: the page filenames, the 5-round weather retry bound, and labelling the polygon license 'pending' are planner choices. The Dott license comes from its fixture if present. T-0053 adds jinja2, which the charter lists as preferred.
