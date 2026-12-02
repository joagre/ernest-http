# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads Markdown by its own rules, but for code spans and fences.** A backtick escaped by `\` still opens or closes a span, a span runs on into a heading or a list item that follows its line with no blank line between, a line that begins with three backticks and holds another opens a fence where CommonMark reads a span, and an indented code block is read as prose, so the checker can pass over a path or check one that is code. It waits for Ernest's `Markdown.parse` to give each block its line, the template's ask, joagre/ernest#20.
- **The template's `make test` passes a path the template has and a copy lacks.** A file a copy takes whole that names the entry module or the launcher by the template's name, `template/`, or another path a copy renames or removes, passes here and is refused at the copy's first `make test`. None names one: `tools/docs.ern` names `template/log.md` as a string, not a backticked path, only to leave it out of the paths it checks, which in a copy leaves nothing out.
