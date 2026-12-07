# ADR: German at <page>.html, English at <page>.en.html, all UI strings in one Python catalog

_Recorded 20261010-141450 by the NIGHTSHIFT planner._

## Context
Charter G1 asks for one language per page with German as the default. An English version is generated next to it, and an ADR chooses between en/index.html and index.en.html. Every existing string keeps both translations, and a test must fail if a key exists in one language only. Today every template hard-codes German and English spans side by side, and map.js hard-codes bilingual messages. Assets (site.css, map.js, data/profiles.json) are linked with relative paths, and serve.py serves the site directory as flat static files.

## Decision
German pages keep their current filenames (index.html, map.html, methodology.html, impressum.html, datenschutz.html). English pages are written to the same directory as <stem>.en.html. Every UI and prose string lives in src/berlinbikes/site/i18n.py as STRINGS[key] = {'de': ..., 'en': ...}. Templates use t(key, **kwargs), which returns Markup and escapes its arguments. An unknown key or language raises, and there is never a fallback to the other language. build_site renders each template once per language with a lang context variable. map.js reads its strings from a JSON block the template emits from the catalog. Each page carries <html lang>, hreflang de/en/x-default alternates (x-default = German) and a header language switch; the switch is the only element allowed to carry the other language's lang attribute. Hrefs stay relative because no real domain may be committed. Absolute URLs for OG meta come from an optional BIKES_PUBLIC_URL setting (T-0018).

## Consequences
No asset paths, serve.py routes or Docker/deploy files change, and existing tests that read PAGES keep their meaning for the German pages. URLs for English pages are slightly less pretty than /en/. Long methodology and legal prose sits in Python strings with inline markup, which is accepted so that one completeness test covers every string. The Impressum and Datenschutz texts are not reworded, only split by language (assumption: splitting them is not 'changing the placeholders'). The data-source 'used for' text gains a German translation. Without BIKES_PUBLIC_URL, hreflang and og URLs stay relative; crawlers may ignore relative hreflang, which is accepted for this run.
