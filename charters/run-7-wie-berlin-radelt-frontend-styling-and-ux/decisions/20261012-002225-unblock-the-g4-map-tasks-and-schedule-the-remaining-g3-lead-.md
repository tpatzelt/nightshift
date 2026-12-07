# Unblock the G4 map tasks and schedule the remaining G3 lead and table polish

_Recorded 20261012-002225 by the NIGHTSHIFT planner._

## Context
T-0033 depended on T-0032, which is parked after two zero-turn timeouts. T-0037 re-issues T-0032 but depended on T-0033. Together they formed a cycle through a parked task, so neither could start. Every charter definition-of-done test now exists in the repo (i18n sweep, G2 chart conventions, tokens, dark block, no raw color literals, header nav, progress component, contrast, meta, map legend and hash). G3's lead paragraph has a class but no CSS rule. T-0034 and T-0035 never checked their pages visually.

## Decision
T-0037 now has no dependencies, and T-0033 depends on T-0037, because both edit i18n.py and test_site_map.py. Add T-0038 (G3/M3) to style .lead-text with type tokens and fix the sources-table wrapping. It carries the overdue screenshot check from T-0034 and T-0035. Order by charter priority: T-0038 (G3) before the G4 tasks. Lessons are unchanged. Assumptions: the cause of T-0032's zero-turn timeouts is unknown, so T-0037 keeps a 45-minute budget, with notes that forbid running the full suite. T-0011 (untracking .pyc) stays parked, because the gate forbids deleting files under tests/. Lessons 1 to 3 cover the workaround.

## Consequences
Once these three tasks land, M3 and M4 can close, and the backlog falls to the charter's idle work. If T-0037 times out again with zero turns, the cause is in the worker environment, not the task, and should be reported rather than re-issued.
