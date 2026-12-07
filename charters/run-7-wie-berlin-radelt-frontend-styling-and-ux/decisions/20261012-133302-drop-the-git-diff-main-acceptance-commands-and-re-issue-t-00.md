# Drop the `git diff main` acceptance commands and re-issue T-0085 as T-0090 from its saved work

_Recorded 20261012-133302 by the NIGHTSHIFT planner._

## Context
T-0084 and T-0085 were parked with exit 128 from `git diff --exit-code main -- src/`. This repo has only agent/integration, master and tp/nightshift-run6, and there is no `main`. The ready tasks T-0086, T-0087 and T-0088 carry the same command, so every one of them would fail at the gate. T-0085's worker reported its test change done and passing. All charter goals already have their definition-of-done tests (ADR 20261012-131543), so the run stays in idle mode.

## Decision
Remove the git-ref acceptance command from T-0086, T-0087 and T-0088. src/** in protected_paths already enforces that src/ stays untouched. Re-issue T-0085 as T-0090 with continue_from T-0085 and no git-ref command. Order T-0090 first, because both it and T-0086 edit tests/test_site_i18n.py, and make T-0086 depend on T-0090. Assumption: T-0085's saved commit 835b52e is retrievable by the gate even though it is not in the read-only mount, as T-0084's was for T-0089. Lessons stay unchanged, since the list is at its 15-item limit and the fault was in the planner's acceptance commands, not in worker behaviour.

## Consequences
Four small test-only tasks can now pass the gate. From now on, acceptance commands name no git refs. The other parked tasks stay parked as superseded.
