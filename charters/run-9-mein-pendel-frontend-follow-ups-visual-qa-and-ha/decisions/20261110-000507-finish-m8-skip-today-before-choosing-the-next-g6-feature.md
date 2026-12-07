# Finish M8 (skip today) before choosing the next G6 feature

_Recorded 20261110-000507 by the NIGHTSHIFT planner._

## Context
Skip today (M8) has its storage, scheduler, /commutes buttons and /today display merged (T-0112 to T-0114). Three gaps remain. First, the edit route rebuilds the Commute without skipped_on, so saving an edit un-skips a commute skipped today and the scheduler notifies again that day (confirmed in src/pendel/app.py, where paused=existing.paused has no skipped_on next to it). Second, the visual check T-0115 was done but parked twice, because its PNG acceptance command also matched the two tracked app icons. Third, the by-eye check found that the skipped marker on /commutes is an oversized unstyled .status box.

## Decision
Do not start a new feature yet. The charter says to build one feature at a time and finish it before starting the next. Fix the skip-loss bug first (T-0131), because it breaks the exit criterion 'for the rest of that Berlin day the scheduler neither fetches nor notifies'. Re-issue T-0115 as T-0133 with continue_from and the icon-excluding PNG check that T-0117 already used. Then fix the marker by giving it the existing compact status-paused badge class (T-0132), which reuses colour tokens that already pass the contrast tests instead of adding new ones. Tighten the skip tests (T-0134) and record the followup decisions (T-0135). Decline a distinct today-board badge for skipped, because M8's exit criteria require the 'not active today' label there. Move the G6 tasks ahead of the G1 to G5 backlog, following the priority order.

## Consequences
M8 should reach its exit criteria after T-0131 to T-0133. The next planner run should then choose the next G6 feature and record the alternatives it considered. Lesson 14 is merged into lesson 2, and the freed slot now holds the icon-PNG rule, because two visual tasks (T-0111 and T-0115) were parked over those icons.
