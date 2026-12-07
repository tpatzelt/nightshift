# Idle phase: pin the last unchecked map select labels against i18n.STRINGS

_Recorded 20261012-113506 by the NIGHTSHIFT planner._

## Context
I read /repo/berlin-bike-data at 363af33. T-0078 and T-0079 have merged, the backlog is empty, and every goal's definition-of-done test is still in the tree: G1 test_site_i18n, G2 test_site_charts/test_site_weather, G3 test_site_layout, G4 test_site_map, G5 test_site_contrast/test_site_meta. The T-0079 worker and reviewer both flagged that the pick-station and pick-ortsteil label texts are never compared to the catalog. They are the only map control labels left unchecked: search, hour and weekday are already pinned. The reviewer also flagged that _Controls records None for a select with no id, and that its docstring is stale. The parked tasks were superseded earlier (ADR 20261012-082740).

## Decision
Add one test-only idle task, T-0080 (G4/M4), limited to tests/test_site_map.py with a 60-line diff cap. Declined followups: the remaining Leaflet, viewport and noscript substring checks in test_map_page_structure, because they pin the SRI hashes and are still correct; making the test_site_i18n site fixture module-scoped, because the empty build is fast; page_url reuse and the comment and docstring nits in test_site_i18n and the methodology tests; and line-length nits on merged lines, because reformatting is a non-goal. Lessons are unchanged. Assumptions (conservative): the goals count as done based on the merged tests at 363af33. I did not run the suite, because the mount is read-only and the gate's test_cmd is the authority.

## Consequences
Rendered output does not change. A wrong-language or missing station or Ortsteil label on either map page now fails a test. After T-0080, the backlog should stay empty unless one of these appears: a red suite on main, a defect in rendered output, or a contrast regression. Any of those is scheduled ahead of idle work.
