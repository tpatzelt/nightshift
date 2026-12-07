# Backlog runs in idle mode: parked tasks are superseded, and only test-hardening followups are queued

_Recorded 20261012-082740 by the NIGHTSHIFT planner._

## Context
I read /repo/berlin-bike-data at 97600a8. Every goal's definition-of-done feature is in place. G1: .en.html counterparts with hreflang and a lang switch. G2: weather and other charts with axes, dashes and headline callouts, and label/headline collision tests (T-0019 landed via T-0020). G3: tokens, header, lead, callouts, toc, and a <progress> not-enough-data macro. G5: skip link, favicon, OG/Twitter meta, og-image.png, contrast test, and .lead-text styled (T-0039 landed via T-0040). G4: tap-to-pick markers with aria-labels, a legend, the URL hash, and a searchable datalist. Every parked task (T-0002, T-0009, T-0011, T-0017, T-0018, T-0019, T-0022, T-0032, T-0038, T-0039, T-0051, T-0053, T-0057) was finished by a later task or made moot. The remaining followups are test-robustness nits. One of them, the T-0062 followup about #profile-table stacking, does not apply: only .sources-table is set to display:block at narrow widths.

## Decision
Do not re-issue any parked task. Queue only charter-allowed idle work: two small test-only tasks. T-0071 pins _SourcesTable's nesting-depth tracking. T-0072 gives _DetailsTableParser a depth counter. Both cite G5/M5. Lesson 4 now asks for an honest full-suite outcome, after repeated reviewer notes (T-0061, T-0066, T-0068, T-0070). Lesson 13 now asks for a local mutation check, which T-0054 and T-0071/T-0072 called for. Assumption (conservative): I did not run the full suite on master, so 'all goals done' is inferred from the code and the merged task history. The gate's test_cmd run on each new task serves as that check.

## Consequences
The backlog stays small and low-risk while the human is away. I declined these followups: dropping 'name' from profiles.json (it changes the data shape for no goal) and folding _OutlineParser into _SourcesTable (the reviewer found the separation defensible). If a full-suite run on master ever fails, that failure becomes the top task ahead of idle work.
