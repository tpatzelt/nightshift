# Idle work: re-issue the methodology test hardening fresh and add a generic G1 sweep over data-source translations

_Recorded 20261012-050653 by the NIGHTSHIFT planner._

## Context
All five goals have their done checks merged, so the run schedules only allowed idle work. T-0051 (methodology outline and media-block test hardening) was parked twice. In the first attempt the reviewer produced no usable JSON, and in the second the worker reported no status after 3 turns. Its saved commit d56d7d4 is not visible on the mounted repo. The T-0049 reviewer and worker left two test followups: failure messages on the source assertions, and a generic sweep over every DataSource _de/_en field pair.

## Decision
Re-issue T-0051 as T-0053 from scratch, not with continue_from, because the saved commit cannot be checked and holds at most a few turns of work. Fold the T-0049 failure-message followup into T-0053, since it touches the same file. Add T-0054 for the generic G1 sweep, dependent on T-0053 so the two never edit tests/test_site_methodology.py at once. Keep T-0052 first. Assumptions: a scroll hint for wide index tables (T-0046 followup) and a shared station-label field (T-0047 followup) would add new UI or reshape the payload, so they are left out under 'nothing new'. The lessons list stays as it is, because no new pattern has recurred twice.

## Consequences
The backlog holds three small, tests-only tasks that need no screenshots. T-0051 stays parked as superseded by T-0053. Once these land, a G1 regression from a new single-language data-source field fails a test, and the methodology outline and narrow-screen tests check the right elements and report which source failed.
