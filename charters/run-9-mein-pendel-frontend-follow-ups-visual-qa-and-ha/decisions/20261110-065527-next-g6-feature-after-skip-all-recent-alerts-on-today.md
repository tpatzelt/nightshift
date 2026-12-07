# Next G6 feature after skip-all: recent alerts on /today

_Recorded 20261110-065527 by the NIGHTSHIFT planner._

## Context
M7 to M12 (return trip, skip today, skip until, holiday skip, commute names, skip all) are merged and visually checked. The backlog holds only G1–G5 work, so charter G6 requires the next feature. The notifications table records which disruption was sent and when it cleared, but not the text, so a rider who swipes away a lock-screen alert cannot read it again. Every alert links to /today, which shows only the current verdict. Other options considered: (a) a device-transfer link for the cookie-only identity. It is useful, but it is a bearer credential with privacy and security weight, and it comes close to the 'no user accounts' non-goal. (b) Per-commute channel selection: little user benefit with only two channels. (c) A filter on disruption kind: the delay threshold already covers the main case, and it changes the semantics of alerting. (d) Calendar export of skips: niche.

## Decision
Build M13 'Recent alerts': store the de and en reason of each sent alert (one additive migration, defaults ''), and show up to 3 alerts per commute from the last 7 days on /today, with their time, line, reason and active or resolved state as text. Three tasks: storage (T-0178), the /today UI (T-0179) and the eight-combination visual check (T-0180). Also scheduled: the open skip-all error-spacing defect (T-0181) and the G5 decisions for the latest followups (T-0182). Assumption: 7 days and 3 entries are conservative defaults that keep cards short at 360px. They are not configurable.

## Consequences
The data is per-commute and is deleted with the commute or user by the existing ON DELETE CASCADE, so it stays within the privacy constraints. Reading it costs no HAFAS calls. Rows from before the migration show only the line. A later feature can build on the stored reasons, for example a history page, without another schema change.
