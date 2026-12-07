# Lessons from this run

_Maintained by the NIGHTSHIFT planner from review findings and parked tasks._

1. Never stage __pycache__ directories or *.pyc files; run Python with PYTHONDONTWRITEBYTECODE=1 and check git status before every commit.
2. Run only the acceptance test files locally, with their -k filters, and run test_site_plan.py, test_site_map.py and test_site_opendata.py in the background; the full suite exceeds the 10-minute tool limit, and the gate runs it.
3. If your change breaks a test outside allowed_paths, stop and report which test pins the old rule. Do not edit around it.
4. Put every user-visible string in i18n.STRINGS with both de and en values. No literal labels in templates or map.js.
5. Check rendered HTML with html.parser, not substring or regex searches, and compare text against STRINGS[key][lang] for the page's own language so a language swap fails.
6. Give every assertion that compares values a failure message naming the page, language or station, and the actual value.
7. Shoot with `ns-screenshot --width 360|1280 [--dark] [--full-page] <page> site-out/shots/<name>.png` (out path second), in both languages and both data states; add --height 800 viewport shots of long sections.
8. Shoot map pages over http (`python -m http.server` in the built site dir, then http://127.0.0.1:<port>/map.html#...); file:// blocks map.js's fetch and shows 'Could not load data'.
9. Render only the PNGs you will open, open every one, name the opened and skipped files in your report, re-shoot after the final commit, and word each visual-qa.md row by what you actually opened.
10. The gate rejects a branch with no commits: a visual task ships a fix, a test or its docs/visual-qa.md rows. Never commit screenshots.
11. Acceptance commands must not name git branch refs; workers' checkouts may not have them.
12. Server templates and map.js must print the same number: read rounded values precomputed in the JSON instead of applying Math.round or '%.0f' separately.
13. The synthetic dataset rarely reaches edge branches; cover each one with a hand-built or monkeypatched payload and say so in the test's docstring.
14. Import at the top of the test module, keep import lists alphabetical, delete unused helpers, and when testing CSS rules strip comments and split selector lists instead of matching exact substrings; share CSS rules through one selector list.
15. Never raise a size or time budget in a test to make data fit; restructure the data. If uv sync or pytest fails, retry once with plain `uv run` (`--offline` fails on pyarrow here), then report blocked with the exact error.
