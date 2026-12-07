# ADR-0009: Rework parked collector-loop task T-0024 as T-0026 with an explicit retry-floor rule and a succeeded-then-failing regression test

_Recorded 20261002-124948 by the NIGHTSHIFT planner._

## Context
T-0024 (run loop + CLI) was parked after attempt 2. Both reviews approved the CLI and the schedule, ttl, exception-isolation and stop tests. Both blocked on the same defect: a failing feed is re-requested about once per second. Attempt 2 fixed the case of a feed that never succeeded, but not a feed that succeeded once and then kept failing, because GbfsClient keeps the last result on failure, so next_due stays in the past. T-0025 and, through it, T-0007, T-0009 and the whole G1 critical path depend on T-0024. The repo has collector.py with poll_feed only and no __main__.py. gbfs.py already exposes backoff_delay(). No worker followups.

## Decision
Add T-0026 as the rework of T-0024 with the same scope. Its notes prescribe the exact retry rule: a per-feed _retry_at = now + min(interval, 120 s) on any failure, cleared on success, and effective due = max(client.next_due, _retry_at). The '1 s minimum sleep' wording is removed, and three regression tests are required: never-succeeded, succeeded-then-failing and recovery. allowed_paths are narrowed to collector.py, __main__.py, the new test file and tests/helpers/__init__.py. gbfs.py, storage.py, schemas.py and backoff.py are added to protected_paths so the fix stays in the collector. max_diff_lines is 450 and the budget stays 45 min / 60 turns. T-0025 now depends on T-0026, and its notes say to build exponential backoff on top of the same floor. Its notes are restated in full because update_task replaces lists. T-0024 stays parked as superseded. Assumption: the 120 s floor (2 minutes, the charter's poll cadence) is the conservative minimum retry interval until T-0025 adds exponential backoff.

## Consequences
The G1 path is T-0026 -> T-0025 -> T-0007, then T-0008/T-0009 for Dott, and the G3 tasks keep their order behind it (G1 > G3). Spelling out the rule and the failing scenario should prevent a third revise cycle on the same defect. If T-0026 is parked again for this issue, the next planner should consider moving the retry floor into GbfsClient.next_due (gbfs.py) as a separate small task. No milestones change.
