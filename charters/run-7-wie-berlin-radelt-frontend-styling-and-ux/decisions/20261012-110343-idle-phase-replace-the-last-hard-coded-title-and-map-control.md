# Idle phase: replace the last hard-coded title and map-control substring checks with parser checks against i18n.STRINGS

_Recorded 20261012-110343 by the NIGHTSHIFT planner._

## Context
I read /repo/berlin-bike-data at 508d603 (T-0076 and T-0077 merged). Every goal's definition-of-done test is still in the tree, and the backlog is empty. ADR 20261012-103234 named the remaining substring checks: test_map_page_structure, the test_site_i18n title checks and chart legend slicing. A grep confirms the following. test_site_i18n.py:84 checks only two of the ten page variants for their <title>, against hard-coded copy. test_site_map.py:56-57 matches label and select tags by substring. test_site_map.py:178-179 matches hard-coded weekday option markup. The T-0077 reviewer left three cheap followups in test_site_map.py. The highest task id in git history is T-0077, so new ids start at T-0078. The repo mount is read-only, so I did not run the suite.

## Decision
Add two test-only idle tasks, each limited to one test file, in charter priority order. T-0078 (G1/M1) checks every page's <title> in both languages against STRINGS['title.<page>']. T-0079 (G4/M4) moves the map structure and weekday-option checks onto the existing _Controls parser with catalog copy and folds in the T-0077 followups. Declined: chart legend slicing in test_site_charts.py (it slices SVG and is still correct), the line-length nits and docstring tweaks on merged lines (reformatting is a non-goal), and folding _OutlineParser into _SourcesTable (declined before). Parked tasks stay parked because they were superseded earlier. Lessons are unchanged, since no new pattern has recurred. Assumption (conservative): the goals count as done based on the merged tests at 508d603.

## Consequences
Rendered output does not change. The G1 test now catches a missing or wrong-language title on any page, and the G4 no-JS controls test follows the catalog and survives attribute reordering. Once both tasks land, the backlog should stay empty unless a red suite on main, a rendered-output defect or a contrast regression shows up. Any of those goes ahead of idle work.
