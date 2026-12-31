# Findings

The release 0.6.0's review of `f7594d0`, 2026-12-31: K, the cold reader, over the README, the module's page and the examples, and C, the code reader, over what changed since `f0e7209`. A line each until it is done, dropped, planned or a known issue. Each reader's whole list stands below the lines. What the third reader found enters with its fix.

## The lines

To fix in the code, by an agent:

- **C1** No case runs the forwarder of `writeRequest`'s page, and `writtenOn` filters headers another way than §9 has it. `writtenOn` writes on as the page does, and a case refuses `gzip, chunked`.
- **C4** No case holds that `OPTIONS` is compared exactly, in `target` and in `filePath`.
- **C6** `encoding` writes out what `Uri.percentEncode` does.
- **C7** `versionOf` and `statusOf` write `None` twice.
- **C8** `chunk` writes a line's ending another way than the rest of the module.
- **C9** `read` names two things in `bodyCopied` and in `bodiesAlone`.
- **C10** `beside` does not say that it is a megabyte of text.
- **K13** No example keeps a connection. `readRequestBody`'s example gives the bytes after a body to the next head's read.

To fix in words, by the session:

- **C2** `fetch` words `Truncated` by the bare word.
- **C3** `fetch` writes a URL that it refuses, a password in it too.
- **C5** `hasHost`'s comment claims the whole rule of RFC 9112, section 3.2, and the program checks the count alone.
- **K1** `writeResponse`'s example says that it closes the connection, and it does not.
- **K2** The page names no status for a server to answer each `Left` with.
- **K3** The page does not say that a kept connection with no more requests answers as a head cut short does.
- **K4** The page does not say that a write's `Protocol(Malformed)` is the program's own to tell from a read's.
- **K5** The page does not say that a reader answers a body whole. That none answers it in pieces becomes a known issue.
- **K6** `Version` has no order, and the page has a program compare versions. The page shows the comparison.
- **K7** "reads no body" does not say that a client leaves out the call.
- **K8** The page does not say what a server does with a body of unknown size for an HTTP/1.0 client.
- **K10** The README does not say where a program of `examples/` is copied from.
- **K12** The README tells how a checkout is linked, and shows neither the command nor the entry.
- **K15** Sentences read twice: the README's on an interim response and on a linked checkout, and the page's on a `limit` below 0, on a `Left` of either kind and on a path and a query.

Dropped:

- **K9** The site's page names its release, as the README says. That the page `make doc` writes names none is Ernest's, E2.
- **K11** A writer given fewer than 1 millisecond answers as `Tcp.write` does, whose page is silent: E5.
- **K14** A reader of `Set-Cookie` and one of `Connection`: §1 leaves the connection to the program, and no program has asked for the other.
- **K15**, the rest: the README's sentence on later releases of Ernest and the version it gives as an example are the template's, and the other sentences are as exact as their rules.

To carry to Ernest, each once its tracker is searched: C11 with E4, C12, C13, C14, C17, E1, E2, E3, E5 and E6. C15 was answered by ernest-language/ernest#162. C16 and E7 are what `Either` and `<-` cost where a step's error is worded, and ask for nothing.

## K's list

Cold reader K: `http` at f7594d0 on Ernest 1.0.0

I found no behavior of the library that breaks a claim of the README or of the module's page. Every README step worked. Seven programs of my own each compiled at their first build. The one defect is a sentence of the page that its own example does not keep. The rest is clarity, wants, and Ernest's.

The line numbers are those of the page `make doc` writes.

### Defects

**K1. The page, `Http.writeResponse`, example (L1247-1260).** "A server's handler that answers status 404, its phrase the body, and closes the connection after it". The handler writes a `Connection: close` header and returns; nothing closes the socket. Fix: "and says that it closes the connection", or add the `Tcp.close`.

### Matters of clarity, and what I wanted and could not find

**K2. The page never says what a server answers to each `Left`.** Place: "After a `Left`" (L54-57) and `Http.Error` (L278-300). "It may still write its answer, and then closes the connection." No status is named for any error but the missing `Host` (400, L467-469), and no example on the page answers a `Left`. I guessed 400 for `Malformed`, 414 for `LineTooLong`, 431 for `HeadersTooLarge`, 413 for `BodyTooLarge`, 408 for `Socket(Timeout)`, and a bare close for the rest (`dep/src/server.ern`, `refuse`). 414 is itself a guess, since `LineTooLong` is any first line. Fix: one line per constructor in `Http.Error` naming the status RFC 9110 gives it.

