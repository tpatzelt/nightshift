# Re-issue T-0057 with the map structure test in scope; queue the last reviewer test follow-ups

_Recorded 20261012-064410 by the NIGHTSHIFT planner._

## Context
All five goals already have their done checks merged, so only the charter's allowed idle work remains. T-0057 (fallback tables inside <details> become focusable sideways-scrolling regions at 360px) was parked twice as blocked. Its index.html part, CSS and layout tests are done. The block came from tests/test_site_map.py:46 asserting the exact substring '<table id="profile-table">', which a tabindex attribute breaks, and that file was outside allowed_paths. Open reviewer follow-ups: T-0063 (the profile-title test compares against the first option, not the selected one) and T-0061 (a redundant in-function import).

## Decision
Re-issue T-0057 as T-0064 with continue_from T-0057 and tests/test_site_map.py added to allowed_paths. The substring check becomes an HTMLParser check that also requires tabindex="0", so the old rule's test is extended, not weakened. Rank T-0064 first, since it is an accessibility and 360px layout fix and the rest are test tidy-ups. Add T-0065 (selected-option assertion, which depends on T-0064 because both edit test_site_map.py) and T-0066 (drop the redundant import). Keep T-0058 and T-0062 as they are. Lessons are unchanged. Assumption: the tracked .pyc files stay tracked, as recorded in the earlier ADR, because untracking them needs a human decision.

## Consequences
The backlog has five small tasks, and after them only idle work is left. T-0064 must still produce viewed screenshots at 360px and 1280px, in light and dark, per lesson 5. If it is blocked again, the cause is no longer the test file, and the planner should read the worker's handoff before re-issuing.
