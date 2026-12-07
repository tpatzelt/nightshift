# Data-source metadata carries its own de/en variants

_Recorded 20261012-043023 by the NIGHTSHIFT planner._

## Context
The methodology sources table rendered the license text and url_note from single-language DataSource fields, so English prose showed on the German page, which breaks G1. used_for already had de/en fields in sources.py.

## Decision
Prose fields on DataSource (used_for, license, url_note) each come as a _de/_en pair in sources.py, and the template picks one by page language. Proper names and license identifiers keep the same value in both languages. These strings stay out of i18n.STRINGS because they are per-source data, not interface copy.

## Consequences
Adding a data source means writing both languages in sources.py. The methodology tests assert each variant appears only on its own page. Earlier parked tasks (T-0002, T-0009, T-0011, T-0017, T-0018, T-0019, T-0022, T-0032, T-0038, T-0039) were superseded by the done tasks T-0012, T-0020, T-0013, T-0025, T-0029, T-0031, T-0037 and T-0040. They stay parked and are not re-issued.