**K3. A kept connection that goes idle looks like a head cut short.** Place: `readRequest` (L452-460). After every clean exchange my server's next read answered `Socket(Closed)`, the same as for a client that died inside a head. A connection on which no byte came answered `Socket(Timeout)`, the same as half a head.
- Show: `( sleep 5 ) | nc -q 6 127.0.0.1 PORT` gets my server's 408, and `printf 'GET /hello HTTP/1.1\r\nHo' | nc -q 0 ...` logs the same `Socket(Closed)` as a finished curl.
- "A reader's `Left`, of either kind ... reads no more from that connection" also rules out reading again after an idle timeout.
- Fix: one sentence saying a server cannot tell the two and what it does, or an answer that says no byte was read.

**K4. One `<-` chain cannot tell whose `Protocol(Malformed)` it holds.** Place: `Http.SocketError` (L337-340), `writeResponse` (L1221-1226). Every socket example on the page chains reads and writes in one `Either(Http.SocketError, _)`. My server did the same, and answered the client `400 malformed` for its own response header, `X-Echo: a\r\nSet-Cookie: stolen=1`. Show: `curl -i http://127.0.0.1:PORT/badheader`. The write was rightly refused, and nothing was sent. Fix: a sentence that a write's `Left` is mapped apart from a read's, with the status a server gives it.

**K5. No reader gives a body piece by piece.** Place: "A body" (L59-80), `readRequestBody`, `readResponseBody`. The brief asked for a program that reads a body in chunks. The only way is the chunked coding decoded whole into memory, up to `limit`. A large upload or download cannot go to a file as it comes, and a chunked body with no end cannot be read at all: it ends in `Socket(Timeout)`, the bytes gone. The writers have pieces (`writeChunk`, `writeBody`) and the readers do not. Fix: one sentence in "A body" that the readers answer a body whole.

**K6. `Http.Version` has no order, and the page has the program compare versions four times.** Place: L147-149, L583-585, L1276-1278, L555-556. At the shell, `Http.Version(major = 1, minor = 0) < Http.http11` answers ``[missing-member] `<` needs Http.Version.compare, and Http.Version has no compare``. Both `examples/web_server.ern:338-345` and my server take the version apart and compare a tuple. Fix: `derives compare` on `Version`, or show the tuple idiom once on the page.

**K7. "reads no body" after `HEAD`.** Place: L77-80 and L640-642. "so a client that sent either reads no body". I had to guess that it means "does not call `readResponseBody`"; a call would wait for the `Content-Length` bytes that never come. Fix: say "does not call `readResponseBody`".

**K8. No writer leaves a body to run to the close.** Place: `renderResponse` (L991-993), `writeChunk` (L1276-1278). The readers read such a body, and the page forbids chunks to an HTTP/1.0 request. `writeResponse` with an empty body writes `Content-Length: 0`, so for a body of unknown size to a 1.0 client I wrote the head by hand with `Tcp.write` (`server.ern`, `/toclose`). Fix: a sentence saying what a server does there.

**K9. README L7, "The page names its release".** The published page does, in its footer (v0.5.0). The page `make doc` writes, `build/doc/http.md`, names none: its top says "*Since http 0.1.0.*", which I first took for the release, and its end "Generated by ern 1.0.0". Only the manual page's footer says `http 0.6.0-dev`. Fix: say where the release stands, and that "Since" is not it.

**K10. README L93, "a program is copied out of the package first".** Copied from where? After `make install` from a checkout the installed package holds only `build`, `LICENSE`, `package.conf`, `src` and `VERSION`: no `examples/`, no `docs/`. After `ern install` of the archive the examples stand under `lib/ernest/build/package/lib/http/examples/`, a path the README gives for the docs alone (L57). I copied from the checkout. Fix: name the path, and say a checkout's `make install` carries no examples.

**K11. A writer given fewer than 1 millisecond.** Place: `writeRequest` (L1135-1139). Each reader has a sentence for it; the writers have none. `Http.writeRequest(socket, request, <<>>, 0)` answers `Socket(Timeout)` at once and sends nothing (the server saw the connection close with no request), where the page says "its bytes may still be sent". Fix: one sentence.

