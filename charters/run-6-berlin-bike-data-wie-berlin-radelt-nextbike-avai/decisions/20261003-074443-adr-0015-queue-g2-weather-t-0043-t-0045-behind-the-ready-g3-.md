# ADR-0015: queue G2 weather (T-0043-T-0045) behind the ready G3 metrics; Berlin open-data polygons are blocked by the egress rule

_Recorded 20261003-074443 by the NIGHTSHIFT planner._

## Context
G1's definition of done is met by recently completed work (fixtures, restart, outage gaps and backoff, the no-bike_id test, Dott parametrized across the collector suites). Four G3 metric tasks (T-0013-T-0016) are ready, and their notes match tests/synthetic.py: the empty window 07:45-08:30, cumulative flow at 07:30/08:30 and 17:30/18:30, BZ-C net zero, 96 snapshots/day. The remaining G3 metric (rain vs dry, cold vs warm) needs a weather table, which G2 has not built yet. ADR-0003 deferred it for that reason. G2 also needs Bezirk/Ortsteil GeoJSON from Berlin open data. The charter, however, allows live calls only to the two GBFS hosts and api.brightsky.dev.

## Decision
Keep T-0013-T-0016 first, as G3 has priority over G2. Then add three small G2 tasks under M2: T-0043 records two compact Bright Sky fixtures that span the 2026-03-29 and 2025-10-26 DST days and parses them into WEATHER_SCHEMA. T-0044 adds a WeatherClient with the configured User-Agent and the shared Backoff, plus a write-once cache at {data_dir}/weather/date=YYYY-MM-DD/weather.parquet. T-0045 adds a weather view and a join on UTC hours, tested on both DST days. Do not schedule the polygon download.

## Consequences
The rain/cold G3 metric can follow once T-0045 is done. It will need a synthetic weather helper in a new test module, because tests/synthetic.py stays protected. Fetching the Berlin Bezirk/Ortsteil GeoJSON is blocked: the egress rule does not include Berlin open-data hosts, so a human must commit the files and data/SOURCES.md, or confirm that the host is allowed. Until then, G2's station-mapping definition of done cannot be met. Point-in-polygon code could be built against synthetic polygons in a later batch. Assumptions: T-0043 protects tests/fixtures/gbfs/** instead of tests/fixtures/** so it can write tests/fixtures/brightsky/**. Bright Sky last_date is exclusive (T-0043 verifies this). Weather days newer than today-2 are not cached because DWD revises recent observations. Not yet scheduled, and a known remaining item: moving the upstream NYC files into upstream-nyc/ and the README credit, both required by the charter's non-goals section.
