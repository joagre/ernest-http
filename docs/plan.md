# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` at `v0.12.5` and brought to `v1.0.1`, with the library `Http` as Ernest 0.12.0 shipped it, which Ernest 0.13.0 drops; this repository holds it as the package `http`, its design and its tests its own. Its last release is 0.5.0, 2026-12-28, on Ernest 0.17.0, whose archive and checksum stand on the repository's releases page for ernest-httpd's manifest to name. The floor `package.conf` names is now Ernest 1.0.0, under which 0.5.0 does not build. Milestone 6 is open, and the first section of `CHANGES.md` holds what its release carries so far.

## Milestone 6: Http 0.6.0 on Ernest 1.0.0

1. **Ernest 1.0.0 and the template's v1.0.1**, with a body cut short over TLS answered as an error. Done: the log's *On Ernest 1.0.0* and the entries after it.
2. **The style of 1.0.0.** The sources, their examples and the README are swept for what `guide/style.md` now asks: a value joined to a string stands in a hole of it, and a string that holds a `"` and no `'` stands between single quotes.
3. **The release 0.6.0**, as [`release.md`](release.md) says, to the tag and the archive. The push waits for the check by Ernest's session and then for the user's word. ernest-httpd names this release next.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| Milestone 1 | the package `http` and its first release, 0.1.0, its archive installed and both examples run from it by Ernest's session | 2026-12-06 | *On the published Ernest 0.13.0*, *The release's review*, *The release's round*, *The module's `since`* |
| Milestone 2 | Http 0.2.0 on Ernest 0.14.0 and the template's v0.14.1, its archive installed and both examples run from it by Ernest's session, and issue #1 closed | 2026-12-13 | *On Ernest 0.14.0*, *The template's v0.13.14 to v0.14.0*, *Four lines answered by Ernest 0.14.0*, *The release 0.2.0's review*, *The release 0.2.0's round*, *The template's v0.14.1* |
| Milestone 3 | Http 0.3.0 on Ernest 0.15.0 and the template's v0.15.1, its archive installed and both examples run from it by Ernest's session | 2026-12-20 | *On Ernest 0.15.0*, *The template's v0.15.0*, *The template's v0.15.1*, *Five lines answered by Ernest 0.14.1 and 0.15.0*, *The release 0.3.0's review*, *The release 0.3.0's round* |
| Milestone 4 | Http 0.4.0 on Ernest 0.16.0 and the template's v0.16.2, its archive checked by Ernest's session, installed and named as a dependency, with both examples run from it | 2026-12-23 | *On Ernest 0.16.0*, *The template's v0.15.2 to v0.16.0*, *Five lines answered by Ernest 0.16.0*, *The known issues read for 0.4.0*, *The release 0.4.0's review*, *The template's v0.16.1*, *The release 0.4.0's round*, *The template's v0.16.2* |
| Milestone 5 | Http 0.5.0 on Ernest 0.17.0 and the template's v0.17.0, after the first full review of the repository, its archive checked by Ernest's session, installed and named as a dependency, with both examples run from it | 2026-12-28 | *On Ernest 0.17.0*, *The template's v0.17.0*, *The full review of `50a877b`*, and the entries after it to *The release 0.5.0's round* |
