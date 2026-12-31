# Design

How the library is arranged, stated as rules: what it does, its modules, its interface, and the glossary of its names. This is the library's normative document; where the code and this differ, this is corrected first, then the log, then the code (CLAUDE.md, *Who decides*). Each section has a test whose comment names it, `// design §n: ...`, and every `design §n` in a module's comment names a section; `make test` holds both.

## 1. What the library does

HTTP/1.1's message syntax, RFC 9112, and of its semantics, RFC 9110, the date and the status phrases: a request's or a response's head read from bytes or from a socket, its body read after it, a head and a body written to bytes or to a socket, a request's target read in its form and its path placed under a root, and RFC 6265's `Cookie` header read. It opens, keeps and closes no connection, and reads no `Connection` header: whether a connection carries another exchange is the program's.

## 2. Modules

The package `http` holds one module, `Http`, at `src/http.ern`. It is Ernest alone and declares no `foreign fn`.

## 3. The interface

```
type Version = Version(major : Int, minor : Int)
type Header = Header(name : String, value : String)
type Request = Request(method : String, target : String, version : Version, headers : List(Header))
type Response = Response(version : Version, status : Int, headers : List(Header))
type Limits = Limits(line : Int, headers : Int, headerCount : Int) // the most bytes of any line, and of the headers together, and the most headers
type Error = Malformed | LineTooLong | HeadersTooLarge | BodyTooLarge
type Parsed(a) = Incomplete | Parsed(head : a, rest : Bytes)
type SocketError = Protocol(Error) | Socket(Io.Error) // the error of every function over a socket
Http.http11 : Version // HTTP/1.1
Http.defaultLimits : Limits // a line of 8192 bytes, and 100 headers of 65536 bytes together
Http.parseRequest : (Bytes, Limits) -> Either(Error, Parsed(Request))
Http.parseResponse : (Bytes, Limits) -> Either(Error, Parsed(Response))
Http.readRequest : (Address(Tcp.SocketMsg), Bytes, Limits, Int) -> Either(SocketError, #(Request, Bytes)) // the request and the bytes after its head
Http.readResponse : (Address(Tcp.SocketMsg), Bytes, Limits, Int) -> Either(SocketError, #(Response, Bytes)) // the response and the bytes after its head
Http.readRequestBody : (Address(Tcp.SocketMsg), Bytes, Request, Int, Int) -> Either(SocketError, #(Bytes, Bytes)) // the body the request's headers frame, none where they frame none, at most the limit, and the bytes after it
Http.readResponseBody : (Address(Tcp.SocketMsg), Bytes, Response, Int, Int) -> Either(SocketError, #(Bytes, Bytes)) // the body the response's headers frame, none for a 1xx, 204 or 304, to the close where they frame none, at most the limit, and the bytes after it
Http.writeRequest : (Address(Tcp.SocketMsg), Request, Bytes, Int) -> Either(SocketError, Unit) // the head and the body, as renderRequest writes them
Http.writeResponse : (Address(Tcp.SocketMsg), Response, Bytes, Int) -> Either(SocketError, Unit) // the head and the body, as renderResponse writes them
Http.writeChunk : (Address(Tcp.SocketMsg), Bytes, Int) -> Either(SocketError, Unit) // one chunk, as chunk writes it; empty bytes the last chunk
Http.writeBody : (Address(Tcp.SocketMsg), Bytes, Int) -> Either(SocketError, Unit) // bytes of a body as they are, a later piece of one the head's Content-Length counts
Http.errorText : (Error) -> String // the error in words
Http.socketErrorText : (SocketError) -> String // the error of a function over a socket in words
Http.header : (List(Header), String) -> Option(String) // the first value under the name, in any case
Http.headers : (List(Header), String) -> List(String) // every value under the name, in order
Http.elements : (List(Header), String) -> List(String) // every element of the values under the name, parted at commas, in order
Http.renderResponse : (Response, Bytes) -> Bytes // the head and the body
Http.renderRequest : (Request, Bytes) -> Bytes // the head and the body
Http.reason : (Int) -> String // the status's phrase, "" for one with none (§11)
Http.date : (Int) -> String // IMF-fixdate, in UTC; a time before the year 0 faults with Fault("the time is before the year 0"), and one past the year 9999 with Fault("the time is past the year 9999") (report §7.4)
Http.parseDate : (String) -> Option(Int) // IMF-fixdate, RFC 850's or asctime's form; None for another
Http.target : (Request) -> Option(Uri.Reference) // the target read in its form, by the method; None for one of no form
Http.filePath : (Request, Path) -> Option(Path) // the request's path under the root; None for a target of no form, a path that does not begin with /, and a segment that holds a separator, U+0000, bytes that are not UTF-8, or is . or ..
Http.cookies : (List(Header)) -> List(#(String, String)) // every Cookie header's pairs, in order
Http.cookie : (List(Header), String) -> Option(String) // the first cookie under the name
Http.chunk : (Bytes) -> Bytes // one chunk of the chunked coding; empty bytes the last chunk
```