**K12. README L91, the link.** Prose only. I had to guess `mkdir lib; ln -s ../../http lib/http` and the entry `{"name": "http", "version": "0.6.0"}`; both were right. Fix: show the two lines and the entry, as L43-55 does for the archive.

**K13. No example keeps a connection.** Every socket example passes `<<>>` and drops the bytes after (`_`). I wrote the loop from "The bytes after a head or a body" (L35-39) and it worked first time, pipelined requests included, but one example of a body's `carried` given to the next head's read would save the guess.

**K14. Smaller wants.** Nothing reads a `Set-Cookie` (the example parts it by hand, `web_server.ern:276-280`). Nothing reads `Connection` to say whether to keep the connection, which the page leaves to the program (L41-45); it cost me ten lines.

**K15. Sentences I read twice.**
- README L9: "The example's server sends no interim response, which is one of status 1xx."
- README L33: "Every file in it is root's and writable by its owner alone, so that what root unpacks by hand, with `tar`, stays root's."
- README L61: "use it once a release of the program names it."
- README L85: `0.3.0-dev`, where this checkout's `VERSION` says `0.6.0-dev`.
- README L91: "without the `-dev` that one between releases ends in"; and "Only `ern unpack` reads them".
- Page L47-52: "it answers from `carried` alone, with the head or the body that it holds whole or with the refusal of what it holds, and otherwise with `Socket(Timeout)`."
- Page L54: "A reader's `Left`, of either kind" (which two kinds?).
- Page L59-62: "a response's runs to the connection's close, as it does where its last transfer coding is not chunked."
- Page L243-244: "The most bytes of the first line, and of a header, the lines it is folded over among them".
- Page L603-605, three times: "A `limit` below 0 lets no body in, one of no bytes and that of a request whose headers frame none among them."
- Page L1126-1133: "A `Left` is `Socket(error)`" and, next paragraph, "The `Left` is `Protocol(Malformed)`".
- Page L1141-1151, the whole paragraph on writing a request on; "writes a request on" took a while to read as "forwards".
- Page L841-842: "A path and a query, the whole of an origin form and what follows an absolute form's scheme and authority, are percent-encoded before they are read."
- Page L933-934: "A path that does not begin with `/` is `None`, that empty path, an `OPTIONS` request's `*` and a `CONNECT` request's among them."
- Page L1399-1401, the two-digit year.

### Ernest's, and not this program's

**E1. Two messages I did not understand.** `Io.errorText` of a failed `Tcp.connectTls`, through the fetch example:
- `fetch.erc https://example.com:80/ CA` says `TLS client: In state hello at tls_record.erl:524 generated CLIENT ALERT: Fatal - Unexpected Message {unsupported_record_type,72}`.
- `fetch.erc https://self-signed.badssl.com/ CA` says `TLS client: In state certify at ssl_handshake.erl:2314 generated CLIENT ALERT: Fatal - Bad Certificate selfsigned_peer`.

**E2. `ern doc` writes no package release into the CommonMark page**, though `ern doc --man` writes it into the manual page's footer. This is the root of K9.

**E3. A doc example of declarations ends in a bare name.** The page's socket examples end in `serve`, `post`, `forward`, `stream`, which I first read as a slip. The guide's §7.1 tells of `// =>` and `// refused:`; only report §11.2 says "an example ends with an expression".

**E4. `Io.errorText` is terse for a socket.** It gives `closed` and `truncated`, so a message reads "cannot read the response's body: truncated". `examples/fetch.ern:429-433` rewords `Closed` itself.

**E5. `Tcp.write(socket, bytes, 0)` answers `Left(Io.Timeout)` and sends nothing** (`zero/zero.ern`). Guide §8.8 says "A write given while the host holds nothing returns at once" and nothing of a time below 1.

**E6. A fault under `Process.run` is still printed.** It comes back as a `Reason` and is also written to standard error with its trace, so a program that probes on purpose cannot keep its output clean.

**E7. Where the language made my code longer.**
- `Process.run` around an `Either` gives `Right(Right(..))`, `Right(Left(..))`, `Left(reason)`: a three-clause match in every program.
- Each `Tcp` call inside an `Either(Http.SocketError, _)` chain needs `Either.mapLeft(..., Http.Socket)`.
- No `if` without `else`: `if List.isEmpty(rest) then Unit else Clock.sleep(400)`.

