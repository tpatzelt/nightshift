# Idle mode continues: one test-hardening task from the T-0071/T-0072 followups, and lesson 4 stops asking workers for a full-suite run

_Recorded 20261012-085931 by the NIGHTSHIFT planner._

## Context
I read /repo/berlin-bike-data at d07384a. Every goal's definition-of-done test is already in the tree: G1 in test_site_i18n, G2 in test_site_charts/weather, G3 and the not-enough-data progress in test_site_layout, G4 in test_site_map, and G5 in test_site_contrast/meta. All the remaining parked tasks were superseded earlier (ADR 20261012-082740). The open followups are test nits. Lesson 4 conflicted with the environment: the T-0070, T-0071 and T-0072 workers could not finish a roughly 23-minute suite inside a 10-minute tool limit, and reviewers kept flagging how the commit bodies described that.

## Decision
Queue one test-only task, T-0073 (G5/M5), which pins the nested-cell behaviour of _SourcesTable and splits the _DetailsTableParser unit test into one case per assert. Rewrite lesson 4 so workers skip the full suite and say so in fixed wording, because the gate runs test_cmd anyway. Lesson 15 now also says not to reflow existing long lines. Many test files exceed 100 characters, and reformatting them is a charter non-goal. I declined these followups: comment and docstring line-length nits on lines already merged (reformatting is a non-goal), and folding _OutlineParser into _SourcesTable (declined before). Assumption (conservative): the goals are treated as done based on the code and the merged history. I did not run the full suite on master here.

## Consequences
The backlog stays at one small, low-risk task. Workers stop spending turns on a suite run that cannot finish, and the gate's test_cmd remains the authority on whether the suite is green. If the gate ever reports a red suite on master, fixing it goes ahead of all idle work. Once T-0073 lands, the planner should consider leaving the backlog empty instead of minting more cosmetic test tweaks.
