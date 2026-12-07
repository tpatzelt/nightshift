# Idle mode: leave the backlog empty now that T-0073 has landed

_Recorded 20261012-093038 by the NIGHTSHIFT planner._

## Context
I read /repo/berlin-bike-data at 0664fba (T-0073 merged). Each goal's definition-of-done test is in the tree. G1: test_site_i18n checks single-language pages, English twins, hreflang plus the language switch, and catalog completeness. G2: test_site_charts covers axes, ticks, unit titles, headline and dashes for every server-rendered chart, and test_site_weather covers label and headline collisions. G3: test_site_layout covers root tokens, dark redefinition, no raw colour literals, header nav and the not-enough-data progress element. G4: test_site_map covers the no-JS curve and table, the hash round-trip, the legend and marker names. G5: test_site_contrast and test_site_meta cover contrast, skip link, OG and favicon. The parked tasks (T-0002 … T-0057) were superseded earlier (ADR 20261012-082740), and their useful work is on master. That includes T-0039's .lead-text and sources-table rule (0eacc3a). The remaining followups are optional test refactors: a shared feed for the two _DetailsTableParser tests, and folding _OutlineParser into _SourcesTable, which was declined twice before. The rest are line-length nits on merged lines, and reformatting is a charter non-goal. The previous ADR (20261012-085931) said to consider an empty backlog once T-0073 landed.

## Decision
Add no tasks this round. I decline the optional parametrize and collector-fold refactors because they are cosmetic and add churn without serving a goal more closely. I am not issuing a screenshot-only re-check of T-0039's lead and sources-table styling because a task with no code diff does not fit the task model. Lessons stay as they are. Assumption (conservative): the goals count as done based on the merged code and tests. I did not run the full suite on master in this planning pass.

## Consequences
The backlog stays empty, and worker spend stops on cosmetic test tweaks. New work should come only from a real defect: a red gate suite on master, a reviewer finding on rendered output (for example overflow at 360px in the sources table or the lead), or a contrast regression. Each would be scheduled as a small G1–G5 idle task under the matching milestone M1–M5, with a red suite going ahead of everything else.
