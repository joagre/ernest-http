# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads the lines against the code, as [`release.md`](release.md)'s *The readers* says.

## Lists and cookies

- **No function writes a `Set-Cookie` header.** A server joins its value by hand, `id=...; Path=/; HttpOnly`, and nothing checks a cookie's name, its value or an attribute against RFC 6265, section 4.1, as `cookies` reads a `Cookie` header.

## A head read from a socket

- **No case holds that a head's reader searches each byte for a line feed once.** `lineWithin` searches only the bytes that arrived, so a client that sends a byte at a time costs no search of the whole line for each. A reader that searched the line again at every read would pass every case, since no case can count the searches.
- **A header's value kept longer than its head keeps the bytes it was read with.** A value of more than 64 bytes is a part of the bytes the reader took from the socket, which stay in memory as long as the value does. A program that keeps such a value of each request, in a store of sessions or a log it gathers, so holds more than the values' sizes say. Ernest's library has no function that promises a copy, which ernest-language/ernest#165 asks for.

## Writing

- **A 2xx to a `CONNECT` request is written with `Content-Length: 0`.** RFC 9110, section 8.6 forbids the header there, and the writer cannot know which request a response answers. A program that serves `CONNECT` writes that head by `Tcp.write`.
- **No writer writes a response whose body runs to the connection's close.** Under headers that carry neither `Content-Length` nor `Transfer-Encoding`, `renderResponse` adds a `Content-Length`. A server streaming a body of unknown length to an HTTP/1.0 request, which RFC 9112, section 6.1 bars from the chunked coding, so has no way to frame it, though `readResponseBody` reads such a body.

## A checkout's path

- **Some target fails where the path of a checkout or of an unpacked archive holds a `'`, a `"`, a backtick or a `$`.** The recipes write the path between quotes, so the shell stops with a syntax error or reads another path.

## A run by hand

- **`make format` under an `ern` before 0.16.0 does not stop, and may lay the modules out in that `ern`'s own layout.** Where the two layouts differ, `make test` under the release `package.conf` names refuses the modules, with the command that lays them out again.
