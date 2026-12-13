# Http

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

Http is a library for [Ernest](https://ernest-lang.org) of HTTP/1.1's messages as RFC 9112 writes them, for a server or a client over `Tcp`. It reads a request's or a response's head, from bytes or from a socket, and the body after it, and it writes a head and a body. Beside them it reads a request's target and its cookies, and has RFC 9110's dates and status phrases. It is the package `http`, whose one module is `Http`. An Erlang module of its own, `http_head`, reads the heads, and the package's archive carries it compiled.

A client's exchange, from [`examples/web_server.ern`](examples/web_server.ern): the request written, then the response's head and its body read, the body from the bytes the head's read took past the head.

```ernest
fn exchange(socket : Address(Tcp.SocketMsg),
            request : Http.Request) : Either(String, #(Http.Response, Bytes)) = {
    let _ <-
        Either.mapLeft(Http.writeRequest(socket, request, <<>>, 5000),
                       fn(error) = "cannot send the request: " <> Http.socketErrorText(error));
    let #(response, carried) <-
        Either.mapLeft(Http.readResponse(socket, <<>>, Http.defaultLimits, 5000),
                       fn(error) =
                           "cannot read the response's head: " <> Http.socketErrorText(error));
    let #(body, _) <-
        Either.mapLeft(Http.readResponseBody(socket, carried, response, 65536, 5000),
                       fn(error) =
                           "cannot read the response's body: " <> Http.socketErrorText(error));
    Right(#(response, body))
}
```

Begin with the module's page, which `man Ernest.Http` shows once the package is installed and `make doc` writes under `build/doc/`, and the two programs of [`examples/`](examples/). One is a web server with sessions, which a person visits with `curl`, or a client of its own does. The other is a client that fetches a JSON document over HTTPS, or one its own server sends in chunks. This repository was begun from [`ernest-template`](https://github.com/joagre/ernest-template).

## Installing

Each release's archive, `http-<version>.tar.gz`, stands with its checksum on the repository's [releases page](https://github.com/joagre/ernest-http/releases). `sha256sum -c http-<version>.tar.gz.sha256` checks it. `ern install http-<version>.tar.gz` enters the package into the installation of Ernest, so that a program built where there is no `package.conf` finds `Http`, as the programs of `examples/` do. `ern uninstall http` takes it out. A program with a `package.conf` names the package among its `packages` instead, by its name, version, URL and digest, the first word of the archive's `.sha256`, and `ern unpack` puts it under `lib/` (report §11.9):

```json
{
  "ernest": "0.14.0",
  "packages": [
    {
      "name": "http",
      "version": "<version>",
      "url": "https://github.com/joagre/ernest-http/releases/download/v<version>/http-<version>.tar.gz",
      "sha256": "<64 hexadecimal digits>"
    }
  ]
}
```

The archive carries the module's pages: `docs/modules/http.md`, in CommonMark, and its manual page under `docs/man/`. In `http-<version>/`, the directory `tar xzf http-<version>.tar.gz` writes, `man -M docs/man Ernest.Http` reads it. `ern install` of the archive keeps both under `lib/ernest/build/package/lib/http/docs/` beneath the installation's prefix. It also writes the manual page into the installation's `share/man/man3/`, where `man Ernest.Http` finds it, as `make install` from a checkout does. `ern uninstall http` removes the page.

## Building

It needs [Ernest](https://ernest-lang.org) on your `PATH`, of the release `package.conf` names or a later one, and, in a checkout, git; `make release` needs `sha256sum` too. Before Ernest's 1.0 a later release may refuse the program, and the program is then brought to that release. An `ern` of an earlier release stops `make` and names both releases: at `ern unpack` from 0.14.0 on, and at `ern build` before it. One before 0.11.0 stops at `ern unpack`, with `ern: no job unpack`. `ERN=path/to/ern make` names another `ern`: its directory stands first on `PATH` for everything the build starts, so whatever names `ern` by its name, a test or an example's shell, runs that one too. A file not called `ern` is not reached this way.

`make install` writes where only root may when an application's `PREFIX`, or for a library the installation of the `ern` that runs, is such a place, `/usr/local` among them. Then `make` runs first as yourself, and `sudo env PATH="$PATH" make install` after it, so that nothing in the checkout is compiled again and its files stay yours. `make uninstall` runs as `sudo env PATH="$PATH" make uninstall`. `env PATH="$PATH"` gives root your `ern` and `erl`, which its own `PATH` may lack, and where you built with `ERN=path/to/ern`, each line ends with it.

```
make            # builds: lib/ filled, each package and then the program compiled
make test       # in a checkout: the layout, every module's tests, test/ and the examples where they exist,
                # a dependent's build of the program, then the documents and the design's citations,
                # refusing any paragraph past 150 words, any sentence of
                # a first reader's page past 35, any comment or
                # text a user reads that names the project's history,
                # any command whose description stands without its #,
                # and any Ernest block of the README that no module holds
make examples   # each program of examples/ built and run, what it writes under build/examples/
make doc        # the module pages under build/doc/, and the manual pages under build/man/man3/
make release    # with a release of ern and each file it carries committed: the
                # archive, build/http-<version>.tar.gz, and its checksum beside it
make install    # builds, then enters the library and its manual pages into the installation of the ern that runs, by ern install
make uninstall  # takes the library and its pages out of that installation, by ern uninstall
```

A package the program loads is an entry of `package.conf`, its name, version, URL and digest, as the report's §11.9 says. `make lib` runs `ern unpack`, which unpacks each package from its archive under `lib/`, `lib/<package>-<version>.tar.gz`, and says which archive to download where one is not there. It then builds the package's own Erlang, `erl/http/`, by its own `make`, which compiles `http_head` with `erlc`. `make` builds each package before the program.

Everything the program loads beyond the standard library and Ernest's own libraries is a package under `lib/` or the package's own Erlang under `erl/http/`. `--libs-dir erl` puts its `ebin` on the load path of the tests and the examples.

`make examples` runs each program of `examples/` with one argument, `build/examples/<program>` followed by the Makefile's `EXAMPLE_SUFFIX`, the path it writes. By hand, once `make examples` has built it, a program runs from the checkout's top as `ern run --load-path build --libs-dir erl examples/build/<program>.erc` and its arguments. Once `make install` has entered the package into the installation, it runs from `examples/` as its opening comment says.

`make doc` writes the module pages, CommonMark, under `build/doc/`, and the manual pages, roff, under `build/man/man3/`; a library's archive carries the module pages under `docs/modules/` and the manual pages under `docs/man/man3/`, which `man -M` reads. `make format` lays the modules out. `make clean` removes what the build wrote and each package `ern unpack` wrote beside its archive, and leaves the archives, a link under `lib/` and what `erl/http/`'s `make` built.

## The documents

`src/http.ern` is the library's module, and [`docs/design.md`](docs/design.md) its design; in the repository, `docs/README.md` says what each other document is.

The tests live in the modules they test, which `make test` runs. `test/`, where it exists, holds tests run end to end, modules of tests that run the program with the checkout as their working directory. `tools/` holds the checker of the documents, and `make test` runs both.

`make test` reads the project's history by its own forms, and lets a bare word through. A comment names no milestone, step or item followed by a number, whatever it counts, and no finding by its name after the word "finding". It names neither the plan's file nor the findings', and no date written year, month and day. It may cite a log entry by its title, `the log's *Title*`. A line of this README, of `CHANGES.md` or of a module under `src/` names no milestone, step or item followed by a number. In the repository, `docs/release.md` gives a release's note its rules, the lines of `CHANGES.md` under a heading such as `## 1.2.0, 2026-11-23`. `make test` refuses there a date outside the heading, a finding, the plan's file or the findings', a log entry, and a cold, code, document, independent or security reader.

## License

Http is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). Third-party code, where there is any, is listed with its licenses in `THIRD_PARTY_LICENSES`.
