# Idle-phase backlog: small test and refactor tidy-ups from reviewer followups

_Recorded 20261012-074543 by the NIGHTSHIFT planner._

## Context
The commit history shows a done-check or feature commit for every goal: G1 (T-0006), G2 (T-0014, T-0021), G3 (T-0015, T-0016, T-0025, T-0029), G5 (T-0022/T-0031, T-0023, T-0034, T-0035) and G4 (T-0026–T-0028, T-0033). The backlog is empty. The parked tasks are superseded by finished re-issues: T-0002 by T-0003–T-0006, T-0009/T-0019 by T-0020, T-0011 by T-0013, T-0017 by T-0025, T-0018 by T-0029, T-0022 by T-0031, T-0032 by T-0037, T-0038/T-0039 by T-0040, T-0051/T-0053 by T-0055, and T-0057 by T-0064. Reviewers left small followups on test robustness and naming. I did not run the suite during planning (the repo is mounted read-only), so I assume goal completion from the commit record.

## Decision
Schedule only the charter's allowed idle work. Four small tests and refactors, each limited to one file, adopted from reviewer followups: an HTMLParser count and a shared collector for the methodology sources table (T-0067), a rename of the bar-chart label helper (T-0068), a whitespace and docstring tidy in the map option test (T-0069), and moving the token-block patterns to the top of the helper module (T-0070). I did not adopt the profiles.json 'name' removal (it changes the data payload with no goal benefit), a horizontal-overflow browser test (it would need Playwright), or explicit ARIA roles on #profile-table (it is a two-column table that scrolls rather than stacks, so the stacking issue from T-0062 does not apply). Lesson 4 now requires the commit body to say when the full suite was skipped. Lesson 14 now spells out removing the whole multi-line Leaflet element. Lesson 15 now covers attribute-string matching and nesting depth.

## Consequences
Rendered output does not change. The tests get sturdier against harmless markup reordering. Parked tasks stay parked and are not re-issued. If a later planner run finds a goal's done-check failing on main, it should raise a goal task above these idle tasks.
