# Re-issue T-0019 as T-0020 with i18n.py and site.css in allowed_paths

_Recorded 20261011-032955 by the NIGHTSHIFT planner._

## Context
T-0019 continued T-0009's saved commits. Both T-0019 attempts finished the collision fix but failed the gate, because the cumulative diff from main includes T-0009's changes to src/berlinbikes/site/i18n.py (weather axis and label strings) and site.css. T-0019's allowed_paths left those files out. The first attempt also exceeded max_diff_lines of 300 and used 59 of 60 turns.

## Decision
Park T-0019 as it stands and add T-0020 with continue_from T-0019. T-0020 adds i18n.py, site.css and tests/test_site_charts.py to allowed_paths, raises max_diff_lines to 500 and the budget to 80 turns and 75 minutes, and scopes the work to verifying, visually checking and landing the existing fix. T-0014 now depends on T-0020 instead of T-0019. Assumption (conservative): T-0009's edits to i18n.py and site.css are legitimate G2 work (axis titles and label styling), so the task allows them instead of reverting them. The worker reports blocked if the diff touches anything else.

## Consequences
The weather charts can land and unblock the G2 done-check (T-0014). From now on, a task that continues saved work must list every file in the cumulative diff. Lesson 11 records this for workers. G3 tasks T-0015 to T-0018 stay behind G2 in the queue, in charter priority order.
