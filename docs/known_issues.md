# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads the lines against the code, as [`release.md`](release.md)'s *The readers* says.

## Lists and cookies

- **No function writes a `Set-Cookie` header.** A server joins its value by hand, `id=...; Path=/; HttpOnly`, and nothing checks a cookie's name, its value or an attribute against RFC 6265, section 4.1, as `cookies` reads a `Cookie` header.

## A head read from a socket

- **No case holds that a head's reader searches each byte for a line feed once.** `lineWithin` searches only the bytes that arrived, so a client that sends a byte at a time costs no search of the whole line for each. A reader that searched the line again at every read would pass every case, since no case can count the searches.

## A body read from a socket

- **No reader answers a body in pieces.** `readRequestBody` and `readResponseBody` hold a body whole in memory, up to their `limit`, and answer it once its last byte has come. A program can so write no upload to a file as it comes, and read no chunked body that never ends, as a stream of events is.
- **Reading a body of tens of megabytes takes many times its size in memory.** The buffers that the reader lets go stand until the host collects them. A body of 16 MB has taken up to 3 times its size, one of 64 MB under `Content-Length` up to 5 times, and one of 128 MB in chunks of 16 KB up to 16 times. Set `limit` by the memory a connection may take, and not by the largest body alone.

## Writing

- **A 2xx to a `CONNECT` request is written with `Content-Length: 0`.** RFC 9110, section 8.6 forbids the header there, and the writer cannot know which request a response answers. A program that serves `CONNECT` writes that head by `Tcp.write`.
- **No writer writes a response whose body runs to the connection's close.** Under headers that carry neither `Content-Length` nor `Transfer-Encoding`, `renderResponse` adds a `Content-Length`. A server streaming a body of unknown length to an HTTP/1.0 request, which RFC 9112, section 6.1 bars from the chunked coding, so writes that head by `Tcp.write`, though `readResponseBody` reads such a body.

## A checkout's path

- **Some target fails where the path of a checkout or of an unpacked archive holds a `'`, a `"`, a backtick or a `$`.** The recipes write the path between quotes, so the shell stops with a syntax error or reads another path.
