# Re-issue T-0018 as T-0029 with tests/test_site_layout.py in allowed_paths

_Recorded 20261011-175626 by the NIGHTSHIFT planner._

## Context
T-0018 (article lead, key-number callouts, section anchors for G3) was blocked twice. Both times the only problem was tests/test_site_layout.py::test_footer_links_resolve_to_generated_files, which treats in-page '#id' hrefs as files. That file was outside allowed_paths. The saved commit 31e6aa3 holds the finished feature work.

## Decision
Add T-0029 with continue_from T-0018 and the same paths plus tests/test_site_layout.py. The worker makes the link test skip '#' hrefs but also checks that each one resolves to an id on the same page, so the test is extended, not weakened. Put the smaller G3 tidy-up T-0030 next, then the G5 and G4 tasks in charter priority order (G3 > G5 > G4). Assumption: the saved commit is still usable as reported, and T-0029 and T-0030 are serialized because both touch tests/test_site_layout.py.

## Consequences
G3's done-check should be fully met once T-0029 and T-0030 land. The G5 tasks T-0022 and T-0023 move to third and fourth. The lessons list stays as it is, because no new pattern recurred.
