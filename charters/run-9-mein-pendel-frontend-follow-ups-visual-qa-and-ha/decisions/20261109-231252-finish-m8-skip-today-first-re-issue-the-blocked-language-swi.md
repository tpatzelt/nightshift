# Finish M8 skip-today first; re-issue the blocked language-switch fix with its old-rule test in scope

_Recorded 20261109-231252 by the NIGHTSHIFT planner._

## Context
M7 (return trip) has reached its exit criteria: T-0103/0104/0105/0109/0110/0117/0118/0120 are merged, and T-0117 finished parked T-0111. M8 tasks T-0112 to T-0115 are ready but were queued behind lower-priority work. T-0056 was blocked because tests/test_web_language.py pins the old fall-back-to-'/' behaviour and was outside its allowed_paths. Parked T-0044, T-0046 and T-0059 were superseded by the merged T-0054 and T-0073. New followups arrived from T-0099, T-0120, T-0122 and T-0123.

## Decision
Reorder the backlog by charter priority so M8 (G6) runs first, then G1, G4, G2, G3 and G5. Re-issue T-0056 as T-0124 with the old-rule test in allowed_paths and the design the worker proposed. Adopt two G4 precision followups in T-0126 and record decisions for the rest in T-0125. No new G6 milestone is added until M8 is finished, because the charter says one feature at a time. Lessons are unchanged.

## Consequences
Skip-today will be worked on end to end next. The language switch on form error pages will keep riders on their form. Once T-0115 is done, the next planner run must pick the next G6 feature and record why it beat the alternatives.
