# Next G6 feature: skip a commute until a chosen date (M9)

_Recorded 20261110-005146 by the NIGHTSHIFT planner._

## Context
M7 (return trip) and M8 (skip today) are functionally complete: T-0112 to T-0114 and T-0131 to T-0133 are merged, and T-0134 only tightens tests. G6 requires choosing the next feature. Candidates considered: (a) skip until a date, for holidays and runs of home-office days; (b) commute nicknames such as 'Zur Arbeit'; (c) a daily morning digest message; (d) automatic skipping on public holidays; (e) a per-commute 'notify on resolution' toggle.

## Decision
Build (a). Commuters regularly miss several days in a row, and today they must either skip day by day or pause and remember to resume, which is the failure mode M8 fixed for a single day. It reuses M8's plumbing and stays server-rendered with a native date input that works without JS. Nicknames are less useful because the 'A → B' titles already tell outward and return trips apart. A digest adds a new notification type with more message-format risk and no new rider decision. Holiday auto-skip needs a holiday data source, and no live calls are allowed. Resolution messages already exist. Store the range as an additive column skipped_until (end) next to the existing skipped_on (start). Reusing skipped_on as an end date alone would also skip a crossing-midnight window that started the day before the skip, which an existing scheduler test forbids. Accept dates from today up to 365 days ahead, a conservative assumption since the charter sets no limit. Invalid input redirects to /commutes?skip_error=<id> so the error appears without JS.

## Consequences
Migration 0005 adds skipped_until with default '', so existing rows behave as before. set_skipped_on keeps its meaning by clearing skipped_until. Two visual-QA tasks (T-0140, T-0141) close the milestone. The G4, G2, G3 and G5 backlog keeps its order behind the feature, and new G4/G5 tasks T-0142 to T-0144 triage the T-0045, T-0047, T-0082 to T-0084 and T-0131 to T-0133 followups. The next feature candidate after M9 is commute nicknames.
