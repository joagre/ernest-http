# Findings

The release 0.1.0's review, read at `ea74046` by K, the cold reader, as `docs/release.md`'s third step has it. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## Defects

- **K1.** A library's `make release` fails on Ernest 0.13.0: the recipe moves `docs/modules/index.md`, and 0.13.0's `ern doc` writes `_index.md`. The Makefile is the template's: carried to it as joagre/ernest-template#26, which its v0.13.2 answers, taken here.
- **K2.** `examples/web_server.ern` answers `HEAD` with a body, since `handle` never reads the method.
- **K3.** `parseResponse` reads `HTTP/1.1 099 Odd` as the status 99, which `renderResponse` faults on, where the design's §11 says a status line's reader refuses a status outside 100 to 999. Decided with K4: both readers refuse a status below 100, the design's §5 says so.
- **K4.** `renderRequest` and `renderResponse` write a version `parseRequest` refuses, `HTTP/1.10` and `HTTP/-1.1`, where they fault on a method, a target or a header the reader refuses. Decided with K3: a version is one digit each in both first lines, both readers refuse another and both writers fault on it, the design's §5 and §11 say so.
- **K5.** A body given with a head that names `Transfer-Encoding: chunked` is written raw after the head, unframed. Decided: a body that is not empty under a head whose last transfer coding is `chunked` faults the caller, the design's §11 says so.

## Clarity

- **K6.** No way is given to run an example by hand in a checkout: the headers say only "with the package installed".
- **K7.** How a server answers `HEAD` is said nowhere on the module's page.
- **K8.** `parseRequest`'s page leaves out what else is `Malformed`: a header's name or a method that is no token, a target outside visible ASCII.
- **K9.** `parseResponse`'s page says a response is read as a request is, but no empty line before the status line is skipped.
- **K10.** The chunk size line's wording, "hexadecimal digits, spaces and tabs", reads as if white space may come first.
- **K11.** That a body's `limit` counts the chunked coding's framing is not in the first sentence.
- **K12.** The README's block calls `socketErrorText`, which it does not show.
- **K13.** The README's *Installing* shows no `package.conf` entry to copy, and no place where an installed package's pages stand.
- **K14.** The README's sentences on submodules under `erl/` and `--recursive` do not fit: `erl/http` is the package's own Erlang, tracked, which the README never names.
- **K15.** Smaller points: a `POST` with an empty body is written with no `Content-Length: 0`; the page's client example leaves its socket open at a `Left`; the examples cite the design's sections without naming `docs/design.md`; the headers' commands leave `visits.txt`, `jar` and `shape.txt` in a checkout; `fetch` asks for a certificate file for an `http://` URL.
- **K16.** Wanted and not found: a function that words a `SocketError`; a reader of a query's or a form body's pairs; an example of the keep-alive loop; a writer of `Set-Cookie`.

## Ernest's

- **K17.** `Tcp.connectTls` sometimes answers `Left(Io.Closed)` for a certificate that fails the check, where its page says `Left(Other(text))`; intermittent, and the far end closing first is not ruled out.
- **K18.** A TLS failure's text is the host's raw line, which a program cannot match.
- **K19.** `man Ernest.Http` finds nothing after `ern install`, and the guide's §9.6 does not say where an installed package's pages stand.
- **K20.** `ern build` repeats `no module Http under the source root or on the load path` at every use, with no word that a package may provide it.
- **K21.** A doc example that only declares a function must end in a bare name, which reads as a stray word: six sites on the page.
- **K22.** A hole takes a name or a field only, so a `let` is written to feed it: 18 sites.
- **K23.** `Process.run` prints a fault's trace though its caller holds it as `Left(Fault(...))`.
- **K24.** A constructor of named fields is no function, so `fn(#(name, value)) = Http.Header(=name, =value)` is written three times.

## K's list

The cold reader's list, as handed in, on Ernest 0.13.0, in a scratch installation, building the clone at `ea74046`.

What it built and ran: in the clone, `make`, `make doc`, `make examples`, `make test` (148 and 50 cases, none failed), `make install`, `make uninstall`, `make format` and `make clean` passed; `make install PREFIX=...` was refused with a clear line; `make release` failed. Both examples ran themselves; `web_server` on 127.0.0.1:8080 served `curl -c jar -b jar` visits 1, 2 and 3; `fetch` fetched `https://httpbin.org/json`, and 13 error and odd-URL cases.

