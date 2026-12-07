# ADR-0006: Rework parked backoff task T-0018 as T-0020 with a total Retry-After parser

_Recorded 20261002-080256 by the NIGHTSHIFT planner._

## Context
T-0018 (stdlib backoff.py) was parked after two review rounds. Attempt 1 failed because isdigit() accepted non-ASCII digits and the cap test was weak. Attempt 2 fixed both, but parse_retry_after('Fri, 31 Dec 9999 23:59:59 -2359') still raised OverflowError from the timezone conversion. backoff.py is not on master. T-0019 (GBFS client) and T-0006 (collector) depend on T-0018, so the whole G1 critical path is blocked. No worker followups were reported.

## Decision
Add T-0020 as a fresh rework of T-0018. It has the same scope, budget (300 diff lines, 30 min, 40 turns) and paths. Its notes spell out a total parse_retry_after contract: one try block around the parse, the conversion and the subtraction; catch TypeError, ValueError, OverflowError and IndexError; return None for non-finite delta-seconds. They also list the exact invalid inputs from both reviews, so the tests must cover every defect found so far. T-0019 and T-0006 now depend on T-0020 instead of T-0018, and their notes are restated in full with the new reference. T-0018 stays parked as superseded. The backlog order is T-0020, T-0019, T-0005, then the G1 tasks, then the G3 tasks, following G1 > G3 in the charter priority. Assumptions: update_task replaces list fields wholesale. Starting from master is safer than salvaging the parked branch, because a reviewer-ready design already exists in the notes and the module is small.

## Consequences
The G1 critical path is unblocked as soon as T-0020 passes. Both review findings are encoded in the notes, so a third revise cycle on the same class of bug is unlikely. No milestones, goals or path protections change, and G3 tasks keep their existing dependencies.
