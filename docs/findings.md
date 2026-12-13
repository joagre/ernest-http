# Findings

The release 0.2.0's review: K, the cold reader, over commit `0237fd8`, 2026-12-13. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## The lines

- **K1** `VERSION` says 0.1.0 under `## 0.2.0, unreleased`. Dropped: the release step sets `VERSION` before the tag (`docs/release.md`, *The release*).
- **K2** `examples/fetch.ern` and the page's example under `readResponse` take a 1xx for the final response. To fix: each reads again while the status is 1xx, given the bytes as `carried`.
- **K3** The design and the page do not say that a `Left` loses the bytes the read took. To fix: a sentence in design §8 and on the page.
- **K4** Chunks are written to an HTTP/1.0 request, and no writer writes a body that runs to the close. To fix: a sentence at `writeChunk`; the missing writer a line of `known_issues.md`.
- **K5** No sentence says the library keeps no connection and reads no `Connection` header. To fix: a sentence in design §1 and the page's head; the looping example dropped.
- **K6** The README's *Installing* does not say the archive must stand under `lib/` before `ern unpack`. To fix.
- **K7** *Since 0.1.0.* does not say it counts the package's releases. Carried to Ernest as joagre/ernest#75.
- **K8** The archive carries `http_head` compiled and not its source. To fix: the README says where the source stands; the archive's contents dropped.
- **K9** The archive carries `assets/social.png`. The template's Makefile: carried to the template as joagre/ernest-template#37.
- **K10** The README's paragraph on `make test`'s forms is for a contributor. The template's words: carried to the template as joagre/ernest-template#37.
- **K11** The README's "A file not called `ern` is not reached this way". The template's words: carried to the template as joagre/ernest-template#37.
- **K12** `fetch`'s failure line shows `Json.UnexpectedByte(...)`. To fix: the example words `Json.Error`, which K21's line names.
- **K13** "passes its `Limits`" reads as "meets them". To fix: "exceeds" where the page and the design mean it.
- **K14** `target`'s "such a target" points six sentences back. To fix.
- **K15** README sentences read twice. Lines 7 and 72 to fix; lines 51, 53, 66 and 76 the template's words, carried to the template as joagre/ernest-template#37.
- **K16** Nine sentences of the page read twice. To fix.
- **K17** Two sentences of the examples' comments read twice. To fix.
- **K18** The by-hand route from `examples/` leaves its files in the checkout. Dropped: the files are the ones the person names, and the commands say where they are written.
- **K19** `ern run`'s `--package-dir` help leads nowhere for a package's own example. Carried to Ernest as joagre/ernest#76.
- **K20** TLS failures in the host's words. Dropped: joagre/ernest#55 decided it, its verdict agreed.
- **K21** `Json` has no words for its `Error`. Carried to Ernest as joagre/ernest#77.
- **K22** `ern install` of a package written for an earlier release says nothing of the release. Carried to Ernest as joagre/ernest#78.
- **K23** A hole takes a name only. Dropped: joagre/ernest#59 decided it, its verdict agreed.
- **K24** "within `ms` milliseconds" promises more of a write than the host keeps. To fix: a sentence at the writers pointing at `Tcp.write`'s.

## K's list, whole

Every step the README gives worked on the first try, and the module page kept every claim K tested. Two defects, one a release matter to confirm, and the rest clarity.

What K ran: Ernest installed from its archive; the clone's `make`, `make test`, `make doc`, `make examples`, `make release`, `make format`, `make lib`, `make clean`, `make install`, `make uninstall`, and `ERN=path make`; the archive's checksum, `tar xzf`, `man -M docs/man Ernest.Http`, `ern install`, `man Ernest.Http`, `ern uninstall http`; both examples three ways; a project of its own naming `http` in `package.conf`, a keep-alive server driven with curl and nc, and about 120 probes of the page's claims over the loopback. Not verified: the messages of an `ern` before 0.14.0, the `sudo` route, the sessions' forgetting, an IPv6 fetch.

### Defects

**K1. The commit builds as 0.1.0, a version already published with other contents.** `VERSION` says `0.1.0` while `CHANGES.md` heads the work `0.2.0, unreleased`; `make release` writes `build/http-0.1.0.tar.gz` with digest `ad46b3a2…` where the published one has `c741cc3e…`; `make install` enters this code as `http 0.1.0`. The published 0.1.0 does not install under 0.14.0: `ern install http-0.1.0.tar.gz` gives 40 errors (`unknown type Optional`), then `ern install: http 0.1.0 does not build, and http 0.1.0 stays`. Fix: `VERSION` says `0.2.0` before the archive is cut, or confirm the release step does it.

