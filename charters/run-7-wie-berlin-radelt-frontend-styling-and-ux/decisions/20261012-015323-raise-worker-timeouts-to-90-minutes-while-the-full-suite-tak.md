# Raise worker timeouts to 90 minutes while the full suite takes about 23 minutes

_Recorded 20261012-015323 by the NIGHTSHIFT planner._

## Context
T-0032 and T-0038 each timed out twice at 40 to 45 minutes with zero worker turns, and their saved commits (71f0cdb, caa6b99) do not exist in the repo. The full suite takes about 23 minutes, and recent finished tasks used 22 to 40 minutes of wall time with only around 10 turns. That points to suite runs, not worker reasoning, as what uses up the time budget. Assumption: the zero-turn timeouts come from the time budget, not from a sandbox restriction, so raising the budget is the conservative fix and stays within the charter.

## Decision
Re-issue T-0038 as T-0039 from scratch with timeout_min 90 and no continue_from, because there is no saved work to continue. Raise T-0037 (which re-issues T-0032) and T-0033 to timeout_min 90. Order the backlog by charter priority: G3 (T-0039) before G4 (T-0037, T-0033). Keep the targeted-tests-first rule in lesson 4.

## Consequences
Each task may hold a worker for longer, but small copy and CSS tasks should no longer die before their first turn. If a 90-minute task also times out with zero turns, the cause is likely infrastructure, and the planner should park the task as blocked instead of re-issuing it again. T-0011 (untracking the tracked .pyc files) stays parked, so lessons 1 and 2 remain in force.
