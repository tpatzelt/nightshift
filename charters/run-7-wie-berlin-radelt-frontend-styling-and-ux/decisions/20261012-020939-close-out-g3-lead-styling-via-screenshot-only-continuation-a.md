# Close out G3 lead styling via screenshot-only continuation and spend remaining G5 effort on control size, test robustness and heading outline

_Recorded 20261012-020939 by the NIGHTSHIFT planner._

## Context
G1 and G2 are met on main (T-0020 landed the T-0009/T-0019 work). T-0039 was held back only because nobody had looked at it in screenshots. Two tasks (T-0032, T-0038) timed out with zero turns twice each; their reissues (T-0037, T-0039) then ran in a handful of turns, which points to a transient infrastructure cause rather than oversized tasks. Open G5 followups: Leaflet zoom buttons below 44px, a contrast test whose series coverage holds by accident, and a redundant methodology h2.

## Decision
T-0040 is issued as continue_from T-0039, limited to the visual check. Three small G5 tasks are added: T-0041, T-0042 and T-0043. The order is G3 > G5 > G4 per the charter, so the existing map copy and search tasks T-0037 and T-0033 run last. Assumption: deleting the now-unused methodology.h2 catalog key in both languages counts as copy editing within G5, not a lost translation. Left unadopted: the untracking of __pycache__ files (T-0011), because the gate forbids deleting files under tests/, and it serves no charter goal directly. Also left unadopted: the deploy/.bikes.env.example change (deploy/ is excluded by the charter's non-goals) and the 3:1 gridline proposal (G2 asks for light gridlines).

## Consequences
Once these tasks land, the remaining backlog is G4 polish. After that, only the charter's idle work remains: tests, accessibility, chart clarity and copy edits. Budgets stay at 40–60 turns and 45–60 minutes, since recent finished runs used fewer than 40 turns.
