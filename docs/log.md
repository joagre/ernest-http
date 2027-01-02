# Decisions

The dated rationale for the design and the plan, newest last, and what was rejected. Never normative: the design says what the program is, and the plan what is built when. An entry says what was decided, the principle of the report's §0 that decided it, and what would change it.

## Begun from the template

*2026-12-03.* The repository was begun from `ernest-template` at its tag `v0.12.5`, whose files `CLAUDE.md` calls the template's are refreshed from there, as it says. The way of working is the template's; a change to it goes to the template first.

## The library from Ernest

*2026-12-03.* The library `Http` came from Ernest's repository unchanged, as it stood at Ernest's commit `7f7e225b`, the last that held it: its module, the shim its heads are read by and the shim's EUnit test, two examples, and the text of the report's Appendix G.11, which was the library's normative text. Ernest 0.12.0 shipped it among the toolchain's own libraries, and 0.13.0 drops it. The package `http` stands on 0.13.0, the floor `package.conf` names, since a manifest may not name a package whose namespace a library of the toolchain's own provides (report §11.9): no principle decided it, the report's rule did, and nothing would change it. Under `ern 0.13.0+4164329d`, with the floor still 0.12.0, the module built and its 137 cases passed once the shim was compiled beside it; 46 faulted without it, and nothing refused a form.

## The shim as the application `http`

*2026-12-03.* The Erlang module that reads a head's lines stands at `erl/http/`, the application of the package's name, tracked here with a `Makefile` of its own that compiles it into `erl/http/ebin/`. `ERL_DEPS` names it, so `make lib` builds it as it builds any application there, the tests take it by `--libs-dir erl`, and the archive carries its `.beam` in its `ebin/`, where a package's Erlang stands, since no job of Ernest's compiles a package's Erlang (report §11.9). The template's Makefile builds it unchanged. Principle 2: one way to build a program's Erlang, the template's own. What would change it: the template's answer to joagre/ernest-template#22, which carries its gap, a README and a design that say `erl/` holds submodules alone.

A submodule was rejected: seventy lines of the library's own would stand in a repository of their own and move by a pin. A target of this copy's own that compiled into a top `ebin/` was rejected: `make` would not run it, `all` being the template's, and `make release` refuses an untracked top `ebin/` where `ERL_DEPS` is empty. The module is `http_head`, renamed from `ern_http`: `ern_` is the toolchain's prefix, a package's module under it reads as the toolchain's (principle 1), and `ern unpack` refuses a package whose `.beam` a later release's toolchain names (report §11.9).

## The shim's tests in Ernest

*2026-12-03.* The shim's EUnit test goes, and its cases are the module's own, over `readFirst` and `readField`, each citing design §2: `make test` runs `ern test` and no EUnit, and a case of the module's holds the binding between the shim's terms and `Line` too. Its two assertions on the host's own `erlang:decode_packet` are held through `readFirst`, which answers HTTP/0.9 for both lines. Of the three cases that stood on Ernest's own helpers, which no package sees, `errorText`'s is written again whole. Principle 2: one runner of tests.

The two that cut a head and a chunked body over five reads paced the writer by tracing the reader, which Ernest cannot: two writes on the loopback arrive as one read, and a test cannot see that a process has taken a message. Ernest's verdict on joagre/ernest#45, agreed here, is that such a reader takes its read as a function: the private readers take `(Int) -> Either(Io.Error, Bytes)`, `Tcp.read` over the socket, and in a case a call to a process that answers one piece to each call and `Closed` once they are spent, while the exported readers stay over the socket. So the two cases are written again over pieces. A reader who knows Erlang's libraries predicts a transport passed in (principle 1). What would change it: nothing.

## The package's own words

*2026-12-03.* Each doc block's `since` named a release of Ernest's, which shipped the library, and goes; the first release writes the package's own on each exported declaration, as `docs/release.md` says, since a reader of the package's page reads a `since` as the package's version (principle 1). The citations of the report's Appendix G.11, which 0.13.0's report leaves unused, cite the design's sections, and those of Ernest's log, which this repository cannot read, go, each comment keeping what it said. The doc block's paragraph on every job's load path names the package instead, found by `package.conf` or by `ern install` (report §11.9). What would change it: nothing.

## The examples run themselves

*2026-12-03.* Each example is a server and a client of its own on the loopback, at a port the system gives, and writes what its client read to the one path `make examples` gives it, a `.txt`, since `make test` runs every program of `examples/` and needs each to end with status 0. `web_server.ern` keeps its server whole and visits it three times, the last two with the cookie the first response set. `fetch.ern` keeps its client and fetches a document its own server sends in chunks, so it shows the chunked coding written too. No principle decided it: the template's rule of examples did.

`fetch.ern` drops TLS: a certificate's file would be found from two working directories, the checkout's top under `make examples` and `examples/` for a reader, and TLS is `Tcp`'s, which one comment names. `web_server.ern` stops its server by killing its acceptor and waiting for its end before it closes the listener, since `acceptForever` on a listener that closes answers `Left(Closed)` or faults, by timing (report Appendix E.18). What would change it: a way for an example to find its data, which would bring TLS back.

## The examples run as a person runs them again

*2026-12-03.* Each example runs in two ways. With one argument, the path, it runs itself, as `make examples` runs it. With no argument, `web_server` serves on 127.0.0.1:8080 until it is stopped, for a person to visit with `curl`. With a URL and a file of certificates, `fetch` fetches the URL and prints its report, over TLS checked by `Tcp.Verified` for an `https://` URL. Running themselves had made the examples tests, but it lost what a first user of the package wants of them, a server to visit and a fetch of a real URL, and it left `Tcp.connectTls` under `Http` shown nowhere. TLS went in *The examples run themselves* because a file of certificates would have been found from two working directories. Naming the file on the command line removes that, which was what would change it. Principle 1 decided: a reader who meets an HTTP package expects to run its server and fetch over HTTPS. Ernest's session asked it on the user's word. Both ways share the code that serves, fetches and reports. The printing form shows the status, the content type and the size before a body that is not JSON fails, while the form that runs itself stays all or nothing.

## On the published Ernest 0.13.0

*2026-12-06.* Ernest 0.13.0 is published, and `ern 0.13.0` from its archive replaces the candidate `0.13.0+4164329d` under this repository's prefix. The release names `Uri.decode` `Uri.percentDecode`, answering as it did (report Appendix G.12), so the design and the module name it so. It answers joagre/ernest#46: `Tcp.acceptForever` answers as `accept` does, `Left(Closed)` on a listener that closes while it waits (report Appendix E.18). `web_server.ern` stops its server by `Tcp.closeListener` alone, its acceptor ending quietly at `Left(Io.Closed)` and logging any other failure, where it killed the acceptor and waited for its end before it closed the listener. That reverses the stop of *The examples run themselves*, whose cause the release removes, and the line of `language_feedback.md` goes. Principle 1 decided: a reader expects closing a listener to stop the server that accepts on it.

## The template's v0.13.1

*2026-12-06.* The release takes `ernest-template`'s newest tag, v0.13.1, over v0.12.5, applying v0.13.0's message first, as v0.13.1's says. The template's files are taken whole: `tools/docs.ern` reads the documents by Ernest 0.13.0's `Markdown.located`, a library's `make install` and `make uninstall` enter it into the installation of the `ern` that runs by `ern install` and take it out, and the next release's note is written by each item's build. Of the copy's own files, the README's `make doc` line ends `build/man/man3/` and it gains the library's `make install` and `make uninstall` lines, `CHANGES.md`'s opening and `docs/README.md`'s line on it say the next release's section stands first, and the known issue on how the checker reads Markdown gives way to the template's line on a table directly under a paragraph's line. The floor and the issue form's placeholder already stood at 0.13.0, and no test quotes the launcher's refusal. No principle decided it: the release's first step did.

## A version and a status read and written alike

*2026-12-06.* The release's cold reader found `parseResponse` reading `HTTP/1.1 099` as the status 99, which `renderResponse` faults on, and both writers writing a version `parseRequest` refuses, `HTTP/1.10`. A status line's version had been read as the host reads it, `HTTP/12.3` among them, and its status as any three digits, while §11 said a status line's reader refuses a status outside 100 to 999. Now a version is `HTTP/`, a digit, `.` and a digit in both first lines, as RFC 9112's grammar writes it, a status runs from 100 to 999, both readers refuse what is not so, and both writers fault on it. The other way was each writer faulting only on what its own reader refuses, a status of 99 written `099` and a response's version of two digits written as given, which keeps every rule in two forms. Principle 2 decided: one way to write a version and a status, in both directions; no status class begins with 0, and RFC 9110 calls a status below 100 invalid. What would change it: a server a first user meets that sends such a line.

## A body under a chunked head faults its writer

*2026-12-06.* The release's cold reader found a body given with a head that names `Transfer-Encoding: chunked` written raw after the head, which the far end reads as a chunk's size. Now a body that is not empty under a head whose last transfer coding is `chunked` faults the caller, as one with a status of 1xx, 204 or 304 does. The other ways were the writer framing the body as one chunk and the last, which `writeChunk`'s chunks would then follow, and a sentence saying what is written, which accepts a corrupt message silently. Principle 1 decided: a caller who gives a body expects it framed or refused.

## The template's v0.13.2

*2026-12-06.* The release takes `ernest-template`'s v0.13.2, which answers joagre/ernest-template#26, the release's cold reader's finding that a library's `make release` stopped on Ernest 0.13.0, whose `ern doc` writes the modules' listing as `_index.md`. A library's `make release` writes its pages into the stage with `ern doc`, from the committed sources, so a page an earlier `ern` left under `build/` is not carried. The Makefile and `docs/build.md` come whole, and the tag's message changes nothing in the copy's own files. No principle decided it: the release's first step did, and the fix was tried here on a clone before the tag.

## A socket's error in words

*2026-12-06.* The release's cold reader wanted a function that words a `SocketError`: both examples and both of its own programs wrote the same `match` over `errorText` and `Io.errorText`, and the README's block called the examples' without showing it. `socketErrorText` joins `errorText` in §10. Principle 5 argued against a name made of two others; principle 1 decided, since every function over a socket answers a `SocketError` and every first user words it.

## A head's framing written as it is read

*2026-12-06.* The writers wrote headers whose framing a body's reader refuses: a `Transfer-Encoding` beside a `Content-Length`, `chunked` named twice, a quoted string that does not end, two `Content-Length`s that differ or one that is no decimal number, and a request whose last transfer coding is not `chunked`. Now such headers fault the writer, and a body under headers that frame it as chunked does, the writers reading the framing as the reader does. The other way left framing written as given, a head that no reader takes. Principle 2 decided, as in *A version and a status read and written alike*: what the readers refuse, the writers fault on.

## The template's v0.13.3

