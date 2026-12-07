# Idle-phase planning: test hardening from followups while all goal tests exist

_Recorded 20261012-130926 by the NIGHTSHIFT planner._

## Context
All five goals now have the definition-of-done tests the charter names in the repo: i18n twins, hreflang and catalog completeness; G2 chart axis, headline and dasharray tests; G3 token, dark-block and no-literal tests with header nav and a not-enough-data progress test; G4 no-JS map, hash round-trip, legend and marker names; G5 contrast, skip link, OG meta, favicon and the 1200x630 preview. The backlog was empty. The parked tasks T-0002 through T-0057 predate the work that landed later and are superseded by it.

## Decision
Schedule only charter-allowed idle work: small test-only tasks from reviewer followups, each scoped to one test file with src/ protected. I do not re-issue stale parked tasks. Assumption, chosen conservatively: the parked tasks' goals are met by later DONE work, so continuing from their saved commits would risk conflicting diffs.

## Consequences
The backlog holds five low-risk tasks of 40 to 120 diff lines. If a test exposes hard-coded copy in src/, the worker reports blocked, and a follow-up task with src/ in allowed_paths fixes it. Lessons stay unchanged.
