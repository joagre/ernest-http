# Http

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

Http is a library for [Ernest](https://ernest-lang.org) of HTTP/1.1's messages as RFC 9112 writes them, for a server or a client over `Tcp`. It reads a request's or a response's head, from bytes or from a socket, and the body after it, and it writes a head and a body. Beside them it reads a request's target and its cookies, and has RFC 9110's dates and status phrases. It is the package `http`, whose one module, `Http`, is written in Ernest alone.

The module's page stands at [ernest-lang.org/packages/ernest-http/http.html](https://ernest-lang.org/packages/ernest-http/http.html). The page names its release, and `make doc` writes this checkout's under `build/doc/`.

A client's exchange, from [`examples/web_server.ern`](examples/web_server.ern): it writes the request, then reads the response's head and its body. The head's read may take bytes past the head, and the body's read begins with them. A server may send interim responses, of status 1xx, before its final one, and the example's server sends none. A client of another server reads past them, as `readResponse`'s example on the module's page does.

```ernest
fn exchange(socket : Address(Tcp.SocketMsg),
            request : Http.Request) : Either(String, #(Http.Response, Bytes)) = {
    let _ <-
        Either.mapLeft(Http.writeRequest(socket, request, <<>>, 5000),
                       fn(error) = "cannot send the request: \{Http.socketErrorText(error)}");
    let #(response, carried) <-
        Either.mapLeft(Http.readResponse(socket, <<>>, Http.defaultLimits, 5000),
                       fn(error) =
                           "cannot read the response's head: \{Http.socketErrorText(error)}");
    let #(body, _) <-
        Either.mapLeft(Http.readResponseBody(socket, carried, response, 65536, 5000),
                       fn(error) =
                           "cannot read the response's body: \{Http.socketErrorText(error)}");
    Right(#(response, body))
}
```

Begin with the module's page. `man Ernest.Http` shows it once the package is installed and the `bin` of Ernest's installation is on your `PATH`. Then read the two programs of [`examples/`](examples/). One is a web server with sessions, which a person visits with `curl`, or a client of its own does. The other is a client that fetches a JSON document over HTTPS, or one its own server sends in chunks. This repository was begun from [`ernest-template`](https://github.com/ernest-language/ernest-template).

## Installing

Each release's archive, `http-<version>.tar.gz`, stands with its checksum on the repository's [releases page](https://github.com/joagre/ernest-http/releases). `sha256sum -c http-<version>.tar.gz.sha256` checks it. Every file in it is root's and writable by its owner alone, so that what root unpacks by hand, with `tar`, stays root's. `ern install` and `ern unpack` write files of the user who runs them.

A program with no `package.conf` finds `Http` once `ern install http-<version>.tar.gz` has entered the package into the installation of Ernest. `ern uninstall http` takes it out.

A program with a `package.conf` does not look there, and names the package in its manifest:

1. Put the archive at `lib/http-<version>.tar.gz`, since `ern unpack` downloads nothing.
2. Name the package among the manifest's `packages`, as below. `sha256` is the first word of the archive's `.sha256`. `ernest` is the least release your own program needs, `1.0.0` or a later one.
3. Run `ern unpack`, which unpacks the archive under `lib/` (report §11.9), then `ern build src`, and `ern run build/<module>.erc` for the module of your `main`.

```json
{
  "ernest": "1.0.0",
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

It needs [Ernest](https://ernest-lang.org) on your `PATH`: the release this repository's `package.conf` names, or a later one with the same major number. A release of Ernest with a higher major number may refuse the library or change what it does. Before you use one, wait for a release of the library written for it. `ERN=path/to/ern make` names another `ern`, and its directory stands first on `PATH` for everything the build starts. The path may begin with `~`. Where no `ern` can be run, a target that needs one says so and stops. In a checkout, `make test`, `make format`, `make install` and `make release` need git too, and `make release` needs `sha256sum`.

`make install` and `make uninstall` take no `PREFIX` and no `DESTDIR`, and refuse either, since the package goes into the installation of the `ern` that runs. Where only root may write, as under `/usr/local`, run `make` as yourself first, then `sudo env PATH="$PATH" make install`, so that nothing in the checkout is compiled again and its files stay yours. Run `make uninstall` as `sudo env PATH="$PATH" make uninstall`. `env PATH="$PATH"` gives root your `ern` and `erl`, which its own `PATH` may lack. Where you built with `ERN=path/to/ern`, each `sudo` line ends with the same `ERN=path/to/ern`, the path written out: a `~` there may be read as root's home.

```
make            # builds: lib/ filled, each package and then the program compiled
make lib        # lib/ filled by ern unpack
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

In a checkout between releases, `VERSION` names the release the checkout works toward, with `-dev` after it, `0.3.0-dev`. `make install` there installs the build as that version. `make release` refuses there, since another program's `package.conf` can name only a release.

`make release` carries each package that stands under `lib/`, and does not check that `package.conf` names it. An archive to publish is therefore made in a fresh clone.

Http loads nothing beyond Ernest's own libraries, so its `package.conf` names no package, and `make lib` finds nothing to unpack.

A dependent can use a checkout in place of the archive. It links the checkout as `lib/http`:

```
mkdir -p lib
ln -s /path/to/ernest-http lib/http
```

Its manifest's entry is then `{"name": "http", "version": "<version>"}`, the version being the checkout's `VERSION` without a `-dev` at its end. The entry needs no `url` and no `sha256`: `ern unpack` alone reads the two, and it passes over a package that stands at its entry's version (the guide's §9.6). The dependent's build writes Http's modules into the checkout's `build/`. After the checkout's `make clean`, the dependent's run finds no `Http` until the dependent is built again.

`make examples` runs each program of `examples/` with one argument, the path it writes. That path is `build/examples/<program>.txt`. By hand, once `make examples` has built it, a program runs from the checkout's top as `ern run --load-path build examples/build/<program>.erc` and its arguments. Ernest refuses to build one from within `examples/`, which stands inside the package. With the package installed, copy a program from a checkout or an unpacked archive to a directory outside any package, and build and run it there, as its opening comment says.

`make doc` writes the module pages, CommonMark, under `build/doc/`, and the manual pages, roff, under `build/man/`, where `man -M build/man Ernest.Http` shows the module's page. `make clean` also removes each package `ern unpack` wrote beside its archive, and leaves a package linked under `lib/` by hand.

## The documents

`src/http.ern` is the library's module, and [`docs/design.md`](docs/design.md) its design; in the repository, `docs/README.md` says what each other document is. [`CHANGES.md`](CHANGES.md) says what each release changes, and what a user of the release before must change.

The tests live in the modules they test, which `make test` runs. `tools/` holds the checker of the documents, which `make test` runs last.

Report a security hole privately, through the *Security* tab of [the repository](https://github.com/joagre/ernest-http), *Report a vulnerability*, and not in an issue.

## License

Http is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). It carries no third-party code.
