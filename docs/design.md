# Design

How the library is arranged, stated as rules: what it does, its modules, its interface, and the glossary of its names. This is the library's normative document; where the code and this differ, this is corrected first, then the log, then the code (CLAUDE.md, *Who decides*). Each section has a test whose comment names it, `// design §n: ...`, and every `design §n` in a module's comment names a section; `make test` holds both.

## 1. What the library does

HTTP/1.1's message syntax, RFC 9112, and of its semantics, RFC 9110, the date and the status phrases: a request's or a response's head read from bytes or from a socket, its body read after it, a head and a body written to bytes or to a socket, a request's target read in its form and its path placed under a root, and RFC 6265's `Cookie` header read. It opens, keeps and closes no connection, and reads no `Connection` header: whether a connection carries another exchange is the program's.

## 2. Modules

The package `http` holds one module, `Http`, at `src/http.ern`, and the Erlang module `http_head` at `erl/http/src/http_head.erl`, which `make lib` compiles into `erl/http/ebin/` and lays out in the checkout's top `ebin/`, and the package's archive carries in its `ebin/`.

A head is read by `http_head`, a line at a time over the host's `erlang:decode_packet/3`, written in the host's language (report Appendix E.0, rule 1); the rest is Ernest.

`http_head` answers a line as the host reads it, with the bytes after it: a request line's version, a status line's version and status, a header's name as written and its value with the white space after it, the empty line that ends the head, or a line the host cannot read; or that the bytes end within a line, or that a line passes the size it is given before its line feed. A method or a header's name that holds U+007F, which the host reads as a token's character, is a line the host cannot read. `Http` reads again a first line's words, its target, a status's three digits, the limits and a header's value.

## 3. The interface

```
type Version = Version(major : Int, minor : Int)
type Header = Header(name : String, value : String)
type Request = Request(method : String, target : String, version : Version, headers : List(Header))
type Response = Response(version : Version, status : Int, headers : List(Header))
type Limits = Limits(line : Int, headers : Int) // the most bytes of any line, and of the headers together
type Error = Malformed | LineTooLong | HeadersTooLarge | BodyTooLarge
type Parsed(a) = Incomplete | Parsed(head : a, rest : Bytes)
type SocketError = Protocol(Error) | Socket(Io.Error) // the error of every function over a socket
Http.http11 : Version // HTTP/1.1
Http.defaultLimits : Limits // a line of 8192 bytes, and headers of 65536 together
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
Http.reason : (Int) -> String // the phrase of IANA's registry of status codes, RFC 9110's among them; "" for a status it does not assign, or assigns for a time or has made obsolete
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

`Malformed` is a first line the host cannot read, a request line with no version and a status line whose status is not three digits from 100 to 999 among them, a header line with no `:`, or a header value holding a carriage return, a line feed or U+0000, the first two what a header folded over two lines holds in a request; in a response a fold is read as one space, as RFC 9112 has a client read it; `LineTooLong` is a first line past `limits.line` bytes; `HeadersTooLarge` is a header line past `limits.line`, or headers past `limits.headers` bytes together. A version, in a request line and a status line alike, is `HTTP/`, a digit, `.` and a digit and nothing more, read as written, `Version(major = 2, minor = 0)` among them, and a first line whose version is of another form is `Malformed`.

A request line is three words parted at runs of white space, the third a version; one of more than three words, one whose third word is no version, a target with a byte outside U+0021 to U+007E, the visible ASCII characters, within which RFC 3986 writes a target, or two empty lines before it is `Malformed`, one being skipped as RFC 9112 has a server skip it, within `limits.line`, and so is a header line with no name, one the host cannot read, or a value holding bytes that are not UTF-8.

A value is read without the white space before and after it. A limit counts a line's ending, a line is refused as soon as its bytes cannot fit the limit, before its line feed comes, and a limit below 1 lets no line in. `defaultLimits` is `Limits(line = 8192, headers = 65536)`. `header(headers, name)` is the first value under the name, compared in any case of the letters `A` to `Z`, and `headers(headers, name)` every value under it, in order.

## 6. The target and the file path

`target(request)` reads the request's target as a URI reference (report Appendix G.12) in the form RFC 9112 has a server read it, by the method: a `CONNECT` request's target is an authority alone, read as a reference with that authority and an empty path; an `OPTIONS` request's `*` is the path `*`; a target beginning with `/` is origin form, with no scheme and no authority; any other is absolute form, which carries a scheme. An origin form's path may begin `//`, a reference for which `Uri.toString` faults (report Appendix G.12). It is `None` for a target of no form, one with a fragment among them.

