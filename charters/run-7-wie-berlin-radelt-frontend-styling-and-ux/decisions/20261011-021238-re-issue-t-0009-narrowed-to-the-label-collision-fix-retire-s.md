# Re-issue T-0009 narrowed to the label-collision fix; retire superseded parks

_Recorded 20261011-021238 by the NIGHTSHIFT planner._

## Context
T-0009 was parked after review. Its axes, dashes and line-end labels pass, but the moved series label now overprints the 8:00 headline. T-0002 and T-0011 are also parked, for gate failures caused by tracked bytecode. T-0012 has since completed T-0002's remaining work, and T-0013 untracked the src bytecode, so both are superseded. Assumption (conservative): neither is re-issued, and tests/__pycache__ stays tracked per lessons 1–3, since removing it trips the deleted-test gate.

## Decision
Add T-0019 with continue_from T-0009, limited to collision-aware placement of the series labels against the headline, plus a box-intersection test and the root_font_size class fix. Make the G2 done-check T-0014 depend on T-0019 and T-0010. Add a lesson on collision-checking chart text, because overprint findings recurred in T-0007, T-0008 and T-0009.

## Consequences
G2 closes once T-0019, T-0010 and T-0014 are done, and then G3 work (T-0015 to T-0018) proceeds in priority order. G5 and G4 tasks will be planned once G3 is under way. The visual passes that earlier followups asked for are folded into each chart task's ns-screenshot note, not scheduled separately.
