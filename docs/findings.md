# Findings

The release 0.3.0's review, scoped as a patch at the user's word: K, the cold reader, over `git diff v0.2.0 86ebf36 -- README.md examples/`, 2026-12-20. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## The lines

- **K1** "An older `ern` stops `make`" is not kept by `make format` and `make uninstall`. The template's words and Makefile: to carry to the template.
- **K2** The README does not say how a dependent links a checkout, and a checkout does not load. To fix: one sentence in *Building*.
- **K3** `make test`'s line no longer names the layout it checks first. The template's words: to carry to the template.
- **K4** With `git` off `PATH`, `make test` and `make release` fail in words that do not name git. The template's Makefile: to carry to the template.
- **K5** The sentence on an older `ern` read twice. The template's words: to carry to the template.
- **K6** "before the top `ebin/`" raises what the README does not answer. To fix: the clause goes.
- **K7** `make clean` leaves what `erl/http/`'s `make` built, and nothing says what removes it. To fix: `make -C erl/http clean`.
- **K8** "The module pages stand at" does not say they are the latest release's, and Http has one module. The template's rule: to carry to the template.
- **K9** The README's sentence on `test/`. Dropped: the template's words, and "where it exists" covers a library with none.
- **K10** `fetch` calls a body with a repeated member "not JSON". To fix: "cannot read the body as JSON: ".
- **K11** `ern format` lays out a package written for a later release. Ernest's: a line of `language_feedback.md`, to carry.
- **K12** `ern format --check` names a file and not that its layout is wrong. Ernest's: a line of `language_feedback.md`, to carry.
- **K13** `Json.errorText` quotes a number in the host's spelling, names a byte for a character, and lacks a verb. Ernest's: a line of `language_feedback.md`, to carry.
- **K14** How to link a package's checkout under `lib/` is said only in passing. Ernest's: a line of `language_feedback.md`, to carry.

## K's list

Every changed line's main claim held when tried:

- make, make test (155 + 55), make examples, make doc, make release, make install and make uninstall (into a copy of the installation).
- ERN= with no ern on PATH.
- the README's manifest with "ernest": "0.15.0" (a dependent naming 0.14.0 under ern 0.14.2 refused: "http 0.2.0 is written for ern from 0.15.0, and this is ern 0.14.2").
- git off PATH: make, make doc, make examples, make format, make clean ran, make test, make install, make release stopped.
- older ern: 0.14.0 and 0.14.2 stop at ern unpack, 0.11.0 to 0.13.0 at ern build src after erlc, 0.9.0 with "ern: no job unpack".
- linked checkout: faulted before make lib ("no module http_head on the load path"), ran after.
- "before the top ebin/" holds.
- make clean removes build, tools/build, examples/build, top ebin/, lib/leaf, leaves archives, links, erl/http/ebin/.
- module pages URL answers 200.
- fetch.ern over 14 non-JSON bodies: status, type, size, one line, exit 1.

### Defect

K1. README.md:53 "An older `ern` stops `make` with a line that names both releases". Not kept for make format and make uninstall, which start no build. ERN=old/0.14.2-release/bin/ern make format exits 0 and lays the modules out with the older ern; with 0.12.0, make format stops with "examples/web_server.ern:95:42: unknown escape", naming no release; make uninstall stops with "ern: no job uninstall". Fix: "stops a build" and name the two targets, or make format tests the release first.

### Clarity

K2. README.md:69 "so that a checkout linked under a dependent's `lib/` loads it". The README does not say how to set it up; guessed: link named lib/http; manifest entry needs only name and version; version must be the checkout's VERSION; make lib in the checkout first; the dependent's ern build writes build/ into the checkout. Found in report §11.9 and guide/language.md:3594. Also: a checkout does not "load"; the dependent's run does. Fix: one sentence: "Link it as lib/http, name http at the checkout's VERSION in the manifest, and run make lib in the checkout (guide, Packages)."

K3. README.md:59-60 make test's line: the diff dropped "the layout", but make test still runs ern format --check src tools examples first; a mis-laid line prints only "examples/fetch.ern" and "make: *** [Makefile:203: test] Error 1". Fix: put "the layout (make format mends it)" back at the head.

K4. README.md:53 "make test, make install and make release need git too". Holds, but make test without git runs every test then ends "docs: git ls-files failed", and make release prints only "/bin/sh: 1: git: not found"; make install says it well. Fix: test for git at the head of make test and make release, with a line like make install's.

K5. README.md:53 "from 0.14.0 at its first step, and from 0.11.0 to 0.13.0 only once the Erlang applications under erl/ are built". Read twice: "from 0.14.0" means "from 0.14.0 on", against the message's "written for ern from 0.15.0"; "its first step" has no clear owner; "applications" plural for one. Fix: "One from 0.14.0 on is stopped at ern unpack, make's first step; one from 0.11.0 to 0.13.0 only at ern build, after erl/http/ is compiled."

K6. README.md:69 "--libs-dir erl puts erl/http/ebin/ on the load path of the tests and the examples, before the top ebin/". Read twice: nothing says why the top ebin/ is on the load path (report §11.9: a root package's own ebin). Fix: add "which ern run and ern test read as the root package's own (report §11.9)".

K7. README.md:73 make clean "removes ... the ebin/ that make lib laid out at the top ... leaves ... what erl/http/'s make built". make clean runs rm -rf ebin priv; the page names ebin/ only (harmless, no priv). Wanted how to remove erl/http/ebin/, found only in erl/http/Makefile. Fix: add "make -C erl/http clean removes that".

K8. README.md:7 "The module pages stand at ernest-lang.org/projects/ernest-http/". The site says "For ernest-http 0.2.0": the last release's pages, not the checkout's; "module pages" where line 29 says "the module's page". Fix: "The module's page, of the latest release, stands at ...".

K9. README.md:79 "modules of tests that run the program ... and make test runs them too". Read twice: Http has no test/, "the program" and "where it exists" describe nothing; the template's words. Fix: none if the template owns it, or "Http has no test/".

K10. examples/fetch.ern:330 "the body is not JSON: " <> Json.errorText(error). "fetch: the body is not JSON: the member "a" named twice" has no verb, and a body with a repeated member is JSON by RFC 8259; "unexpected `1.0e999` at line 1, column 7" for a body holding 1e999. The other 12 read well. Fix: none unless the prefix becomes "the body holds no JSON value Ernest reads: "; the phrases are Ernest's (K13).

### Ernest's

K11. ern format holds no release test: it reads no manifest (report §11.9), so an older ern formats a package written for a later one; this makes K1. Ask: ern format started in a root package holds the manifest's ernest.

K12. ern format --check writes a bare path, examples/fetch.ern, with no word that the layout is wrong; as report §11.6 documents, but under make test it is the whole failure.

K13. Json.errorText's phrases, as man Ernest.Json documents: "the member "a" named twice" lacks its verb beside the others; a sequence spelled as the host spells it, 1.0e999 for 1e999, so the message quotes text the document does not hold; a non-ASCII character in a valid String reported as byte 0xC3.

K14. A linked package is hard to find in Ernest's documents: man ern does not mention it; the guide has one passing sentence; the report has "a directory or a link to one" deep in §11.9.

Ernest's refusals and faults met were all clear. Not tried: ern 0.14.1, 0.10.x, sudo installs, a real test/, CHANGES.md and the module's page.
