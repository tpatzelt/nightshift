# Finish M11 before the next G1 feature; triage of the T-0141 to T-0151 follow-ups

_Recorded 20261111-010221 by the NIGHTSHIFT planner._

## Context
M11 (open data) still has part 5 (T-0143) and its wrap-up (T-0152) left. The methodology schema tables are cramped at 360px. T-0151 had a fix, but it parked because the reviewer returned no usable JSON. Workers also could not read the full-page 360px screenshots, which are about 18000px tall. The reviewers and workers of T-0141 to T-0151 left follow-ups, and G6 needs a decision for each one.

## Decision
Order: T-0143 (G1), then T-0157 (re-issue of T-0151, continue_from), then T-0152, then the G6 test tasks. T-0152 now depends on T-0157. Follow-up decisions: the builder import order (T-0141) is already alphabetical on agent/integration, so nothing to do. The station_id equality check and the explanatory comment (T-0150 reviewer) become T-0158. The shared .sources-table/.open-data-schema selector list (T-0151 worker) goes into T-0157. The viewport crops (T-0149, T-0151 workers) go into lesson 8. Harmonising the opendata.p.station_ids wording with the per-column strings: declined, both are correct, and rewording copy is not a G1–G5 fix. A table of contents or collapsing the schema tables (T-0150 worker): declined for now, the stacked layout in T-0157 fixes the 360px defect, and T-0152's visual check reopens it if the page still looks unfinished. The empty-state wording on the methodology page (T-0150 worker): declined, it already uses the shared not_enough_data macro. Per-table description strings next to CSV links (T-0149 worker): declined, extra copy that no goal requires. Re-checking the 360px light shots of the map controls (T-0146): covered by T-0152's visual pass. T-0101 (untracking tests/__pycache__) is not re-issued now: the bytecode is still tracked, but lesson 1 has kept tasks landing, and the earlier attempt reported blocked.

## Consequences
M11 should close after three more tasks, and then the next G1 feature, need 1 or 2 extensions, is chosen. M7–M10 are already built. The G6 test tasks run after M11 and do not block it. The methodology page's phone layout matches the sources table and shares its CSS.
