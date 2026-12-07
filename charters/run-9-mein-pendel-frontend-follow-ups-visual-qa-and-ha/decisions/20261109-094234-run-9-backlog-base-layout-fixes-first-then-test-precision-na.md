# Run 9 backlog: base-layout fixes first, then test precision, nav and a11y

_Recorded 20261109-094234 by the NIGHTSHIFT planner._

## Context
All five visual-QA audits (T-0034 to T-0037, T-0042) are done. T-0033 stays parked because T-0042 superseded it. The audits repeat a few shared defects across every page: the header is 960px wide and main is 480px at widths of 640px and up, footer link gaps are uneven in English, native buttons do not inherit the font, and wrapped h1 has a loose line-height. They also found page-specific defects: commute forms do not stack, the stop-search button wraps in German, the inactive badge has no rule, and delay and platform text wrap. The test-precision inventory in docs/test-precision.md lists the G4 work.

## Decision
File one fix task per root cause rather than per page, each naming its pages, viewports, modes and languages, ordered G1 > G4 > G2 > G3 > G5 as the charter requires. Split the G4 inventory per test file and chain tasks that edit the same file. Close G4 with a doc pass and G5 with docs/followups.md. Decline the POST language-switch target and the telegram-pending UX change as outside G1-G4.

## Consequences
Fewer, larger-scope CSS fixes, each verified by eye across representative pages. The tasks that edit test_design.py are serialized through depends_on where they overlap. The G5 triage doc will hold planned entries until their tasks merge, and a later task must flip them to done.