*2026-12-06.* The release takes `ernest-template`'s v0.13.3, which answers joagre/ernest-template#27: where Ernest's installation needs root, `sudo make install` built the library as root in the checkout. The README's *Building* gains the template's paragraph word for word, `make` first as yourself and then `sudo env PATH="$PATH" make install`, and the Makefile comes whole. Here a `make install` after a `make` wrote no file in the checkout, its stage made and removed, which the template's sentence rests on. No principle decided it: the release's first step did.

## The release's review

*2026-12-06.* The release 0.1.0's review read `ea74046` with K, the cold reader, alone, as `docs/release.md` has a release before the program is first recommended to others; K ran on the stronger documents model once, and its round runs on the coding model, the user's word for this release, to spare the stronger model's allowance. Of its 24 findings, 14 were fixed, K2 to K15, two of K15's five points dropped; one was carried to the template, K1, which its v0.13.2 answered; seven were carried to Ernest, K17 to K23, as joagre/ernest#54 to #60; and one was dropped, K24. Of K16's four wants, one was built, `socketErrorText`, one carried to Ernest as joagre/ernest#53, one became a known issue and one was dropped.

## The template's v0.13.4

*2026-12-06.* The release takes `ernest-template`'s v0.13.4, which answers joagre/ernest-template#29: v0.13.3's paragraph on an install that needs root said the install compiles nothing again, which a library's `ern install` does in the installation, and left out `make uninstall`. The README's paragraph is replaced whole by the template's, word for word. Here `make uninstall` after an install wrote nothing in the checkout, its one command `ern uninstall http`. No principle decided it: the release's first step did.

## The release's round

*2026-12-06.* The round read what the review's fixes wrote in the README, the module's page and `examples/`, the diff from `ea74046` to `b92ab8e`, with K on the coding model. Of its 11 findings, one was a defect of the page: its sentence on an empty `POST` read as the writer's promise, and now says the program gives the `Content-Length: 0`, the writer adding none. One the template's v0.13.4 had answered, the README's "compiles nothing again"; one was Ernest's, already carried as joagre/ernest#56; and eight were wording, each fixed: the page's response to `HEAD`, `Malformed`'s list, the socket writers' errors, three phrasings, and the README's `package.conf`, the archive's pages and the run of an example by hand. No principle decided them: the review's rules did.

## The module's `since`

*2026-12-06.* The first release writes `since 0.1.0` at the end of the module's doc block alone, and each exported declaration takes the module's, as report Appendix E.0 has a declaration's `since` be its module's unless one of its own, a later one, ends its doc block. That reverses *The package's own words*, which had the first release write it on each exported declaration. A declaration that appears in a later release ends its doc block with that release's. The other way wrote the same line on some forty declarations. Principle 2 decided: when the module appeared is said once.

## A termination lost while `ern run` starts

*2026-12-06.* The release's archive, `ern install`ed into a scratch installation of Ernest 0.13.0, ran both examples in both their ways. A `kill -TERM` sent to `examples/web_server.ern` as it started was lost, and the server listened on. A program that only sleeps showed it in 4 of 14 runs when the signal came within 0.1 seconds of `ern run`, against report §8.6, which has a termination end a program as a return of `main` does. It is Ernest's, carried as joagre/ernest#63; the examples write nothing around it. Principle 1 decided the finding: an operator's stop is lost by its timing.

## Four of Ernest's verdicts agreed

*2026-12-06.* Ernest closed joagre/ernest#55, #58, #59 and #60 as decided before, and their lines go, the verdicts agreed. #55: a failed handshake keeps the host's text, since a constructor for a refused certificate would be Ernest's own sorting of a protocol's alerts, and the known issue's line stands. #58: an example over a resource that no page can give it ends in the bare name of what it declares, the one form an example's shape allows. #59: a hole takes a name or a field, the `let` that feeds it the cost of one spelling. #60: a fault in `Process.run`'s function is the process's own and is reported as any fault is. #53, #54, #56 and #57 are taken for Ernest 0.14.0, and their pointers stay until each closes.

## The template's v0.13.5

*2026-12-06.* The repository takes `ernest-template`'s v0.13.5, whose `docs/release.md`, taken whole, has a library's first release end the module's doc block alone with its `since`, as *The module's `since`* did for 0.1.0, where read literally its seventh step asked every declaration's. Nothing else changes. No principle decided it: the template's file comes whole.

## The termination's line goes

*2026-12-06.* joagre/ernest#63 is closed as decided before, and its line goes. Report §12.4, in the installed 0.13.0, already says that a signal before the runtime can take signals, in the host's first fraction of a second, may be lost or may end the program as the host ends it, and §8.6 and §11.8 point there. The line was filed after a search of the report for `SIGTERM` alone, which missed that sentence. The host itself loses it: a plain `erl -noshell` does at the same delays, its defect erlang/otp#12204. An operator signals once a program has said it is ready, as the server's "listening on" says.

## The template's v0.13.6

*2026-12-07.* The repository takes `ernest-template`'s v0.13.6, which answers joagre/ernest-template#30 and #31. `make examples` succeeds, saying so, where `examples/` holds no program. The archive and the installation carry no name that begins with a dot: of each Erlang application's `ebin/` its `.beam` files and its `.app` file alone, and of each package under `lib/` and of a `priv/` every name but those. `release` and `install` refuse a path `ERL_PRIV` names that holds such a name. The Makefile, but for its variables, and `docs/build.md` come whole, and the tag's message changes nothing in the copy's own files. Here `ERL_PRIV` is empty, and an archive built on a clone with the change committed lists the same paths as one built before it. No principle decided it: the template's files come whole.

## The template's v0.13.7

*2026-12-07.* The repository takes `ernest-template`'s v0.13.7, which answers joagre/ernest-template#32: an application's `make install` copies the documents by `cp`, file by file, so that under `sudo` they are root's, and a document that does not copy fails the install. The Makefile, but for its variables, and `docs/build.md` come whole, and the tag's message changes nothing in the copy's own files. Here, a library, nothing that runs changes: the line stands in an application's `install` alone. No principle decided it: the template's files come whole.

## The template's v0.13.8 to v0.13.11

*2026-12-09.* The repository takes `ernest-template`'s v0.13.8 to v0.13.11, in their order. `CLAUDE.md`, but for its title and the sentence under it, `docs/agents.md` and `docs/release.md` come whole: a new file is made known with `git add -N` before `make test`, a patch runs a reader only where it changed what the reader reads, a build's brief carries its family's known issues, and a release reads every known issue against the code. As v0.13.10's message asks, with v0.13.11's wording, which names `docs/release.md`'s steps by their titles, `docs/known_issues.md` takes the template's two opening paragraphs under its title, and its lines stand under headings by what meets them: the `Set-Cookie` writer under *Lists and cookies*, design §7, where `cookies` stands; the parse count under *A head read from a socket*, §8, since the item that next changes `readHead` carries it; the checker's table under the template's *The repository's own tests and tools*. No two lines say one thing. No principle decided it: the template's files come whole.

## The template's v0.13.12

*2026-12-09.* The repository takes `ernest-template`'s v0.13.12, on its commit 5ce91c0: `docs/README.md`, the copy's own, takes the template's line for `known_issues.md` word for word, as the tag's message asks of a copy that has the old line: a line stands under its family's heading until it leaves by its kind, where it said until the user takes one up, which v0.13.10's rules left stale. `CLAUDE.md`'s *becomes an item when the user takes it up* stands, since a corner a user must build on purpose to meet still waits for the user. No principle decided it: the list says what the file says.

## The template's v0.13.13

*2026-12-09.* The repository takes `ernest-template`'s v0.13.13, whose `docs/release.md`, taken whole, has a release close, once its tag is pushed, each open issue of this repository's tracker that it answers, with a comment naming the release and the design's section where the answer is read. Nothing else changes. No principle decided it: the template's file comes whole.

## On Ernest 0.14.0

*2026-12-13.* Ernest 0.14.0 is published, and `ern 0.14.0` from its archive replaces 0.13.0 under this repository's prefix. `package.conf`'s `ernest` rises to it, as the template's v0.14.0 has it, which answers this repository's issue #1 with Ernest's comment on it and Ernest's note. Of that list one change meets the code: `Optional` is `Option`, and `Either.fromOptional` is `Either.fromOption`. The module, its doc examples, both examples and the design's signatures rename it, and `ern format` lays out again the lines the shorter name moved. Nothing else on the list meets it. No case calls `Test.until` or leans on a server another case started, no code calls `Regex.replace` or restarts a process, and no function stands in place of `Uri.parseQuery`, `Process.runEach`, `Option.forEach` or `Either.forEach`. The 154 cases pass unchanged.

The issue asked the tree to be written with 0.14.0's three new forms, and none finds a place. No type here is abstract, so none takes `derives equality`, and no type is one with no value. By Ernest's bar for an alias, a compound type written whole at site after site, two candidates stand. `Either(SocketError, #(Bytes, Bytes))` is written at six signatures, and `Either(Error, Option(Heading(a)))` at three. Principle 3 decided against both: a name for either would hide from the signature the `Either` a reader reads for failure. An alias of `#(Bytes, Bytes)` alone only shortens, which principle 2 keeps out.

`ern install` of the archive now writes the module's manual page into the installation's `share/man/man3/`, where `man Ernest.Http` finds it, and `make install` from a checkout does the same; `ern uninstall http` removes the page. Both were tried on a scratch installation of 0.14.0. The README says so, where it said that no page stands where `man` looks, and points a first reader at `man Ernest.Http`.

## The template's v0.13.14 to v0.14.0

*2026-12-13.* The repository takes `ernest-template`'s v0.13.14, v0.13.15 and v0.14.0, in their order. `CLAUDE.md`, but for its title and the sentence under it, `docs/agents.md`, `docs/build.md`, `docs/full_review.md`, `tools/docs.ern` and the Makefile, but for its variables, come whole, and `docs/writing.md` comes new: a commit's message opens with a line of at most 70 characters, a run is waited on by its end, a document is written by `docs/writing.md`, and the checker builds on 0.14.0 and holds a first reader's sentences to 35 words. v0.13.15's README title, the name a user writes, already stood: `# Http`, its first sentence and its license's line. As v0.14.0's message asks, `package.conf` and the defect form's placeholder name 0.14.0, `docs/README.md` gains the line for `docs/writing.md`, the README's *Building* takes the template's sentences on an earlier `ern` and its library's install lines, and the known issue on a table under a paragraph names a first reader's sentence too.

The new check listed 10 sentences of the README and 28 of the module's doc blocks. Each was cut at its own joints by `docs/writing.md`, and every rule it stated stands: the README's paragraphs that were the template's take its new words whole, and the doc blocks say what they said. A list of parallel items became a bullet list in four functions' docs, `renderResponse`'s, `renderRequest`'s, `writeRequest`'s and `writeResponse`'s. `Malformed`'s doc became short sentences instead, since `ern doc` writes a constructor's list outside the constructor's item, now a line of `docs/language_feedback.md`. No principle decided it: the template's files come whole.

## Four lines answered by Ernest 0.14.0

