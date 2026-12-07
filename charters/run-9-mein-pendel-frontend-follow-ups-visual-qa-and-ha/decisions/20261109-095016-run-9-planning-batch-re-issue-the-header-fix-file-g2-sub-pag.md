# Run 9 planning batch: re-issue the header fix, file G2 sub-page and G4 follow-ups, triage declines

_Recorded 20261109-095016 by the NIGHTSHIFT planner._

## Context
T-0044 was parked only because its reviewer returned no usable JSON, and its commits ca54ccf can be reused. The T-0044 worker said ns-screenshot can only write to /tmp/shots, but `ns-screenshot --help` shows an optional positional `out` path. T-0033 was parked, but its retry T-0042 is done. The followups contain duplicated cross-page defects (header width and English footer gaps), which T-0054 and T-0045 already cover, plus G2 and G4 items that no task covers yet.

## Decision
Re-issue T-0044 as T-0054 with continue_from and put it first, then the G1 fixes, then G4, then G2 (by charter priority G1>G4>G2>G3>G5). Add T-0055 (sub-page aria-current), T-0056 (language switch on POST error pages), T-0057 (commutes `!=` and guard messages) and T-0058 (test-precision doc corrections). Fold the telegram-pending font-weight check into T-0048. T-0033 stays parked as superseded by T-0042. Declined: the telegram-pending 'Not linked' plus Unlink UX change (a behaviour/feature change, outside the no-new-features non-goal); the ntfy form at 360px called 'cramped' (the worker recorded no defect, so G1 visual QA can revisit it if it is measured against the --space tokens); the D1/D2 defect-ID legend in the QA docs (cosmetic, no goal needs it); the 'summary omits both languages' wording note (minor, the QA rows already list the language). Assumption: G2 and G3 items not yet in the backlog (44px CSS test, i18n key rename, step-indicator <ol>, chip border, subgrid/:has fallbacks, status-class order) will be planned in later batches once the G1/G4 queue drains.

## Consequences
The backlog has 16 ready tasks. The header alignment fix unblocks a clean re-check of all pages. M2 now has its first tasks. M3 still has none and must be planned before the run ends.
