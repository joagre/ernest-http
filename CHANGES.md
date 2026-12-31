# Changes

Each release's note, newest first, from the first release on. Between releases, the first section says what the next release will change. A `§` after a change is the section of `docs/design.md` that states it. In the repository, `docs/release.md` says what a section holds and when it is written.

## 0.6.1, unreleased

- Where no `ern` can be run, `make` names the releases of Ernest that the README names: the one Http's `package.conf` names, or a later one with the same major number. It said "or later", and a release with a higher major number may refuse Http: README, *Building*.

## 0.6.0, 2026-12-31

Http brought to Ernest 1.0.0. Over TLS, Ernest now tells a connection that was cut from one that was closed, and Http no longer answers a body that was cut as a whole one.

**Moving from 0.5.0.** What a program that uses it changes:

- A program that uses Http needs `ern 1.0.0`, the release Http's `package.conf` names, and changes as the 1.0.0 section of `share/doc/ernest/CHANGES.md` in Ernest's installation says: README, *Installing*.
- Over TLS, `readResponseBody` answers `Left(Http.Socket(Io.Truncated))` for a body that runs to the connection's close, where the connection ended without the server's closing alert. It answered `Right` with the bytes that had come. Some servers never send the alert. A client gets no body from such a server unless `Content-Length` or the chunked coding frames it: `docs/design.md`, §9.
- Over TLS, a reader answers `Left(Http.Socket(Io.Truncated))` where the connection ended in the middle of a head or of a framed body, or before a head began, without the far end's closing alert. It answered `Left(Http.Socket(Io.Closed))`. Some clients never send the alert, so a server that treats `Io.Closed` as the ordinary end of a connection treats `Io.Truncated` the same: §8, §9. `socketErrorText` words the new error `truncated`.
- A proxy, or another program that forwards a response, looks at its `Transfer-Encoding`. Where that names any coding but `chunked`, the program decodes the body or refuses the response, since `readResponseBody` answers such a body still coded. The page of 0.5.0 told only a program that forwards a request to do this, so a proxy written from it may forward a coded body with nothing that says it is coded: §9, and `readResponseBody`.
- A client begun from `examples/fetch.ern` of 0.5.0 or an earlier release writes each URL that it refuses to standard error, with the password it may hold, and words a connection cut over TLS as `truncated`. Take `targetOf` and `errorText` from this release's program.

The other changes, each where it is read:

- The pages say that over TCP a response's body that runs to the connection's close may have been cut short, and that no reader can tell. This is so on every release, and no page said it. On 0.5.0 and earlier releases it is so over TLS too, GHSA-f9v9-rhgj-4x46 of Ernest's. A client that must have the whole body takes only one that `Content-Length` or the chunked coding frames: §9, and `readResponseBody`.
- The pages say that a body that runs to the connection's close also ends where the program itself ends the socket from another process, as a watchdog does, over TLS too. This is so on every release: §9.
- The bytes answered after a body no longer keep the body in memory where they are fewer than it. Part of a next request, read with a body of 1 MB before it, kept that 1 MB for as long as the program held those bytes: §9.
- The module's page says which status a server answers each refusal with, that a reader answers a body whole, that its `limit` does not bound the memory that reading takes, and how a server keeps its connection from one request to the next: *After a `Left`*, *A body*, and `readRequestBody`.
- `make install` and `make uninstall` refuse a `DESTDIR`, as they refuse a `PREFIX`, before anything is built. They passed over it without a word, and `ern install` wrote into the installation of the `ern` that runs, or `ern uninstall` took the package out of it: README, *Building*.
- Where no `ern` can be run, as where none is on your `PATH`, each target of `make` that needs one says so, with the release it needs, where Ernest is found and `ERN=path/to/ern`. It ended in `make: ern: No such file or directory`: README, *Building*.
- `make` takes an `ERN` that begins with `~`, `make test ERN=~/opt/ernest/bin/ern`, in a shell that leaves the `~` in it, as zsh and dash do. `make test` ended there in an error that named no remedy: README, *Building*.

## 0.5.0, 2026-12-28

Http brought to Ernest 0.17.0, after a review of the whole repository. A head is now read in Ernest alone, and a body whose framing two readers could take two ways is refused. Several of the changes close what a far end could use against a program on 0.4.0 or an earlier release, so a program that faces a network moves to this one.

**Moving from 0.4.0.** What a program that uses it, or a machine that holds it, changes:

