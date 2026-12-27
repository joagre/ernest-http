# Http

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

Http is a library for [Ernest](https://ernest-lang.org) of HTTP/1.1's messages as RFC 9112 writes them, for a server or a client over `Tcp`. It reads a request's or a response's head, from bytes or from a socket, and the body after it, and it writes a head and a body. Beside them it reads a request's target and its cookies, and has RFC 9110's dates and status phrases. It is the package `http`, whose one module is `Http`. An Erlang module of its own, `http_head`, reads the heads. The package's archive carries it compiled, and its source is `erl/http/src/http_head.erl` in this repository.

The module's page stands at [ernest-lang.org/packages/ernest-http/http.html](https://ernest-lang.org/packages/ernest-http/http.html). The page names its release, and `make doc` writes this checkout's under `build/doc/`.

A client's exchange, from [`examples/web_server.ern`](examples/web_server.ern): it writes the request, then reads the response's head and its body. The head's read may take bytes past the head, and the body's read begins with them. Its own server sends no interim response of status 1xx, and `readResponse`'s example on the module's page reads past one.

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

Begin with the module's page, which `man Ernest.Http` shows once the package is installed, and the two programs of [`examples/`](examples/). One is a web server with sessions, which a person visits with `curl`, or a client of its own does. The other is a client that fetches a JSON document over HTTPS, or one its own server sends in chunks. This repository was begun from [`ernest-template`](https://github.com/ernest-language/ernest-template).

## Installing

Each release's archive, `http-<version>.tar.gz`, stands with its checksum on the repository's [releases page](https://github.com/joagre/ernest-http/releases). `sha256sum -c http-<version>.tar.gz.sha256` checks it. `ern install http-<version>.tar.gz` enters the package into the installation of Ernest, so that a program built where there is no `package.conf` finds `Http`, as the programs of `examples/` do. `ern uninstall http` takes it out. A program with a `package.conf` does not find it there. It names the package among its `packages` instead, by its name, version, URL and digest, the first word of the archive's `.sha256`. `ern unpack` downloads nothing: once the archive stands at `lib/http-<version>.tar.gz`, it unpacks it there (report §11.9). The manifest reads:

```json
{
  "ernest": "0.17.0",
  "packages": [
    {
      "name": "http",
      "version": "<version>",
      "url": "https://github.com/joagre/ernest-http/releases/download/v<version>/http-<version>.tar.gz",
      "sha256": "<the 64 hexadecimal digits of http-<version>.tar.gz.sha256>"
    }
  ]
}
```

The archive carries the module's pages: `docs/modules/http.md`, in CommonMark, and its manual page under `docs/man/`. In `http-<version>/`, the directory `tar xzf http-<version>.tar.gz` writes, `man -M docs/man Ernest.Http` reads it. `ern install` of the archive keeps both under `lib/ernest/build/package/lib/http/docs/` beneath the installation's prefix. It also writes the manual page into the installation's `share/man/man3/`, where `man Ernest.Http` finds it, as `make install` from a checkout does. `ern uninstall http` removes the page.

## Building

It needs [Ernest](https://ernest-lang.org) on your `PATH`: the release this repository's `package.conf` names, or a later one. Before Ernest's 1.0 a later release may refuse the program: use the release `package.conf` names until a release of the program names the later one. `ERN=path/to/ern make` names another `ern`, and its directory stands first on `PATH` for everything the build starts. In a checkout, `make test`, `make install` and `make release` need git too, and `make release` needs `sha256sum`.

Where only root may write, as under `/usr/local`, run `make` as yourself first, then `sudo env PATH="$PATH" make install`, so that nothing in the checkout is compiled again and its files stay yours. Run `make uninstall` as `sudo env PATH="$PATH" make uninstall`. `env PATH="$PATH"` gives root your `ern` and `erl`, which its own `PATH` may lack. Where you built with `ERN=path/to/ern`, each `sudo` line ends with the same `ERN=path/to/ern`.

```
make            # builds: lib/ filled, each package and then the program compiled
make lib        # lib/ filled by ern unpack, and each Erlang application ERL_DEPS names built by its
                # own make
make test       # in a checkout: the check of the layout, every module's tests, the examples
                # where they exist, a build of a program that depends on this one, and the check
                # of the documents
make examples   # each program of examples/ built and run, what it writes under build/examples/
make doc        # the module pages under build/doc/, and the manual pages under build/man/man3/
make format     # lays every module out, as make test checks
make release    # in a checkout: make test, then the archive, build/http-<version>.tar.gz, and its
                # checksum beside it; needs an ern from a release, not a development build, and every
                # change committed
make install    # builds, then enters the library, its manual pages and its license notices
                # into the installation of the ern that runs, by ern install
make uninstall  # takes the library and its pages out of that installation, by ern uninstall
make clean      # removes what the build wrote, and leaves the archives under lib/
```

Each target that builds the program stops under an `ern` older than the release `package.conf` names, with a line that names both releases.

In a checkout between releases, `VERSION` names the release the checkout works toward, with `-dev` after it, `0.3.0-dev`. `make install` there installs the build as that version. `make release` refuses there, since a `package.conf` can name only a release.

`make release` carries the packages under `lib/` and what is built under `erl/` as they stand. It does not check that each package there is one `package.conf` names, or that git tracks each source under `erl/`. An archive to publish is therefore made in a fresh clone.

Http loads nothing beyond Ernest's own libraries and its own Erlang, `erl/http/`, so its `package.conf` names no package. `make lib` runs `ern unpack`, which finds nothing to unpack, and then builds `erl/http/`, the one application the Makefile's `ERL_DEPS` names, by its own `make`, which compiles `http_head` with `erlc`. It then lays `http_head` out in `ebin/` at the checkout's top, where the archive holds it. In a checkout, the tests and the examples run `ern` with `--libs-dir erl`, which puts `erl/http/ebin/` on the load path.

A dependent can use a checkout in place of the archive, once `make lib` has run there. It links the checkout as `lib/http`. Its manifest's entry names `http` at the checkout's `VERSION`, without the `-dev` that one between releases ends in, and needs no `url` and no `sha256`. Only `ern unpack` reads them, and it passes over a package that stands at its entry's version (the guide's §9.6). The dependent's build writes Http's modules into the checkout's `build/`. Before `make lib`, a call of `Http` that reads a head, as `parseRequest` does, faults with `no module http_head on the load path`. After the checkout's `make clean`, the dependent's run finds no `Http`, and once built again it faults as before `make lib`.

`make examples` runs each program of `examples/` with one argument, the path it writes. That path is `build/examples/<program>` followed by the Makefile's `EXAMPLE_SUFFIX`. By hand, once `make examples` has built it, a program runs from the checkout's top as `ern run --load-path build --libs-dir erl examples/build/<program>.erc` and its arguments. Once `make install` has entered the package into the installation, it runs from `examples/` as its opening comment says.

`make doc` writes the module pages, CommonMark, under `build/doc/`, and the manual pages, roff, under `build/man/`, where `man -M build/man Ernest.Http` shows the module's page. A library's archive carries the module pages under `docs/modules/` and the manual pages under `docs/man/man3/`, which `man -M docs/man` reads in the unpacked archive. `make clean` also removes the `ebin/` that `make lib` laid out at the top, and each package `ern unpack` wrote beside its archive. It leaves a package linked under `lib/` by hand, and what `erl/http/`'s `make` built, which `make -C erl/http clean` removes.

## The documents

`src/http.ern` is the library's module, and [`docs/design.md`](docs/design.md) its design; in the repository, `docs/README.md` says what each other document is. [`CHANGES.md`](CHANGES.md) says what each release changes, and what a user of the release before must change.

The tests live in the modules they test, which `make test` runs. `tools/` holds the checker of the documents, which `make test` runs last.

## License

Http is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). Third-party code, where there is any, is listed with its licenses in `THIRD_PARTY_LICENSES`.
