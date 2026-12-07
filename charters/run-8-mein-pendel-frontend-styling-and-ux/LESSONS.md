# Lessons from this run

_Maintained by the NIGHTSHIFT planner from review findings and parked tasks._

1. Save ns-screenshot PNGs inside /work, the only tree the sandbox lets you read. Open and check them at 360px and 1280px in light and dark mode, list in the commit body only the images you actually opened, delete the PNGs before committing, and never git add a PNG.
2. For cookie-gated pages that ns-screenshot cannot reach, render the template to a static HTML file under /work with the CSS inlined and screenshot that file. Do not skip the visual check.
3. Assert every user-visible string in both DE and EN. Never write a check that passes for one language without testing anything.
4. Scope assertions to the element they describe, such as one card's slice or one CSS rule, rather than counting matches across the whole page.
5. Write one CSS rule per selector when a test inspects that rule's body, so the test checks each selector.
6. When CSS relies on :has() or subgrid, add a fallback so the state or layout stays visible without it.
7. Assert that a re.search match is not None, and that a selector is present before split()[1], so a missing rule fails with a clear message instead of AttributeError or IndexError.
8. Put every color in :root and the dark block as a token. Raw color literals elsewhere fail test_design.
9. Keep existing markup hooks (data-commute-id, data-status, data-stop-id, data-channel-kind, class names that tests pin) unless the task updates those tests.
10. When a test outside allowed_paths conflicts with the markup the task notes ask for, follow the test, keep the no-JS behaviour, and report the conflict as a followup. Never edit the test.
11. In HTML tests, match class names as tokens (\bname\b inside class="...") and attributes in any order, and compare text after html.unescape.
12. Mention in the summary every style change the task notes did not ask for, even when it falls inside an allowed rule.
13. When you add or harden a test, mutate the code or input once to confirm the test fails, and name that mutation in the commit body.