## 4. Messages

A `Request` is its method, its target as the client wrote it, its version and its headers, in their order and with their names as written; a `Response` is its version, its status and its headers, the status line's phrase being the status's. A body stands beside either as `Bytes`: `renderResponse` and `renderRequest` take one, and a reader of a head answers the bytes after it. `http11` is HTTP/1.1, `Version(major = 1, minor = 1)`.

## 5. A head read from bytes

`parseRequest(bytes, limits)` and `parseResponse(bytes, limits)` read one head from the bytes: `Incomplete` where the bytes end before the head's empty line, else the head and the bytes after it. A line ends in a line feed, with or without a carriage return before it.

A request line is three words parted at runs of white space: a method, a target and a version. A method is a token (RFC 9110, section 5.6.2). A target is one or more bytes from U+0021 to U+007E, the visible ASCII characters, within which RFC 3986 writes a target. One empty line before a request line is skipped, as RFC 9112 has a server skip it, within `limits.line`.

A status line begins with two words parted so: a version, and a status of three digits, from 100 to 999. What stands after the status is dropped.

A version is `HTTP/`, a digit, `.` and a digit and nothing more. It is read as written, `Version(major = 2, minor = 0)` among them. White space after a first line's last word is dropped, and white space before its first is refused.

A header line is a name, a `:` and a value. The name is a token, and the `:` follows it directly. The value is read without the white space before and after it. A value that holds a carriage return, a line feed or U+0000 is refused, and so is one whose bytes are not UTF-8, which no `String` holds, where RFC 9110 has a recipient take such a byte as opaque.

A line after a header line that begins with white space folds the header. In a response each fold is read as one space, as RFC 9112 has a client read it. In a request it is refused.

A first line or a header line of any other form is `Malformed`, answered once the line has come, whatever follows it. One that is past a limit too answers the limit's error.

`LineTooLong` is a first line past `limits.line` bytes. `HeadersTooLarge` is a header past `limits.line` bytes, its folds counted with it, header lines past `limits.headers` bytes together, or more headers than `limits.headerCount`. A limit in bytes counts a line's ending. A head is refused as soon as its bytes cannot fit the limits, before a line feed comes. A `line` below 1 lets no line in, and a `headers` or a `headerCount` below 1 no header. `defaultLimits` is `Limits(line = 8192, headers = 65536, headerCount = 100)`.

What a head holds as text is a copy of its line's bytes, so that a value a program keeps holds no memory of what was read with its line.

`header(headers, name)` is the first value under the name, compared in any case of the letters `A` to `Z`, and `headers(headers, name)` every value under it, in order.

## 6. The target and the file path

`target(request)` reads the request's target as a URI reference (report Appendix G.12) in the form RFC 9112 has a server read it, by the method: a `CONNECT` request's target is an authority alone, read as a reference with that authority and an empty path; an `OPTIONS` request's `*` is the path `*`; a target beginning with `/` is origin form, with no scheme and no authority; any other is absolute form, which carries a scheme. An origin form's path may begin `//`, a reference for which `Uri.toString` faults (report Appendix G.12). It is `None` for a target of no form. One with a fragment is of no form, and so is one whose authority is none that `Uri.parseAuthority` reads (report Appendix G.12), `[::1]8080` among them.

Whether the scheme, the authority and the `Host` header fit the server is the server's. An absolute form's authority is read as written, with userinfo, with an empty host or absent, where RFC 9110 has a recipient reject an `http` URI with an empty host and treat one with userinfo as an error. A `CONNECT` request's authority is read as written too, with userinfo, with an empty host or with no port, where RFC 9112 writes it as a host and a port.