I met no refusal I did not understand and no defect of the toolchain. The pages of the installation I used (guide §0-4, §8.7-8.8, §9; report §11.2) answered what I asked.

### What I could not try
- The published 0.6.0 archive and its download; see the stand-in above.
- The `sudo` lines (README L63), and the claim that four targets need git (L61).
- `make clean` removing an unpacked package, and `make release` carrying one (L87, L95): `http` names none.
- A later major release of Ernest.
- The example's cap of 10,000 sessions, its ten-minute forgetting, and its wait at the limit of open files.

### What I tried that worked

**Building.**
- `make`, `make lib`, `make doc`, `make examples`, `make format`: all exit 0 and leave the tree clean.
- `make test`: exit 0, 178 cases of `Http` and 61 of the document checker, 0 failed.
- `make release` refuses `0.6.0-dev` with a line I understood.
- With no `ern` on `PATH`, and under `ERN=` naming Ernest 0.17.2, each target stops with a clear line naming both releases. `ERN=path/to/ern make` works.
- `man -M build/man Ernest.Http` renders, escapes intact.

**Installing.**
- `make install` into my copy; `man Ernest.Http`; both examples copied out, built and run with no `package.conf`; `make uninstall` removes the library and the page.
- The link as `lib/http` builds and runs. After the checkout's `make clean` the dependent says `http 0.6.0-dev is under lib and not built; ern build builds it`, and builds again.
- With the stand-in archive: `sha256sum -c`; every entry `0/0`, `644` or `755`; `man -M docs/man Ernest.Http` in the unpacked directory; `ern install` keeps `docs/modules/http.md` and the manual page and writes `share/man/man3`; `ern uninstall http` removes them; the three steps for a program with a `package.conf` work as written.

**The examples.**
- `web_server` by hand: curl with a jar counts visits; `HEAD`; 400 with no `Host` under HTTP/1.1 and 200 under 1.0; garbage gets 400; a second instance says `address already in use`; 400 visits at 50 at once all 200.
- `fetch` of `https://httpbin.org/json` and of its own server; its refusals of bad URLs, a missing or empty certificate file, a refused port, a body that is no JSON.

**My server and client** (`server.ern`, `client.ern`; curl and nc in `scripts/curls.sh`).
- Seven exchanges on one connection; three requests sent at once, read through `carried`.
- Bodies by `Content-Length`, in chunks, in pieces by `writeBody`; `Expect: 100-continue`; an interim 103 read past; 204; a folded response header read with one space.
- A body to the close; `Socket(Closed)` for a `Content-Length` or a chunk cut short; `Protocol(Malformed)` for a chunk ended by a line feed alone.
- The limit counts the wire: chunks pass at 36 and fail at 35; a body to the close passes at 18 and fails at 17.
- The page's forwarder, pasted (`pasted.ern`), in front of my server: chunked in, `Content-Length` out; `gzip, chunked` refused.
- The page's `readResponse` example, pasted, fetched `example.com`.

**Each error a reader answers** (`probe.ern`, `frames.ern`, `drip.ern`).
- Refusals come when the page says: a first line past the limit after 1 ms with no line feed sent; the eleventh header at its first byte; a request's folded header at its line feed; `Content-Length` past the limit before any body; a chunk that cannot fit at its size line.
- The milliseconds bound the whole head and the whole body: 408 at 3001 ms for a byte each 400 ms; a dripped response times out at 1002 ms.
- Given 0 ms, the readers answer from `carried` alone.
- Some 60 framings read as the page says, among them `+3`, `1_0`, `0x3`, a full-width digit, two differing `Content-Length`s, `chunked` twice, `chunked;q=1`, both framings, HTTP/1.0 with chunks, and trailers and extensions past the limit.
- The writers answer `Protocol(Malformed)` for a value with a line feed before anything faults, and fault with clear causes for a name, a method, a target, a status and a body under `chunked`.

**Over TLS** (`tls.ern`, `scripts/tls.sh`, a certificate of my own). `Socket(Truncated)` for a client killed inside a head and for a server killed inside a body to the close; a `Right` after `Tcp.close`.

**Size.** 50 MB by `Content-Length` in 0.3 s; 100 MB in 1,600 chunks in 0.3 s; 200,000 one-byte chunks in 44 ms; nothing quadratic.

