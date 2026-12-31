# Language feedback

What writing Http felt against the five principles of Ernest's report, a line each, kept as `CLAUDE.md`'s *The work* says. A line carried to Ernest is a pointer to its issue, which holds the finding whole, until the issue closes.

- **`Io.errorText` words `Closed` and `Truncated` as one word each**, which after a program's own words reads as if what was read were at fault: `cannot read the response's body: truncated`. `examples/fetch.ern` words both itself.
- **Two forms write a literal's bytes, and no page chooses**: `String.toUtf8("a")` and `<<"a":utf8>>` are equal. Http writes the first at some 110 sites, and the second where a pattern stands beside it.
- **A byte of a protocol has no literal in a guard**: a pattern takes `<<"\r":utf8>>`, and a byte that is bound is compared as `byte != 0x0D`. Http holds some 30 such numbers.
- **No page says what a write given fewer than 1 millisecond does.** `Tcp.write(socket, bytes, 0)` answers `Left(Io.Timeout)` and sends nothing.
- **Two sentences of the style guide meet where a text is too long for its line**: it is split after each run of line ends, and no string holds holes alone, so `"HTTP/1.1 200 OK\r\n\{lines}"` can be split nowhere. Nor does it say whether an `if` whose branch is an interpolation is bound before the string whose hole reads it.
- **The CommonMark page that `ern doc` writes names no release of the package**, where the manual page's footer does. A reader took its `*Since http 0.1.0.*` for the release.
- **A socket cannot end its sending side alone, so a server that reads on before it closes makes its client wait**: ernest-language/ernest#170.