Whether the scheme, the authority and the `Host` header fit the server is the server's. An absolute form's authority is read as written, with userinfo, with an empty host or absent, where RFC 9110 has a recipient reject an `http` URI with an empty host and treat one with userinfo as an error. A `CONNECT` request's authority is read as written too, with userinfo, with an empty host or with no port, where RFC 9112 writes it as a host and a port.

`target` percent-encodes a path and a query before it reads them. They are the whole of an origin form, and what follows an absolute form's scheme and authority. It encodes each visible ASCII character RFC 3986 writes in neither but `#`, which begins a fragment: `"`, `<`, `>`, `[`, `\`, `]`, `^`, `` ` ``, `{`, `|` and `}`.

A `%` before two hexadecimal digits begins an encoding and is kept; any other `%` is encoded as `%25`. An encoding `target` writes has upper-case digits. A scheme and an authority are read as written, an IP literal's brackets among them. So `/?a[]=1` is read as the path `/` and the query `a%5B%5D=1`, which `Uri.percentDecode` (report Appendix G.12) reads as `a[]=1`. The `Request` keeps its target as written. RFC 9112 §3.2 has a server answer such a target with a 400 or a redirect to the target encoded; `target` reads it encoded instead.

`filePath(request, root)` places the request's path under `root`, whatever the target's scheme and authority. It reads `target(request)`, `None` for a target of no form. An empty path is `/` where the target has a scheme, but in an `OPTIONS` request, whose empty path stays empty (RFC 9110, section 4.2.3), and a path that does not begin with `/` is `None`, a `CONNECT` request's among them. The path is parted at `/` while still encoded, its empty segments dropped, and each segment is decoded (report Appendix G.12): one whose octets hold a separator of the path syntax (report Appendix E.14) or U+0000, or are not UTF-8, is `None`. No segment answers `root`, and otherwise it answers `Path.under(root, Path.join(segments))`, `None` for a segment `.` or `..` (report Appendix E.14).

## 7. Lists and cookies

`elements(fields, name)` is the elements of every value under the name among `fields` as one list, in order, as RFC 9110 reads a list header: each value parted at its commas, an element read without the white space around it and otherwise as written, and an empty element dropped. A comma within a quoted string does not part. A quoted string begins at a `"` and ends at the next `"`, and a `\` within it takes the character after it, so `\"` does not end it. One that does not end runs to its value's end. Nothing else keeps a comma from parting: a comment's parentheses do not, nor the `<` and `>` around a URI.

`cookies(fields)` is the pairs of every `Cookie` header among `fields`, RFC 6265's, in order: each value parted at `;`, each part parted at its first `=`, its name and its value each trimmed of the white space around them, a part with no `=` or with an empty name dropped, and a value otherwise kept as written, its quotes among them. `cookie(headers, name)` is the first value under the name, compared exactly.

## 8. A head read from a socket

`readRequest(socket, carried, limits, ms)` and `readResponse(socket, carried, limits, ms)` read one head from a socket of `Tcp` (report Appendix E.18): `carried` is what an earlier read took past its head, a pipelined request among them, and is read before the socket; `ms` bounds the whole head and not each read, so a client that sends a byte a second meets it. A `Left` is a `SocketError`, the error of every function over a socket: `Protocol(error)`, the parse's, or `Socket(error)`, the socket's, `Socket(Timeout)` when the milliseconds pass and `Socket(Closed)` where the connection closes before the head ends. A head's read answers no `Protocol(BodyTooLarge)`, which a body's read alone finds.

A `Left` of a head's read or a body's (§9) answers none of the bytes the read took, so the connection serves no further read. A head's read or a body's given `ms` below 1 reads nothing from the socket: it answers a head or a body that `carried` holds whole, and otherwise `Socket(Timeout)`.

## 9. A body read from a socket

`readRequestBody(socket, carried, request, limit, ms)` and `readResponseBody(socket, carried, response, limit, ms)` read the body the head's headers frame and answer it with the bytes after it: `Transfer-Encoding: chunked` decoded, its chunks' extensions and its trailers dropped, else `Content-Length` bytes; where neither frames one a request has no body, and a response's runs to the connection's close (RFC 9112). A response of status 1xx, 204 or 304 has no body, whatever its headers; one to a `HEAD` request has none either, which the reader cannot know, so a client that sent `HEAD` reads none.

`ms` bounds the whole body. `limit` counts the body's bytes as they come, the chunked coding's framing among them: a body past it is `Protocol(BodyTooLarge)`, found as soon as the bytes read cannot fit it, and at once for a `Content-Length` past it or a chunk that would pass it with its framing. A `Content-Length` that is no decimal number or two that name different numbers, and a `Transfer-Encoding` beside a `Content-Length` or naming `chunked` twice, are `Protocol(Malformed)`; a response whose last transfer coding is not `chunked` runs to the connection's close, as RFC 9112 has a client read it, and such a request is `Protocol(Malformed)`. Where the connection closes before a body of a size or a chunked body ends, the answer is `Socket(Closed)`. A body's read answers neither `Protocol(LineTooLong)` nor `Protocol(HeadersTooLarge)`.