**K2. `examples/fetch.ern` reports an interim response as the final one.** (`examples/fetch.ern` lines 207 to 213; the page's `Http.readResponse`: "A client that reads one reads again for the response after it".) Against a server whose `/hints` sends 103 and then 200 with a body, `ern run fetch.erc http://127.0.0.1:18474/hints CA` prints `status: 103 Early Hints`, `content type: none`, `body: 0 bytes`, `fetch: the body is not JSON: Json.UnexpectedEnd`, and exits 1. The page's own `fetch` under `Http.readResponse` has the same gap. Fix: read again while the status is 1xx, giving the bytes as `carried`.

### Clarity: wanted and could not find

**K3. What a `Left` leaves on the connection.** (The page's **Waiting**, and `readRequest`.) A read that meets its milliseconds drops the bytes it took, so a server that polls with a short time and reads again gets `Malformed` from a sound request. The client sends `GET /first HTTP/1.1\r\nHost: a`, waits 500 ms, then sends `\r\n\r\n`; the server's `readRequest(…, 200)` then `readRequest(…, 2000)` answer `#(Left(Socket(Timeout)), Left(Protocol(Malformed)))`. `Tcp`'s page says "A wait that times out takes nothing"; this page says nothing either way. Fix: a sentence under **Waiting**, "After a `Left` the bytes read are gone, and the connection is closed".

**K4. A body of unknown length to an HTTP/1.0 client.** (`http11`, `writeChunk`, `renderResponse`.) `http11` says a server answers a 1.0 request in 1.1. The `stream` example sends `Transfer-Encoding: chunked` whatever the request's version, which RFC 9112, section 6.1 forbids toward a 1.0 request. The writer cannot write the alternative, a response with no `Content-Length` whose body runs to the close: with neither header it adds `Content-Length`. The library reads such a response and cannot write one. Fix: a sentence at `writeChunk` saying chunks answer an HTTP/1.1 request only, and a way to write a head with no `Content-Length` or a line saying there is none.

**K5. That `Connection` and `Host` are the caller's.** (The page's head.) No sentence says the library reads no `Connection` header, sends no `Host`, and leaves keeping or closing the connection to the program. Every example closes after one exchange; K assembled the keep-alive loop from three paragraphs. Fix: one sentence in the page's head and one looping server example.

**K6. README, *Installing*: "and `ern unpack` puts it under `lib/`".** It does not say the archive must first be downloaded to `lib/http-<version>.tar.gz`; K guessed that `ern unpack` fetched the `url`. Its refusal put K right. Fix: "once the archive stands at `lib/http-<version>.tar.gz`".

**K7. The version a page describes.** (The page's *Since 0.1.0.*; the manual page's footer, "Ernest 0.14.0".) Nothing says which release of `http` the page documents, or that "0.1.0" counts the package's releases and not Ernest's; Ernest's `Tcp` page also says *Since 0.1.0.* Fix: "Since http 0.1.0", or the package's version in the head.

**K8. The Erlang source of `http_head`.** (README: "the package's archive carries it compiled".) The archive holds `ebin/http_head.beam` and no `.erl`, so the part that reads every head cannot be read or rebuilt from what `ern install` leaves. Fix: carry the source in the archive, or say where it is.

**K9. Half the archive is a picture nothing reads.** `assets/social.png`, 525 KB of 1.0 MB; `assets/README.md` says GitHub takes it "not from this file". Fix: leave it out of the archive.

### Clarity: messages not understood

**K10. README, the paragraph that opens "`make test` reads the project's history by its own forms".** Read three times, with no idea what a user of the library is to do with it. Fix: move it to a contributor's document, or open it with who it is for.

**K11. README: "A file not called `ern` is not reached this way."** First read as "`ERN` must name a file called `ern`". `ERN=K/alt/ern14 make test`, a link named `ern14` with no `ern` on `PATH`, passes whole. Fix: drop it, or say "a test that runs `ern` by name would not find one called otherwise".

**K12. `fetch`'s failure line.** `fetch: the body is not JSON: Json.UnexpectedByte(byte = 60, at = Json.Position(line = 1, column = 1))`, a constructor with a decimal byte where the example's other errors are words. Fix: "an unexpected `<` at line 1, column 1".

### Clarity: sentences read twice

**K13. The page's head: "A head that passes its `Limits` is refused at the bytes that pass them".** "Passes its limits" reads first as "meets them". The verb recurs in `readRequest` and `readRequestBody`. Fix: "exceeds".

**K14. `Http.target`: "RFC 9112, section 3.2 has a server answer such a target with a 400 or a redirect, and `target` reads it instead."** "Such a target" follows a sentence on schemes and IP literals; its referent is six sentences back. Fix: "a target with such raw characters".

**K15. README sentences.** Line 7: "the body from the bytes the head's read took past the head." Line 51: "at `ern unpack` from 0.14.0 on, and at `ern build` before it." Line 53: "`make install` writes where only root may when an application's `PREFIX`, or for a library the installation of the `ern` that runs, is such a place", an application's `PREFIX` in a library's README, and "each line ends with it". Line 66: "with a release of ern and each file it carries committed". Line 72: "the package" is first a package the program loads, then `http` itself, and "the program" is the library; with `"packages": []` the paragraph's first half is about nothing. Line 76: "with one argument, `build/examples/<program>` followed by the Makefile's `EXAMPLE_SUFFIX`, the path it writes."

**K16. The page's sentences.** Line 47: "Nor has one to a `HEAD` request, which its reader cannot know". `Limits`: "of any of its lines, the line ending among them, and of its header lines together, theirs among them." `readRequestBody`: "a header that names no coding is read as naming another last"; "the last two of which may be absent". `target`: "A target's path may begin `//`, and `Uri.toString` faults for such a reference."

K16, continued. `filePath`: "An empty path is `/` where the target has a scheme, but in an `OPTIONS` request, whose empty path stays empty", "but" meaning "except". `renderResponse`: "The writer knows no request. A response to `HEAD` is given an empty body and, among its headers, the `Content-Length` a `GET` would get, which the writer would otherwise write as 0". `renderRequest`: "and it is read from the headers given, before a `Content-Length` is added." `writeBody`: "any later piece of a body whose head, with its first piece, `writeRequest` or `writeResponse` wrote." `reason`: "`Not Found` for 404, RFC 9110's among them".

**K17. The examples' comments.** `examples/web_server.ern` lines 10 to 14, one sentence of 60 words ("Called with a path, it runs itself: …"). `examples/fetch.ern` lines 371 to 375: "the file of certificates, which `connectTls` reads before it dials, that cannot be read or holds no certificate, which it answers as `Other`, …", read three times.

**K18. What the by-hand route leaves in a checkout.** Following the comments in `examples/` writes `web_server.erc`, `fetch.erc`, `visits.txt`, `shape.txt` and `jar` there; `make clean` removes none, and the last three show as untracked. Fix: `make clean` removes `examples/*.erc`, and says so.

### Ernest's, not the program's

**K19. The `--package-dir` help leads nowhere for a package's own example.** In the extracted archive's `examples/`, with `http` not installed, `ern run web_server.erc v.txt` says `no module Http, which WebServer uses, on the load path; started outside any package, ern run read the installation's package, and --package-dir …/http-0.1.0 reads the one web_server.erc stands in`. Following it gives `ern run: no module Http, which WebServer uses, on the load path` and no more, since a root package's own `build` is not on the load path; `--load-path …/http-0.1.0/build` makes it run. Ask: where the missing module is the root package's own namespace, name `--load-path <dir>/build` or `ern install`.

**K20. TLS failures in the host's internal words.** `TLS client: In state wait_cert_cr at ssl_handshake.erl:2314 generated CLIENT ALERT: Fatal - Bad Certificate selfsigned_peer`, and for a plain server `… Unexpected Message {unsupported_record_type,72}`. Ask: words such as "the certificate is not trusted" and "the far end does not speak TLS".

**K21. `Json` has no words for its error.** No `Json.errorText`, so a program prints `Json.UnexpectedByte(byte = 60, …)` through `Io.show` or words it itself, as `Http.errorText` and `Io.errorText` spare it elsewhere.

**K22. `ern install` of a package written for an earlier release.** The published `http-0.1.0.tar.gz` names `"ernest": "0.13.0"`; under 0.14.0 it gives 40 errors in the package's source, and none says the likely cause. The last line, `http 0.1.0 does not build, and http 0.1.0 stays`, reads as a contradiction where both archives carry one version. A first run piped into `head` ended `ern install` mid-work and left the failing package in place of the working one, as the report allows.

**K23. A hole takes a name only.** `"\{Io.show(read)} in \{took} ms"` is refused, so each computed text needs a `let`; K's probes have about fifteen, and both examples do the same.

**K24. `Tcp.write`'s milliseconds do not bound a first write.** A 64 MB `Http.writeResponse` with 300 ms, to an end that reads nothing, answers `Right(Unit)` at once; `Tcp.write`'s page says so ("The host takes a write whole, whatever its size"). So "Writes … within `ms` milliseconds" on Http's page promises less than it reads, and the host holds the 64 MB. A sentence at `Http.writeResponse` pointing at this would help; the holding is Ernest's.