It finished the stage `make release` left by hand, and with that archive `sha256sum -c`, `ern install` and `ern uninstall http` worked as the README says. A file server of its own over the installed package (keep-alive, `HEAD`, a `POST` echo, a chunked stream, `Expect: 100-continue`, `If-Modified-Since`, 413, 414, 431 and 400) compiled at once and passed about 30 requests; a project whose `package.conf` names `http` made six exchanges on one connection.

Its probes found the waits bound the whole head (1001 ms under a 1000 ms limit), a limit found before the line ends (1 MB with no line feed refused in 7 ms) and the body reads linear (40 MB in 270 ms, 400,000 chunks in 431 ms).

Defects:

1. **`make release` fails on Ernest 0.13.0** (`Makefile:377`; README line 45). `mv $$pages/modules/index.md $$pages/modules/README.md`, where `ern doc` of 0.13.0 writes `_index.md`. `cd $K/http && make release` ends `mv: cannot stat 'stage/http-0.0.0/docs/modules/index.md': No such file or directory` and `make: *** [Makefile:356: release] Error 1`, and leaves `stage/http-0.0.0` with an empty `docs/man/man3`. Fix: move `_index.md`; the comment at `Makefile:213` names `build/doc/index.md` too.
2. **The example server answers `HEAD` with a body** (`examples/web_server.ern:165-178`). `handle` never reads `request.method`. `printf 'HEAD / HTTP/1.1\r\nHost: x\r\n\r\n' | nc -q 2 127.0.0.1 8080` gets `Content-Length: 14` and then `Visit number 1`. The page says a client that sent `HEAD` reads no body, so the example leaves 14 stray bytes on the connection. Fix: for `HEAD`, give `Content-Length` in the headers and `<<>>` as the body.
3. **`parseResponse` reads a status that `renderResponse` faults on** (page lines 351-352, 836-840). `HTTP/1.1 099 Odd` parses to `status = 99`; writing that head again faults, `the status 99 is not three digits`, so a relay faults on a peer's bytes, and the cause misdescribes what was sent. Fix: `parseResponse` refuses a status below 100 as `Malformed`.
4. **A version that `parseRequest` refuses is rendered with no fault** (page lines 869-876). `Http.Version(major = 1, minor = 10)` renders `GET / HTTP/1.10`, and `major = -1` renders `HTTP/-1.1`, where a method, a target and a header that would not read back fault. Fix: fault where either number is not one digit.
5. **A body given with `Transfer-Encoding: chunked` is written raw** (page lines 902-905, 996-998, "rendered with an empty body"). `renderResponse` with that header and the body `hi` gives `...Transfer-Encoding: chunked\r\n\r\nhi`. Fix: fault as for a body given with 204, or say what is written.

Clarity:

