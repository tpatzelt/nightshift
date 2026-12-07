# Re-issue T-0022 as T-0031 with the methodology link test and __main__.py allowed; English map copy uses 'Ortsteil'

_Recorded 20261011-202300 by the NIGHTSHIFT planner._

## Context
T-0022 (skip link, OG meta, favicon, preview image) was finished in 74fa358, but it was parked twice. Its skip link href='#main' fails tests/test_site_methodology.py::test_footer_links_resolve_to_other_generated_pages, which was outside allowed_paths. This is the same pattern T-0029 fixed for test_site_layout.py. The worker also could not wire the optional site base URL through __main__.py. Separately, reviewers found that the English map page mixes 'Ortsteil' and 'District', that one German string is ungrammatical, and that the map hash and search are fragile. The followup about missing ARIA in map.js showNotEnoughData is obsolete: that function no longer exists, because the server renders the component since T-0026.

## Decision
T-0031 continues from T-0022. It adds tests/test_site_methodology.py, __main__.py and tests/test_main_build_site.py to allowed_paths, and makes the methodology test skip '#' hrefs without weakening it. deploy/ stays protected, so the base URL env var is documented in the commit body only. Assumption: the operator sets it before posting. T-0023 waits for T-0031 because both touch site.css. It also takes over the avail-token contrast cleanup from T-0028's review. English map copy uses 'Ortsteil' throughout, matching the existing English intro. Unused i18n keys are left in place, which is the conservative choice.

## Consequences
G5's meta, skip link and favicon can land without redoing work. og:image becomes absolute only when the operator configures the base URL. The backlog runs in this order: T-0031, T-0023, T-0032, T-0033. M5 should then meet G5's definition of done. Visual follow-ups (legend hidden in the empty state, client and server tick parity) stay deferred as idle work.
