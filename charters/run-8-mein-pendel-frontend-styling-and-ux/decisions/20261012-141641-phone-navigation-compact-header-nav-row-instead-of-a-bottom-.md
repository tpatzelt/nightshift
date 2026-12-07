# Phone navigation: compact header nav row instead of a bottom tab bar

_Recorded 20261012-141641 by the NIGHTSHIFT planner._

## Context
G1 requires header navigation (Heute, Meine Pendel, Benachrichtigungen) that is usable with one thumb at 360px. It may be either a bottom tab bar or a header row that fits, and an ADR must pick one. The app is server-rendered, must work without JS and already has a footer, and 'Benachrichtigungen' is a long label.

## Decision
Use a header nav row, not a fixed bottom tab bar. At narrow widths the header has two rows: the app name plus the language switch, then the three nav items as equal-width items at least 44px high whose labels may wrap to two lines. At wider widths it becomes one row. No position:fixed. This ADR also records the planning assumptions. Commutes have no name field and no schema change is allowed, so the 'commute name' on today's card is the existing 'origin → destination' title. Today sorts disrupted, failed, ok, inactive, paused. The old test that required 44px on bare `a` is replaced, as G1 explicitly demands. Confirmation pages are added only for commute delete and channel unlink, not for the existing one-click 'delete my data'.

## Consequences
Nothing is fixed in place, so the nav cannot overlap content, the footer, the on-screen keyboard or the iOS home indicator, and nothing depends on JS. Because the nav sits at the top, the thumb reaches it less easily than a bottom bar; equal-width 44px targets make up for that. Long labels may wrap at 360px, and the 360px layout check must accept that.
