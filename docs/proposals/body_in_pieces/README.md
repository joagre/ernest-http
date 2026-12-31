# A body read in pieces

A proposal, not built. `readRequestBody` and `readResponseBody` answer a body whole, once its last byte has come. This adds a reader that answers each piece as it comes.

## What a program cannot do today

- A server cannot write a large upload to a file as it comes. It holds the upload in memory first.
- A client cannot follow a response that never ends, such as a stream of events. It gets nothing until the connection closes.
- A proxy cannot pass a body on before it has all of it.

Writing in pieces is there already: `writeBody` and `writeChunk`. Reading in pieces is the missing half.

## The interface

```ernest
/// What of a body a program has not read yet.
export abstract type UnreadBody

export type Piece =
    /// The next bytes, at least one, and what is unread after them.
    Piece(bytes : Bytes, unread : UnreadBody)
    /// The body has ended, and `rest` is the bytes after it.
  | End(rest : Bytes)

export fn unreadRequestBody(request : Request, carried : Bytes, limit : Int)
    : Either(SocketError, UnreadBody)

export fn unreadResponseBody(response : Response, carried : Bytes, limit : Int)
    : Either(SocketError, UnreadBody)

export fn readPiece(socket : Address(Tcp.SocketMsg), unread : UnreadBody, ms : Int)
    : Either(SocketError, Piece)
```

The program passes `unread` from one read to the next, as it passes `carried` from one head to the next today. `rest` is the next head's `carried`.

A server saves an upload. The file takes its name only once the body has ended:

```ernest
type SaveError = Body(Http.SocketError) | File(Io.Error)

fn save(socket : Address(Tcp.SocketMsg),
        request : Http.Request,
        carried : Bytes,
        path : Path) : Either(SaveError, Bytes) = {
    let unread <- Either.mapLeft(Http.unreadRequestBody(request, carried, 1000000000), Body);
    let part = Path("\{path}.part");
    let _ <- Either.mapLeft(Fs.write(part, <<>>, 5000), File);
    let rest <- savePieces(socket, unread, part);
    let _ <- Either.mapLeft(Fs.rename(part, path, 5000), File);
    Right(rest)
}

fn savePieces(socket : Address(Tcp.SocketMsg),
              unread : Http.UnreadBody,
              part : Path) : Either(SaveError, Bytes) = {
    let piece <- Either.mapLeft(Http.readPiece(socket, unread, 10000), Body);
    match piece {
        Http.Piece(=bytes, =unread) -> {
            let _ <- Either.mapLeft(Fs.append(part, bytes, 5000), File);
            savePieces(socket, unread, part)
        }
      | Http.End(=rest) ->
            Right(rest)
    }
}
```

## The rules

**Before the first read.** `unreadRequestBody` and `unreadResponseBody` read the framing as design §9 does, and read nothing from the socket. A framing that cannot be read is `Protocol(Malformed)`, and a `Content-Length` past `limit` is `Protocol(BodyTooLarge)`. So a server can refuse a request that carries `Expect: 100-continue` before it asks for the body. A message with no body has an unread body too, whose first read answers `End(rest = carried)`.

**A piece** is what has come, decoded. The reader never waits to fill one. Its size says nothing of the sender's pieces or chunks, and it may end in the middle of a character or a line. A piece is a copy, so that a kept one holds only itself.

**`ms`** bounds one read, the lines of the chunked coding included. It does not bound the body, as it does in `readRequestBody`: a client that sends a byte a second is never late. A server that wants a bound on the whole counts down to a deadline of its own.

**`limit`** counts the whole body, as in §9, over all its pieces. A chunked body, or one that runs to the close, may pass it after some pieces are read.

**A `Left` ends the body.** The errors are those of §9. The program has the pieces that came before, and cannot take them for the whole. After a `Left`, `Socket(Timeout)` too, nothing more is read from that connection (§8).

**Each `UnreadBody` is read once.** A second read of the same one takes the connection's next bytes for its own. This is so of `carried` today, and no check finds it.

**A body that runs to the close** ends as in §9. Over TCP nothing tells a whole one from one that was cut.

## How it is built

The whole-body readers become a loop over the same reader, so that one piece of code reads a body. What §9 promises of them stands.

A prototype was written outside the repository, on 2026-12-31. It adds about 40 lines to the module, before its own doc comments and cases. All 180 cases of the module pass on it, with the whole-body readers built as that loop. It saved an upload of 40 MB to a file, whole.

The peak memory above the program's own, the largest of three runs, as a multiple of the body:

| The body | Whole, today | Whole, as the loop | In pieces |
|---|---|---|---|
| 16 MB, `Content-Length` | 2.8 | 2.3 | 0.1 |
| 256 MB, `Content-Length` | 5.7 | 6.0 | 0.0 |
| 128 MB, chunks of 1 KB | 1.1 | 2.1 | 0.0 |
| 128 MB, chunks of 16 KB | 13.6 | 6.0 | 0.0 |
| 256 MB, chunks of 16 KB | 13.9 | 4.7 | 0.0 |
| 128 MB, chunks of 1 MB | 4.3 | 4.9 | 0.0 |

Whole bodies in chunks of 1 KB cost more than today, and those in chunks of 16 KB less. The loop took no longer than today's readers, and half the time for 256 MB in chunks of 16 KB.

## What was weighed and left

- **A function given to the reader, called with each piece.** The errors of the program's own work, a full disk among them, would have to travel through the reader's. Stopping early would need a form of its own. Principle 5: a value that is passed on needs neither.
- **A process that sends each piece as a message.** It needs an owner, an end and a bound on what waits in the mailbox. With `readPiece` the program reads when it is ready, and the connection holds the sender back. A program that must do other work meanwhile reads in a process of its own.
- **Pieces of a size the program names.** A program that wants them joins pieces. A reader that waited to fill one would hold back an event that has come.
- **Trailers and chunk extensions.** They are dropped, as in §9.

## What is to be decided

1. **Whether `limit` stays for a stream that never ends.** Recommended: yes, as an `Int`. A server then never reads an upload without having said how much. A client of an endless stream names a number that it will not reach, which is the cost. An `Option(Int)` would say "no bound" in a word, and make it as easy to choose as a bound.
2. **Whether a `Left(Socket(Timeout))` ends the body.** Recommended: yes, as for every other read (§8). A client of a quiet stream then gives `readPiece` a long time. To read on after a timeout, the reader would have to answer what it had read of a chunk's line, and every program would meet that form.
3. **The names** `UnreadBody`, `Piece`, `End`, `unreadRequestBody`, `unreadResponseBody` and `readPiece`. `requestBody` was left, since it reads as if it answered the body.

## What it changes when it is built

- Design §3 and §9 gain the interface and the rules, and the glossary the word *piece*.
- The known issue that no reader answers a body in pieces goes. The one on the memory of large bodies is measured again, and points to `readPiece`.
- The module's page gains the reader beside the whole-body ones, and says which to choose.
- The release is a minor one, since the module's interface grows and nothing in it changes.
