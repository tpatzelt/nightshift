# Finish M13 (recent alerts) before choosing the next G6 feature

_Recorded 20261110-101043 by the NIGHTSHIFT planner._

## Context
M13 is merged in storage (T-0178), rendering (T-0179) and visual check (T-0180). T-0180 left three open defects: inconsistent state placement (T-0184 already queued), the line name shown twice (T-0183, blocked because tests/test_visual_pages.py was outside its allowed_paths), and possibly faint alert text whose contrast was never measured. The charter says to finish each feature before starting the next.

## Decision
Re-issue T-0183 as T-0190 under M13, adding tests/test_visual_pages.py to allowed_paths and following the worker's own planned change. T-0183 has no saved commits, so the task starts fresh and does not use continue_from. Treat the faint-text item as a G1 decision backed by a new contrast test for --color-muted on --color-surface, and decide the 1280 orphan word in the same task. No new G6 milestone in this batch. The next feature is chosen once T-0190 and T-0184 are merged.

## Consequences
The next workers to run are T-0190 and T-0184, which close M13's exit criteria for readable alert rows. Choosing the next feature waits one planner cycle, and the backlog keeps 29 ready tasks in the meantime. The contrast test makes any future token change that drops muted text below AA on cards fail.
