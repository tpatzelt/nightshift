# Next G6 feature after the holiday skip: named commutes (M11)

_Recorded 20261110-044750 by the NIGHTSHIFT planner._

## Context
M10 (holiday skip) is merged in T-0145 to T-0152. Its only remaining exit criterion is the visual check of commute-edit and the full commutes-holidays page, scheduled as T-0155. G6 needs the next feature. Riders now often have an outward commute and a return trip (M7). Their cards on /commutes and /today and their Telegram and ntfy alerts are told apart only by long BVG stop names such as 'S+U Berlin Hauptbahnhof (Tief) → Bahnhof Berlin-Charlottenburg-Wilmersdorf', which are truncated on a lock screen. Other candidates considered: (a) a per-commute disruption history page built from the notifications table; (b) quiet hours for notifications; (c) an .ics calendar export of the departure window; (d) a manual 'check now' per commute.

## Decision
Build M11, an optional commute name of at most 40 characters, shown as the card heading on /commutes and /today and used in notification messages. It beats (a) because the history rows hold only disruption keys and timestamps, and a useful history needs new presentation and retention decisions. It beats (b) because notifications already arrive only inside the rider's own window. It beats (c) because a calendar entry adds little over the saved window and needs a new export endpoint. It beats (d) because /today's refresh already covers it. The name gives an immediate, visible benefit on every page and every alert, needs only one additive column, and splits into small tasks: storage, form, cards, messages and visual check.

## Consequences
Migration 0007 adds commutes.label TEXT NOT NULL DEFAULT '', so existing commutes stay unnamed and render unchanged. Three new bilingual strings plus the hint. The return-trip link deliberately does not copy the name. After M11, the next planner run picks another feature, with the disruption history the leading candidate. The holiday-checkbox defects found by T-0155 become G1 fix tasks.