The codings of a body's framing are the elements of the head's `Transfer-Encoding` headers, as `elements` reads them. A `Transfer-Encoding` value in which a quoted string does not end is `Protocol(Malformed)`, in a request and in a response. A coding is compared in any case of the letters `A` to `Z`. A coding written with a parameter, `chunked;q=1`, is not `chunked`, and a `Transfer-Encoding` that names no coding is read as one whose last coding is not `chunked`.

A line of the chunked coding ends as a head's does, in a line feed with or without a carriage return before it. A chunk's size line is the size in hexadecimal digits of either case, then white space, then a `;` and the extensions; the white space and the extensions may be absent, and both are dropped. A chunk of size 0 is the last, however many digits write it. A size line of any other form, white space before the size among them, and a chunk whose bytes a line's ending does not follow directly are `Protocol(Malformed)`. A trailer is dropped unread, whatever its form.

## 10. Errors in words

`errorText(error)` is the error in words, which stand after a program's own: `malformed`, `line too long`, `headers too large` and `body too large`, for the four constructors in their order in `Error`. `socketErrorText(error)` is `errorText` of a `Protocol(error)` and `Io.errorText` of a `Socket(error)` (report Appendix E.1).

## 11. Writing

`renderResponse(response, body)` and `renderRequest(request, body)` write the head and the body: the first line, with the value's version, each header as `name: value`, `Content-Length` of the body's size where the headers carry none and no `Transfer-Encoding`, the status is no 1xx, 204 or 304, and, for a request, the body is not empty, an empty line, and the body.

A header whose name holds anything but a token's characters or whose value holds a carriage return, a line feed or U+0000, a method that is empty or is no token, a target that is empty or holds a byte outside U+0021 to U+007E, which `parseRequest` refuses, a version whose major or minor is not one digit, 0 to 9, which both readers refuse, a status that is not three digits, from 100 to 999, which a status line's reader refuses as `Malformed`, headers whose framing a body's reader refuses as `Protocol(Malformed)` (§9), and a body that is not empty with a status of 1xx, 204 or 304 or under headers that frame it as chunked fault the caller, a request this section refuses which the program alone could have kept (report §7.4), the cause naming the header or the word; otherwise a value is written as given.

A response's status line carries the phrase `reason(status)` gives, the one IANA's registry of status codes gives the status, RFC 9110's among them, and `""` for a status the registry does not assign, assigns for a time, lists as unused or has made obsolete.

`chunk(bytes)` writes one chunk of the chunked transfer coding, RFC 9112 §7.1: the size in hexadecimal, a carriage return and a line feed, the bytes, and a carriage return and a line feed. Empty bytes write the last chunk and an empty trailer section, `0` and two carriage returns and line feeds. The chunks follow a head whose headers frame its body as chunked.

`writeRequest(socket, request, body, ms)`, `writeResponse(socket, response, body, ms)` and `writeChunk(socket, bytes, ms)` write to a socket of `Tcp` what `renderRequest`, `renderResponse` and `chunk` render, within `ms` milliseconds (report Appendix E.0, shape rule 11). A `Left` is `Socket(error)`, the socket's, `Socket(Timeout)` when the milliseconds pass, or, from `writeRequest` and `writeResponse`, `Protocol(Malformed)` for a header's value that holds a carriage return, a line feed or U+0000, text another party may have sent; the values are read first, and what else the rendering refuses faults the caller as it does there.

`writeBody(socket, bytes, ms)` writes `bytes` as they are, within `ms` milliseconds: a later piece of a body whose head `writeRequest` or `writeResponse` wrote, with its first piece, under a `Content-Length` that counts every piece. It counts nothing itself. A `Left` is `Socket(error)`.

## 12. Dates

`date(time)` writes a time as RFC 9110's `IMF-fixdate`, `Sun, 06 Nov 1994 08:49:37 GMT`, over `Time` (report Appendix G.10); `parseDate(text)` reads that form and the two obsolete ones the RFC has a reader accept, RFC 850's `Sunday, 06-Nov-94 08:49:37 GMT` and asctime's `Sun Nov  6 08:49:37 1994`, each in its own case and spacing with the day of the week the date's, RFC 850's two-digit year read against the clock as the year with those digits that puts the date not more than fifty years after now; it answers `None` for any other text.

## Glossary

The names that recur across modules, one for each concept, in every module. A name the report states takes the report's; the names of the glossary of Ernest's `guide/style.md` hold here too.

- **White space**: spaces and tabs.
