# Re-issue the commute-form stacking fix from T-0046's commits and triage run-9 followups

_Recorded 20261109-131414 by the NIGHTSHIFT planner._

## Context
T-0046 produced a reviewed-correct commute-form stacking fix but was parked because its by-eye report was incomplete. The follow-on T-0059 blocked because commute_new.html was outside its allowed_paths and the T-0046 commits were not in its base. The backlog also had no tasks for three G3 items (chip border width and :has() fallback, subgrid fallback, `[class^=status-]`). About 40 followups from T-0046 to T-0059 were waiting for triage.

## Decision
Add T-0073 with continue_from T-0046, with the template, CSS, design tests and both visual-QA docs in allowed_paths, so the fix and the full 32-shot report land together. Add T-0075 (by-eye re-check of today and index after the T-0048 to T-0051 fixes), T-0074 (sturdier CSS tests), and T-0076, T-0077 and T-0078 for the missing G3 items. Add T-0079 to record the declined followups. Leave T-0033, T-0044, T-0046 and T-0059 parked, since their work is superseded by T-0042, T-0054 and T-0073. Order the backlog G1 > G4 > G2 > G3 > G5. Assumption: the pending-Telegram 'Trennen' button is intended behaviour (it is the only way to cancel a pending link), not a defect.

## Consequences
The commute-form defect gets a single path to merge. All G3 definition-of-done tests now have tasks. Tasks that edit the same CSS and test files are ordered with depends_on. Every run-9 followup now maps to a task or a recorded decline. Two new lessons cover fragile CSS-regex tests and partial matrix coverage.
