# Idle mode: one small G1 test-hardening task from the T-0089, T-0090 and T-0082 followups

_Recorded 20261012-140424 by the NIGHTSHIFT planner._

## Context
All five goals already have their definition-of-done tests merged: i18n sweep, hreflang and catalog completeness (G1), chart axes, headline and dash conventions (G2), tokens, dark block, header and progress component (G3), map legend, hash round-trip and no-JS curve (G4), and contrast, skip link, OG meta and the 1200x630 image (G5). T-0086 to T-0090 have all landed. Of the remaining followups, only the redundant exact-match heading check and the over-broad index column-header catalog leave a real G1 gap, which is silent foreign-language copy. The rest are cosmetic.

## Decision
Schedule a single test-only task, T-0091, scoped to tests/test_site_i18n.py, under the allowed idle work 'tests'. Cosmetic followups stay unscheduled: the bare-crossorigin form, elif vs plain-if parser style, and identical de/en 'Station'/'Ortsteil' labels, which are correct in both languages. The parked tasks stay parked as superseded. Lessons are unchanged because no new pattern has recurred. Assumption: the roadmap milestones M1–M5 are effectively met, but they are left as written because the ops cannot change milestone status.

## Consequences
The backlog holds one small, low-risk task. Once it lands, the backlog should stay empty unless a new defect, a reviewer finding or a charter-relevant followup appears.
