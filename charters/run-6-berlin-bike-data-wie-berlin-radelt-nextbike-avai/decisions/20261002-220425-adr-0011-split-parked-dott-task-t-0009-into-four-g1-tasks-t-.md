# ADR-0011: Split parked Dott task T-0009 into four G1 tasks (T-0029..T-0032) and store a missing num_docks_available as null

_Recorded 20261002-220425 by the NIGHTSHIFT planner._

## Context
T-0009 (Dott source plus parametrizing five test files plus threaded multi-source run_collect) failed twice. Attempt 1 was reviewed as incomplete: no parametrization, a StubSource used instead of DottSource, untested threading, and num_docks_available defaulted to 0. Attempt 2 hit the 80-turn limit. Reading the code shows that the Dott station_status fixture omits num_docks_available on all 568 stations, while the collector indexes it directly and the schema marks it non-nullable. G1 is the last open item before G3 and has the highest charter priority, but the backlog held only G3 tasks.

## Decision
Split T-0009 into: T-0029, DottSource plus enabled_sources(settings) plus a nullable num_docks_available stored as null, with a dedicated Dott test file built on the real DottSource. T-0030, a test-only parametrization of the three test_collector_* files over a shared source_name fixture. T-0031, the same for the two restart test files. T-0032, run_collect running one supervised thread per enabled source, logging and restarting a crashed loop after 120 s, with isolation tests. All four cite G1/M1 and are ordered ahead of the G3 backlog. Assumptions: null (not 0) is the conservative value for a missing num_docks_available, because a virtual station has no docks and 0 would bias the G3 metrics. No migration is needed because the collector has not been deployed. If the test-only tasks find collector bugs, they are reported as followups with strict xfail rather than widening those tasks' allowed_paths into src/.

## Consequences
G1's 'Dott passes the same tests' criterion is met incrementally, each part within a 300-450 line budget. G3 tasks (T-0010 onward) wait until the G1 tasks are done. The synthetic dataset builder in T-0010 writes through storage and so inherits the nullable num_docks_available field; analysis must treat null docks as unknown. Mapping Dott's vehicle_capacity to capacity is deliberately left out until a G3 metric needs it.
