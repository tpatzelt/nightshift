# Close M7 (return trip) before starting M8 (skip today)

_Recorded 20261109-191620 by the NIGHTSHIFT planner._

## Context
M7's code is merged (T-0103, T-0104, T-0109, T-0110). Its visual check, T-0111, was parked only because the acceptance command flagged the tracked app icons as committed screenshots. A followup found that the return-trip heading and hint are lost after a validation error. G6 says to finish one feature before starting the next.

## Decision
Re-issue T-0111 as T-0117 with continue_from and a PNG check that excludes src/pendel/static/icons/. Add T-0118 to carry return_trip through the POST error re-render. Order both ahead of the M8 tasks. Record the remaining M7 followups under G5 in T-0119. The redirect to '/' is declined because M7's exit criteria do not require /commutes as the redirect target.

## Consequences
M7 can reach its exit criteria within two small tasks, then M8 (T-0112 to T-0115) starts. Assumption: T-0111's saved report rows are complete. If they are not, T-0117 re-renders only the missing shots.