- A program that uses Http needs `ern 0.17.0`, the release Http's `package.conf` names, and changes as the 0.17.0 section of `share/doc/ernest/CHANGES.md` in Ernest's installation says: README, *Installing*.
- `writeRequest` and `writeResponse` answer `Left(Http.Protocol(Http.Malformed))`, and write nothing, for headers whose framing a body's reader refuses, where they faulted: a program that caught the fault matches the `Left`, §11.
- A program that writes a body longer than the `Content-Length` it gives beside it faults, where the body was written whole. It gives the body's own size, or leaves the header out, and the writer counts: §11.
- A program that reads a message and its body and writes them on, as a proxy does, leaves out the `Content-Length` and `Transfer-Encoding` headers it came with, and the writer frames the body it is given. To a request's empty body that came framed the program gives `Content-Length: 0`, since the writer writes none. This is so on every release, and no page said it. Where the program keeps a `Transfer-Encoding: chunked`, a body that is not empty faults the writer, and an empty one lets a client write a request that the program never saw on the connection to the next server: §9, and `writeRequest`'s example.
- A program that writes `Http.Limits(...)` gives `headerCount` too, the most headers a head may hold: §3.
- A server begun from `examples/web_server.ern` of 0.4.0 or an earlier release ends, with status 0, once its open files run out, which a client that only opens connections can bring about. It takes any session id a client sends, so that whoever plants a cookie knows the session, and it keeps a session for every visitor with no bound. It answers a request that carries no `Host`, or two, as any other. Take its processes from this release's program: `SessionMsg` and the store, the acceptor and what calls it, `handle` with `hasHost` and `closeAfterReading`, and `sessionCookie`.
- A client begun from `examples/fetch.ern` writes a server's text to the terminal as it came, its control characters among it, and reads as many interim responses as come in its ten seconds, and past a 101. Take the report, `finalResponse` and the `fetch` that calls it from this release's program.
- A directory that root unpacked by hand, with `tar`, from the archive of 0.4.0 or an earlier release can belong to another user, who can change what stands there. `ls -l` in it shows the owner. Remove such a directory, take out what root installed from it, by `ern uninstall http` run as root, and install from this release's archive. What `ern unpack` or `ern install` wrote from an archive is the user's who ran it, and may stay: README, *Installing*.

The other changes, each where it is read:

- A head of more than 100 headers is `HeadersTooLarge` under `defaultLimits`, where only their bytes were limited. A header takes memory beside its bytes, so a far end that opened some hundred connections, and sent each 21,800 headers of 3 bytes, could end a program for want of memory. A server or a client on 0.4.0 or an earlier release is open to it: §5.
- A body whose head carries `Transfer-Encoding` in a version below HTTP/1.1 is `Protocol(Malformed)`, and a writer refuses such a head. It was decoded, where another reader of the same bytes may take them for a body without framing and so begin the next message elsewhere: §9.
- A line of the chunked coding ends in a carriage return and a line feed, and in nothing else. A line feed alone ended one too, and a carriage return was let stand in a chunk's extensions, which another reader may read otherwise. A server on 0.4.0 or an earlier release behind a proxy that reads either otherwise can be sent a request the proxy never saw: §9.
- A chunk's size line is read in memory that does not grow with it, where a line of 10 MB, within a body's limit of as much, took a program to 1 GB: §9.
- A chunked body that cannot fit its limit is refused at once, where some waited for the deadline: §9.
- What follows a `Content-Length`'s bytes is read as the next message, so a program that forwarded a body longer than its head said let the body's sender write a message of its own on the connection. The writers refuse such a body: §11.
- A program that forwards a head it did not read the body of, as in the answer to a `HEAD`, gets `Left(Http.Protocol(Http.Malformed))` for a `Content-Length: 5, 5` that the far end wrote, where the writer faulted: §11.
- `cookies` and `cookie` part a `Cookie` header at every `;` and at the first `=`, where a combining mark, or another character that joins with one, hid it. A server on 0.4.0 or an earlier release could see other cookies than a proxy before it: §7.
- A response's header folded over many lines is read in time that grows with its bytes, where each fold read the header again from its start: §5.
- A text kept from a head, a cookie's value in a store of sessions, a list's element or a body holds no memory of what was read with it, where one of more than 64 bytes held all of it: §5, §7, §9.
- The module is Ernest alone. The archive holds no Erlang and no `ebin/`, and a checkout linked under a dependent's `lib/` needs no `make lib`: README, *Building*; §2.
- The programs of `examples/` say how they are run under Ernest 0.17, which refuses to build one from within `examples/`: README, *Building*.
- Every file of the archive is root's, by number, and writable by its owner alone, where it named the user who made the archive: README, *Installing*.
- `target` answers `None` for an authority with more than a port after an IPv6 address, `[::1]8080` in a `CONNECT` request or `http://[::1]8080/`, where the host was read as `::1]8080`: §6.

## 0.4.0, 2026-12-23

Http brought to Ernest 0.16.0, its module unchanged from 0.3.0 but for its doc comments: the module's doc block is written `//!`, and two examples are laid out as 0.16.0's `ern format` lays them.

**Moving from 0.3.0.** What a program that uses it, or a checkout of it, changes:

