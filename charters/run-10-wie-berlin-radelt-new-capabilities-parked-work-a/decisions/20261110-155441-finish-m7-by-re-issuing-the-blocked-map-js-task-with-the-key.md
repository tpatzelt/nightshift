# Finish M7 by re-issuing the blocked map.js task with the key-set test in scope

_Recorded 20261110-155441 by the NIGHTSHIFT planner._

## Context
T-0105 blocked because tests/test_site_map.py pins the exact #map-i18n key set and was outside its allowed paths. T-0102 parked because its acceptance command named the agent/integration ref, which the worker's checkout did not have (exit 128). The repo still tracks 49 __pycache__/*.pyc files on agent/integration, although the charter says upstream removed them; T-0101 already covers this. T-0104's reviewers left gaps in the panel's test coverage, plus a German wording problem.

## Decision
Re-issue T-0105 as T-0108, without continue_from because it saved no commits. T-0108 has tests/test_site_map.py in allowed_paths, so the plan strings can go into #map-i18n as one nested 'plan' key. Add T-0109 for the panel test gaps and a separate none_unknown string. Order: T-0101, T-0108, T-0109, T-0106. Assumptions, chosen as the conservative options: extend the existing #map-i18n element rather than adding a second JSON element, and keep acceptance commands free of branch refs. Followup decisions: the source/station_id collision is declined for now, because there is one source per id today and it matches station_profiles. The spatial grid is declined, because the O(n²) search is fine at about 1,050 stations. A minimum-snapshot display threshold is not needed, because MIN_SNAPSHOTS already nulls sparse cells. Measuring the largest station in the payload-size test, and the stricter is_installed test in test_metric_odds.py, are deferred to G5. Whether the odds sentence should read as a forecast is deferred to T-0106's methodology text. The unseen visual check of .map-plan goes to G3.

## Consequences
One milestone stays in progress until T-0106 lands. The #map-i18n key set grows by one key ('plan'). The next G1 feature (need 2, short-term outlook) starts only after M7's exit criteria are met.
