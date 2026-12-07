# ADR-0016: rework blocked T-0043 as an offline weather parser (T-0046); defer real Bright Sky fixture recording to a human

_Recorded 20261003-074854 by the NIGHTSHIFT planner._

## Context
T-0043 bundled a live recording of two Bright Sky fixtures with the weather parser. It was parked after two attempts, each reporting 'blocked', and the park reason does not say why. The likely cause is that the worker sandbox could not reach api.brightsky.dev, or the request failed. The task correctly said to stop rather than fabricate a fixture. T-0044 and T-0045 depended on T-0043, so G2's whole weather chain was stuck. G2's DST definition of done ('weather joins are correct across a DST boundary') is tested by T-0045 on synthetic weather Parquet files and does not need a recorded response. G3 metrics T-0013 to T-0016 remain ready and keep priority (G3 > G2).

## Decision
Leave T-0043 parked and do not retry the live recording automatically. Add T-0046 (G2/M2): WEATHER_SCHEMA and parse_weather, tested fully offline on Bright Sky-shaped payloads built inside the test. These cover a 23-hour and a 25-hour local day, offset normalization and the invalid inputs. Repoint T-0044 to depend on T-0046 and serve in-test payloads through httpx.MockTransport instead of tests/fixtures/brightsky/*.json. Add a test that only the requested UTC date's rows are cached. Order: T-0013, T-0014, T-0015, T-0016, T-0046, T-0044, T-0045.

## Consequences
The weather chain is unblocked without network access, and the test suite stays offline. Assumption: the parser follows Bright Sky's public documented /weather shape (a 'weather' list with timestamp/precipitation/temperature/condition), and last_date is treated as exclusive, guarded by filtering rows to [day, day+1). That shape is not yet confirmed by a real response. A human, or a later task once egress to api.brightsky.dev is confirmed, should record one real fixture under tests/fixtures/brightsky/ with a README giving source and license (DWD open data via Bright Sky). Adding it is a test-only change. Still open from ADR-0015: the Berlin Bezirk/Ortsteil GeoJSON and data/SOURCES.md need a human, because Berlin open-data hosts are outside the allowed egress list. Moving the upstream NYC files into upstream-nyc/ and the README credit are not yet scheduled. The G3 rain-vs-dry and cold-vs-warm metric follows T-0045.
