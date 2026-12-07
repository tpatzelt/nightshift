# Re-issue the methodology test tidy-up from T-0053's saved work and queue a contrast-test readability task behind the G1 sweep

_Recorded 20261012-051540 by the NIGHTSHIFT planner._

## Context
Code read at /repo/berlin-bike-data (HEAD 07bc0c4). The main G1–G5 definition-of-done tests already exist: per-language pages with hreflang and the language switch, catalog completeness, G2 axis conventions, the token, dark-block and color-literal checks, the header and nav, the progress component, contrast in both modes, skip link, OG meta, favicon, and the map legend, hash round-trip and no-JS fallback. T-0054 (the generic G1 sweep over DataSource *_de/*_en fields) is the only ready task. tests/test_site_methodology.py still lacks the h1 < first p check and still finds its media block with the first '@media (max-width'. T-0051 and T-0053 did this work but were parked for process reasons: no status returned, and no reviewer JSON. Their saved commits are not visible in the read-only mount, but the system reports T-0053's commits as usable for continue_from.

## Decision
Keep T-0054 first, since G1 has the highest priority. Re-issue T-0053 as T-0055 with continue_from, narrowed to verifying and landing the three test fixes. Add T-0056, a readability change to the contrast test that does not weaken it. Do not re-issue the older parked tasks (T-0002, T-0009, T-0011, T-0017, T-0018, T-0019, T-0022, T-0032, T-0038, T-0039, T-0051): the current code and tests show that later tasks have superseded them. Assumption, recorded conservatively: the parked list is stale rather than missing work, because the matching features and tests are present at HEAD.

## Consequences
The backlog stays small and ordered by charter priority, and all remaining work is test hardening within G1 and G5. Further idle work, such as a shared station label field in profiles.json for G4 or a check that fallback tables scroll accessibly at 360px, waits until these tasks land. The lessons list is unchanged.
