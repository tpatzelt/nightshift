# Idle phase: close the remaining i18n, table-semantics and SRI-test gaps found in the code

_Recorded 20261012-123733 by the NIGHTSHIFT planner._

## Context
All five goals' definition-of-done tests exist on main. Favicon, OG image, skip link, contrast tests, the map legend and hash round-trip, the designed not-enough-data component and the single-language pages are all in place. The parked tasks T-0002 to T-0057 cover work that later tasks have since landed (for example, T-0057's details>table scroll rule and tabindex are on main). The backlog was empty. Reading the code turned up three real gaps: hard-coded 'Ortsteil'/'Bezirk' table headers that bypass i18n.STRINGS (G1), fallback tables whose display:block can drop table semantics (G5, flagged twice in T-0062 followups), and substring-based SRI/no-JS checks on the map page (G4, a T-0079 followup and lesson 15).

## Decision
Schedule three small idle tasks in charter priority order: T-0082 (G1), T-0081 (G5), T-0083 (G4). Each touches at most three files and stays under 120 diff lines. Leave the old parked tasks parked, because their goals are met on main and re-issuing them would duplicate landed work. The lessons list stays unchanged: the recent followups (full-suite timing, commit-body honesty, parser depth) are already covered by lessons 4, 13 and 15. Assumption: the English site keeps 'Ortsteil' and 'Bezirk' as German loanwords, as the existing English copy does, so moving them into the catalog changes no visible text.

## Consequences
Every table header gets its text from the catalog, and a test fails if one is hard-coded. Screen readers keep table semantics on the scrollable fallback tables. The Leaflet SRI pin and the no-JS link are tested per element. No visual changes, so these tasks need no screenshots.
