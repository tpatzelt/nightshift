# Idle mode: the backlog stays empty because nothing has changed since T-0073 landed

_Recorded 20261012-100105 by the NIGHTSHIFT planner._

## Context
I re-read /repo/berlin-bike-data. HEAD is still 0664fba (T-0073), the same commit the previous ADR (20261012-093038) assessed. No new task has merged and no worker or reviewer has reported anything new since then. Every goal still has its definition-of-done test in the tree. G1: test_site_i18n. G2: test_site_charts and test_site_weather. G3: test_site_layout. G4: test_site_map. G5: test_site_contrast and test_site_meta. The parked tasks (T-0002 to T-0057) were superseded earlier (ADR 20261012-082740), and their useful work is on master. The open followups are the ones already declined. One is an optional parametrize or shared feed for the two _DetailsTableParser tests (T-0073). Another is folding _OutlineParser into _SourcesTable (T-0067), declined several times. The rest are line-length nits on merged lines (T-0069, T-0070), and reformatting is a charter non-goal. There are no rendered-output defects, contrast regressions or red-suite reports.

## Decision
Add no tasks, reorder nothing and park nothing. Lessons stay as they are, so the lessons field is left out. Assumption (conservative): the goals count as done based on the merged code and tests at 0664fba. I did not run the full suite in this pass. The gate's test_cmd is the authority on whether the suite is green, and the repo mount is read-only.

## Consequences
Worker spend stays at zero until a real defect appears. That would be a red gate suite on master, a reviewer finding on rendered pages (for example overflow at 360px, or illegible chart text), or a contrast regression. Each would be scheduled as a small idle task under the matching milestone (M1 to M5), with a red suite ahead of everything else. Cosmetic test refactors from the followups stay declined.
