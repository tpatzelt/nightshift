# All five goals have their done-checks merged; schedule idle work from recurring followups

_Recorded 20261012-035735 by the NIGHTSHIFT planner._

## Context
T-0043 is merged. The done-check work for G1 (single-language pages, hreflang, catalog completeness), G2 (the chart sweep test, T-0014), G3 (tokens, header, not-enough-data component), G4 (no-JS map, hash round-trip, legend, marker names) and G5 (contrast, skip link, OG meta, favicon, preview image) has all landed on agent/integration. The backlog is empty. The remaining parked tasks have either been superseded by later finished tasks (T-0002 by the G1 work, T-0009/T-0019 by T-0020, T-0017 by T-0025, T-0018 by T-0029, T-0022 by T-0031, T-0032 by T-0037, T-0038/T-0039 by T-0040) or are T-0011, which stays parked per the earlier ADRs. The followups keep raising the same small issues: chart text oversized at 1280px, the methodology sources table at 360px, duplicated station-label formatting, weak heading checks, and a contrast-count blind spot.

## Decision
Treat G1–G5 as done and schedule only the charter's allowed idle work. The five tasks are chart clarity (T-0044), methodology typography (T-0045, T-0046), test hardening (T-0048) and a small G4 select-label fix (T-0047), ordered by charter priority G2 > G5 > G4. Do not re-issue the superseded parked tasks. Assumption: capping svg.chart at a rem max-width still lets charts break out wider than the 68ch prose measure, so it stays within G3's breakout rule. I chose the conservative bound of chart text at most about 24px at the cap.

## Consequences
Each idle task is small and stays inside existing files, adds no new copy and no new dependencies, and uses a 60–90 minute budget. Lesson 5 now makes listing the PNGs that were viewed a requirement, because three tasks (T-0033, T-0039, T-0043) skipped the visual check. Lesson 15 replaces no existing rule and records the heading-test pattern that reviewers flagged twice. Once these five tasks land, further idle work should come only from new followups.