6. **No way is given to hand-run an example in a checkout** (README line 25; `examples/web_server.ern:42-47`). The header says only "With the package installed ... by `ern install` of its archive". In a checkout with nothing installed, `ern build web_server.ern` says `no module Http...`, and `ern run examples/build/web_server.erc` says `no module Http, which WebServer uses`. What works, found by trial: `make examples`, then `ern run --load-path build --libs-dir erl examples/build/web_server.erc`; with `--load-path build` alone the handler faults, `no module http_head on the load path`. Fix: one line in the README and each header, naming `make install` or that command.
7. **How a server answers `HEAD` is said nowhere** (the page, `renderResponse` and `writeResponse`), guessed from the `Content-Length` rule at lines 827-830. Fix: one sentence and an example.
8. **The list of what is `Malformed` is incomplete** (page lines 25-27, 248-253, 311-317). `Host : a`, `Ho(st: a` and a tab in a name, a method that is no token (`G@T`) and a target outside visible ASCII (`/café`) are `Malformed`; the last two are told only under `renderRequest`'s Errors. Fix: say in `parseRequest` that a name and a method are tokens and a target is visible ASCII.
9. **`parseResponse` does not skip an empty first line** (page lines 347-349, "read as `parseRequest` reads a request's"). `parseResponse("\r\nHTTP/1.1 200 OK\r\n\r\n")` is `Malformed`. Fix: say a response has no such line.
10. **The chunk size line's wording is loose** (page lines 465-466, "hexadecimal digits, spaces and tabs"). `"3 \r\n"` and `"3\t\r\n"` are read; `" 3\r\n"` and `"3 3\r\n"` are `Malformed`. Fix: "hexadecimal digits, then spaces and tabs".
11. **`limit` counts framing, which the first sentence hides** (page lines 446-448, "at most `limit` bytes"). A chunked body of 10 bytes is `BodyTooLarge` at the limit 19 and read at 20. Fix: put "as they come on the connection" in the first sentence.
12. **The README's block calls a function it does not show** (README lines 14, 17, 20): built alone, `unknown name socketErrorText`. Fix: show its five lines, or see 16a.
13. **The README's *Installing* gives no entry to copy and no place for the pages** (line 29). It guessed the URL `.../releases/download/v0.0.0/http-0.0.0.tar.gz`. After `ern install`, `man Ernest.Http` finds nothing; the pages stand at `<prefix>/lib/ernest/build/package/lib/http/docs/man` and `docs/modules/http.md`, found with `find`; `make install` from a checkout installs no pages. Fix: show the entry, and the `man -M` path or a link to a rendered page.
14. **The submodule sentences do not fit this repository** (README lines 51-53). There is no `.gitmodules`, and `erl/http` is tracked; the README never says the package has Erlang of its own, which `make` compiles with `erlc`, and line 5 says "whose one module is `Http`". Fix: say so, and drop `--recursive` here.
15. **Smaller points.** A `POST` with an empty body is written with no `Content-Length: 0` (page lines 864-867; RFC 9110 §8.6 has a user agent send it): a sentence telling the caller to give it. The page's client example (lines 424-438) leaves its socket open at a `Left`, where the guide's §8.8 teaches `Process.run`. The examples cite "design §7, §8, §11" without naming `docs/design.md`. The headers' commands leave `visits.txt`, `jar` and `shape.txt` untracked in a checkout. `fetch` asks for a certificate file for an `http://` URL too.
16. **Wanted and not found.** (a) A function that words a `SocketError`: the page says to write the `match` (lines 536-537), and all four programs did. (b) A reader of a query's or a form body's pairs (`a=1&b=2`, `+`, percent-decoding): `Http.target` gives the query raw, and `Uri` has none. (c) An example of the keep-alive loop: both examples send `Connection: close`, so `carried` is never shown crossing two requests. (d) A writer of `Set-Cookie`.

Ernest's, not the program's:

17. **`Tcp.connectTls` sometimes answers `Left(Io.Closed)` for a certificate that fails the check**, where its page says `Left(Other(text))` "where the handshake fails, a check of the certificate among it". Seen in 3 of about 17 handshakes: `fetch` on `https://expired.badssl.com/` said `the connection closed` in 2 of 4 runs, and a probe on `untrusted-root.badssl.com` gave `Closed` in 1 of 4. The far end closing first is not ruled out.
18. **The TLS failure text is the host's raw line**, `TLS client: In state certify at ssl_handshake.erl:2296 generated CLIENT ALERT: Fatal - Certificate Expired`, which a program cannot match. Ask: a constructor, or plainer words.
19. **`man Ernest.Http` finds nothing after `ern install`.** Ernest's README says every library has one, and the guide's §9.6 is silent on where an installed package's documents stand; `:doc Http.reason` works after `:load Http`.
20. **`ern build` repeats `no module Http under the source root or on the load path` at every use**: ten times and 40 lines for one program, with no word that a package may provide it.
21. **A doc example that only declares a function must end in a bare name**: six sites on the page (lines 401, 500, 948, 984, 1015, 1050), which read as a stray word.
22. **A hole takes a name or a field only**: a `let` written just to feed a hole at 18 sites, 7 in the two examples.
23. **`Process.run` prints the fault's trace though the caller holds it as `Left(Fault(...))`**: seventeen traces in one probe, so a program that turns a fault into a value, as §8.8 advises for sockets, cannot keep standard error clean.
24. **Small frictions.** A constructor of named fields is no function, so `fn(#(name, value)) = Http.Header(=name, =value)` was written three times; `if ... then Tcp.close(far) else Unit`, once.
