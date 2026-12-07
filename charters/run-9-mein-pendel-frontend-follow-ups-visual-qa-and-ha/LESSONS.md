# Lessons from this run

_Maintained by the NIGHTSHIFT planner from review findings and parked tasks._

1. Pass ns-screenshot an explicit output path in the worktree: `ns-screenshot [--width W] [--dark] <target> .shots/<name>.png`. Never use the /tmp/shots default. If the guard refuses to Read a PNG, report blocked and do not try another path.
2. Render only the screenshots you will open, and open every one. Report one line per opened file and the count opened vs rendered. Cover every viewport, mode and language the task names, and list each one you skipped as a followup.
3. Write each visual-QA row from its own shot: name only the strings in that row's language, and record at least one detail specific to that shot, such as a colour, a wrap count or a position. Never write 'same', 'same, dark' or copy one row across combinations.
4. Render pages with `uv run python tests/visual_pages.py .shots/pages` and the real stylesheet. Never hand-build a page or inline the CSS with re.sub; that garbles escapes such as \00a0.
5. Assert the exact marker or count that defines a state, scoped to the element it belongs to. Never compare two whole pages with `!=`, and never use `>=` when the exact count is known.
6. Give every non-obvious assert a failure message that names the scenario, status, language or field, including `is not None` guards before `.group()`.
7. When a test is parametrized over lang, assert the string for that lang only. Never accept either language with `or` or alternation.
8. Do not fix defects in an audit task. File each one as a followup naming the page, viewport, mode, language and defect, and check docs/visual-qa/defects.md first so a known defect is cited, not filed again.
9. Fix a defect that appears on every page once, in the shared base CSS or base.html, not page by page.
10. In every visual fix task, name the root cause (selector and property) and confirm the defect by eye in screenshots before and after the fix.
11. The sandbox's system-ui font has no bold face. Judge font weight from the CSS, not from screenshots, and say so in the report. When you give a measured width, say whether it is the content box or the border box.
12. Find tests by name, not by line number. In CSS tests, locate the rule or @media block first, then search inside it; never depend on rule order, exact whitespace or @media spelling, or a bare selector string that a compound selector would slip past.
13. Split rendered cards with a regex keyed on the card's own attribute (data-commute-id), never on the first '</li>', a literal attribute prefix or the card's list position.
14. If the fix needs a file outside allowed_paths, report blocked and name the file. Do not leave the fix half-applied.
15. Every new visual-QA scenario lives in the committed tests/visual_pages.py. .shots/ is gitignored and is not kept between gate commands, so never rely on a file rendered there in an earlier command, and src/pendel/static/icons/*.png are tracked icons, not screenshots.
