# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and a path in it is reported at the paragraph's first line.
- **No case holds that a head's reader parses each line at most three times.** `readHead` reads a line again only where the new bytes hold a line feed or reach the size at which a limit passes, so a client that sends a byte at a time does not cost a parse for each byte. A reader that parsed the line again at every read would pass every case, since no case can count the parses.
- **No function writes a `Set-Cookie` header.** A server joins its value by hand, `id=...; Path=/; HttpOnly`, and nothing checks a cookie's name, its value or an attribute against RFC 6265, section 4.1, as `cookies` reads a `Cookie` header.
