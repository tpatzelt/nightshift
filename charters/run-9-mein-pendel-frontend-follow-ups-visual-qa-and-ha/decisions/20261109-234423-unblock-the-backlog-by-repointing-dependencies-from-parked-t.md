# Unblock the backlog by repointing dependencies from parked tasks to the tasks that superseded them

_Recorded 20261109-234423 by the NIGHTSHIFT planner._

## Context
All 18 ready tasks were gated, directly or transitively, on parked tasks: T-0044, T-0046, T-0056, T-0074 and T-0111. Most of these had already been finished by retries that have merged: T-0054 (header max-width, now 480px in style.css), T-0073 (`.commute-form > fieldset` stacking), T-0124 (form-error language switch), T-0098 (.result-link :hover with its test in tests/test_web_stops.py) and T-0117 (the T-0111 report). T-0074 was never finished. It was parked twice only because the reviewer produced no usable JSON, and test_departure_delay_and_platform_do_not_wrap still uses the order-dependent regex. As a result, recent workers ran only decision-log tasks, and the M8 skip-today feature (G6, top priority) never started.

## Decision
Drop the stale dependencies on T-0044, T-0046 and T-0111, and repoint T-0056 to T-0124. Re-issue T-0074 as T-0127 with continue_from and point T-0077, T-0086 and T-0092 at it. Put the M8 chain (T-0112 to T-0115) first. Adopt the T-0124 worker followup as T-0128: the language switch drops query params on GET pages and on the create error page, so a rider switching language mid-setup loses their stops. Adopt the T-0126 test-precision followups as T-0129. Leave the remaining ledger nits to T-0130 for one-line decisions. Leave parked T-0033, T-0044, T-0046, T-0056, T-0059, T-0064 and T-0111 parked as superseded. Their work is merged through T-0042, T-0054, T-0073, T-0124, T-0098 and T-0117.

## Consequences
The skip-today feature can start right away, and the G1, G4, G2 and G3 tasks behind it become schedulable in charter priority order. T-0128 runs after T-0112 so the G6 work goes first. Lessons are unchanged because no new pattern recurred. If T-0127's reviewer fails a third time for a technical reason, its saved commits stay available.
