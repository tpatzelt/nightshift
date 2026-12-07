# Re-issue T-0102 as T-0107 from its saved commits, and drop acceptance commands that name the agent/integration ref

_Recorded 20261110-153247 by the NIGHTSHIFT planner._

## Context
T-0102 (ride planner part 1, need 1) parked twice even though the worker reported that its tests passed. The only gate failure was `git diff --quiet agent/integration -- ...`, which exited 128 with 'fatal: bad revision agent/integration': the gate's checkout does not have that ref, though the worker's did. T-0101, T-0103 and T-0104 carried the same kind of command, and T-0101's `test -z "$(git diff ... agent/integration)"` would pass without checking anything, because its error goes to stderr. Followups from T-0102: (a) expose odds in the site with DE/EN strings; (b) output omits source, so ids could collide across sources; (c) set a minimum n_snapshots for sparse cells.

## Decision
Re-issue T-0102 as T-0107 with continue_from T-0102 and the same scope. Its acceptance runs only the pytest commands. Remove every acceptance command that names agent/integration from T-0101, T-0103 and T-0104, and rely on protected_paths, which the gate enforces, to keep those files unchanged. Assumption: the charter's 'compare against agent/integration, not main' forbids comparing against main. It does not require a ref check where the gate cannot resolve the ref. T-0103 now depends on T-0107. Followup decisions: (a) done by T-0103 to T-0105; (b) declined, because the existing profiles payload already keys stations by station_id alone, and changing that is outside M7; (c) adopted in T-0103 as MIN_SNAPSHOTS=8 (cells below it are null), so a newly installed station is not shown as 100 % from a few snapshots.

## Consequences
Workers no longer park on a ref the gate cannot see. Unchanged-file guarantees now rest on protected_paths alone. M7 order: T-0101, T-0107, T-0103, T-0104, T-0105, T-0106. T-0102 stays parked and is superseded by T-0107. Future tasks must not name branch refs in acceptance commands.
