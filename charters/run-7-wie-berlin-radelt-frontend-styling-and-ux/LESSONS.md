# Lessons from this run

_Maintained by the NIGHTSHIFT planner from review findings and parked tasks._

1. Run every pytest as `env PYTHONDONTWRITEBYTECODE=1 uv run pytest ...`. tests/__pycache__ .pyc files are still tracked, and a plain run rewrites them and dirties the tree.
2. Never stage, commit, untrack or delete any __pycache__/ or *.pyc file, and never delete or `git rm --cached` anything under tests/. If `git status --porcelain` shows one, restore it with `git checkout -- <path>`.
3. Before committing, run `git status --porcelain`. It must be empty after the commit, and the diff must list only files inside allowed_paths.
4. Run the targeted test files, then commit. The full suite takes about 23 minutes, longer than the 10-minute tool limit in the foreground or background, so do not start it. The gate runs it. The commit body must say 'Full suite skipped: exceeds the 10-minute tool limit; gate runs it', or give the real outcome if you did run it.
5. Write ns-screenshot output to site-out/shots/ inside the work tree (gitignored), never to /tmp. Shoot both an empty-data and a synthetic-data build. Open every PNG you take with Read, or take fewer, and list the opened PNGs in the commit body. If one cannot be viewed, say why in the commit body.
6. In tests, import layout constants from charts.py (CHART_FONT_SIZE, HEADLINE_CHAR_WIDTH, VIEW_WIDTH, ...) and derive offsets from them. Never copy a magic number from the code.
7. Put shared test helpers in tests/helpers/svg.py instead of copying them between test files, and remove imports a test does not use.
8. Every new user-visible string goes into i18n.STRINGS with both de and en. Never hard-code copy in a template or in map.js.
9. When you place or move any chart text (series labels, legend, headline), check its estimated box against every other text box in the same SVG, tick labels included, and add a test asserting that no two boxes intersect.
10. On a continue_from task, the gate checks the whole diff from the base branch, including the earlier task's commits. This repo has no `main` branch, so find the base with `git branch -a` and never name `main` in a command. Check `git diff --stat <base>...HEAD` against allowed_paths and max_diff_lines before you finish, and report any mismatch as blocked instead of reverting the earlier work.
11. Site builds are slow. Reuse the session-scoped built-site fixtures from conftest.py in read-only tests. Never rebuild the site per test.
12. Keep chart constants such as the headline hour in charts.py and pass derived values to templates. Never repeat a literal like hours[8] or 14 in a template or in map.js.
13. Never let a test assertion pass vacuously: assert that the file, element or CSS rule you check exists before you check its contents. When you add a test, break the code it guards once locally, confirm the test fails, and say so in the commit body.
14. Never let a page make a live tile, GBFS or weather request. Before screenshotting map.html, remove the whole multi-line unpkg Leaflet <link ...> and <script ...> elements, including their integrity/crossorigin continuation lines, from a copy in site-out/shots/. Removing only the lines that contain 'unpkg' leaves stray text behind.
15. Parse HTML in tests with an HTMLParser-based collector that tracks nesting depth, and compare against per-language strings from i18n.STRINGS. Never match tags or attribute strings by substring such as '<h2>' or '<table class=...>', and never accept either language's text on either page. Keep new docstring and comment lines under 100 characters, and do not reflow existing long lines.