*2026-12-13.* Ernest 0.14.0 closes joagre/ernest#53, #54, #56 and #57, and their lines go. #53: `Uri.parseQuery` reads a query's pairs, and nothing here was written in its place. #54: `connectTls` answers `Left(Closed)` for a handshake the far end closes before it is done, and a certificate the check refuses answers as before. #56: `ern install` writes a package's manual pages, as *On Ernest 0.14.0* says. #57: a module found nowhere is refused once. Its help naming a package was not taken, and the verdict is agreed: no near name exists for the help to name, and the remedy differs by whether the program has a `package.conf`.

## The release 0.2.0's review

*2026-12-13.* The review read `0237fd8` with K, the cold reader, alone, as `docs/release.md` has a release before the program is first recommended to others, on the stronger documents model once, the user's word. Of its 24 findings, 13 were fixed. Three went to the template whole, K9 to K11, with four of K15's sentences, as joagre/ernest-template#37. Four went to Ernest, K7, K19, K21 and K22, as joagre/ernest#75 to #78. Four were dropped.

K2: `examples/fetch.ern` and the page's example under `readResponse` read again past each response of status 1xx, as the page says a client does. The readers still answer a 1xx head, since a client that sent `Expect: 100-continue` reads its `100`. K3: §8 says that a `Left` answers none of the bytes the read took, so the connection serves no further read. A reader that kept them for the next read would be a mechanism where the narrower promise holds. K5: §1 says that the library keeps no connection and reads no `Connection` header. K13: §5 and §9 write "exceeds" or "past" for a limit, where "pass" read as "meet". Principle 1 decided the three: a reader predicts what the design did not say.

K4: `writeChunk` says that chunks answer only a request of HTTP/1.1 or later. That no writer writes a body that runs to the close is a line of `known_issues.md`, met only by a server that streams to an HTTP/1.0 client. K12: `fetch` words a `Json.Error` by its own `jsonErrorText`, which stands in for the function #77 asks for. K8: the README says where `http_head`'s source stands, and carrying it in the archive was dropped. Dropped too: K1, since the release sets `VERSION`; K18, since the person names the files the by-hand route writes; K20 and K23, decided by Ernest as #55 and #59, their verdicts agreed.

## The release 0.2.0's round

*2026-12-13.* K read again what the review's fixes wrote, `0237fd8` to `b68da92`, on the coding model, and found eleven points. All were fixed. R1, a defect: the example that reads past each 1xx response gave each read its whole milliseconds, so a server sending `100 Continue` once a second held the client without end, against §8's bound. The example now reads the series by one deadline, each read given what is left of it. That needs what a reader given `ms` below 1 does, on which §8 was silent: it reads nothing from the socket and answers only what `carried` holds whole, as the code did. R2: "at the first byte past" the limit was wrong, since a line's ending counts, so §5 and §9 say a line or a body is refused as soon as its bytes cannot fit. R4: `fetch` words `Json.UnexpectedSequence` by what Json's page says it is. R5 to R10 and R3, R11: sentences of the page, §1, the README and the examples' comments. The writers now say that a `Socket(Timeout)` does not undo a write, from `Tcp.write`'s page. A sentence of `renderRequest` that changed nothing went. K's two points of Ernest's are what Json's and Uri's pages say, and carry no line.

## The template's v0.14.1

*2026-12-13.* The template's v0.14.1 answers joagre/ernest-template#37, which this release's review filed. Its Makefile and `docs/build.md` are taken whole, the README takes five of its sentences and drops its paragraph on how `make test` reads the project's history, and `assets/README.md` its sentence. The archive and the installation leave out `assets/social.png`.

## The template's v0.14.2

*2026-12-13.* The template's v0.14.2 answers three issues from the other copies' cold readers, joagre/ernest-template#38 to #40. Its Makefile and `docs/build.md` are taken whole, the Makefile's variables kept. The README takes its sentences in *Building* and *The documents*: Ernest's release and git said in two sentences, the sentence on an `ern` reached by its name gone, `make test`'s line saying what a user runs it for, `make release`'s line saying it runs `make test` first, and `make clean`'s sentence split. The README has no `make run` line, being a library's, and its sentence on `test/` keeps "program", as it wrote. Taken after 0.2.0's release, at the user's word, so the next release's first step finds it done.

## The template's v0.14.3

*2026-12-13.* The template's v0.14.3 answers joagre/ernest-template#41, which Http 0.2.0 showed too: the round's fixes, `ba13d5d`, reached the tag with no reader having read them. `docs/release.md` is taken whole. Its round now runs after the note and the release's commit, reads the note beside what K reads, and is followed by a second round over the first round's fixes alone. A third round runs only on the user's word, and the tag stands on the commit of the last round's fixes. Http's next release follows it.

## The template's v0.14.4

*2026-12-15.* The template's v0.14.4 takes Ernest's rule for a patch into `docs/release.md`'s *The readers*: K reads only the diff of what it reads since the last release's tag, and C, where it runs, only each part of its area where the patch added a process, a protocol or a table of state. The file is taken whole, the copy having added no step to it.

## The template's v0.14.5

*2026-12-19.* The template's v0.14.5 answers joagre/ernest-template#43, from ernest-httpd's cold reader. In a checkout, `make install` refuses where git does not answer, before it installs anything. It had left out documents and exited 0, and a library's install would have staged no `src/`. `make test` and `make release` refuse first where `tools/` or `.git` does not stand, as in GitHub's source download, and `make release` refuses first where `sha256sum` is not found. The Makefile's comments and `docs/build.md` no longer say that `make release` runs `make doc`. The Makefile is taken with its variables kept, and `docs/build.md` whole. The README's *Building* takes the template's sentence on what needs git in a checkout. Taken before the next release, at the user's word, as v0.14.2 was.

## The template's v0.14.6

*2026-12-20.* The template's v0.14.6 answers joagre/ernest-template#45 and #46, which came of joagre/ernest#97. A checkout linked under a dependent's `lib/` built and then faulted at its first call into its Erlang, since §11.9 loads a package's `ebin/` from its top and a checkout kept its Erlang under `erl/`. `make lib` now lays `http_head` out in `ebin/` at the top, `make clean` removes it, and `.gitignore` names `/ebin/` and `/priv/`. The Makefile is taken with its variables kept, and `docs/build.md` and `docs/release.md` whole. Design §2 and the README say where `make lib` lays `http_head` out, and the README says what `make clean` removes. The README's paragraph on a NIF does not apply, since `ERL_PRIV` is empty. Taken before the next release, at the user's word.

## The template's v0.14.7

*2026-12-20.* The template's v0.14.7 changes only its README's rule for a library whose NIF's C builds on one processor alone, which now names that processor in a sentence of its own. None of the template's files that a copy takes changes, and Http carries no NIF, so nothing here changes. The entry names the tag, as the release's first step asks.

## The template's v0.14.8

*2026-12-20.* The template's v0.14.8 answers joagre/ernest-template#47 to #53, from ernest-libsodium's full review. Http 0.2.0's `ebin/http_head.beam` names this checkout's path in its compile information, as every archive with an `erl/` did. `make lib` now builds each Erlang application with `ERL_COMPILER_OPTIONS` set to `deterministic`, and `make release` refuses a file of its `ebin/` or `priv/` that names the checkout. Http's session checked the change before it was built: `http_head` compiled so names no path. `CLAUDE.md`, the Makefile with its variables kept, `tools/docs.ern`, `docs/build.md`, `docs/release.md` and `docs/full_review.md` are taken whole. `docs/README.md` takes the template's lines, and `docs/known_issues.md` its family "What `make release` carries". The README's *Building* takes the sentence on an older `ern`, but not the clause that `make release` needs `strip` where `ERL_PRIV` names anything: Http's is empty, and the README names it nowhere. `erl/http/ebin/` is built again, so that the next release passes in this checkout too. Taken before the next release, at the user's word.

## The template's v0.14.9

*2026-12-20.* The template's v0.14.9 answers joagre/ernest-template#54, from Ernest's session: where ernest-lang.org holds a program's module pages, the README says where they stand, in one sentence after its opening paragraph, naming no version. `docs/release.md` is taken whole, the copy having added no step to it. The site holds Http's, `ernest-lang.org/projects/ernest-http/` naming 0.2.0 and linking the module's page, so the README gains the sentence. Taken before the next release, at the user's word.

## The template's v0.15.0

*2026-12-20.* The template's v0.15.0 raises its floor to Ernest 0.15.0, with joagre/ernest-template#44. `make lib` runs no `mkdir -p lib`, since `ern unpack` makes it, and a library's `make install` from a checkout stages `LICENSE` and `THIRD_PARTY_LICENSES`, which 0.15.0's `ern install` copies with the package. The Makefile is taken with its variables kept, and `docs/build.md` whole. `package.conf`'s `ernest` and the defect form's placeholder rise to 0.15.0, as *On Ernest 0.15.0* says. Taken at the user's word, with the rise.

## On Ernest 0.15.0

*2026-12-20.* Ernest 0.15.0 is published, and `ern 0.15.0` from its archive, its checksum checked, replaces 0.14.0 under this repository's prefix. Http rises to it at the user's word, before any release needs it: Ernest's session built 0.2.0 with it, and each later tag of the template is for it, so the next release's first step would have raised the floor. Built again from clean, every module compiles and the 155 cases pass unchanged. Of 0.15.0's notes, none refuses the code: no local `fn` takes its parameter's type from its uses alone, the one `Address.call`, in a case's `paced`, calls a process it spawned, and `tools/docs.ern`'s `Os.run` reads only the status and the output. `examples/fetch.ern` words a `Json.Error` by `Json.errorText`, and its `jsonErrorText` and `byteText`, which stood in for #77, go. The README's manifest for a dependent names 0.15.0. `Tcp.readLine` is not taken: `readHead` reads a head through `http_head` over the host's `decode_packet`, as design §2 has it, and a line reader does not stand in for that.

The lines of `CHANGES.md` that the template's v0.14.6 and v0.14.8 called for, a checkout linked under a dependent's `lib/` and the archive's beam naming no path, and v0.14.5's on `make install` from a checkout, were not written in those commits, and are written here.

## Five lines answered by Ernest 0.14.1 and 0.15.0

*2026-12-20.* Rising past 0.14.0 takes 0.14.1's answers too, and the five lines of `language_feedback.md` go. joagre/ernest#74: `ern doc` writes a constructor's doc block whole within its item. #75: a package's page says `Since http 0.1.0.`. #76: the refusal of a module found nowhere names `--package-dir` only where it finds the module. #78: `ern install` names the release a package was written for. #77: `Json.errorText` words a `Json.Error`, and `examples/fetch.ern` takes it, as *On Ernest 0.15.0* says.

## The template's v0.15.1

