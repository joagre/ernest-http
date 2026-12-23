# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads every line against the code, as [`release.md`](release.md)'s *The readers* says.

## Lists and cookies

- **No function writes a `Set-Cookie` header.** A server joins its value by hand, `id=...; Path=/; HttpOnly`, and nothing checks a cookie's name, its value or an attribute against RFC 6265, section 4.1, as `cookies` reads a `Cookie` header.

## A head read from a socket

- **No case holds that a head's reader parses each line at most three times.** `readHead` reads a line again only where the new bytes hold a line feed or reach the size at which a limit passes, so a client that sends a byte at a time does not cost a parse for each byte. A reader that parsed the line again at every read would pass every case, since no case can count the parses.

## Writing

- **No writer writes a response whose body runs to the connection's close.** Under headers that carry neither `Content-Length` nor `Transfer-Encoding`, `renderResponse` adds a `Content-Length`. A server streaming a body of unknown length to an HTTP/1.0 request, which RFC 9112, section 6.1 bars from the chunked coding, so has no way to frame it, though `readResponseBody` reads such a body.

## The repository's own tests and tools

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and, on a first reader's page, its last sentence's 35, and a path in it is reported at the paragraph's first line.
- **`tools/docs.ern` reads a module's doc blocks by its lines, not by Ernest's tokens.** A line of a `/* ... */` comment between two `///` runs reads as code and ends the block, where Ernest joins the runs. A `///` or `//!` line inside a block comment, or inside a string that spans lines, is read as a doc line.
- **An Erlang module whose name holds a line feed or a carriage return fails `make test` at the dependent's build.** The dependent's module names each module of the program's Erlang in an Ernest string, where neither may stand as itself (report §2.5).

## What `make release` carries

- **A port program or any other executable under `priv/` is carried with its debug information.** `release` strips each `.so` alone, so a NIF loses its debug information and such a file keeps it. A path of the checkout that such a file names is refused as a NIF's is.
- **A `CC` given on make's command line reaches each Erlang application's make without the map.** Make passes it down over the environment's, so what the application builds names the checkout's paths, and `release` refuses them.
- **A checkout at a path short enough to stand in a compiled file by chance, such as `/b`, is refused for a path it does not carry.** `release` refuses a file of the stage's `ebin/` or `priv/` that holds the path's bytes anywhere, and a short path can stand in a file's code or data.
