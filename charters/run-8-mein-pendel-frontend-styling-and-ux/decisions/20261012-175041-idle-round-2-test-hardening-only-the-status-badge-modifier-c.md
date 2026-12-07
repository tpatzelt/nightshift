# Idle round 2: test hardening only; the status-badge modifier-class refactor is deferred

_Recorded 20261012-175041 by the NIGHTSHIFT planner._

## Context
All goals still meet their definition of done (see ADR 20261012-171916), and T-0023 to T-0027 are merged. The open followups are test-hardening gaps (parser unit test, theme-color regex, flex semicolon, font shorthand, duplicate generic rule, Telegram step 1 in the pending state, helper tidying) and a suggestion to replace the `.card [class^="status-"]` prefix selector with a modifier class.

## Decision
Queue three test-only idle tasks in charter priority order: G1 (T-0028), G5 (T-0029), G4 (T-0030). They are chained with depends_on to avoid merge churn. Defer the modifier-class refactor. It would change the pinned `class="status-..."` markup in test_web_today, test_web_commutes and test_design (_STATUS_LABEL_RE), and the compact badge from T-0026 already works with a test that pins its order. Still rejected as before: redirecting the 502 test-message error (a Python behaviour change) and unifying 'Ausstehend'. Assumption: the unlinked-channel 360px visual check needs no code change, so it is not scheduled as its own task.

## Consequences
No production code changes in this round, so the risk to the goals is minimal. A new lesson requires a mutation check for every new or hardened test, because reviewers had to do this themselves twice (T-0017, T-0023). After this round, idle work should stop unless new findings appear.
