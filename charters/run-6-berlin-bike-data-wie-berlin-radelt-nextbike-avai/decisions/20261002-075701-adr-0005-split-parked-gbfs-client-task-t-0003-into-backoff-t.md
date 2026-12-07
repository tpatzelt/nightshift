# ADR-0005: Split parked GBFS client task T-0003 into backoff (T-0018) and client (T-0019)

_Recorded 20261002-075701 by the NIGHTSHIFT planner._

## Context
T-0003 (GBFS client with backoff) was parked after two attempts. Attempt 1 produced a 605-line diff against a 500-line limit, and attempt 2 hit the 60-turn limit. The repo has no gbfs.py or backoff.py, and httpx is not yet a dependency. T-0006 depends on T-0003, and T-0007 and T-0009 depend on T-0006, so the whole G1 critical path is blocked behind a parked task. No worker followups were reported.

## Decision
Replace T-0003 with two smaller tasks. T-0018 is a stdlib-only backoff.py: exponential backoff with jitter, a cap, Retry-After parsing, and a Clock protocol with a FakeClock. It has 300 diff lines and 40 turns, and it does not touch pyproject.toml or uv.lock. T-0019 is gbfs.py: discovery, ttl/next_due, the User-Agent, a FeedError that carries status and Retry-After, and per-feed backoff reuse. It adds httpx in a justified commit, with a limit of 450 diff lines and 60 turns. backoff.py is protected in T-0019 to keep the scope tight. T-0006 now depends on T-0019, T-0018, T-0017 and T-0005, and its notes point to the new modules. The backlog is reordered as T-0018, T-0019, T-0005, then the rest in the existing order, so G1 stays first per the charter priority. T-0003 stays parked as superseded. Assumptions: update_task replaces the depends_on and notes lists wholesale, so they are restated in full. T-0019 and T-0005 both edit uv.lock, so their sequential ranks are meant to serialize them; neither depends on the other functionally.

## Consequences
Each half fits comfortably within its budget, and the backoff and Clock primitives become reusable by the collector and later by the G2 Bright Sky client. The G1 critical path becomes T-0018, then T-0019, then T-0005, then T-0006 and T-0007, with T-0008 and T-0009 for Dott. No milestones change, and G3 tasks keep their existing dependencies.
