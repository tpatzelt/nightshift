# No-JS confirmation via GET confirm pages and a shared confirm template

_Recorded 20261012-144225 by the NIGHTSHIFT planner._

## Context
G3 requires that deleting a commute and unlinking a channel go through a confirmation page without JS. Both actions are POST endpoints today, and tests pin them. The charter forbids new features and limits Python changes to what templates need. NIGHTSHIFT workers and reviewers kept skipping visual checks because the sandbox blocked reading screenshots outside /work.

## Decision
Add GET /commutes/{id}/delete and GET /notifications/channels/{id}/unlink. Both render one generic confirm.html with a POST form to the unchanged existing endpoint, a danger submit and a secondary cancel link. Foreign, unknown or cookie-less requests redirect to the list page, as the POST no-ops do. The list pages link to the confirm page instead of posting directly. 'Delete my data' stays one-click, as the earlier navigation ADR recorded. Button hierarchy (primary/secondary/danger) lands before the confirm pages so they can use it. Assumptions: G2 work that remains is polish and test hardening, so it goes first by priority. The app icons are left to a later task, because regenerating the PNGs needs care without adding dependencies. Workers save screenshots inside /work and delete them before committing.

## Consequences
The existing POST endpoints and their tests stay as they are, and destructive actions now take two requests. The confirm template is shared, so the two pages look the same. G5 icon regeneration and G4 are still open and will be planned after these tasks.
