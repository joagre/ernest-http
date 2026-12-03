# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads Markdown by its own rules, but for code spans and fences.** A backtick escaped by `\` still opens or closes a span, a span runs on into a heading or a list item that follows its line with no blank line between, a line that begins with three backticks and holds another opens a fence where CommonMark reads a span, and an indented code block is read as prose, so the checker can pass over a path or check one that is code. It waits for Ernest's `Markdown.parse` to give each block its line, the template's ask, joagre/ernest#20.
- **No case holds that a head's reader parses each line at most three times.** `readHead` reads a line again only where the new bytes hold a line feed or reach the size at which a limit passes, so a client that sends a byte at a time does not cost a parse for each byte. A reader that parsed the line again at every read would pass every case, since no case can count the parses.
