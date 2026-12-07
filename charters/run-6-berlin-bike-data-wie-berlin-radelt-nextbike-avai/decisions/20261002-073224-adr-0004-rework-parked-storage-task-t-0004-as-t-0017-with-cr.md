# ADR-0004: Rework parked storage task T-0004 as T-0017 with crash-safe temp files and explicit reader globs

_Recorded 20261002-073224 by the NIGHTSHIFT planner._

## Context
T-0004 (Parquet storage) was parked after two review rounds. Attempt 1 could silently overwrite same-second snapshots and dropped simultaneous gap rows. Attempt 2 fixed both, but a hard crash left a '.tmp-*.parquet' file that existing_snapshots and latest_snapshot then tried to read, so every restart failed. Its diff was 493 lines against a 500 limit. T-0005, T-0006 and T-0010 depend on T-0004, so all of G1 and G3 is blocked behind it. Task ids are never reused. The repo has no storage.py on agent/integration.

## Decision
Add T-0017 as a complete rework of T-0004. Its notes carry the full spec plus every reviewer fix: microsecond-precision filenames with a create-exclusive os.link move, a gaps key of (feed, gap_start) with the feed in the filename, temp files with a non-.parquet suffix, readers that glob only 'part-*.parquet', stale temp files cleaned up at write start, a documented existing_snapshots return type for gaps, and cheap validation of source and reason. Its tests include a hard-crash leftover-file case and a ZoneInfo-based midnight test. max_diff_lines rises from 500 to 650 (under the 800 cap) because the extra tests made attempt 2 tight. The T-0004 dependency in T-0005, T-0006 and T-0010 now points to T-0017, and T-0017 goes to the front of the backlog. Allowed and protected paths are the same as T-0004's. T-0004 stays parked as superseded. Assumption: update_task replaces depends_on wholesale, so full lists are restated.

## Consequences
The storage layer that the collector, the restart tests and the synthetic dataset builder all share is unblocked, and the restart guarantee in G1's definition of done now holds after a real crash. T-0017 and T-0003 both edit uv.lock, so they run in order (T-0017, then T-0003, then T-0005). T-0007 may still touch storage.py for resume helpers. No milestones change.
