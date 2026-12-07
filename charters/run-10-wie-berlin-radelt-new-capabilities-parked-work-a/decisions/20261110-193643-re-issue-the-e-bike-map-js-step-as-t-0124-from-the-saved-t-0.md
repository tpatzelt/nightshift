# Re-issue the e-bike map.js step as T-0124 from the saved T-0121 attempt

_Recorded 20261110-193643 by the NIGHTSHIFT planner._

## Context
T-0118 parked twice as blocked because pytest could not run in the worker sandbox. T-0121 finished with saved commits e3e235f, but its reviewer returned no usable JSON. On agent/integration, renderPlan in map.js still drops #plan-ebike on every interaction, so M9's exit criteria are not met.

## Decision
Re-issue the work as T-0124 with continue_from T-0121, keeping its scope to map.js and tests/test_site_plan.py. Make T-0122 (wording), T-0119 (methodology) and T-0123 (visual wrap-up) run in sequence after it, so M9 finishes before any new G1 feature starts. Add T-0125 for the T-0112 follow-ups (repeated #plan-wait id, and wait_none wording that can be untrue). Assumption: e3e235f cannot be inspected from the read-only mount, so the worker checks it against the listed requirements rather than trusting it. T-0101 (tracked __pycache__ files, 49 still on agent/integration) stays parked for now. Lesson 1 and the protected *.pyc globs contain the damage until a later pass revisits why it was blocked.

## Consequences
M9 can close after T-0123. The next G1 milestone (need 4, station reliability) is planned once M9 closes. The lessons stay unchanged.