**The pure functions**, at the shell: `parseRequest`, `parseResponse`, `header`, `elements`, `cookies`, `target`, `filePath`, the renderers and their faults, `chunk`, `reason`, `date`, `parseDate` with the 50-year rule on today's date. Each as the page says.

No process of mine is left running. Each server was stopped by its process number.
## C's list

Code reader's list, `f0e7209` to `f7594d0`.

`make test` passes there: 61 cases in `tools/docs`, 178 in `Http`. I found no section of the design the code does not keep, no code that lacks a section, and no `foreign fn`. The silent changes in Ernest's 0.17.2 and 1.0.0 notes leave no wrong answer in the module. I broke `src/http.ern` in 125 ways: the tests caught 111, the compiler refused one, and 13 passed. Five of the 13 are in C1 and C4. The notes at the end cover the other eight.

### Defects, and tests that pass with what they test broken

**C1. Nothing runs the forwarder on `writeRequest`'s page, and the test beside it does something else.**
- Place: `src/http.ern:2056-2076` (`fn forward`), and `writtenOn` at about line 5522.
- Quote: "`if List.size(codings) > 1 then`", "`others <> [sized]`".
- Wrong: a user copies this program to avoid request smuggling, but it has no `// =>`, so `ern test` only compiles it. Three breaks each pass all 178 cases:
  - `> 1` made `> 9`, which forwards a gzip body undecoded;
  - `Content-Length` no longer added;
  - the old framing headers kept.
- `writtenOn` has a filter of its own that writes an empty chunked body on without `Content-Length: 0`, and expects `[host]`. Design §9 says the program gives that header.
- The page's program is right today. I ran it over the loopback with six requests, and each came out as the page says.
- Fix: have `writtenOn` use the page's `forward` and expect `host :: sized("0")`, with a case for `gzip, chunked` refused.

**C2. `fetch` words the new TLS error as one bare word.**
- Place: `examples/fetch.ern:429-433`.
- Quote: "`Io.Closed -> "the connection closed"` / `| _ -> Io.errorText(error)`".
- Wrong: `Truncated` is new in 1.0.0 and falls to the second clause. The user is not told that the connection ended without the closing alert.
- Shown: against a TLS server that closes without the alert, `fetch https://localhost:18443/cut cert.pem` writes `fetch: cannot read the response's body: truncated`. With the alert, the same body is reported whole.
- Fix: add `| Io.Truncated -> "the connection ended without the server's closing alert"`.

**C3. `fetch` writes a password to standard error** (the lines are older than the range).
- Place: `examples/fetch.ern:287`, and by the same means 271 and 289.
- Quote: "`Left("a URL with user information is refused: \{url}")`".
- Wrong: 1.0.0's `Io.Invalid` leaves out a host that holds `/` or `@`, since a URL may hold a password. This program writes the whole URL.
- Shown: `fetch http://user:secret@127.0.0.1:18080/x cert.pem` writes `...is refused: http://user:secret@127.0.0.1:18080/x`.
- Fix: leave the URL out of the text at 287. At 271 and 289, leave it out where it holds an `@`.

**C4. No case holds that `OPTIONS` is compared exactly.**
- Place: `noForm`, about line 2665, and `filePaths`.
- Quote: "A method is compared exactly, so that `connect` is no `CONNECT`".
- Wrong: only `connect` has a case. Comparing `OPTIONS` in any case, in `target` or in `filePath`, passes every test.
- Fix: add `#("options", "*")` to `noForm`; I tried it, and it fails under the `target` break. For `filePath`, add `#("options", "http://example.org")`, which is `/srv` today.

**C5. `web_server` answers 200 to an invalid `Host`.**
- Place: `examples/web_server.ern:336-345`.
- Quote: "Whether the request carries the `Host` header as RFC 9112 §3.2 has it: once".
- Wrong: that section also has a server answer 400 to a `Host` with an invalid value. The file's head says the value is not checked, but this comment claims the RFC's whole rule.
- Shown: `Host: a b/c` gets `HTTP/1.1 200 OK`. `Uri.parseAuthority("a b")` is `None`.
- Fix: `[host] -> Option.isSome(Uri.parseAuthority(host))`, or have the comment say that only the count is checked.

### Clarity

C6 to C8 pass all 178 cases as I propose them.

