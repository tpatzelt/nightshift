# Route the T-0080/T-0081 and test-precision followups into file-scoped tasks, and drop the checked-chip bold

_Recorded 20261109-144423 by the NIGHTSHIFT planner._

## Context
New followups came in from T-0080, T-0081, T-0052, T-0053, T-0057, T-0058, T-0069 and T-0087. The checked chips still set font-weight 700, which widens them in browsers that have a bold face, and the T-0080 commute-edit chip shots were never looked at. The test-precision followups cluster in test_design.py, test_web_today.py, test_web_commutes.py/test_web_setup_flow.py, test_web_notifications.py and test_web_shell.py. Parked T-0033, T-0044, T-0046 and T-0059 remain superseded by done tasks.

## Decision
Add T-0091 (G1): remove the checked-chip bold, pin it with a CSS test, check commute-new and commute-edit in all 8 combinations, and correct the setup-flow.md row. Add one G4 task per test file (T-0092 to T-0096), each depending on the earlier backlog task that edits the same file, and add T-0097 (G2) for the uncovered sub-page nav states. Extend T-0079 with one-line declines for the Playwright toggle test, the real-browser bold check, the OK label, style-only line wraps, the no-departures mock and the moved Decision paragraph. T-0084 now waits for T-0091. IDs start at T-0091 because T-0090 was named in an earlier decision and must not be reused. Assumption: dropping the bold rather than reserving its width is the most conservative fix. The check mark (which works without :has()) and the accent border still show the checked state without relying on colour, and it needs no template change.

## Consequences
Chip width no longer depends on font metrics. The old test that pinned 700 in test_web_commutes.py is replaced with a stricter check-mark assertion, not loosened. Every run-9 followup received so far now has a task or a recorded decline, so G5 becomes checkable once T-0079 merges. The lessons list stays unchanged, because no new pattern has recurred twice.
