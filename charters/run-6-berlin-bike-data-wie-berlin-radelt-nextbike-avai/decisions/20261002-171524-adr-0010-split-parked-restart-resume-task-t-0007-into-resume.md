# ADR-0010: Split parked restart-resume task T-0007 into resume/daily-skip (T-0027) and collector_down gaps (T-0028)

_Recorded 20261002-171524 by the NIGHTSHIFT planner._

## Context
T-0007 (restart resume) was parked after two revisions. Its diff reached 386 of 400 lines. The open review points were a missing daily-feed-skip test and a collector_down gap that a gap-key collision could drop silently when the feed is unchanged after restart. Restart without duplicates or gaps is part of the G1 definition of done, and T-0009 (Dott) depended on the parked task. T-0009 also cited a non-existent tests/test_collector.py.

## Decision
Rework T-0007 as two tasks inside M1. T-0027 restores _last_written from storage at run() start, skips daily feeds already fetched on the current Europe/Berlin day (judged by snapshot_ts), and tests quick restart, daily skip (including the UTC/Berlin midnight edge) and a crash in the real os.link write path. T-0028 adds Storage.latest_gap_end and collector_down gaps for downtime over 2x the poll interval. Those gaps start at max(last snapshot, latest stored gap_end) and stay open until the first genuinely new snapshot. Stale gaps may not reuse a taken key, and any skipped gap write counts as a bug. T-0009 now depends on T-0028 and T-0008 and cites the real test files, with max_diff_lines raised to 600 (still under 800) because it parametrizes five test files. Assumptions: a fetch failure during an open collector_down outage extends that row rather than opening a fetch_error row, and a downtime of 2x the interval or less needs no gap row.

## Consequences
Each half fits a 400-line budget and can be reviewed on its own. G1 work is ordered ahead of G3 per charter priority: T-0027, T-0028, T-0008, T-0009, then the G3 tasks. A rainy/cold-vs-dry/warm metric task is not yet scheduled because it needs G2's weather join. It will be added when M2 work starts.
