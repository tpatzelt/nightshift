# Finish M7 return trip with an end-to-end test and a return heading; choose skip-today (M8) as the second G6 feature

_Recorded 20261109-190407 by the NIGHTSHIFT planner._

## Context
T-0103 to T-0105 merged the return-trip link and the pre-filled form. M7's exit criterion that saving the form adds a second commute shown on /commutes and /today has no test yet. T-0105 found that the form does not say it is a return trip, and that its scenario could not show the carried delay. The previous ADR named skip-today as the likely next feature. The other candidates considered were: a notification history page (new UI and a query over notifications, of less everyday value), public-holiday awareness (no offline holiday data source), several windows per commute (a schema reshaping risk), and a return-trip window inference (it guesses wrong often).

## Decision
Close M7 with T-0109 (end-to-end save test, tests only), T-0110 (return heading and hint, de and en, plus the T-0104 test followups) and T-0111 (visual check of 16 shots with a non-default delay and full-page shots). Then build M8 skip-today in four dependent tasks: T-0112 adds an additive skipped_on column, the db helpers and the scheduler exclusion; T-0113 adds the /commutes POST buttons; T-0114 adds the /today rendering, reusing the 'inactive' status so that no new colour token, contrast pair or sort rank is needed; T-0115 does the visual check. Skip-today beat the alternatives because riders often have one-off days off, pausing a commute risks forgetting to resume it, and the scheduler resumes a skipped commute automatically the next day. It needs only one additive column, no new HAFAS calls and no JS. T-0116 records decisions for the followups from T-0071, T-0072, T-0078 and T-0103 to T-0105. Assumptions: the return heading appears on GET only and is not kept on POST error re-renders; a skipped commute shows on /today as 'inactive' with its own text; a skipped_on date in the past is ignored and never cleaned up.

## Consequences
M7 can be marked done after T-0111. M8 starts only after that, because of depends_on, which keeps the charter's one-feature-at-a-time rule. One additive migration (0004) is introduced, and existing databases keep working through its default. The five-status sort tests stay valid. Lessons are unchanged, since no new pattern recurred twice.