`target` percent-encodes a path and a query before it reads them. They are the whole of an origin form, and what follows an absolute form's scheme and authority. It encodes each visible ASCII character RFC 3986 writes in neither but `#`, which begins a fragment: `"`, `<`, `>`, `[`, `\`, `]`, `^`, `` ` ``, `{`, `|` and `}`.

A `%` before two hexadecimal digits begins an encoding and is kept; any other `%` is encoded as `%25`. An encoding `target` writes has upper-case digits. A scheme and an authority are read as written, an IP literal's brackets among them. So `/?a[]=1` is read as the path `/` and the query `a%5B%5D=1`, which `Uri.percentDecode` (report Appendix G.12) reads as `a[]=1`. The `Request` keeps its target as written.

RFC 9112, section 3.2 has a server answer such a target with a 400 or a redirect to the target encoded. It warns against reading the target corrected, since a target may be written so to pass a filter that stands before the server. `target` reads it corrected all the same, since browsers send such targets, and a server behind a filter that reads targets otherwise compares `request.target` itself.

`filePath(request, root)` places the request's path under `root`, whatever the target's scheme and authority. It reads `target(request)`, `None` for a target of no form. An empty path is `/` where the target has a scheme, but in an `OPTIONS` request, whose empty path stays empty (RFC 9110, section 4.2.3), and a path that does not begin with `/` is `None`, a `CONNECT` request's among them. The path is parted at `/` while still encoded, its empty segments dropped, and each segment is decoded (report Appendix G.12): one whose octets hold a separator of the path syntax (report Appendix E.14) or U+0000, or are not UTF-8, is `None`. No segment answers `root`, and otherwise it answers `Path.under(root, Path.join(segments))`, `None` for a segment `.` or `..` (report Appendix E.14).

## 7. Lists and cookies

`elements(fields, name)` is the elements of every value under the name among `fields` as one list, in order, as RFC 9110 reads a list header: each value parted at its commas, an element read without the white space around it and otherwise as written, and an empty element dropped. A comma within a quoted string does not part. A quoted string begins at a `"` and ends at the next `"`, and a `\` within it takes the character after it, so `\"` does not end it. One that does not end runs to its value's end. Nothing else keeps a comma from parting: a comment's parentheses do not, nor the `<` and `>` around a URI.

`cookies(fields)` is the pairs of every `Cookie` header among `fields`, RFC 6265's, in order. Each value is parted at each `;`, and each part at its first `=`, both read as bytes, so that no character beside one hides it. A name and a value are each trimmed of the white space around them. A part with no `=` or with an empty name is dropped. A value is otherwise kept as written, its quotes among them.

`cookie(headers, name)` is the first value under the name, compared exactly.

An element, and a cookie's name and value, is a copy of its bytes, so that a kept one holds no memory of the value it stood in.

## 8. A head read from a socket

`readRequest(socket, carried, limits, ms)` and `readResponse(socket, carried, limits, ms)` read one head from a socket of `Tcp` (report Appendix E.18): `carried` is what an earlier read took past its head, a pipelined request among them, and is read before the socket; `ms` bounds the whole head and not each read, so a client that sends a byte a second meets it. A `Left` is a `SocketError`, the error of every function over a socket: `Protocol(error)`, the parse's, or `Socket(error)`, the socket's, `Socket(Timeout)` when the milliseconds pass and `Socket(Closed)` where the connection closes before the head ends, whether or not a byte of it has come. Over TLS it is `Socket(Truncated)` where the connection ends so without the far end's closing alert. A head's read answers no `Protocol(BodyTooLarge)`, which a body's read alone finds.

A `Left` of a head's read or a body's (§9) answers none of the bytes the read took, so the connection serves no further read. A head's read or a body's given `ms` below 1 reads nothing from the socket: it answers what `carried` decides, a whole head or body or its refusal, and otherwise `Socket(Timeout)`.

## 9. A body read from a socket

`readRequestBody(socket, carried, request, limit, ms)` and `readResponseBody(socket, carried, response, limit, ms)` read the body the head's headers frame and answer it with the bytes after it: `Transfer-Encoding: chunked` decoded, its chunks' extensions and its trailers dropped, else `Content-Length` bytes. A coding before `chunked` is left in the body. Where neither frames one a request has no body, and a response's runs to the connection's close (RFC 9112).

