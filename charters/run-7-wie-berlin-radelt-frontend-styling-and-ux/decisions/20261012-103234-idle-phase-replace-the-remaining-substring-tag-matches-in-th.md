# Idle phase: replace the remaining substring tag matches in the G3, G5 and G4 site tests with HTMLParser checks

_Recorded 20261012-103234 by the NIGHTSHIFT planner._

## Context
Every goal has its done-check merged (see ADR 20261012-074543), and the T-0067 to T-0073 tidy-ups have landed. The backlog is empty. A grep of tests/test_site_*.py still finds tag and attribute substring matches that lesson 15 forbids. Three of them guard charter behaviour: the not-enough-data progress component in test_site_layout.py (G3), the methodology lead paragraph in test_site_methodology.py (G5), and the map hour picker and search controls in test_site_map.py (G4). The map test also hard-codes German and English copy instead of reading i18n.STRINGS. The repo is mounted read-only, so I did not run the suite while planning. Highest id seen in git history is T-0074 (from an earlier era), so new ids start at T-0075.

## Decision
Add three test-only tasks, each limited to one test file, in charter priority order: T-0075 (G3), T-0076 (G5), T-0077 (G4). I did not adopt: reflowing long existing lines in test_site_map.py (lesson 15 says do not reflow); folding _OutlineParser's table index into _SourcesTable (no goal benefit beyond what T-0076 touches); the optional parametrize of the near-duplicate _DetailsTableParser tests; or a horizontal-overflow browser test (it would need Playwright). Parked tasks stay parked, because finished re-issues have superseded them. Lessons are unchanged: no new pattern has recurred twice.

## Consequences
Rendered output does not change. The tests for G3, G4 and G5 behaviour no longer break when attributes are reordered, and the map test follows the catalog copy. Other substring checks remain (test_map_page_structure, test_site_i18n title checks, chart legend slicing) and can be queued later as idle work if needed. If a later run finds a done-check failing on main, it should schedule a goal task ahead of these.
