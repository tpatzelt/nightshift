# All charter goals meet their definition of done; schedule only allowed idle work

_Recorded 20261012-171916 by the NIGHTSHIFT planner._

## Context
Checked against the code as of 2026-10-12. G1: test_web_shell covers the header, nav, aria-current and language switch on every page in DE and EN, and test_design pins 44px on nav, buttons and controls but not on bare a. G2: test_web_today covers the OK, disrupted, paused and failed sort, the headings, the badge text, Stand and the refresh link. G3: test_web_setup_flow covers the step indicator, the product groups and aria-describedby, and the confirm pages exist. G4: commute cards and channel cards are tested. G5: the tokens, skip link, theme-color per scheme and the raw-color test exist, the legal pages extend base.html, and both icons use #0b4fbf (= --color-accent light). The backlog was empty.

## Decision
No new goal work. Queue only charter idle work drawn from recurring followups, in priority order: skip-link test hardening (G1), test_design hardening (G5), G4 test-helper tidying, a compact paused badge on commute cards with a 360px check of the action rows, and a Telegram step-1 copy fix. Rejected as outside the conservative scope: turning the test-message 502 error into a redirect (a Python behaviour change not required by a template) and unifying 'Ausstehend' with 'Nicht verknüpft' (that key is still used for masked targets in app.py). Assumption: an app icon cannot vary by color scheme through the manifest, so a light-accent icon plus a per-scheme theme-color satisfies 'match the accent in both modes'.

## Consequences
These tasks change only tests, CSS tokens and one string pair, so the risk of regressing a goal is low. When they are done, further work should be limited to accessibility and copy checks, with no new scope.
