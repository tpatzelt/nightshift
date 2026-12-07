# Render and check .shots files in one acceptance command; finish M11's name-field fix from T-0167's commits

_Recorded 20261110-055048 by the NIGHTSHIFT planner._

## Context
T-0155, T-0163 and T-0167 all parked on a `test -f .shots/pages/<scenario>.<lang>.html` command that came after a separate `uv run python tests/visual_pages.py .shots/pages` command. In a fresh copy of the repo at HEAD, that render does write commute-edit-label.{de,en}.html. So T-0167's scenario existed, and its worker reported every check passing. The most likely cause is that the gate does not keep .shots/ (gitignored) between acceptance commands, or runs the commands independently. M11 (commute names) is the active G6 feature. Only the name-field width fix (T-0167), the delete-confirm name (T-0168), the error-banner copy (T-0169) and the test tightening (T-0171) remain.

## Decision
Every acceptance that checks a rendered page now renders and checks in one `&&`-joined command. T-0167 is re-issued as T-0173 with continue_from T-0167 and keeps its scope, adding only the shots T-0167 left unopened. T-0170 gets the same acceptance fix. T-0164 now depends on T-0170 instead of the parked T-0163, and T-0172 on T-0173 instead of T-0167. The M11 tasks go first, by charter priority (G6 > G1). The next G6 feature is not chosen yet, because the charter says to finish one feature before starting the next. The lessons list stays at 15: the old icon-PNG lesson is merged into a new one about the committed scenarios and the .shots/ behaviour, a pattern seen in three parks. Assumption: the gate behaves as inferred. If T-0173 fails the same way, treat the .shots/ check as blocked and use a grep on the scenario list instead.

## Consequences
Visual tasks stop parking on an artifact of how the gate runs. T-0167's work is kept rather than redone. M11 can close after T-0173, T-0168, T-0169 and T-0171, and the next planner run then chooses the next G6 feature. The parked tasks T-0155, T-0163 and T-0167 stay parked, superseded by T-0170 and T-0173.