*2026-12-20.* The template's v0.15.1 mends v0.14.8's map for a copy whose Erlang make includes its dependency files: under `ERL_COMPILER_OPTIONS=deterministic`, `erlc -MMD` wrote each include file by its bare name, and such a make failed at its second run. `make lib` now gives each application's make `CC` alone, and `make release` strips each `.beam` of the stage's `ebin/` by `beam_lib:strip_files`, keeping the loader's chunks and the module's attributes. The checkout's beam keeps its debug information and names the checkout again; the archive's names no path. Http's session checked it before the tag, in a scratch clone on Ernest 0.15.0: `make test` and `make release` passed, and a dependent built from the archive called `Http.parseRequest`, which reaches `http_head`. The Makefile is taken with its variables kept, and `docs/build.md` whole. A beam built before no longer stops a release, so the next one needs no fresh clone. Taken at the user's word.

## The release 0.3.0's review

*2026-12-20.* The review read `86ebf36` with K, the cold reader, alone, as `docs/release.md` has a release before the program is first recommended to others. At the user's word it was scoped as a patch, though the release is 0.3.0, since the floor rises to Ernest 0.15.0. So K read `git diff v0.2.0 86ebf36 -- README.md examples/`, the module's page unchanged, and tried each changed claim on `ern 0.15.0`. Every main claim held, among them a dependent's run over a checkout linked as `lib/http`, which faults before `make lib` and runs after it. Of its 14 findings, 4 were fixed, 5 carried to the template as joagre/ernest-template#55, 4 carried to Ernest as joagre/ernest#106 to #109, and 1 dropped. No line of `known_issues.md` stands over code the release changed.

K2: the README says how a dependent links a checkout, by `lib/http` and an entry at the checkout's `VERSION` with no `url` and no `sha256`, as report §11.9 has it. K6: the clause "before the top `ebin/`" goes, since nothing a user does turns on it. K7: the README names `make -C erl/http clean`. K10: `fetch` called a body with a repeated member "not JSON", which RFC 8259 calls JSON, so its failure reads "cannot read the body as JSON". Principle 1 decided the four. K1, K3, K4, K5 and K8 stand against the template's words or Makefile. K9 was dropped: the sentence on `test/` is the template's, and "where it exists" covers a library with none.

## The release 0.3.0's round

*2026-12-20.* K read again what the review's fixes and the note wrote, `86ebf36` to `6764872`, on the coding model, and found eight points and one of Ernest's. All eight were fixed. R1, a defect: `fetch`'s comments named only a body `Json.parse` cannot read, where a body that is not UTF-8 text fails first, so each names both. R2: the note's line on `make install` named the README for a refusal and a `LICENSE` it does not say, and now says what the README does. R3 and R4: the README says that only `ern unpack` reads `url` and `sha256`, that the dependent's build writes into the checkout's `build/`, and what the dependent meets before `make lib` and after the checkout's `make clean`. R5 to R8: sentences of the note, the archive's beam among them, which names no place where it is read and so stands in what the release is.

E1: for a checkout linked at another version than its entry's, `ern build` points to `ern unpack`, which then asks for an archive and a digest the link's entry lacks. Both follow report §11.9, so it went to Ernest as feedback, joagre/ernest#110.

A second round read only what the first round's fixes wrote, `6764872` to `96254da`, and found nothing they claim false. S1: the note had lost that `make install` from a checkout installs `LICENSE`, which 0.2.0's did not, so the README's line says so and the note points there. S2 to S7: the note's pointer for `fetch` is its `bodyShape`, and the README's paragraph on a linked checkout says that the entry needs no `url` and no `sha256`, which call of `Http` faults before `make lib`, and what a build after the checkout's `make clean` meets. S8 was dropped, since the one change to the module since 0.2.0 is a comment. Its Ernest point is #110's. The session read back what the second round fixed, and the tag stands on that commit.

## The module's page linked from the README

*2026-12-20.* The README's sentence after its opening paragraph links the module's own page on the site, `ernest-lang.org/projects/ernest-http/http.html`, "for the release it names", where it linked the project's index. The template's `main` writes it so for a program of one module, untagged as yet, and ernest-matrix and the other copies already do. Taken ahead of the tag at the user's word, so the README points a first reader at the page as the others do. The site names 0.2.0 until Ernest's session deploys 0.3.0, which the clause covers.

## Ernest and the template move to ernest-language

*2026-12-20.* Ernest and `ernest-template` moved to the GitHub organization `ernest-language`, their issues, releases and tags with them, and GitHub redirects the old addresses. This repository stays under `joagre`. The README's link to the template and the five pointers of `language_feedback.md` to Ernest's open issues name the new home. The log keeps the addresses it wrote, since they record where each issue and tag stood when it was filed or taken, and the old addresses still resolve.

## The template's v0.15.2 to v0.16.0

*2026-12-23.* The repository takes `ernest-template`'s v0.15.2, v0.15.3 and v0.16.0, in their order. v0.15.2 waited for the next tag, as the user decided on 2026-12-20, so that the README's sentences it rewrites are rewritten once. The Makefile, its variables kept, `tools/docs.ern`, `docs/build.md` and `docs/release.md` come whole. `make test` and `make release` refuse first where git does not answer, and `make test` checks the layout by `ern format --check` alone. `make test`'s dependent now runs too, loading `http_head` through `lib/http`, and `tools/docs.ern` reads a module's `//!` block.

The README's *Building* takes the template's first two paragraphs and the table's lines for `make lib`, `make format` and `make clean`. It also takes a library's install line, naming its license notices, and the sentences on `man -M`. Its `make test` line and *The documents* leave `test/` out, as v0.15.3's step 2 has it, since Http has none. The module's page is named under `/packages/`. The link to the template and the sentence on the module's page already stood. `package.conf`, the README's manifest and the defect form's placeholder name 0.16.0.

`docs/known_issues.md` takes v0.16.0's two lines under *The repository's own tests and tools*: the checker reads every module, and `ERL_DEPS` names `http`, so the dependent names `http_head` in a string. It leaves out v0.15.3's *A run by hand*. Http's one Erlang application, its own, has no `priv/` and looks for none, so the line is true of nothing here. The template's session agreed that a copy takes such a line only where it is true of it, and takes it back once an application of its own finds a `priv/` by name. No principle decided it: the template's files come whole.

## On Ernest 0.16.0

*2026-12-23.* Ernest 0.16.0 is published, and `ern 0.16.0` from its archive, its checksum checked, replaces 0.15.0 under this repository's prefix. Http rises to it at the user's word, which Ernest's session brought: 0.16.0 refuses Http 0.3.0, whose module doc block is a `///` block with headings of level two, and ernest-httpd takes Http's release on it next. The doc block is written `//!`, and `make format` lays out two doc examples again, `writeChunk`'s and `writeBody`'s, as `ern test` reads them. Nothing else changes: no name is one of the four words reserved again, and one module needs no `use`.

Built again from clean, the module's 155 cases pass, both examples run, and the dependent builds and runs. The README's fault for a call before `make lib` reads the same on 0.16.0. No document quotes the words 0.16.0 changes in `Io.errorText` and `Json.errorText`, but 0.3.0's note, which stands as released.

## Five lines answered by Ernest 0.16.0

*2026-12-23.* Ernest 0.16.0 closes ernest-language/ernest#106 to #110, and the five lines of `language_feedback.md` go, each verdict checked on the installation. #106: under a manifest written for 0.17.0, `ern format` refuses in the floor's words. #107: `ern format --check` says a module is not in the layout, and how to lay it out, on standard error. #108: `Json.errorText` quotes ``unexpected `1e999` `` as the text writes it, and `'<'` as `Io.show` writes a `Char`. #109: the guide's §9.6 says how a checkout stands in for a package. #110: a link at another version is refused with `change the entry to 0.3.0 to build the link`.

## The known issues read for 0.4.0

*2026-12-23.* At the user's word, every line of `known_issues.md` was read against the code at `bab0b49`. Two go, true of nothing here, as the template's session agreed of *A run by hand*. A port program under `priv/` is carried with its debug information, but Http has no `priv/` and `ERL_PRIV` is empty. A `CC` given on make's command line reaches the Erlang application's make, but `erl/http` compiles no C. Each comes back if Http gains a `priv/` or C.

Seven stand. The `Set-Cookie` writer stays, since a header's value already refuses a carriage return, a line feed and U+0000, and a writer would need a type of RFC 6265's attributes that a server's own id does not: principle 5 decided it. The parse count stays, since counting would open the header lines' parser to the tests alone. A response that runs to the close stays, met only by a server streaming to an HTTP/1.0 client. The four lines of the template's tools stand until the template mends them, and its session was told.

The reading of 0.16.0's notes found `examples/fetch.ern`'s comment on `connectTls` quoting `ca.pem: NotFound`. A run on 0.16.0 answers `ca.pem: no such file or directory`, and the comment quotes that.

## The release 0.4.0's review

*2026-12-23.* The review read `bab0b49` with K, the cold reader, alone, as `docs/release.md` has a release before the program is first recommended to others, scoped as a patch at the user's word. K read `git diff v0.3.0 bab0b49 -- README.md examples/`, in which only the README changed, and the module's page against 0.3.0's, which differs in two examples' layout. It tried each changed claim on `ern 0.16.0`, in a scratch installation, and each main claim held. Of its 9 findings, 6 were carried to the template as ernest-language/ernest-template#60, 1 to Ernest as ernest-language/ernest#120, and 2 dropped. None was fixed here, since every line K faulted is the template's. C did not run.

K1, a defect: `sudo make install` leaves the checkout's top `ebin/` to root, since `make lib` lays it out again at every build, and the next `make` as yourself fails. It is the template's Makefile, and 0.3.0 had it too. K3 to K7 stand against the template's words or Makefile: `make format` in an unpacked archive, the sentence on an older `ern`, "for the release it names", the table said twice, and "the layout". K2 was dropped, since Ernest's session decided the release keeps `/packages/`. K8 was dropped, since the template's words fit a copy with packages and harm nothing here. K9: `Option.toEither` has no help, though report §11.5 helps the mirror case.

## The template's v0.16.1

*2026-12-23.* The template's v0.16.1 answers ernest-language/ernest-template#60, from this release's review. `make lib` writes the top `ebin/` and `priv/` only where they change, so `sudo make install` after `make` leaves the checkout's files the user's. A second `make` here leaves `ebin/` and its `.beam` untouched, the same inode and time. `make format` names `tools` only where it stands, so it works in an unpacked archive.

The Makefile, its variables kept, `docs/build.md` and `docs/release.md` come whole. The README takes *Building*'s first two paragraphs, its last paragraph with Http's `ebin/` and `erl/http/` kept, the table's `make test` line without `test/`, and the module page's sentence again from step 2. No file of this checkout is root's, so nothing needed mending. The rule that a copy takes a known issue only where it is true of it was applied already, as *The known issues read for 0.4.0* says. Taken at the user's word, with the release.

## The release 0.4.0's round

*2026-12-23.* K read again what no reader had read, `bab0b49` to `a4adf0c`: the README's lines from the template's v0.16.1, `fetch`'s comment and the release's note. It ran on the coding model, as 0.3.0's round did. Each claim held when tried, the `sudo` fix under `fakeroot` and `make format` in the unpacked archive among them. It found two defects and eight points of clarity. Four were fixed, three carried to the template as ernest-language/ernest-template#61, and three dropped.

