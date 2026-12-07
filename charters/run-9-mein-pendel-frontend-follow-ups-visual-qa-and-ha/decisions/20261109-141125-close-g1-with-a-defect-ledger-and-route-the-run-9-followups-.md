# Close G1 with a defect ledger and route the run-9 followups into file-scoped tasks

_Recorded 20261109-141125 by the NIGHTSHIFT planner._

## Context
All pages are audited in all eight combinations (docs/visual-qa/*.md). Most audited defects are fixed: T-0048 to T-0051, T-0054 and T-0073. The English footer gap and the stops search row are queued as T-0045 and T-0047. Three G1 gaps had no task: the 'Open in Telegram' weight defect, the chip width shift on check, and the T-0075 re-check rows, which were copy-pasted. The T-0063 step indicator also lacked screenshots in most combinations. Parked T-0033, T-0044, T-0046 and T-0059 are superseded by the done tasks T-0042, T-0054 and T-0073.

## Decision
Add fix or decision tasks T-0080 and T-0081, re-checks T-0082 and T-0083, and a ledger T-0084 that maps every distinct defect to its fix or decision. Group the test-precision followups by test file (T-0085 to T-0089) and make each depend on the backlog task already editing that file, to avoid conflicting edits. Record the declined followups in T-0090. Order the backlog G1 > G4 > G2 > G3 > G5. The parked tasks are left parked, not re-issued. Assumptions: the 'Open in Telegram' weight defect is treated as likely a sandbox-font artifact, because .button-primary declares bold, and it gets a CSS-pinned decision rather than a style change. G2's sub-page rule is read as covering only the listed /commutes sub-pages, so /stops and the notifications unlink confirm page are not given nav marking.

## Consequences
G1 becomes checkable through docs/visual-qa/defects.md once T-0045, T-0047 and T-0080 to T-0083 merge. The G4 and G2 test tasks wait behind the earlier tasks on the same files, so they finish later but merge cleanly. Lessons now forbid copy-pasted visual rows and hand-built render pages, since both came up twice. Lessons 10 and 11 were merged to stay within 15.
