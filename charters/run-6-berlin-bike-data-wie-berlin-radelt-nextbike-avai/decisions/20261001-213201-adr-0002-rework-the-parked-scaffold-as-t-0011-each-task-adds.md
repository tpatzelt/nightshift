# ADR-0002: Rework the parked scaffold as T-0011; each task adds the runtime dependencies it first uses

_Recorded 20261001-213201 by the NIGHTSHIFT planner._

## Context
T-0001 (package scaffold) was parked after two attempts. Attempt 1 went over the diff limit (506 lines, mostly lock entries for httpx/pyarrow/duckdb). Attempt 2 passed every gate, but the reviewer asked for dependency justification in the commit message and a .gitignore pattern for a local data dir. The work never reached agent/integration, which still has no Python code, and every M1 task depends on it. Task ids are never reused. T-0003 and T-0004 need httpx and pyarrow but could not edit pyproject.toml or uv.lock.

## Decision
Add T-0011 as a rework of T-0001. It includes the reviewer's required fixes (one commit with a body justifying pytest and hatchling and recording the deferred deps, a bikes-data/ ignore pattern) and the cheap non-blocking ones (connect_ex in the guard, empty optional var = default, pin 3.12 if available). The T-0001 dependency in T-0002–T-0005 is repointed to T-0011, and T-0011 goes to the front of the backlog. Runtime dependencies are added by the first task that uses them: httpx in T-0003, pyarrow in T-0004, h3 in T-0005, duckdb in the first G3 query task. T-0003 and T-0004 therefore gain pyproject.toml and uv.lock in allowed_paths. Protected paths are unchanged. Assumptions: update_task replaces list fields wholesale, so the full lists are restated. T-0001 stays parked and is superseded by T-0011, not deleted.

## Consequences
The scaffold diff stays small, and each dependency is justified in the commit that needs it, as the charter requires. Several tasks now edit uv.lock, so they must run in dependency order (T-0011 → T-0002 → T-0004 → T-0003 → T-0005) to avoid lock conflicts. The 3.14 vs 3.12 pin is settled in T-0011, and the G5 Docker base image must match it. No new milestones are needed.