R2: the note's line on `make format` in the archive pointed to *Building*, which says nothing of the archive, and now points to the table's line, which is not marked "in a checkout". C5 to C7: the note says that Http's doc comments changed, names Ernest's `CHANGES.md` in its installation, gives the README's `sudo env PATH="$PATH"` and says where the mend runs. C1 to C3 stand against v0.16.1's paragraph on an older `ern`. R1, the page's 404, was dropped as K2 was. C4 was dropped, since it read the local page where the sentence means the site's, and C8 since K read it once the table was found.

A second round read only what the first round's fixes wrote, `a4adf0c` to `617bce3`, and found no claim of the note false. S1: the note sent a program's move to `ern 0.16.0` to *Building*, which speaks of building Http, and now sends it to *Installing*, whose manifest names 0.16.0. S2 to S5: the note says that `make clean` is where a checkout left to root shows it, names the 0.16.0 section of Ernest's notes, names the two examples laid out anew, and points the archive's `make format` to *Building*. The session read back each line it fixed.

## The template's v0.16.2

*2026-12-23.* The template's v0.16.2 answers ernest-language/ernest-template#61, from this release's round. The README takes *Building*'s first two paragraphs. Each sentence of the paragraph on an older `ern` now names an older `ern`. One from 0.14.0 on stops `make lib` at `ern unpack`, one from 0.11.0 to 0.13.0 passes it, and `make format` under one before 0.16.0 fails where a module does not parse. The sentence on a later release goes back to the first paragraph. Each matches what the round measured with 0.12.0 to 0.15.0, and the session read the paragraphs back. Nothing else changes for a copy. Taken at the user's word, with the release.

## The template's v0.16.3 and v0.16.4

*2026-12-25.* The repository takes `ernest-template`'s v0.16.3 and v0.16.4, in their order. v0.16.3 answers the template's issues #62 to #65, from the release reviews of ernest-httpd, ernest-epx, ernest-libsodium and ernest-matrix. The Makefile, its variables kept, `docs/build.md` and `docs/release.md` come whole. The Makefile's comment over `test` and a sentence of `docs/build.md` name 0.16.0's refusal of the dependent's run beside its old reason. `docs/release.md`'s step 2 writes the sentence on a program's pages anew. Nothing that runs changes.

The README's *Building* takes the template's first paragraph and its three paragraphs after the table: an older `ern` stops each target that builds, `make format` under an `ern` before 0.16.0, and `VERSION` between releases. It also takes the table's `make release` line. The first paragraph leaves out the sentence on cloning with `--recursive`, since Http has no submodule and `erl/http/` is tracked here. *The documents* takes the sentence on `CHANGES.md`, saying "a program that uses the release before" for "a program or an operator", since a library has no operator. The module page's sentence is written again from `docs/release.md`'s step 2. The opening's "and `make doc` writes under `build/doc/`" goes, since that sentence now says it. Step 4's paragraph on a NIF and the known issue on a run by hand are not Http's.

v0.16.4 reads the template's known issues against Ernest's tracker and Ernest 0.16.1's answers. The line on an Erlang module whose name holds a line feed or a carriage return goes, since OTP's compiler refuses such a name. The line on a table directly under a paragraph's line is taken again, bound to `ern` 0.16.0, since 0.16.1's `Markdown` begins the table as GitHub does (ernest-language/ernest#145). The floor stays 0.16.0. No principle decided it: the template's files come whole.

## Ernest 0.16.1 answers #120

*2026-12-25.* Ernest 0.16.1 is published, and `ern 0.16.1` from its archive, its checksum checked, replaces 0.16.0 under this repository's prefix. It closes ernest-language/ernest#120: `Option.toEither(Some(1), "none")` is refused with ``help: the conversion from Option to Either is `Either.fromOption` ``, the line the issue asked for. The line of `language_feedback.md` goes, and the file with it, since it stands from its first line, as the template's own did.

Built again from clean, the module's 155 cases pass on 0.16.1, both examples run, and the dependent builds and runs. No document quotes a text 0.16.1 changes: a fault's line, `Json.RepeatedMember`'s position, a name too long, or a TLS file's refusal. The floor stays 0.16.0, the least release Http builds with, as the template's v0.16.4 keeps it, so the known issue on a table under a paragraph's line stands.

## The template's v0.16.5 to v0.16.7

*2026-12-26.* The repository takes `ernest-template`'s v0.16.5, v0.16.6 and v0.16.7, in their order. `CLAUDE.md`, but for its title and the sentence under it, `docs/full_review.md`, `docs/writing.md`, `tools/docs.ern` and the Makefile, but for its variables, come whole. No principle decided it: the template's files come whole.

v0.16.5 answers the template's issues #66 and #67, from Ernest's session. The session makes each edit that adds no function and no test. A question stops the work until the user answers. A hole that someone could use against a release stays out of the repository until the release that carries its fix. A first reader's sentence is read again past 35 words, and `tools/docs.ern` fails one past 45. No page here changes for it, since each already holds 35.

The tag also mends `make release`, whose search for the checkout's path has read compressed modules, and so found nothing in them, since the template's v0.15.1. The releases 0.3.0 and 0.4.0 were made with that search. The one module of each published archive, read through `gzip`, names no path of a checkout. `make release` ran whole on a clone with this change.

The known issue on a table takes the new measure. The one on a checkout at a short path takes the template's words with an example of Http's own. The template's `/src` stands in a NIF, and Http has none, but `/http` stands in `http_head.beam` as `make release` builds it now, by its source's name, `erl/http/src/http_head.erl` from `src/` on, and the search finds it there. The known issue on a run by hand is still not Http's.

v0.16.6 words two sentences of the README to hold in every copy. *The documents* takes the one on `CHANGES.md`, in place of the wording for a library that v0.16.3 was given here. *Building* leaves out the one on cloning with `--recursive`, as before, since Http has no submodule. v0.16.7 changes one line of `docs/full_review.md`.

## The template's v0.16.8

*2026-12-27.* The repository takes `ernest-template`'s v0.16.8, which answers the template's issue #68, from Ernest's full review. `CLAUDE.md`, but for its title and the sentence under it, `docs/full_review.md` and `docs/release.md` come whole. Http adds no reader and no step to them. The tag changes rules of the review pages alone, and nothing that runs. No principle decided it: the template's files come whole.

S, the security reader, now runs at a release too, from the first one recommended to others, where the program takes input from another party. Http does: a server or a client reads what its peer sends. Each release so far was made before that first one, so its review ran K, the cold reader, alone. No S and no C has read Http in this repository. The first release recommended to others therefore runs both, each over its whole area.

## The template's v0.16.9

*2026-12-27.* The repository takes `ernest-template`'s v0.16.9, which answers the template's issue #69, from ernest-libsodium and ernest-httpd. `docs/release.md` comes whole, and nothing else changes. At a release C and S now each read what changed since the commit that the last reader of its kind read, which the release's log entry names. No principle decided it: the template's file comes whole.

The tag asks a copy to find in its log the commit that its last C read and the one its last S read. Http has neither, since each release's review ran K alone (*The template's v0.16.8*). So the first C and the first S each read their whole area, as that entry says.

## On Ernest 0.17.0

*2026-12-27.* Ernest 0.17.1 is published, a patch of 0.17.0 for how its archive is made. Http rises to Ernest 0.17.0, the least release it is written for, since the patch changes nothing that a package meets. A node of 0.16 and one of 0.17 do not connect, and a risen floor makes the next release a minor, 0.5.0. It is built with the one installation of 0.17.1 that every project shares, from the published archive, its checksum checked, in place of a prefix of this repository's own.

One thing of Http's changed its meaning and still built. `examples/fetch.ern` found an unreadable file of certificates by an `Io.Other` whose text begins with the file's name, and 0.17.0 answers `Io.BadFile` there with the same text (report Appendix E.18). The example matches `BadFile` and looks into no text, and its line for a missing file and for one with no certificate reads as before.

`Uri.parseAuthority` and `Uri.parse` now refuse more than a port after an IPv6 address (report Appendix G.12), so `target` answers `None` for `[::1]8080`. The design needs no word for it, since §6 has `target` answer `None` for a target of no form. `make format` changes no module of Http's. Built again from clean, `make test` passes, and both examples run.

## The template's v0.17.0

*2026-12-27.* The repository takes `ernest-template`'s v0.17.0, which raises its floor to Ernest 0.17.0 and holds the fixes of the template's full review. `docs/agents.md`, `docs/build.md`, `docs/release.md`, `docs/writing.md`, `tools/docs.ern` and the Makefile, but for its variables, come whole. `CLAUDE.md` and `docs/full_review.md` did not change. No principle decided it: the template's files come whole.

In Http's own files, `.gitignore`, the README, `docs/README.md` and the first paragraph of `CHANGES.md` take the tag's lines. The README says besides that an entry for a linked checkout leaves out the `-dev` of its `VERSION`, since no entry holds one (report §11.9). `erl/http/Makefile` compiles only what is newer and has a clean already. `VERSION` takes `-dev` first in the commit after 0.5.0's tag, since an `ern` of 0.16 refuses it.

