# G2 done-check covers server-rendered charts; the map profile curve is G4 work

_Recorded 20261010-235928 by the NIGHTSHIFT planner._

## Context
G2 says every SVG chart gets axes, unit titles and a headline. The map page's profile SVG is drawn by map.js at runtime and is empty in the built HTML. G4 separately requires that curve to have the same axes as G2, a server-rendered fallback and a marker for the selected hour. Workers on T-0004, T-0007 and T-0008 could not view screenshots because the guard blocks reads under /tmp.

## Decision
The G2 done-check test (T-0014) sweeps the server-rendered chart SVGs on index and index.en. The map curve's axes are scheduled under M4/G4, where the server-rendered default-selection curve is also required, and that curve will reuse the same axes_frame conventions. Workers write screenshots to the gitignored site-out/shots/ directory in the work tree. G3 work starts now (tokens, then layout and the not-enough-data component, then the article top) because G2 needs only T-0009, T-0010 and T-0014.

## Consequences
The map chart stays without G2-style axes until M4, which is the lowest charter priority. This is a conservative reading of the charter: G4 explicitly owns that curve. Screenshots stay out of git because site-out/ is gitignored. If the guard also blocks reading that path, workers report it in the commit body and a reviewer must flag it.
