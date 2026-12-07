# Dock chance grid ships in data/dock_odds.json, not in profiles.json

_Recorded 20261111-040703 by the NIGHTSHIFT planner._

## Context
M12 (dock chance, need: full stations) planned a 'dock_odds' 7x24 grid in profiles.json. T-0168 parked because that grid pushes the per-station Berlin-scale estimate in tests/test_site_map.py::test_profiles_json_stays_small_at_berlin_scale past its 3,000,000-byte budget (about 3.4 MB). The worker suggested raising the budget or run-length encoding the grid. Run-length encoding would only shrink the synthetic data, where odds are almost always 100, and real Berlin data would gain little.

## Decision
Keep the profiles.json budget unchanged, since the charter extends tests and never weakens them. Write the dock grid to a separate data/dock_odds.json ({status, full_days, stations: {id: grid|null}}), produced by dock_odds_payload/write_dock_odds_json in site/profiles.py and read by plan.dock_chance. That file gets its own Berlin-scale budget of 1,000,000 bytes. This amends M12's exit criteria in one respect only: the grid lives in dock_odds.json instead of profiles.json. The measure, the MIN_SNAPSHOTS null rule, the #plan-dock sentence, the guard behaviour and the known answers are unchanged. Assumptions: the milestone text cannot be edited by an op, so this ADR records the amendment. T-0168 is superseded by T-0171.

## Consequences
The map page fetches a second JSON file of about 0.7 MB at Berlin scale, and map.js must handle that fetch failing by showing the dock_unknown sentence. profiles.json keeps its existing budget. Declined followups: T-0168's 'raise the 3 MB budget to 3.4 MB' (it would weaken a test) and 'compact the grid run-length' (it saves little on real data).
