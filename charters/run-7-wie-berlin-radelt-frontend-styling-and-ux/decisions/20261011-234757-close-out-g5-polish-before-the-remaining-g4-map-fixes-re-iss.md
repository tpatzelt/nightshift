# Close out G5 polish before the remaining G4 map fixes; re-issue T-0032 fresh

_Recorded 20261011-234757 by the NIGHTSHIFT planner._

## Context
G1, G2 and G3 meet their definitions of done: the i18n sweep, the chart sweep, the token, layout and not-enough-data tests, and the lead and anchors have all landed. G5 has the contrast test, skip link, OG/Twitter meta, preview image and favicon. Still missing are visible focus states, 44px touch targets, prefers-reduced-motion, and typographic care for the methodology page (no h1, right-aligned table, URLs overflowing). The environment-dependent base_url fallback in build_site can also break test_every_page_has_meta. G4's DoD is met, and only robustness and copy fixes remain (T-0033, T-0032). T-0032 timed out twice with zero turns, and its saved commit 71f0cdb is not reachable in the repo.

## Decision
Following the charter priority G5 > G4, schedule T-0034 (focus, touch targets, reduced motion), T-0035 (methodology typography) and T-0036 (explicit base_url) ahead of T-0033 and T-0037. T-0037 re-issues T-0032 from scratch without continue_from. Assumption: zero turns means no useful saved work, and the commit cannot be verified. Its budget is 45 min, and its notes forbid an up-front full-suite run. The tasks are chained with depends_on because they share site.css and test files. deploy/.bikes.env.example (BIKES_SITE_BASE_URL) is left to the operator, because the non-goals keep deploy/ untouched unless a goal strictly requires it.

## Consequences
After these five tasks, every goal's DoD and the G5 polish items are covered, and later planning falls back to the charter's allowed idle work (tests, accessibility, chart clarity, copy editing). The operator still has to set BIKES_SITE_BASE_URL in production before the r/berlin post so the og:image URL is absolute. Lesson 4 now explicitly forbids starting with the full suite, to prevent further zero-turn timeouts.
