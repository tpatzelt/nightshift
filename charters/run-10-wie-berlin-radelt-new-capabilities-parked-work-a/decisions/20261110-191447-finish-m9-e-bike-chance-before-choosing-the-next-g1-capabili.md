# Finish M9 (e-bike chance) before choosing the next G1 capability

_Recorded 20261110-191447 by the NIGHTSHIFT planner._

## Context
T-0118 (the map.js part of M9) parked three times as 'blocked'. Each time the worker could not run pytest in its environment. There was no defect in the code. The saved commit e3e235f is not visible in the read-only mount, but the park record lists it as usable for continue_from. Reviewers on T-0112, T-0113 and T-0117 found that the plan panel was never fully checked by eye. They also found that ebike_unknown misdescribes the cells that are null because they have fewer than MIN_SNAPSHOTS typed snapshots. agent/integration still tracks 49 __pycache__ .pyc files, even though the charter says they were removed upstream. T-0101, which would untrack them, blocked twice within 4 turns.

## Decision
Re-issue T-0118 as T-0121 with continue_from, and add a fallback for running pytest offline. Add T-0122 to fix the wording, which serves the accuracy of the M9 sentence, and T-0123 for the visual check that wraps up M9. Order: T-0121, T-0119, T-0122, T-0123, T-0120. Do not start the next G1 capability (need 4, station reliability) until M9's exit criteria are met, because G1 asks for one feature at a time, finished before the next begins. Leave T-0101 parked. Assumption: its blocks come from a sandbox restriction on removing the bytecode files, so lesson 1 plus the existing .gitignore entries stop new .pyc files from landing until a human or an upstream change removes the tracked ones.

## Consequences
The M9 panel sentence will work after JS interaction and will state its null case truthfully. Once T-0123 merges, the next planning pass adds a G1 milestone for station reliability (need 4) and its tasks. G2 to G6 work stays behind G1 in priority order. The tracked .pyc files remain on agent/integration for now.
