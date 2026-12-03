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
