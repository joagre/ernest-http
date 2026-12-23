# Findings

The release 0.4.0's review, scoped as a patch at the user's word: K, the cold reader, over `git diff v0.3.0 bab0b49 -- README.md examples/` and the module's page against 0.3.0's, 2026-12-23. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## The lines

- **K1** `sudo make install` leaves the checkout's top `ebin/` to root, since `make lib` lays it out again at every build, and the next `make`, `make test` or `make clean` as yourself fails. The template's Makefile and words: to carry to the template.
- **K2** The module's page answers 404 at `/packages/`. Dropped: Ernest's session decided the release keeps `/packages/`, which answers once the site runs on 0.16.0, and `/projects/ernest-http/http.html` then goes.
- **K3** `make format` fails in an unpacked archive, which carries no `tools/`, and its line does not say it is a checkout's. The template's Makefile and words: to carry to the template.
- **K4** The sentence on an older `ern` read three times: "that release" points back to the wrong release, "from 0.16.0 on" covers no `ern` at the floor 0.16.0, and 0.12.0 and 0.13.0 stop `make format` on syntax. The template's words: to carry to the template.
- **K5** "for the release it names" read as the address's or the README's release. The template's sentence, `docs/release.md`'s step 2: to carry to the template.
- **K6** The table's `make format` and `make clean` lines say again what *Building*'s last paragraph says. The template's words: to carry to the template.
- **K7** "the layout" in `make test`'s line reads as a noun with no verb. The template's words: to carry to the template.
- **K8** "leaves the archives under lib/" and "lib/ filled by ern unpack" in a package that names none. Dropped: the template's words fit a copy with packages, and K found them harmless here.
- **K9** `unknown name Option.toEither` has no help, though `Either.fromOption` is the conversion and report §11.5 helps the mirror case. Ernest's: a line of `language_feedback.md`, to carry.

## K's list

Every other claim of the diff held when tried on `ern 0.16.0`, in a clone of `bab0b49` and a scratch installation:

- `make`, `make lib`, `make test` (155 and 58 cases), `make doc`, `make format`, `make release`, `make install`, `make uninstall` and `make clean`.
- `make test`'s order: the layout, the module's tests, the examples, the dependent's build and run, the documents. A module out of the layout fails it in `ern format`'s words, and `make format` mends it.
- `man -M build/man Ernest.Http`, and the module's page differing from 0.3.0's in the three hunks given.
- The archive: `sha256sum -c`, `man -M docs/man Ernest.Http` in the unpacked directory, `ern install` and `ern uninstall http`.
- A dependent under the README's manifest, `"ernest": "0.16.0"`, calling the README's `exchange` verbatim over the archive and over the checkout linked as `lib/http`.
- Both examples over the installed package, as their opening comments say, and `curl` visiting the server.
- Older `ern`s: 0.15.0 and 0.14.0 stop every building target at `ern unpack`, and 0.13.0 and 0.12.0 at `ern build` after `erlc`, each naming both releases. 0.11.0 and earlier not tried.

The findings, as K gave them:

1. **K1** README, *Building*: "run `make` as yourself first, then `sudo env PATH="$PATH" make install`, so that nothing in the checkout is compiled again and its files stay yours." Nothing is compiled again, but `make install` runs `make lib`, which removes and lays out `ebin/` at the checkout's top each time, so under `sudo` it becomes root's. Shown with `fakeroot -u` and a `chmod 555 ebin` standing in for root's: `make` stops at `rm: cannot remove 'ebin/http_head.beam': Permission denied`, `make: *** [Makefile:162: lib] Error 1`, and `make clean` and `make test` likewise. Fix: `make lib` lays `ebin/` out only where it is missing or older than `erl/http/ebin/`; until then the README says `ebin/` becomes root's and `sudo rm -r ebin` mends it.
2. **K2** README, line 7: the link to `ernest-lang.org/packages/ernest-http/http.html` answers 404, as does `/packages/`, while `/projects/ernest-http/http.html` answers 200 and the site's footer reads Ernest 0.15.0. Fix: publish the README once the site serves `/packages/`, or keep `/projects/` until then.
3. **K3** README, the table: "make format     # lays every module out, as make test checks". The archive carries the Makefile and no `tools/`. In `http-<version>/`, `make format` runs `ern format src tools examples` and fails with `ern format: tools: no such file or directory`, where `make test` refuses in a sentence. Fix: "in a checkout:" on the line, as on `make test`'s.
4. **K4** README, *Building*: "An `ern` older than that release stops each target below that builds the program, and `make format` too from `ern` 0.16.0 on; an `ern` before 0.16.0 lays the modules out in its own layout." Read three times:
   - "That release" follows a sentence whose "that release" is the later one.
   - At the floor 0.16.0, "older than that release … from 0.16.0 on" describes no `ern`; it held only with `package.conf` at 0.17.0.
   - "Each target below that builds the program" had to be guessed for `make lib`.
   - "Lays the modules out in its own layout" holds for 0.14.0 and 0.15.0. 0.13.0 stops at `tools/docs.ern:152:6: expected a type name instead of the name 'alias'` and 0.12.0 at `examples/web_server.ern:95:42: unknown escape`, neither naming a release.

   Fix: name the targets an older `ern` stops, and say that `make format` is stopped from 0.16.0 on, and before it lays the modules out its own way or stops on syntax it does not read.
5. **K5** README, line 7: "…, for the release it names." "It" read as the page, the address or the README; the page reads "For ernest-http 0.3.0." Fix: "The page says which release it documents."
6. **K6** README, the table's `make format` and `make clean` lines against *Building*'s last paragraph, "`make format` lays the modules out. `make clean` removes what the build wrote, …". The two `make clean` texts differ in detail, read both to see whether they disagree; they do not. Fix: drop the paragraph's two sentences, or keep only what the table lacks.
7. **K7** README, `make test`'s line: "the layout, every module's tests, …". "The layout" in a list of what runs has no verb; it is `ern format --check`. Fix: "the layout's check".
8. **K8** README, the table: "and leaves the archives under lib/" and "lib/ filled by ern unpack". Http's `package.conf` names no package, so no archive stands under `lib/` and `make lib` makes no `lib/`; the paragraph after the table says so. Harmless; an archive put there survives `make clean`.
9. **K9**, Ernest's: `src/main.ern:22:17: [unknown-name] unknown name Option.toEither`, with no help. The conversion is `Either.fromOption`, found by reading `man Ernest.Either`. A help naming it would have spared the search.

Also Ernest's: the site lags the release, its 0.16.0 notes saying "The site gains a page of packages" while ernest-lang.org serves 0.15.0's site. The cause of K2, and Ernest's session's deploy answers it.
