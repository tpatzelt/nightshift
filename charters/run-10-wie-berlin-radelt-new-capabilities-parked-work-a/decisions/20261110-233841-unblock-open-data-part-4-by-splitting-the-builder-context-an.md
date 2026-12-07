# Unblock open data part 4 by splitting the builder context and the i18n header fix out of T-0142

_Recorded 20261110-233841 by the NIGHTSHIFT planner._

## Context
T-0142 (the methodology schema and download links for M11) parked twice. builder.py was not in its allowed_paths, so the template could not get the OPEN_TABLES registry. test_column_headers_come_from_catalog in tests/test_site_i18n.py also fails on map.html and map.en.html: it pins the page's scope=col headers to the two profile-table headers, but T-0131 added the #reliability-ortsteile table. I could not run pytest in the planner sandbox (uv offline, pyarrow missing from the cache). The failure is inferred from reading the code and from the T-0142 worker's report. T-0142's saved commit 6cf789b is not visible in the read-only mount, so I assume the orchestrator resolves it through continue_from.

## Decision
Add T-0147 (G6): pin the headers per table, so the test gets stricter. Add T-0148 (G1/M11): builder passes open_tables into the context, with tests that pin open_data in both data states. Re-issue T-0142 as T-0149 with continue_from, narrowed to the template, strings and tests, and depending on T-0147 and T-0148. T-0143 now depends on T-0149. M11 stays the only G1 milestone in progress, and no new G1 feature starts until it is done.

## Consequences
M11 can finish in four small tasks. The methodology outline test will pin two h2 headings instead of one. Followups not adopted in this batch stay open for G6 triage: the share_empty_at_0800 one-row table, the DuckDB connection close, the Callable typing, and the 1280px map column height.
