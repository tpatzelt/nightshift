# Close M7 with one guard test before M8 starts, and triage the T-0085 to T-0118 followups

_Recorded 20261109-195058 by the NIGHTSHIFT planner._

## Context
M7 (return trip) has its link, the swapped form, pre-selected weekdays and delay, its own heading, an end-to-end save test and visual checks merged (T-0103 to T-0118). The T-0117 reviewer found that the seeded delay of 10 and the return heading are not pinned in tests/test_visual_pages.py, because T-0117 could not edit that file. M8 (skip today) tasks T-0112 to T-0115 are ready. The charter asks for one feature at a time, finished before the next.

## Decision
Add T-0120 to pin the M7 delay and heading, and order it first so M7 is closed before M8's storage task starts. Schedule M8 next, then G1 > G4 > G2 > G3 > G5 in charter priority. Adopt the precise test followups as T-0122 (return-trip tests) and T-0123 (shell tests) under G4, and record the rest in T-0121. Decline the duplicated return-trip hint: it is the return-trip cue T-0110 added deliberately, not a layout defect, and removing it would undo an M7 behaviour. Lessons are unchanged, because no new pattern recurred.

## Consequences
M7 counts as done once T-0120 merges. M8 then proceeds end to end. Every followup from T-0085 to T-0118 has a home: an adopting task or a recorded decision. Assumption: T-0079 creates docs/followup-decisions.md, so T-0121 depends on it.
