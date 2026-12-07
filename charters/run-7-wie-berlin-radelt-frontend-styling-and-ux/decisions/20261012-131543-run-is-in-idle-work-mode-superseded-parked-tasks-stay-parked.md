# Run is in idle-work mode; superseded parked tasks stay parked

_Recorded 20261012-131543 by the NIGHTSHIFT planner._

## Context
Read-only review of berlin-bike-data at agent/integration 333bce6 on 2026-10-12. Each charter definition of done has a matching test. G1: test_site_i18n has twins, hreflang, a catalog-completeness test and a sweep for copy from the other language. G2: test_site_charts and test_site_weather check axes, unit titles, headlines, dasharray and box collisions. G3: test_site_layout checks tokens, the dark block, no color literals, header nav and the progress component. G5: test_site_contrast and test_site_meta check contrast, skip link, OG meta, favicon and the 1200x630 image. G4: test_site_map checks the no-JS curve and table, the hash round-trip, the legend and marker names. The work of parked tasks T-0002, T-0009, T-0011, T-0017, T-0018, T-0019, T-0022, T-0032, T-0038, T-0039, T-0051, T-0053 and T-0057 is visible in later commits. T-0084 was parked only because its acceptance command used `git diff main`, and this repo has no `main` branch (exit 128).

## Decision
Treat all goals as met. Schedule only the charter's allowed idle work: tests, accessibility and small template/CSS tidies, in priority order. Do not re-issue the superseded parked tasks. Assumption: they were superseded, not lost, based on the presence of the features and tests in the code. Re-issue T-0084 as T-0089 with continue_from and an acceptance command that names no git ref. Fix lesson 10 so it no longer names `main`.

## Consequences
New tasks are small test-hardening items drawn from reviewer followups. T-0085 and T-0086 also edit tests/test_site_i18n.py, so they wait for T-0089 to avoid conflicts. Acceptance commands must not reference git refs that may not exist in the worker's clone.