A body that runs to the close ends over TLS at the server's closing alert. Where the connection ends without the alert, the answer is `Socket(Truncated)`, since RFC 9112, section 9.8 has a client take such a body as incomplete. A server that never sends the alert is answered so too, though it sent every byte. A socket that the program itself ends while the body is read, by a close, a kill or its owner's end, ends the body as the alert does, and the answer is what had come. Over TCP nothing tells a body that was cut short from a whole one, and the answer is the body (report Appendix E.18).

A response of status 1xx, 204 or 304 has no body, whatever its headers. One to a `HEAD` request has none either, nor has a 2xx to a `CONNECT` request. The reader cannot know which request a response answers, so a client that sent either does not call `readResponseBody`.

`ms` bounds the whole body. `limit` counts the body's bytes as they come, the chunked coding's framing among them, each line's ending and each chunk's. A body past it is `Protocol(BodyTooLarge)`, found as soon as the bytes read cannot fit it: at once for a `Content-Length` past it, or for a chunk that leaves no room for itself and the last chunk after it. A chunk's size is judged once its size line has come. A byte both past the limit and malformed is past the limit. Where the connection closes before a body of a size or a chunked body ends, the answer is `Socket(Closed)`, and over TLS without the closing alert `Socket(Truncated)`. A `limit` below 0 lets no body in, one of no bytes among them; a response whose status has no body is read under any `limit`. A body's read answers neither `Protocol(LineTooLong)` nor `Protocol(HeadersTooLarge)`.

These headers frame no body that can be read, and are `Protocol(Malformed)`:

- a `Transfer-Encoding` in a message of a version below HTTP/1.1, which has no transfer codings;
- a `Transfer-Encoding` beside a `Content-Length`;
- a `Content-Length` that is no decimal number, or two that name different numbers;
- a `Transfer-Encoding` that names `chunked` twice, or a value of it in which a quoted string does not end;
- in a request, a `Transfer-Encoding` whose last coding is not `chunked`. Such a response runs to the connection's close, as RFC 9112 has a client read it.

RFC 9112, section 6.1 has a recipient take a `Transfer-Encoding` below HTTP/1.1 as faulty framing and close the connection after the message; the reader refuses the message instead, so that no program goes on reading.

The codings of a body's framing are the elements of the head's `Transfer-Encoding` headers, as `elements` reads them. A coding is compared in any case of the letters `A` to `Z`. A coding written with a parameter, `chunked;q=1`, is not `chunked`, and a `Transfer-Encoding` that names no coding is read as one whose last coding is not `chunked`.

A line of the chunked coding is a size line, the end of a chunk's bytes or a trailer. It ends in a carriage return and a line feed, as RFC 9112, section 7.1 writes it, and not in a line feed alone, as a head's may. A carriage return or a line feed anywhere else in it is `Protocol(Malformed)`.

A chunk's size line is the size in hexadecimal digits of either case, then white space, then a `;` and the extensions; the white space and the extensions may be absent, and both are dropped. A chunk of size 0 is the last, however many digits write it. A size line of any other form, white space before the size among them, and a chunk whose bytes a line's ending does not follow directly are `Protocol(Malformed)`. A trailer is dropped unread but for its ending, whatever its form.

A body is a copy of its bytes, so that a kept one holds no memory of what was read with it. The bytes after a body of a size, or after a chunk, are copied where they are fewer than that body's or that chunk's, so that they do not keep it in memory. `limit` bounds the body and not the memory that reading it takes: what the reader lets go stands until the host collects it (report §10).

The body is answered decoded, while the headers say how it came. A program that writes on a message whose body it has read leaves out its `Content-Length` and `Transfer-Encoding` headers, as RFC 9112, section 7.1.3 has a decoder take `chunked` out, and the writer frames the body it is given (§11). It gives `Content-Length: 0` itself to a request's empty body that came framed, since the writer writes none. Written on under the `Transfer-Encoding` it came with, a body that is not empty faults the writer, and an empty one is a head whose chunks are still to come: whoever reads it takes the connection's next bytes for them. A coding other than `chunked` is still in the body: one before `chunked`, or in a response a last one, whose body runs to the close. A program that does not decode it refuses the message.

## 10. Errors in words

`errorText(error)` is the error in words, which stand after a program's own: `malformed`, `line too long`, `headers too large` and `body too large`, for the four constructors in their order in `Error`. `socketErrorText(error)` is `errorText` of a `Protocol(error)` and `Io.errorText` of a `Socket(error)` (report Appendix E.1).

## 11. Writing

