# Mein Pendel: frontend follow-ups, visual QA and hardening

Charter  (immutable — agents must not edit)

Run 8 gave Mein Pendel an app shell, a status-board "today" page, styled setup forms,
commute and notification cards and a design-system pass, in 30 merged tasks. It also
left a long tail. Reviewers logged about 190 follow-ups: tests that assert less than
their names claim, sub-pages that mark no nav item, inline links that lost their touch
target, a header wider than the content column, a chip border that shifts by 1px, CSS
that silently depends on `:has()` and `subgrid`. Most visual tasks were merged without
anyone looking at the pages. This run works through that tail and checks every page by
eye. It also ships new features, which the orchestrator chooses itself.

## Goals
- G6: New capabilities, chosen by the orchestrator from what users want. A G6 feature
  must let the app do something it could not do before: answer a new question, deliver
  a new kind of information, or act at a new moment. The test: could a user already get
  this outcome today, just with more clicks? If so, it is UX, not G6. Shortcuts,
  presets, skip/pause variants, renaming, extra form fields, filters, sorting, copy
  and visual polish never count. Pick from the researched user needs below, highest
  first unless the code shows one is infeasible. A feature outside the list needs a
  named user need and evidence (an app review, a survey, a forum thread, a followup)
  in the ADR. Each feature gets an `add_milestone` citing G6, whose title names the
  capability and the need it serves and whose exit criteria are observable behaviour.
  Build one at a time, end to end, in small tasks, in German and English, with tests,
  and finish it before starting the next. Then pick the next one, until the deadline.
  The milestone already in progress may be finished, but no further convenience
  features are started.
  Researched user needs, most wanted first (rider surveys and transit-app reviews ask
  for earlier, actionable warnings on the rider's own trip, not more screens):
  1. Planned works ahead: warn days in advance about construction, closures and
     Ersatzverkehr that will hit a saved commute (from the validity dates of HAFAS
     remarks), so riders can plan instead of finding out on the platform.
  2. Leave-earlier briefing: a message a set time before the departure window that
     says the trip is fine or disrupted and what to take instead, like an alarm that
     wakes you earlier when your line is down.
  3. Trips with a change: commutes with a transfer, checked leg by leg, with a warning
     when a delay makes the connection unlikely to work.
  4. Reliability history: how often each commute was disrupted or late over recent
     weeks, by weekday and hour, from the checks the app already makes, so riders know
     when to set off earlier.
  5. Ask on demand: Telegram commands (e.g. /status, /next) that reply with the live
     state of the rider's commutes, without opening the site.
  New HAFAS response shapes are faked by fixtures written by hand from the client's
  existing request format; no live call is made to record them.
- G1: Visual QA of every page. Render every page with `ns-screenshot` at 360px and
  1280px, in light and dark mode, in German and English, with realistic content
  (an OK, a disrupted, a cancelled, a platform-change, a paused and a failed commute;
  linked and unlinked channels; the setup flow at each step, including validation
  errors). Fix the defects you find: overflow, overprinting, misalignment, broken
  wrapping of long German words such as "Benachrichtigungen", contrast, and spacing
  that does not follow the tokens. Each fix is its own task naming the page, the
  viewport, the mode and the defect.
- G2: Navigation and touch-target edge cases. Sub-pages (`/commutes/new`,
  `/commutes/<id>`, `/commutes/<id>/edit`) mark their section's nav item as current.
  The header, main and footer line up at every width. Standalone links that act as
  controls (the refresh link on "today", footer navigation, stop-list rows) get a 44px
  target. Inline prose links stay inline. The `footer_language_switch` i18n key is
  renamed to fit its header placement, with no duplicate "Mein Pendel" keys.
- G3: Accessibility and robustness upgrades. The setup step indicator becomes an `<ol>`
  with `aria-current="step"`, and the edit page hides it. Stop-search result rows get
  hover and `:focus-visible` styles of their own. Chip checkboxes keep a constant border
  width, and they show their checked state on browsers without `:has()`. The departure
  grid stays readable on browsers without `subgrid`. Status styling does not depend on
  `status-` being the first class.
- G4: Test precision. Work through the reviewer follow-ups that say a test checks less
  than it claims: language-independent assertions that pass for any language, regexes
  that accept any value, helpers whose names do not match what they return, tests that
  render only German, missing failure messages, and `.group(1)` called on a possibly
  absent match. Sort-order tests cover all statuses (disrupted, failed, ok, inactive,
  paused). Tests are made stricter, never looser.
- G5: Follow-ups. Reviewer and worker follow-ups raised during this run get triaged.
  Do the ones that fit G6 or G1–G4 or the non-goals below, and record a one-line decision for
  each one you decline.

## Non-goals
- No new notification providers beyond Telegram and ntfy.
- No user accounts with passwords, no payments, no ads, no analytics or trackers.
- No native app, no Web Push, no service worker.
- No frontend framework, bundler, npm or JS build step. No CSS framework, no icon font,
  and no web fonts from a CDN. Icons are inline SVG or Unicode.
- No database schema change that is not additive or that breaks an existing database.
- No edits outside this repo. The homelab repo and the deploy host are off limits, and
  the Dockerfile, `deploy/` and CI change only if a goal strictly requires it.
- The Impressum and Datenschutz placeholders stay as they are.
- No reformatting or restructuring that a specific task does not require.

## Constraints
- Python >= 3.12, uv: `uv sync`, `uv run pytest -q`. New dependencies need a
  justification in the commit message, and none should be needed.
- `uv run pytest -q` must stay green and fully offline. HTTP is replayed from the
  fixtures under `tests/fixtures/**`, and no new live HAFAS calls are needed.
- Server-rendered. Small vanilla JS for progressive enhancement is allowed, but every
  page and every action works with JS disabled.
- German and English for every new string. Every page keeps passing the 360px layout
  test (viewport meta, no fixed widths).
- `tests/test_design.py` and `tests/test_web_a11y.py` keep passing. They may be
  extended, never weakened. Status is never shown by color alone. WCAG AA contrast
  holds in both modes, and touch targets are at least 44px for controls.
- `ns-screenshot` (Playwright + headless Chromium, preinstalled outside the project)
  screenshots a generated page or a local server. Every visual task checks its pages at
  360px and 1280px, in light and dark mode, and says in its report what it saw.
  Playwright must not become a project dependency, and no test may require it. Never
  commit screenshots.
- Never contact Telegram, ntfy or any other messaging service, even though the sandbox
  has open egress. No bot token is provided, none may be created, and no request may be
  sent to api.telegram.org or any ntfy server. Both channels are faked in tests.
- No secrets, tokens, real domains, LAN IPs or personal data in the repository.

## Definition of done per goal
- G6: Every capability started has reached its milestone's exit criteria or been
  recorded as dropped with a reason, at least one capability from the researched list
  is merged and usable, and each G6 ADR names the user need it serves.
- G1: Every page has been screenshotted in all eight combinations (2 widths × 2 modes ×
  2 languages), and every defect found has a merged fix or a recorded decision.
- G2: A test asserts that each sub-page marks exactly one nav item with
  `aria-current="page"`. A CSS test asserts the 44px minimum covers the refresh link,
  footer nav and stop rows, and still excludes bare inline `a`. No i18n key is unused.
- G3: Tests assert the step indicator is an `<ol>` with one `aria-current="step"` and is
  absent on the edit page, that `.result-link` has `:focus-visible` and `:hover` rules,
  and that the chip border width is the same checked and unchecked.
- G4: Every reviewer follow-up about test precision from run 8 is fixed or declined
  with a reason. Sort-order tests cover all five statuses.
- G5: Every follow-up raised in this run has a done or declined decision before the
  run ends.

## Priority order
G6 > G1 > G4 > G2 > G3 > G5

## Allowed idle work (when the backlog is empty)
An empty backlog means it is time to choose the next G6 feature, so the planner adds its
tasks rather than returning no ops. Convenience work on existing flows is not idle work
for G6. Only if no worthwhile feature within the non-goals
remains may it schedule tests, accessibility and visual checks instead.

## Projects
- repo: mein-pendel   goals: [G6, G1, G2, G3, G4, G5]   test_cmd: "uv run pytest -q"
