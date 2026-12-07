# Endgame backlog: small test and accessibility follow-ups only

_Recorded 20261012-063206 by the NIGHTSHIFT planner._

## Context
The repo has tests for every goal's definition of done: single-language sweep and hreflang (G1), G2 chart conventions, tokens/header/progress (G3), contrast/skip link/OG/favicon (G5), and no-JS map, hash round-trip and legend (G4). The parked tasks T-0002, T-0009, T-0017, T-0018, T-0019, T-0022, T-0032, T-0038, T-0039, T-0051 and T-0053 have all been superseded by later done tasks. The __pycache__ .pyc files are still tracked (49 files), and lessons 1–2 still work around that.

## Decision
Leave the superseded parked tasks parked and do not re-issue them. Schedule only small, independently testable follow-ups from the reviewers that serve a charter goal, in priority order G1 > G2 > G5 > G4. Skip the cosmetic rename of charts._station_label, since the charter forbids restructuring that no task requires. Assumption: the tracked .pyc files stay as they are, because untracking them (T-0011) tripped the gate's protection on tests/ and needs a human decision.

## Consequences
The backlog stays short and test-heavy. Workers keep following lessons 1–2 for the .pyc files. Once these tasks land, only the charter's allowed idle work remains.
