# ADR-0012: Split parked T-0030 and unstarted T-0031 into one-test-file-per-task G1 tasks (T-0033..T-0037)

_Recorded 20261002-225700 by the NIGHTSHIFT planner._

## Context
T-0030 parametrized three collector test files over nextbike_bn and dott_berlin. It hit the 60-turn limit twice without reporting. T-0031 (two restart test files) depended on it, so it was blocked and carried the same multi-file risk. G1 has the highest charter priority and is still open on the criterion 'the Dott source passes the same tests behind the interface'. T-0032 (threaded multi-source run_collect) depends only on T-0029 and can proceed on its own. The code shows that each test file hard-codes SOURCE_NAME = 'nextbike_bn' and a module-level BASE_LAST_UPDATED, and that several files carry local StubSource/_settings/_make_collector copies of the tests/helpers versions.

## Decision
Replace T-0030 with T-0033 (conftest source_name fixture, the make_source helper and test_collector_poll.py), then T-0034 (test_collector_gaps.py) and T-0035 (test_collector_loop.py). Park T-0031 unattempted, with a supersession reason, and replace it with T-0036 (test_restart.py) and T-0037 (test_restart_gaps.py). Each covers one test file, depends on T-0033, protects tests/conftest.py and src/**, and has a 200-250 line budget. Every task's notes tell the worker to iterate on its single file and run the full suite once at the end, to save turns. Order: T-0033, T-0032, T-0034, T-0035, T-0036, T-0037, then the G3 backlog. Assumptions: (1) parking a never-attempted task with a supersession reason is the conservative alternative to rewriting it in place, and ids are not reused. (2) The repeated turn-limit failures come from scope, not from a collector bug, so no src/ change is scheduled. Any real Dott bug surfaces as a strict xfail plus a followup. (3) No new milestone is needed, so all tasks stay on G1/M1.

## Consequences
G1's 'Dott passes the same tests' criterion now lands across five small, separately gated tasks instead of two large ones. That costs more task overhead but lowers the chance of another turn-limit park. T-0034 through T-0037 can run in any order after T-0033. They only share tests/helpers/__init__.py, so they should still run one after another to avoid merge conflicts. G3 work (T-0010 onward) waits until these G1 tasks and T-0032 are done.