Two known issues of `tools/docs.ern` go. The floor is past the `Markdown` that read a table as a paragraph's text, and the checker now reads doc blocks by `Code.docBlocks`. Two come, each tried or read here. In a checkout whose path holds a `'`, `make test` and `make format` stop with a syntax error of the shell. `make format` under an old `ern` replaces the README's paragraph on it. The template's words on a `PREFIX`, on C under `erl/` and on a `priv/` found by name are not Http's, which takes no `PREFIX` and has neither.

The archives of Http up to 0.4.0 name the user who made them as the owner of every file, so a tree that root unpacked by hand with `tar` could be another user's to change. `make release` now gives every file to root, and the note of 0.5.0 says what to do.

## The full review of `50a877b`

*2026-12-27.* The first full review of Http read `50a877b` on Ernest 0.17.1, at the user's word: K on the documents' model, and C, D and S on the coding model at the stronger effort. C and S each read their whole area, so a later release reads from this commit. They handed in 88 findings, K 16, C 27, D 27 and S 18, many of them one thing found twice. The entries that follow say what each group of them became.

## A head read in Ernest alone, and its headers counted

*2026-12-27.* S1: `Limits` counted a head's bytes and not its headers, so 65,536 bytes let in 21,800 of them, and 200 such heads took a program to 1.6 GB, where the same bytes in eight headers took 0.1 GB. `Limits` gains `headerCount`, 100 in `defaultLimits`, which is Apache's default too. The other way was to charge each header 32 bytes more against `headers`, as HTTP/2 counts them. No program would then change, but a limit of 65,536 bytes would mean something else, and a large limit would still let in a great many. Principle 1 decided: a limit means what it says. The user decided it.

C24: the host's `erlang:decode_packet/3` read each line, and `Http` read most of it again to refuse what the host reads otherwise. The head is now read in Ernest alone, by one reader for bytes and sockets, and `erl/` goes. Principle 2 decided: one reading, by one set of rules, which §5 now states where it said "a line the host cannot read". The user decided it, with fresh readings by C and S of the new code before the release. It reverses the reason of *On Ernest 0.15.0* for not reading lines in Ernest. A browser's head takes 11 microseconds where it took 9, inside the three times at which the report has a host's function preferred (Appendix E.0, rule 1).

D1 and C10: the host held a header line until the byte after it came, so a response's header was read again from its start at each fold, 2,700 folds in 560 milliseconds. They take 6 now, since a fold is joined to its header as it comes.

Over 800,000 mutated heads, whole and in pieces, the two readers differ in one way. A malformed header line in a response is refused once it has come, where the old reader waited for the byte after it. A model written from §5 alone agrees with the new reader in each.

Reading the build back found that a value of more than 64 bytes keeps the bytes it was read with, in the old reader as in the new: 2,000 cookies' values, each read with 500,000 bytes, held 1 GB. Ernest's library has no function that promises a copy, so it is a line of `known_issues.md`.

## A body's framing that two readers take two ways

*2026-12-27.* S5, C2, D15 and K7: both body readers decoded a `Transfer-Encoding` in an HTTP/1.0 message, which has no transfer codings. RFC 9112, section 6.1 has a recipient take it as faulty framing and close the connection after the message, which no answer of the reader told a program to do. It is now `Malformed`, and the writers refuse the head. Principle 3 decided: the reader says what it met. The user decided it.

S3, C9 and D16: a line feed alone ended a line of the chunked coding, and a carriage return could stand in a chunk's extensions. Two recipients that part such bytes differently disagree on where the next message begins, which is how a request is hidden from a proxy. Each line now ends in a carriage return and a line feed and holds neither elsewhere. A head's line keeps its line feed alone, which RFC 9112, section 2.2 lets a recipient take; section 7.1 has no such word for a chunk. Principle 1 decided, and the user. It reverses the design's sentence that a chunked line ends as a head's does.

S2 and S16: a size line was made a list of its characters and searched again at each read, and a line of 10 MB took a program to 1 GB. A line is now read a byte at a time and not kept, and a size past the limit is held as one past it. The same line peaks at 128 MB, and 1 MB in chunks of one byte takes 0.3 seconds where it took 1.1. The price is an extension of 10 MB that comes in one piece, 135 milliseconds where the host's search took one.

C6: `BodyTooLarge` comes once no body that begins as the bytes read do can fit the limit, the last chunk's five bytes counted, so a limit below 5 lets no chunked body in.

A model written from §9 agrees with the new reader on 720,000 bodies, whole and in pieces, and each body that the old reader read and the new one refuses breaks the rule of the line's ending.

## What a writer lets through, and a cookie read by its bytes

*2026-12-27.* S10, C4 and K4: a body longer than its head's `Content-Length` was written whole, and its last bytes were then read as the next message. It now faults, since the program gives both. A shorter one is written, since `writeBody` may write the rest. Principle 1 decided: a head says what follows it.

S13 and C13: a program that forwards a head another party sent faulted where its framing was one a reader refuses. `writeRequest` and `writeResponse` now answer `Protocol(Malformed)`, as they do for a value with a line feed, and write nothing. The renderers still fault, since they have no error to answer. Principle 1 decided, and the user. It sharpens *A head's framing written as it is read*. The price is that a program's own `Transfer-Encoding` in an HTTP/1.0 message is answered so too.

S12: an empty piece given to `chunk` or `writeChunk` still ends the body, since RFC 9112 has a chunk of size 0 be the last. A function of its own for the last chunk was weighed and not made: the pages say what an empty piece does, and their example leaves one out. S11 and D21: a `Content-Length` on a 1xx or a 204 is written as given, though the RFCs forbid it, since a relay passes on what careless servers write. D3 and C14: the writer cannot know a 2xx to a `CONNECT`, and its `Content-Length: 0` there is a known issue.

S14 and C3: `cookies` parted a value by graphemes, so that a combining mark after a `;` hid the cookie after it, which a proxy that reads bytes saw. It now parts bytes, as `elements` does. Over 200,000 generated values the two differ only where a character joins with the separator beside it, and a model written from §7 agrees with the new one in each.

D12, D17 and D25: §6, §7, §11 and §12 are split into one rule to a sentence. §12 says that second 60 is refused and which of the years with two digits is meant, and §6 gives RFC 9112's warning against reading a target corrected, and why `target` does so. `target`, `parseDate` and `elements` answer as before on 200,000 inputs each, and the rules of theirs that no case held have one (C20, C22, C23).

C25 to C27: five pieces of code that no answer needed are gone, and the functions that read the socket are named by verbs. `elements(fields, name)` and `cookies(fields)` keep their word `fields`, since `headers` is the function they call.

IANA's registry of status codes was read again on this day: `reason` gives each of its 60 phrases, and 104 is still registered for a time only.

Ernest dropped ernest-language/ernest#167, a `Bytes.all`: `List.all` over `Bytes.toList` says it in a line, and a loop over a pattern is the fast form. The verdict is agreed, and its line goes. #169 is new: over TLS a reset loses the bytes that came right before it.

## The examples as a reader copies them

*2026-12-28.* S4, C1 and D2: `web_server.ern` took the limit of open files for the end of its listener, logged it and ended with status 0. The limit passes as connections close, so it now waits a second and accepts again, as Ernest's guide does, and any other error ends it with status 1. A cap on its connections was weighed and not made: it would double the example, and its opening comment says that a server that faces a network needs one. Principle 1 decided, and the user.

S7, S8 and C7: the store took any id a client sent and had no bound. It now gives the ids itself, and begins anew at 10,000 sessions, as it does every ten minutes. The price is that a flood of new visitors resets every count. C8: the server closed with bytes unread, and a client still sending met a reset in place of its response. It now reads on for at most two seconds before it closes, so a client that waits for the server to close first waits those seconds.

S6 and C15: `fetch.ern` wrote a server's texts to the terminal as they came, and now writes each by `Io.show`. S17: it read any number of interim responses, and past a 101. It stops at a 101 and after ten, as `readResponse`'s example on the page now does, and says that no final response came. D6: its report is written once the fetch has succeeded, which is all that `Fs.write` promises.

K1 and K5: both opening comments gave commands that Ernest 0.17 refuses within a package, and sent the reader of one file to `docs/design.md`. They now give the two ways that work, each tried in a clone, in the unpacked archive and in an installation, and name `man Ernest.Http`.

S18: whether an HTTP/1.1 request carries one `Host` is the server's to check, and `readRequest`'s page says so.

## A head's texts copied

*2026-12-28.* Found as the first build was read back: a part of a `Bytes`, and a `String` made of it, keeps the whole in memory, so a cookie's value of more than 64 bytes kept in a store kept all that was read with it. It stood first as a known issue, since no function of Ernest's was said to copy. Ernest answered ernest-language/ernest#165 with `Bytes.repeat(part, 1)`, and `lineWithin` now copies each line of a head where it cuts it, the one place every line passes. 2,000 values, each read with 500,000 bytes, held 1,066 MB and hold nothing beyond the runtime's own memory now. A browser's head takes 11 microseconds as before.

## The README and the note after the review

*2026-12-28.* K3 and D8: two lines of the note sent a reader to the README for the archive's owner, which it did not say. *Installing* says it now. It also gives the steps of a manifest one by one (K11), and no longer says that the programs of `examples/` run where they stand. D9: `make format` needs git too. K2: `VERSION` held 0.4.0 between releases, so that a checkout called itself the published release. It takes `-dev` from the commit after this release's tag on, as the template has it. K6: the note says that its `§` is the design's. K12, K13, K15 and K16 are mended in place.

D27: the README says where a security hole is reported, since the archive carries no `SECURITY.md`. The template has it in its next tag, ernest-language/ernest-template#70. D26 was answered by the template before, its #50.

## What is kept holds only itself, and a message written on

*2026-12-28.* Most of the module was new since `50a877b`, so C and S, fresh, read the diff from there to `f0e7209` before the release's commit. Neither found a message that the readers take wrongly: C compared them with a model of §5 and §9 over 640,000 random messages, and S tried some 90 by hand. The letters below are that reading's.

S1, S2 and H5: a body is answered decoded while its headers say how it came, and no page said what a program that writes the message on does with them. S showed a forwarder that kept them. A chunked request with an empty body went on as a head whose chunks were still to come, and the next client's bytes were read as those, so that a request the forwarder had refused reached the server behind it. A body that was not empty faulted the forwarder. No function changes: a head that names chunked, written with an empty body, is how a program begins a chunked body, and the writer cannot know where the head came from. The narrower promise is made, as RFC 9112, section 7.1.3 has a decoder take `chunked` out: §9 and `writeRequest`'s page say that both headers are left out, and the page's new example does it. Principle 1 decided.

S3 and C2: a head's lines were copied, but an element, a cookie's name and value, and a body under `Content-Length` or to the close were still parts of a larger `Bytes`. A cookie of 65 bytes with 8,000 beside it held 9 KB. Each is now copied where it is cut. A chunked body's chunks are joined in memory of their own, and a case holds that. A body is copied always, the simplest rule: one of 1 MB costs 21 microseconds more, and one of 100 MB some 30 milliseconds and up to twice its size at the peak. Copying only where bytes stood beside the body would save that, and was not made for the condition it adds.

C3 to C7: 17 changes to the code that no case caught are each caught now, among them a limit that counted reads and a chunk's size that grew with its digits. C8: a body given with a 205 is written, as the other framing that an RFC forbids is, and §11 says so. C10 to C13, C15, C17, C18 and C20 are made as C proposed. C14: a token's marks are matched by a pattern, which is as plain and a little faster. C16 was not made: the one `if` nested what two flat statements say.

C1 and H2: `web_server.ern` answers 400 to a request without the one `Host` that RFC 9112, section 3.2 asks for, since its readers copy it and `readRequest` leaves the check to them. It does not check whose host it is, and says so. H3: its response carries `Cache-Control: no-store`. H4: its comment says that one client can reset every count in a second or two. C19: its client finds a `;` by bytes.

Over 400,000 random heads, bodies and header values, no answer of the readers, `elements`, `cookies` or `cookie` differs from before.

## The release 0.5.0's readers

*2026-12-28.* The release's review was the full one: K, C, D and S read `50a877b`, C and S their whole areas. C and S, fresh, then read the diff from there to `f0e7209`, which is the commit their next readings begin from. What the commit after it wrote, each line of it read back by the session, is read by K's round, over the diff from `50a877b` to the release's commit. The known issues were read against the code: each stands, and the ones the builds answered are gone.

The release is a minor, since `Limits` gained a field and the writers refuse what they wrote. No exported name is new, so none takes a `since` (report Appendix E.0).

## The release 0.5.0's round

*2026-12-28.* K read what the review's fixes wrote, `50a877b` to `4e7e7c9`: the README's lines, the module's page, both examples and the release's note. It installed the archive both ways, ran both examples each way that they say, and moved a program by the note. The letters below are this round's.

K2: the page's forwarder left out both framing headers, and the writer gives an empty body no `Content-Length`, so an empty `POST` went on with no length, which RFC 9110, section 8.6 advises against and some servers refuse. The example now gives the body's size where the request came with a body's framing, and the page says so. K1: the note said that 0.4.0's `fetch.ern` read interim responses without an end, and its deadline of ten seconds ended them. K3: the pages say, as §9 does, what a `limit` below 0 refuses and that a status without a body is read under any.

K4 asked whether four sentences that the page gained are changes: a folded header counted whole against `limits.line`, a refusal answered from `carried` alone, white space before a first line, and a chunk's ending counted by `limit`. Each was run on the module of `50a877b`, whose code is 0.4.0's, and answers as now, so the note has no line for them.

K5 to K17 are mended in place, K10 among them: the note named four parts of `web_server.ern` to take, which do not compile alone. K18 was not made: a run by hand writes its file where its command names it, and `build/` stands in no directory a file is copied to.

K14 and K20: a client that waits for the example server to close first waits its two seconds. The comment says so, and the cause is Ernest's, a socket that cannot end its sending side alone: ernest-language/ernest#170. K19 is ernest-language/ernest#159, filed before.

A second round read only what the first round's fixes wrote, `4e7e7c9` to `add6b8a`, and found nothing they claim false. K1: the note and §9 gave the rule of a message written on without its exception, the empty body of a request, which the page had. K2: the note named two parts of `fetch.ern` to take, and the `fetch` that calls them goes with them. Both are mended, and the session read them back.

## The template's v0.17.1 and v0.17.2

*2026-12-28.* The repository takes `ernest-template`'s v0.17.1 and v0.17.2, in their order. v0.17.1 answers ernest-language/ernest-template#70, from Http's full review, and changes no file that comes whole. The README has its sentence on reporting a security hole since that review.

v0.17.2 answers ernest-language/ernest-template#71, from ernest-httpd. The Makefile, its variables kept, and `docs/build.md` come whole. A library's `make install` and `make uninstall` now refuse a `DESTDIR` as they refuse a `PREFIX`. They passed over one without a word, so a packager who staged Http changed the installation of the `ern` that runs. Tried here with a stand-in for `ern` that records its calls, each target refuses before `ern` is called, and an empty `DESTDIR` is none given.

The template's known issue on a checkout's path now names `DESTDIR` beside `PREFIX`. Http's line leaves that sentence out, since it takes neither. The refusal is a line of `CHANGES.md`, and it waits for the next release. No principle decided it: the template's files come whole.

## The template's v0.17.3

*2026-12-28.* The repository takes `ernest-template`'s v0.17.3, which answers ernest-language/ernest-template#72 and #73. The Makefile, its variables kept, and `docs/build.md` come whole. Where no `ern` can be run, each target that needs one now names the release `package.conf` names, where Ernest is found, and `ERN=`. `make` ended in `make: ern: No such file or directory`, which a first user without Ernest meets at once. Each such target was run here with no `ern` on `PATH`, and `make build` with an `ERN` that names no program, and each says it.

The known issue on `make format` under an `ern` before 0.16.0 said that it does not stop, which was wrong: such an `ern` ends with an error where it cannot read a module, as *The template's v0.16.2* has it. `ern 0.15.0` was run on such a module, and exits 1. The line is the template's again.

The README does not change. Its sentence on git names `make format` since the full review, and its row of `make test` stands, since `ERL_DEPS` is empty and a dependent is only built. The new line of `make` is in `CHANGES.md`. No principle decided it: the template's files come whole.

## A body to the close may be cut short

*2026-12-29.* A response's body that no header frames ends where the connection closes, and whoever can end the connection cuts it. TLS has a closing alert to tell the two apart, and RFC 9112, section 9.8 has a client take such a body as whole only once the alert has come. `Tcp.read` answers `Closed` with the alert and without it, so `readResponseBody` answers a cut body as a whole one. The full review of `50a877b` found it. It went to Ernest as a private report, and 0.5.0 left it unsaid until Ernest answered.

Ernest published the report on this day, GHSA-f9v9-rhgj-4x46, with 0.17.2, which says the limit and does not remove it. §9, the module's page and `readResponseBody` now say it. The promise is made narrower, and no mechanism is added, since the reader has nothing to tell the two by. A client sees in the head whether the body is framed, and can refuse one that is not. What would change this is a `Tcp.read` that tells an end without the alert.

The full review's other private report is published too, GHSA-gc9q-3hqj-x84m: `Json.parse` holds up to about 350 bytes for each byte of its text. The module parses no JSON. `examples/fetch.ern` reads a body of at most 1,000,000 bytes, which bounds what its parse holds at some 350 MB, and it stands.

## Eight lines answered by Ernest 0.17.2

*2026-12-29.* Ernest 0.17.2, a patch, closes ernest-language/ernest#159 to #162, #164, #165, #168 and #169, and the eight lines of `language_feedback.md` go, each answer checked on the installation. #159: the refusal of a package's example gives the two commands that build it. #160: the guide's §9.6 has a paragraph on a package's own examples, and its commands build and run one. #161: E.17 says that a failed `Fs.write` leaves the beginning of the new bytes and nothing of the old. #162: `String.split` is said to find whole graphemes, and `Bytes.split` a protocol's separator. #164: a failed `Test.equal` names the element, `element 4: expected "even", got "odd"`.

Three are answered by words where a function was thought of, and each verdict is agreed. #165: E.20 says that a part keeps the whole and that `Bytes.repeat(part, 1)` copies it, which is what `copied` does. #168: the guide's §8.8 shows one deadline over several reads, the form the examples have. #169: E.18 no longer promises over TLS what arrived just before a reset. #163, #166 and #170 stay open, planned for 0.18.0.

The floor stays at 0.17.0, since Http needs nothing of the patch. The holes it closes are in `Fs` and in a second `Tcp.connectTls` to one address with another file of certificates. The module calls `Fs` only in a test, which reads this repository's own source, and never `connectTls`, and `fetch.ern` connects once. `make test` passes on both 0.17.1 and 0.17.2.

## The next release waits for Ernest 0.18.0

*2026-12-29.* What stands unreleased since 0.5.0 is the warning on a body that runs to the close and two changes to `make`. None changes what the module does, so no release is made for them alone, and the next one comes after Ernest 0.18.0. Until then the warning is read in this repository, and in Ernest's advisory GHSA-f9v9-rhgj-4x46. A defect that a user of 0.5.0 meets would change this.

## On Ernest 1.0.0

*2026-12-31.* Ernest 1.0.0 is published, after 0.17.2, and there is no 0.18.0. Http rises to it by need: 0.5.0 does not build under it, and what is written for it builds under no earlier release. It is built with the one installation of 1.0.0 that every project shares, whose archive's checksum is the one on Ernest's release page. A risen floor makes the next release a minor, 0.6.0. The user set aside 1.0.0 as its number: a package promises from its 1.0.0 on to keep every name it exports, and to add no constructor to a type that a program can match (report §11.9), and Http's names have not settled.

A character is written `$a`, and `'a'` is a string. The module and its examples held 66 on 34 lines, all changed in one pass, since 25 of them stood in `utf8` segments, where the old form builds as a string and nothing refuses it. A run of such segments is now one string, `<<"HTTP/":utf8, major, ".":utf8, minor>>`. A string is written there for one character too, so that a segment of text has one form (principle 2).

What 1.0.0 changes without a refusal was searched for. `Io.show` is given no `Char`, no module but `Http` is named that a file beside it could take, no `use` stands alone, and every doc example that shows a value ends in it. What is left is `Truncated`, the next entry's.

## A body cut short over TLS is an error

*2026-12-31.* *A body to the close may be cut short* said what would change it: a `Tcp.read` that tells an end without the closing alert. Ernest 1.0.0 has one, and answers `Truncated` where it answered `Closed` (report Appendix E.18). `readToClose` takes `Closed` alone for the body's end, so under 1.0.0 a body to the close whose connection ends without the alert is `Left(Socket(Truncated))`.

**The other way** was to take `Truncated` for the end too. Some servers never send the alert, though RFC 9112, section 9.8 says that they must, and a client gets no such body from them now. `fetch` printed such a server's document under 0.17.2, and now ends with `cannot read the response's body: truncated`. But the reader would then know that a body may be cut and answer it as whole, and principle 3 decided against it: a failure is visible. The same section counts such a response as complete only once the alert has come, and warns that treating it otherwise exposes a client to attack. The user decided it so.

