# Idle work: point the G1 sweep at T-0055, then fix fallback-table overflow and remove two duplications

_Recorded 20261012-054743 by the NIGHTSHIFT planner._

## Context
Code read at /repo/berlin-bike-data (HEAD 4460a96). The definition-of-done tests for G1–G5 are all present, and T-0055 and T-0056 have landed. T-0054 is the only ready task, but it depends on T-0053, which is parked. T-0055 re-issued T-0053 and is done. Reading site.css shows that the horizontal-scroll rule `main > table` misses every fallback table, because they sit inside <details>. Followups from T-0046, T-0047 and T-0056 point at three small items that serve the charter.

## Decision
Repoint T-0054's depends_on to T-0055 and keep it first (G1). Then, in charter priority order: T-0057 (G5) lets fallback tables scroll within the column at 360px and makes them keyboard-focusable scroll regions. T-0058 (G5 test tidy-up) gives the token-block regexes one constant each. T-0059 (G4) precomputes the station label in profiles.json so the template and map.js share one format. The older parked tasks stay retired, as the 20261012-050653 and 051540 ADRs decided. Assumption, recorded conservatively: depends_on on a parked task would block T-0054 forever, and T-0055 is its true predecessor.

## Consequences
Everything remaining is allowed idle work within G1, G5 and G4, and nothing new is added. T-0057 is the only task with a visible change and must show screenshots at 360px and 1280px in both modes. The lessons list is unchanged.