`renderResponse(response, body)` and `renderRequest(request, body)` write the head and the body: the first line, with the value's version, each header as `name: value`, an empty line, and the body. A value is written as given.

A `Content-Length` of the body's size is written after the headers where they carry neither it nor a `Transfer-Encoding`. None is written for a status of 1xx, 204 or 304, nor for a request whose body is empty.

What a program alone could have kept from the writer faults the caller (report §7.4), the cause naming the header or the word:

- a header's name that is empty or holds anything but a token's characters;
- a header's value that holds a carriage return, a line feed or U+0000;
- a method that is empty or is no token;
- a target that is empty or holds a byte outside U+0021 to U+007E, which `parseRequest` refuses;
- a version whose major or minor is not one digit, 0 to 9, which both readers refuse;
- a status that is not three digits, from 100 to 999, which `parseResponse` refuses;
- headers whose framing a body's reader refuses as `Protocol(Malformed)` (§9), but under a status of 1xx, 204 or 304, whose headers are not read for a framing;
- a body that does not fit its head: one longer than the headers' `Content-Length`, or one that is not empty under headers that frame it as chunked or with a status of 1xx, 204 or 304.

A body shorter than its `Content-Length` is written, since `writeBody` may write the rest.

A `Content-Length` or a `Transfer-Encoding` among the headers of a 1xx or a 204 is written as given, though RFC 9110, section 8.6 and RFC 9112, section 6.1 forbid both there.

The writer cannot know which request a response answers. A response to a `HEAD` request is given an empty body, and among its headers the `Content-Length` a `GET` would get. A 2xx to a `CONNECT` request is given an empty body, and `Content-Length: 0` is written in it, which RFC 9110, section 8.6 forbids. A body given with a 205 is written, which RFC 9110, section 15.3.6 forbids.

A response's status line carries the phrase `reason(status)` gives, the one IANA's registry of status codes gives the status, RFC 9110's among them, and `""` for a status the registry does not assign, assigns for a time, lists as unused or has made obsolete.

`chunk(bytes)` writes one chunk of the chunked transfer coding, RFC 9112 §7.1: the size in hexadecimal, a carriage return and a line feed, the bytes, and a carriage return and a line feed. Empty bytes write the last chunk and an empty trailer section, `0` and two carriage returns and line feeds, and so end the body: a program with a piece that may be empty leaves it out. The chunks follow a head whose headers frame its body as chunked.

`writeRequest(socket, request, body, ms)`, `writeResponse(socket, response, body, ms)` and `writeChunk(socket, bytes, ms)` write to a socket of `Tcp` what `renderRequest`, `renderResponse` and `chunk` render, within `ms` milliseconds (report Appendix E.0, shape rule 11). A `Left` is `Socket(error)`, the socket's, `Socket(Timeout)` when the milliseconds pass.

`writeRequest` and `writeResponse` answer `Protocol(Malformed)`, and write nothing, for what another party may have sent: a header's value that holds a carriage return, a line feed or U+0000, and headers whose framing a body's reader refuses. These are looked at first, and what else the rendering refuses faults the caller as it does there.

`writeBody(socket, bytes, ms)` writes `bytes` as they are, within `ms` milliseconds: a later piece of a body whose head `writeRequest` or `writeResponse` wrote, with its first piece, under a `Content-Length` that counts every piece. It counts nothing itself. A `Left` is `Socket(error)`.

## 12. Dates

`date(time)` writes a time as RFC 9110's `IMF-fixdate`, `Sun, 06 Nov 1994 08:49:37 GMT`, over `Time` (report Appendix G.10). A time whose year is not 0 to 9999, which the form's four digits do not write, faults the caller.

`parseDate(text)` reads that form and the two obsolete ones the RFC has a reader accept, RFC 850's `Sunday, 06-Nov-94 08:49:37 GMT` and asctime's `Sun Nov  6 08:49:37 1994`. It is `None` for any other text:

- Each form is read in its own case and spacing.
- The day of the week is the date's.
- A date or a time of day that the calendar has not is refused, second 60 among them, which the RFC's grammar lets a leap second be written with.
- RFC 850's year of two digits is the latest year with those digits in which the text's date and time are not more than fifty years after now.

## Glossary

The names that recur across modules, one for each concept, in every module. A name the report states takes the report's; the names of the glossary of Ernest's `guide/style.md` hold here too.

- **White space**: spaces and tabs.
