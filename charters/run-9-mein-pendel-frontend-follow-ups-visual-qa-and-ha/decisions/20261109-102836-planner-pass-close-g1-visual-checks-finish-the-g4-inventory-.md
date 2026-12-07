# Planner pass: close G1 visual checks, finish the G4 inventory, schedule G2/G3 definition-of-done tests, open a G5 decision log

_Recorded 20261109-102836 by the NIGHTSHIFT planner._

## Context
Parked T-0046 has accepted code and an incomplete by-eye report. T-0044 and T-0033 are superseded by the done retries T-0054 and T-0042. The audits list two defects with no fix task: the 'Delay threshold' label wrap, which belongs to T-0046's form fix, and the 'Open in Telegram' weight, which is a sandbox font artifact because .button-primary already sets bold. docs/test-precision.md has open entries for the shell, stops, commutes, design, setup-flow, notifications and language tests that no backlog task covers. G2 and G3 had no tasks for the touch-target test, the i18n key rename, the step <ol>, result-link hover, chip border width, the subgrid fallback or the status-class selector. No file records G5 decisions.

## Decision
Re-issue T-0046 as T-0059 with continue_from, narrowed to the missing visual report. Add G4 tasks T-0069 to T-0072, one per test file group, chained where they touch the same file. Add G2 tasks T-0060 to T-0062 and G3 tasks T-0063 to T-0066 and T-0064 against the code as it is today. Add G1 re-check T-0073 and G5 decision log T-0068 (docs/followups.md). Reorder by charter priority G1 > G4 > G2 > G3 > G5. Assumptions: docs/followups.md is a new file, because no existing file records G5 decisions. T-0044 and T-0033 stay parked as superseded rather than being re-issued. The refresh link, footer nav and stop rows already meet 44px, so T-0060 is a test-first task and changes CSS only if the test finds a gap. Lessons grew from 9 to 12 with three recurring patterns: unopened renders (T-0054, T-0048, T-0046), either-language asserts (several G4 inventory entries) and the sandbox bold face (T-0048, T-0036 audit).

## Consequences
Every G2 and G3 definition-of-done test now has a task. The dependencies (T-0061→T-0063, T-0057→T-0071→T-0065, T-0070→T-0064, T-0045→T-0060→T-0062, T-0050/T-0053→T-0066) keep same-file edits apart. Followups that are declined get a one-line reason in docs/followups.md. Once the G1 fixes merge, a final eight-combination re-audit may be needed to close G1.
