# Run 9 plan: harness-first visual QA, per-page audit records, G4 inventory

_Recorded 20261109-084301 by the NIGHTSHIFT planner._

## Context
The backlog is empty at the start of the run. G1 needs pages rendered offline with realistic content. The run-8 reviewer follow-up list is not in /plan, so the 'every run-8 follow-up' part of G4 cannot be listed from the input. Git history already uses T-0001..T-0030 from run 8.

## Decision
Task ids start at T-0031 so they do not collide with run-8 commit prefixes. A test-side harness (tests/visual_pages.py, no Playwright) renders every scenario to static HTML. Audit tasks, one per page group, screenshot all eight combinations and record the results in docs/visual-qa/<group>.md without fixing anything, so each defect becomes its own fix task as G1 requires. G4 is tracked against docs/test-precision.md, an inventory sorted by the charter's categories. Defects already found by reading the code are scheduled directly: the header is 960px wide against 480px content (G2), the chip border goes from 1px to 2px when checked (G3), status styling uses [class^=status-] (G3), and subgrid has no fallback (G3). Assumptions: GET /commutes/<id> does not exist, so G2 covers /commutes/new, /commutes/<id>/edit, /commutes/<id>/delete and the POST /commutes/<id> re-render; /notifications/channels/<id>/unlink counts as a notifications sub-page; /stops stays unmarked.

## Consequences
G1 fix tasks are added once the audits report defects. Workers may extend tests/test_design.py and tests/test_web_a11y.py but never weaken them. The files under docs/visual-qa and docs/test-precision.md are the evidence for the G1 and G4 definitions of done.
