# Header nav items size to their labels instead of equal widths

_Recorded 20261012-164724 by the NIGHTSHIFT planner._

## Context
The 20261012-141641 ADR chose a header nav row with three equal-width items whose labels may wrap. At 360px each item is about 105px wide, and the CSS uses overflow-wrap:anywhere, so 'Benachrichtigungen' breaks in the middle of the word. Workers in T-0013 and T-0016 reported this. G1 requires a header row that fits at 360px and stays usable with one thumb.

## Decision
Keep the header nav row from the earlier ADR, with no position:fixed. Size the items to their content (flex: 1 1 auto) instead of equal widths, and allow wrapping only at word boundaries, never mid-word. Every item keeps a minimum height of 44px. Planning assumptions recorded here: the PNG app icons already use the light accent #0b4fbf with white, so G5's icon requirement is treated as met and the icons stay untouched. A PNG cannot follow the dark scheme, so dark mode is covered by the media-qualified theme-color. The About, Impressum and Datenschutz pages already extend base.html, so they share the layout, and no task is needed beyond the skip-link page test. G4 renames the unlinked channel label from 'Ausstehend/Pending' to 'Nicht verknüpft/Not linked', so it reads as linked or unlinked as G4 asks. This counts as copy editing of an existing state, not a new feature.

## Consequences
Nav items will differ in width at 360px, which is acceptable as long as each one stays at least 44px high and is easy to tap. The test for the new rule forbids mid-word breaking. Tests that pinned the 'Pending' label and the old test-message redirect URL are updated in the tasks that change them.