**C6. `encoding` writes out by hand what the library does.**
- Place: `src/http.ern`, `encoded` and `encoding`, about lines 1587-1624.
- Quote: "`$" -> Some(#($2, $2))`", and 11 more rows.
- Wrong: this is `Uri.percentEncode` for twelve characters, returned as pairs of digits.
- Fix: `let unwritten = String.toList('"%<>[\\]^`{|}')`, and in `encoded` a clause `char :: rest when List.contains(unwritten, char) -> String.toList(Uri.percentEncode(String.toUtf8(String.fromList([char])))) <> encoded(rest)`. The table goes. With C7, the file is 23 lines shorter.

**C7. `versionOf` and `statusOf` write `None` twice.**
- Place: `src/http.ern:515-540`.
- Quote: "`if isDigit(major) && isDigit(minor) then ... else None | _ -> None`".
- Fix: put the test in the clause's guard, as `requestLine` does.

**C8. `chunk` writes a line's ending another way than the rest of the module.**
- Place: `src/http.ern:1984-1987`.
- Quote: "`<> String.toUtf8("\r\n")`".
- Wrong: the rest of the module's code writes a short constant as `<<"\n":utf8>>`.
- Fix: `<<"\r\n":utf8>>`.

**C9. `read` names two things.**
- Place: `bodyCopied(read : Either(...))` at about 1018, and `bodiesAlone` at about 5030.
- Wrong: around `bodyCopied`, `read` is the function that reads the socket; its parameter is a result. In `bodiesAlone`, `fn(#(read, _)) = #(read == body, ...)` hides the case's own function `read`.
- Fix: `answer` in the first, `kept` in the second.

**C10. `beside()` does not say what it is.**
- Place: `src/http.ern`, about 3505.
- Wrong: it is a megabyte of text.
- Fix: `megabyte()`.

### Ernest's

**C11. The words of `Truncated` say nothing of a connection** (Appendix E.1). `Io.errorText` gives `truncated`, which after "cannot read the response's body:" reads as if the body were at fault. Each program over TLS has to word it itself (C2). Ask: words that name the connection.

**C12. A test of `Truncated` cannot be made in Ernest alone.** The library makes no certificate, and by E.18 (read, not tried) a socket sends its alert however it ends. So `truncatedHead` and `truncatedBody` use a faked `read`, and no case runs over TLS. I checked the real thing for a body that runs to the close, with openssl and a Python server. Ask: a certificate for tests, or a page that shows how.

**C13. A literal's bytes have two spellings, and no page chooses.** `String.toUtf8("a")` and `<<"a":utf8>>` give equal bytes. The module writes the first at 115 sites and the second at 6 in its code. Report §5.11 and `guide/style.md` do not say which (principle 2). Ask: a sentence in the style guide.

**C14. A byte has no literal in a guard or a comparison.** `<<"\r":utf8>>` works as a pattern, but a bound byte is compared as `byte != 0x0D && byte != 0x0A`. The module's code has 30 such constants on 13 lines, and `isTokenByte` needs a comment to say which characters they are.

**C15. Parting text at an ASCII character takes a round trip.** `String.split` parts at graphemes, so a protocol's text goes `String.toUtf8`, a split of `Bytes`, then `String.fromUtf8Lossy`, with a comment that nothing is lost. Three places: `elements`, `cookies`, and `web_server`'s `cookiePair`.

**C16. Two forms recur.**
- `Either.mapLeft(..., fn(error) = "cannot ...: \{...}")`: 16 sites in the two examples.
- `let _ <- if ... then Left(...) else Right(Unit);`, to refuse in the middle of a `<-` block: 2 sites, `fetch.ern:215` and `writeRequest`'s page.

**C17. A library's tests stand in the form its users load.** `http.erc` is 742,760 bytes, and 231,820 with the tests cut from the source. I saw no difference in start time. Eight of the module's doc examples take a socket or a network and are only compiled, which is how C1 goes unseen.

### Notes

- **The other eight that passed:**
  - Five change no answer the design promises: two copies made or left out, the size cap at `limit` instead of `limit + 1`, and two size-line guards.
  - One is the line-feed search, already in `docs/known_issues.md`.
  - Two add a clause of their own that no case covers: `Io.Other` taken as a body's end, and `Truncated` worded as `closed`.
- **Checked and right:**
  - a size line of 400,000 digits takes 27 ms, against the comment's "some 25";
  - 5,000 visits to `web_server` took 0.42 s, so "a second or two" for 10,000 holds.