- A program that uses Http needs `ern 0.16.0`, the release Http's `package.conf` names, and changes as the 0.16.0 section of `share/doc/ernest/CHANGES.md` in Ernest's installation says: README, *Installing*.
- A checkout whose top `ebin/` an earlier `sudo env PATH="$PATH" make install` left to root, where `make clean` stops with `Permission denied`, is mended once by `sudo rm -r ebin` at the checkout's top, after which `make` lays it out again as yours.

The other changes, each where it is read:

- `sudo env PATH="$PATH" make install` after `make` in a checkout leaves the checkout's files yours, where it left the top `ebin/` to root and the next `make` failed: README, *Building*.
- `make format` lays the modules out in the unpacked archive too, where it stopped at the `tools/` the archive does not carry: README, *Building*.

## 0.3.0, 2026-12-20

Http brought to Ernest 0.15.0, its module unchanged from 0.2.0, with a checkout that can stand in for the archive under a dependent's `lib/`, and an archive whose `http_head.beam` names no path of the machine that built it and carries no debug information.

**Moving from 0.2.0.** What a program of it changes:

- Ernest is installed anew, `ern 0.15.0`, the release `package.conf` names, and the program changes as Ernest's own notes say, its `CHANGES.md` under `share/doc/ernest/`: README, *Building*.

The other changes, each where it is read:

- A dependent can link a checkout as `lib/http` in place of the archive, since `make lib` lays `http_head` out in a top `ebin/`, which `make clean` removes: README, *Building*; §2.
- `make install` from a checkout needs git, and where git does not list the files it tracks it refuses before it installs anything: README, *Building*.
- `make install` from a checkout installs `LICENSE` with the package: README, *Building*.
- `examples/fetch.ern` words a body `Json.parse` cannot read by `Json.errorText`, ``fetch: cannot read the body as JSON: unexpected `<` at line 1, column 1``, where it used words of its own: its `bodyShape`.

## 0.2.0, 2026-12-13

Http brought to Ernest 0.14.0, with what its readers promise said more exactly, and an example client that reads past interim responses.

**Moving from 0.1.0.** What a program of it changes:

- Ernest is installed anew, `ern 0.14.0`, the release `package.conf` names, and the program changes as Ernest's own notes say, its `CHANGES.md` under `share/doc/ernest/`. Among them, `Optional` is `Option`, the type that `header`, `cookie`, `target`, `filePath` and `parseDate` answer: README, *Building*; §3.

The other changes, each where it is read:

- `ern install` of the archive, and `make install` from a checkout, write the module's manual page where `man Ernest.Http` finds it, and `ern uninstall http` removes it: README, *Installing*.
- `examples/fetch.ern` reads past each interim response of status 1xx to the final one, all of them within one deadline, and words a body that is not JSON: its first comment.
- A reader given fewer than 1 millisecond reads nothing from the socket, and answers what its carried bytes hold whole or `Socket(Timeout)`, as it did: §8.
- A reader's `Left` answers none of the bytes the read took, so the connection serves no further read: §8.
- The library opens, keeps and closes no connection, and reads no `Connection` header: §1.
- A line or a body is refused as soon as its bytes cannot fit the limit, a line's ending counted, as it was: §5, §9.
- The archive leaves out `assets/social.png`, the social preview GitHub takes from the repository's settings.

## 0.1.0, 2026-12-06

The first release of the package `http`, built with `ern 0.13.0`, from Ernest's archive `ern-0.13.0.tar.gz`: the library `Http` that Ernest 0.12.0 shipped among its own and Ernest 0.13.0 drops, as a package of its own. Each § names a section of the design, `docs/design.md`, which the repository and the archive hold.

**Moving from Ernest 0.12.0's `Http`.** What a program of it changes:

- Ernest is installed anew, `ern 0.13.0`, the release `package.conf` names, and the program changes as Ernest's own notes say, its `CHANGES.md`, installed under `share/doc/ernest/`: README, *Building*.
- The package is entered into Ernest's installation by `ern install` of its archive, or named in the program's `package.conf` by its name, `http`, its version, its URL and its digest, where Ernest's installation held the library; the module keeps its name, `Http`, and its functions: README, *Installing*.
- A status line whose version is not `HTTP/`, a digit, `.` and a digit, `HTTP/1.10` among them, or whose status is below 100, `099` among them, is `Malformed`, where it was read as 1.10 or as 99: §5.
- The writers fault on a version that is not one digit each, on headers whose framing a body's reader refuses, a `Transfer-Encoding` beside a `Content-Length` among them, and on a body that is not empty under headers that frame it as chunked, where they wrote each as given: §11.

The other changes, each where it is read:

- `socketErrorText` words a `SocketError`, the parse's error as `errorText` words it and the socket's as `Io.errorText` does: §10.
- `examples/web_server.ern` answers `HEAD` with the head alone, and each example runs by hand from a checkout once `make install` has entered the package: each example's first comment.
