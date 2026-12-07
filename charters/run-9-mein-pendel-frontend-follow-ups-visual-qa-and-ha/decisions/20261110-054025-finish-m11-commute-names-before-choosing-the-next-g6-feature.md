# Finish M11 (commute names) before choosing the next G6 feature; fix the visual-QA acceptance that parked T-0155 and T-0163

_Recorded 20261110-054025 by the NIGHTSHIFT planner._

## Context
All four M11 implementation tasks (T-0157 to T-0160) and its visual check (T-0161) are merged. The visual check left one open defect: the name field is too narrow for a 40-character name, which M11's exit criteria need to be readable. Followups add two small M11 gaps: the delete-confirm page names the route, not the name, and the error banner leaves out the name. T-0155 and T-0163 both parked on `test -f .shots/pages/commute-edit-holidays.*.html`. .shots/ is gitignored, and the scenario was never committed to tests/visual_pages.py, so the gate's checkout cannot produce those files.

## Decision
Schedule three small G6/M11 tasks first (T-0167 field width and muted hint, T-0168 delete-confirm name, T-0169 banner copy) so M11 reaches its exit criteria. Re-issue the M10 visual check as T-0170, continuing from T-0163, with acceptance that greps for the committed scenario and renders the pages before testing for them. Add T-0171 for the label test-precision nits and T-0172 for the G5 decisions on them. Do not start a new G6 feature in this batch: the charter says to finish one before starting the next. Assumption: a fix for a defect inside the feature under construction cites G6/M11, not G1/M1, because it is needed for the feature's own exit criteria.

## Consequences
The next planner run, once T-0167 to T-0169 are merged, should mark M11 done and choose the next G6 feature with an add_milestone and an ADR comparing alternatives. The M10 visual check should now pass the gate without manual intervention. T-0164 and T-0165 also edit style.css after T-0167, so they run in sequence to avoid conflicts.
