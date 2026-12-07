# Re-issue the parked M10 visual check with its missing scenario, and fix form-control border contrast with a dedicated token

_Recorded 20261110-045820 by the NIGHTSHIFT planner._

## Context
T-0155 was parked because its acceptance required .shots/pages/commute-edit-holidays.*.html, and no scenario in tests/visual_pages.py renders that page. T-0155 found two defects: the holiday checkbox sits 4px right of the other fields (UA checkbox margin), and input borders fall below WCAG 1.4.11's 3:1 (1.61:1 light, 1.92:1 dark). The backlog listed M11 tasks behind older lower-priority tasks.

## Decision
Add T-0163, which continues from T-0155 with tests/visual_pages.py and tests/test_visual_pages.py allowed so the scenario can be added. Then add one fix task each for the checkbox offset (T-0164) and the control-border contrast (T-0165). T-0165 adds a --color-control-border token instead of changing --color-border, which also draws decorative card and divider borders. Add T-0166 for the T-0150/T-0151 reviewer test-precision followups. Reorder the backlog by charter priority: M11 (G6) first, then G1, G4, G2, G3, G5. Assumption: the native checkbox's own border is UA-drawn and outside the scope of T-0165. The lessons list stays unchanged, because the missing-scenario cause has been seen only once.

## Consequences
M11 stays the active feature and runs first. The three G1 tasks are chained so that defects.md Open rows move to the fixed table in order. T-0162 should record the T-0150/T-0151 test-precision followups as done by T-0166, and the checkbox-offset and border-contrast followups as done by T-0164 and T-0165.