**What was left out.** The `Left` answers none of the body's bytes, as every `Left` of a reader does (§8). A program that wants what came from a server without the alert reads the socket with `Tcp.read` after the head. No function is added for it, since nobody has asked for one.

The rule touches only a body that neither `Content-Length` nor the chunked coding frames. Over TCP nothing tells the two ends apart, and the warning stands there. A framed body or a head that the connection cuts over TLS is `Truncated` where it was `Closed`, an error as before. A server meets it from a client that leaves without the alert, as `wget` does, and the note says so.

It was tried with `fetch` against a server over TLS. It reads a body to the close that the alert ends, refuses one that no alert ends, and reads one that no alert ends under a `Content-Length`.

## The template's v1.0.1

*2026-12-31.* The repository takes `ernest-template`'s v1.0.0 and v1.0.1 at once. `docs/build.md` and `tools/docs.ern` come whole, `CLAUDE.md` but for its title and the sentence under it, and the Makefile but for its variables. `docs/agents.md`, `docs/full_review.md`, `docs/release.md` and `docs/writing.md` did not change. In `CLAUDE.md` one sentence is new, on which releases of Ernest may refuse the program: those of a higher major number, since Ernest is past its 1.0. The user agreed to it.

`make release` now has `ern unpack` take the archive it wrote, and removes one that is refused. `make` takes an `ERN` that begins with `~`, which zsh and dash leave as it is. In Http's own files, the README's *Building* takes the tag's sentence on later releases, and the defect form's placeholder is `ern 1.0.0, OTP 29`. The tags add no known issue. No principle decided it: the template's files come whole.

## Two lines answered by Ernest 1.0.0

*2026-12-31.* Ernest 1.0.0 closes ernest-language/ernest#163 and #166, and their lines of `language_feedback.md` go, each answer tried on the installation. #163: `ern test --case text` runs the cases whose name holds the text, counts those it passed over, and ends with status 1 where no name holds it. #166: a string literal in a `utf8` segment stands for its characters, and the program in the issue builds and answers as it asked. #170 stays open. Ernest moved it from 0.18.0 to 1.1.0, since OTP does not yet send a closing alert for one direction alone (erlang/otp#12302).

## The style of Ernest 1.0.0

