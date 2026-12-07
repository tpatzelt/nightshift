# Open Graph URLs without a committed domain

_Recorded 20261011-070234 by the NIGHTSHIFT planner._

## Context
G5 needs OG and Twitter-card meta with a preview image, so the Reddit link shows a card. Crawlers want absolute og:image and og:url. The charter forbids real domains in the repository, and the human cannot be asked for the production URL.

## Decision
Add an optional site base URL to config, empty by default and set at deploy time outside the repo. When it is set, og:url and og:image are absolute. When it is empty, they are emitted relative. Tests use https://example.org. The preview image is a 1200x630 PNG committed under src/berlinbikes/site/static/ and copied by the builder. Assumption, chosen as the most conservative reading: deploy/ is not edited in this run, so the operator must set the value before the r/berlin post for the card to resolve.

## Consequences
No domain is in the repo, and pages stay valid without configuration. Until the operator sets the base URL, link previews may not resolve on Reddit. This is flagged for the human.
