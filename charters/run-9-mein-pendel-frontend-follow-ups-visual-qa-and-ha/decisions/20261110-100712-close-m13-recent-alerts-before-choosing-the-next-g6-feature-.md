# Close M13 (recent alerts) before choosing the next G6 feature; show the line once per alert row

_Recorded 20261110-100712 by the NIGHTSHIFT planner._

## Context
T-0178 to T-0180 delivered recent alerts on /today and a by-eye check. The check found that the line name appears twice when the engine's reason starts with it ('S3 S3 hat 12 Minuten Verspätung.'), that the state text placement varies from row to row, and that the alert text looks faint. M13's exit criteria require each entry to give the line and the reason. The charter says to finish one feature before starting the next.

## Decision
Keep the bold line span and drop only a leading '<line> ' from the displayed reason in app._recent_alert_items (T-0183). Stored rows, the engine and the messenger text stay unchanged. Put the alert state on its own line (T-0184). Decline the faintness followup, because the measured contrast is 7.46:1 light and 7.01:1 dark, so AA holds. Schedule no new G6 milestone in this batch: the next feature is chosen once T-0183 and T-0184 have merged and M13's exit criteria are met. Assumption: M13 counts as finished when those two tasks merge, since its other criteria are already covered by T-0178 to T-0180.

## Consequences
Riders read 'S3 hat 12 Minuten Verspätung.' once, with the line still marked up as a line. Alerts stored before the migration (empty reason) show only the line, as before. The existing test that asserted the full reason string is updated to the new exact markup. The next planner run must add the next G6 milestone, with its ADR, as soon as M13 closes.