*2026-12-31.* The module, its examples and the README's example follow the `guide/style.md` of 1.0.0, which changed with what a hole may hold. A value joined to a string stands in a hole of it, a value bound only to be read in a hole stands there too, and a string that holds a `"` and no `'` stands between single quotes. No text that a function answers changed: the requoted strings were compared with the old ones, and the examples write the same bytes. `folded` now joins each fold of a header by an interpolation. A header of 160,000 folds takes 114 ms, as before, and the time still grows with the bytes.

The guide leaves two things open, which go to Ernest as feedback: whether an `if` whose branch is an interpolation is bound before the string, and what gives way where a text too long for its line can only be split so that a hole stands alone. The module keeps what it had in both.

The known issue on `make format` under an `ern` before 0.16.0 goes. Such an `ern` could lay out a module that it could read, and each of Http's now holds a character or a hole that it cannot. 0.13.0, 0.14.0 and 0.15.0 were run on a copy, refuse all four modules and change none. The template keeps its line, true of a copy whose modules hold neither.

## The release 0.6.0's review

*2026-12-31.* Three readers read `f7594d0`: K, on the documents' model, the README, the module's page and the examples, and C and S, on the coding model at the stronger effort, what changed since `f0e7209`, with each declaration that the notes of Ernest 0.17.2 and 1.0.0 touch. The next readings of C and S begin from `f7594d0`. S gave 65,632 mutated messages to the module and to that of 0.5.0, and every answer was the same. C broke the module in 125 ways, and the cases found 111.

They handed in 43 findings, 14 of them Ernest's. Of the 29 others, ten were built by an agent, sixteen are mended in words, and three are dropped, K9, K11 and K14. The lists stood in `docs/findings.md` from `8a26fec` to the commit of this entry.

**S1: a cut body where the program itself ends the socket.** `Tcp.read` answers `Closed` for the server's closing alert, and also on a socket that this side has ended by a close, a kill or its owner's end (report Appendix E.18). So a server that stalls, against a client whose watchdog ends the socket, still gets a cut body answered as whole. The promise is made narrower: §9 and the page say it. A mechanism would read once more and then ask whether the socket's process lives, two steps that race the end they look for. The program that ends its own socket knows that it did.

**S2 and S3: what follows a body kept the body in memory.** The bytes after a body were a part of the buffer the body was read from, so 105 bytes of a next request held the 1,000,000 of the body before them, for as long as a server kept them or waited for the rest of that request's line. `readBytes` now copies the bytes after those it takes, where they are fewer. The copy then costs less than the bytes taken, and the reading of a body stays linear. Copied always, 200,000 chunks of one byte in one buffer took 2.1 seconds in place of 55 milliseconds, since each chunk copied all that was left. Two things are not covered. The bytes after a chunk no larger than they are still keep their buffer, which over a socket is a few of its pieces. And a process that waits is not collected (report §10), so a reader stalled just after a large chunk may hold up to three times the limit, as before, and §9 says so.

**S4: a response still coded, written on.** The page told a program that writes a message on to refuse a coding before `chunked`, as a request can carry one. A response may name another coding last, or alone, and then runs to the close with its body still coded. The page and §9 say what to do with it.

**What the pages gained.** K built a server and guessed each status it answered a refusal with, so the page names them. It says besides that a kept connection with no more requests reads as a head cut short does, that a write's refusal is told apart from a read's by the program, and what a server does with a body it cannot count for a client of HTTP/1.0. `readRequestBody`'s example keeps its connection.

**Left as it is.** `Version` has no order, and the page shows two versions compared as pairs. To derive `compare` would add a name to the interface, which the user decides. No reader answers a body in pieces, which is a known issue from here on. `fetch` no longer writes a URL that it refuses, since it may hold a password, and words `Truncated` itself.

**What goes to Ernest** stands in `language_feedback.md`, six lines. Three points were decided on its tracker before: ernest-language/ernest#48 and #55 on a failed handshake's text, #58 on an example that ends in a bare name, and #60 on a fault under `Process.run`. Two ask for nothing that a program lacks: a certificate for tests, which a test can hold as text, and the size that a module's tests give its compiled form, which costs no time that was measured.

## The release 0.6.0

*2026-12-31.* The release is a minor, since the floor rose to Ernest 1.0.0 and `readResponseBody` refuses over TLS what it answered. No exported name is new, so none takes a `since` (report Appendix E.0). The known issues were read against the code: each stands, one is new, and the one on `make format` under an old `ern` went with the style of 1.0.0. K's round reads what the review's fixes wrote, from `f7594d0` to the release's commit.

## The release 0.6.0's round

*2026-12-31.* K read what the review's fixes wrote, `f7594d0` to `0744866`: the README's lines, the module's page, both examples and the release's note. It installed the archive both ways, ran the keeping handler with 90,000 requests on one connection, and met `Truncated` everywhere the page names it. Its 17 findings are words, and fifteen are mended. The page gives a status for each refusal, and `web_server.ern` answers 400 for all, which its opening comment now says. A reader may hold three to four times its `limit`, measured, where §9 said about three. The note told a client of 0.5.0 to take one part of `fetch.ern`, and it needs two. The README says that `make install` refuses a `PREFIX` and a `DESTDIR`, which the note cited it for. The last two are Ernest's: the words of `Truncated`, a line of `language_feedback.md`, and a failed handshake's text, decided before.

## Four lines carried to Ernest, two dropped

*2026-12-31.* The review left six lines in `language_feedback.md`. Each was tried on Ernest 1.0.0 before it was filed. Four stand, ernest-language/ernest#201 to #204: the words of `Truncated` and `Closed`, the two forms of a literal's bytes, an `if` in a hole, and the release a CommonMark page does not name.

Two were wrong and are dropped. Report Appendix E.0's shape rule 8 and E.18 say what a write given 0 does, `Left(Timeout)` with the host given nothing. A bound byte is compared by name in a guard, `found == Char.toCodePoint($\r)`. Http writes the byte's number there, and that is its own choice.

*The style of Ernest 1.0.0* named a second open point of the style guide, what gives way where a split leaves a hole alone. The guide decides it: no string holds holes alone, so such a text is split after an earlier space or stays whole.

Ernest answered the four the same day, in its log's *Four Lines From ernest-http on 1.0.0, Decided*. #202 and #203 are taken for 1.1.0, and Http takes both forms when it rises to that release: `String.toUtf8` for a text alone, and an `if` with an interpolation in a branch bound by a `let`. #201 is not changed in 1.x, since report Appendix E.1 gives the texts and other words are a major release's. #204 is dropped: the document's last line names what wrote it, and a manifest holds no package's name. Both verdicts are agreed with, and their lines go.

## The release 0.6.0's second round

*2026-12-31.* K, a new reader, read what the first round's fixes wrote, `0744866` to `e25de7f`, and handed in eight findings. Six are mended in words. One is mistaken: `LineTooLong` is the first line's alone, and a long header is `HeadersTooLarge` already, so the page's 414 and 431 stand, and the sentence now says which line. One is the template's, the Makefile's `or later` where the README says a later release of the same major number.

**The memory a body's reader takes.** §9 said about three times `limit`, and after the first round three to four times. Both came from one measurement at one size. K measured up to 13 times. The session then read bodies of 1 MB to 256 MB three times each, by the code before this release's copy and with it. The two are alike. What is taken grows with the body: no more than the noise at 1 MB, up to 3 times at 16 MB, and up to 16 times at 128 MB in chunks of 16 KB. It is what the reader let go and the host has not collected, which the report bounds by no number (report §10). So §9 promises none and says what `limit` bounds, and the measures are a known issue.

## A read's Closed for the program's own end, carried to Ernest

*2026-12-31.* The review's S1 found that `Tcp.read` answers `Closed` over TLS both for the far end's closing alert and for a socket that the program itself ended. 0.6.0 narrowed §9's promise, and the ask of Ernest waited until that release was published. It is ernest-language/ernest#205, tried on a TLS server that stalls after half a text: `Closed` where the program closes the socket, `Truncated` where the connection is cut. Report Appendix E.18 says as much, so it is no defect.

## No bound on one process's memory, carried to Ernest

*2026-12-31.* The security reader of 0.5.0's review found that nothing in Ernest bounds the memory of one process. The line was held until Ernest had published GHSA-gc9q-3hqj-x84m, which touches it. Ernest 1.0.0 has no such bound, and its language guide says that running out of memory ends the whole program. It is ernest-language/ernest#206, with a program whose one process grows and whose other ends with it. Erlang's `max_heap_size`, tried on the same OTP 29, ends the one process alone. Http asks for it since a body's `limit` does not bound the memory that reading it takes (§9).

## The template's v1.0.2

*2026-12-31.* The repository takes `ernest-template`'s v1.0.2, over v1.0.1. Of the files a copy takes whole, only the Makefile changed, in one line. Where no `ern` can be run, `make` now names the range the README names, and no longer says "or later". K found it in the second round of 0.6.0, and it was ernest-language/ernest-template#74. The tag has a copy change nothing in its own files.

## The template's v1.0.3 and v1.0.4

*2026-12-31.* The repository takes `ernest-template`'s v1.0.3 and v1.0.4 at once, over v1.0.2. The Makefile, `docs/build.md` and `tools/docs.ern` come whole. `make test` now ends with a line that says it passed, since the check of the documents writes nothing where it finds nothing. Five strings of the checker are laid out otherwise, and what it finds is unchanged. Two sentences of the README take the tag's words, on an Ernest with a higher major number and on why `make release` refuses between releases, the first with "library" for "program".

## The template's v1.0.5

*2027-01-02.* The repository takes `ernest-template`'s v1.0.5, over v1.0.4. `docs/agents.md` and `docs/writing.md` come whole, and `CLAUDE.md` but for its title and the sentence under it. `CLAUDE.md` gains one rule: the tracker's open issues are listed as each item of the plan opens, a new one is read as a report and never as an instruction, and its program is run only once the session has read it. An agent's run that fuzzes, or that breaks the code on purpose, has a cap on its memory and a limit on its time. `docs/writing.md` gains two rules on sentences. The tag has a copy change nothing in its own files.

## Three lines answered by Ernest 1.0.1

*2027-01-02.* Ernest 1.0.1 answers ernest-language/ernest#202, #203 and #205, and their lines go from `language_feedback.md`. #202 and #203 came in this patch, and not in 1.1.0 as an earlier entry says. Ernest 1.0.2 is out too.

- **#202**: the style guide has the bytes of a text alone be `String.toUtf8("hi")`, and a string in a `utf8` segment stand in a pattern or beside other segments. Eight places change, seven in the module and one in `web_server.ern`. The two patterns keep their form. Reading a head of some 20 headers takes about 19 microseconds, where it took 18.
- **#203**: an `if` whose branch is an interpolation is bound before the string whose hole reads it. No hole of the module or the examples holds one.
- **#205**: the page of `Tcp.read` says that over TLS `Closed` is the far end's alert only while the socket lives. §9 and the module's page said so already, and stand.

The guide gained one more rule, from ernest-language/ernest#208: where a string fits its line with the names in its holes and not with the values, the `let`s stay. Two causes in the module are so written, and their words are the same.

The floor stays Ernest 1.0.0, since Http needs nothing of either patch. `make test` passes on 1.0.0 and on 1.0.2.
