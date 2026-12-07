# Wie Berlin radelt: new capabilities, parked work and visual QA

Charter  (immutable — agents must not edit)

Run 7 restyled Wie Berlin radelt as a data article, in 75 merged tasks, and the site has
since gone public. It also parked 15 tasks, and reviewers left about 400 follow-ups.
The parked tasks include the not-enough-data component, the article's lead paragraph
and key-number callouts, the skip link, favicon and Open Graph preview card, the
weather small multiples, scrollable fallback tables at 360px, and several i18n tests.
Their attempts are kept in this repo under `refs/nightshift/run-7/attempts/` and can be
continued with `continue_from`. Several parked because of the committed `__pycache__`
files, which have since been removed upstream. This run lands the parked work, works
through the follow-ups and checks every page by eye. It also ships new features, which the orchestrator chooses itself.

## Goals
- G1: New capabilities, chosen by the orchestrator from what users want. A G1 feature
  must let the app do something it could not do before: answer a new question, deliver
  a new kind of information, or act at a new moment. The test: could a user already get
  this outcome today, just with more clicks? If so, it is UX, not G1. Shortcuts,
  presets, skip/pause variants, renaming, extra form fields, filters, sorting, copy
  and visual polish never count. Pick from the researched user needs below, highest
  first unless the code shows one is infeasible. A feature outside the list needs a
  named user need and evidence (an app review, a survey, a forum thread, a followup)
  in the ADR. Each feature gets an `add_milestone` citing G1, whose title names the
  capability and the need it serves and whose exit criteria are observable behaviour.
  Build one at a time, end to end, in small tasks, in German and English, with tests,
  and finish it before starting the next. Then pick the next one, until the deadline.
  The milestone already in progress may be finished, but no further convenience
  features are started.
  Researched user needs, most wanted first (in bike-share rider surveys, empty or full
  stations are the top complaint, and riders ask for availability one to two hours
  ahead and for telling e-bikes from pedal bikes):
  1. Plan a ride: pick a station, a weekday and a time, and get the likelihood of
     finding a bike there, plus the nearest stations that usually still have one when
     it is usually empty (as a static page with no server, from the data already
     collected).
  2. Short-term outlook: for each station, how availability typically develops over
     the next two hours from a given time of day, so riders know whether waiting helps.
  3. E-bike vs pedal bike: availability split by vehicle type wherever the collected
     feed already carries it.
  4. Station reliability: a score and ranking of how often each station or Ortsteil
     runs empty at commute times, so riders and the city can see which ones fail
     people most.
  5. Open data downloads: the aggregated, privacy-safe tables behind every chart as CSV
     with a documented schema, for journalists and researchers.
- G2: Land the parked run 7 work. Re-issue each parked task (T-0002, T-0009, T-0017,
  T-0018, T-0019, T-0022, T-0032, T-0038/T-0039, T-0051/T-0053, T-0057, T-0084,
  T-0085), continuing from its attempt where that still applies, split smaller where
  it timed out, or record why it is no longer needed. T-0011 is already done upstream.
  Acceptance commands compare against `agent/integration`, not `main`.
- G3: Visual QA of every page. Render every page with `ns-screenshot` at 360px and
  1280px, in light and dark mode, in German and English, from the synthetic dataset both
  above and below the 14-day guard. Fix the defects you find: overflow, labels
  overprinting lines or callouts, unreadable SVG text, misalignment, broken wrapping of
  long German compounds, contrast, and spacing that does not follow the tokens. Each
  fix is its own task naming the page, the viewport, the mode and the defect.
- G4: Charts and the map. Work through the chart and map follow-ups. Direct labels never
  collide with each other or with the headline callout. Ticks stay legible at 360px.
  The map's selection, hash round-trip, legend and keyboard path behave as run 7's
  charter asked, and the markers' accessible names are tested.
- G5: Test precision. Work through the reviewer follow-ups that say a test checks less
  than it claims: assertions that pass for either language, regexes that accept any
  value, string-search checks that a parser should make, missing failure messages.
  Tests are made stricter, never looser.
- G6: Follow-ups. Reviewer and worker follow-ups raised during this run get triaged.
  Do the ones that fit
  G1–G5 or the non-goals below, and record a one-line decision for each one you decline.

## Non-goals
- No new external data sources and no collector changes. New analyses and metrics built
  on the data already collected are allowed, and existing metrics keep their definitions.
  Bike ids are never written, logged or joined on.
- No frontend framework, bundler, npm, or JS build step. No CSS framework, and no JS
  charting library (Vega or D3 included). Leaflet stays the only third-party script,
  pinned with SRI.
- No analytics, trackers, cookies, or third-party requests other than the map tiles
  and Leaflet already in use.
- No edits to the homelab repo, the Dockerfile, `deploy/` or CI beyond what a goal
  strictly requires.
- The Impressum and Datenschutz placeholders stay as they are.
- No reformatting or restructuring that a specific task does not require.

## Constraints
- Python >= 3.12, uv: `uv sync`, `uv run pytest -q`. New dependencies need a
  justification in the commit message, and none should be needed.
- `uv run pytest -q` must stay green and fully offline. Pages are rendered from the
  synthetic dataset, both with enough data and below the 14-day guard. Every page must
  look finished in both states.
- Every page keeps passing the 360px layout test (viewport meta, no fixed widths). The
  existing chart-fallback, theme-token, i18n, contrast and methodology tests keep
  passing. They may be extended, never weakened.
- `ns-screenshot` (Playwright + headless Chromium, preinstalled outside the project)
  screenshots a generated page or a local server. Every visual task checks its pages at
  360px and 1280px, in light and dark mode, and says in its report what it saw.
  Playwright must not become a project dependency, and no test may require it. Never
  commit screenshots, except the G2 Open Graph preview image.
- The sandbox has open egress. No live calls to the GBFS feeds, Bright Sky or the tile
  server are needed in this run, and none may be made.
- Generated site output goes to `BIKES_SITE_DIR` and is never committed.
- No secrets, tokens, real domains, LAN IPs or personal data in the repository.

## Definition of done per goal
- G1: Every capability started has reached its milestone's exit criteria or been
  recorded as dropped with a reason, at least one capability from the researched list
  is merged and usable, and each G1 ADR names the user need it serves.
- G2: Every run 7 parked task is merged, superseded by a merged task, or declined with a
  recorded reason. Every page has a skip link, OG meta and a favicon link, and the
  preview image exists at its declared size.
- G3: Every page has been screenshotted in all eight combinations (2 widths × 2 modes ×
  2 languages) and both data states, and every defect found has a merged fix or a
  recorded decision.
- G4: A test asserts that no two direct labels in a chart, and no label and headline
  callout, have overlapping boxes as computed from their coordinates. A test asserts
  map markers carry an accessible name.
- G5: Every reviewer follow-up about test precision from run 7 is fixed or declined
  with a reason.
- G6: Every follow-up raised in this run has a done or declined decision before the
  run ends.

## Priority order
G1 > G2 > G3 > G4 > G5 > G6

## Allowed idle work (when the backlog is empty)
An empty backlog means it is time to choose the next G1 feature, so the planner adds its
tasks rather than returning no ops. Convenience work on existing flows is not idle work
for G1. Only if no worthwhile feature within the non-goals
remains may it schedule tests, accessibility and visual checks instead.

## Projects
- repo: berlin-bike-data   goals: [G1, G2, G3, G4, G5, G6]   test_cmd: "uv run pytest -q"
