# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` at `v0.12.5` and brought to `v0.16.2`, with the library `Http` as Ernest 0.12.0 shipped it, which Ernest 0.13.0 drops; this repository holds it as the package `http`, its design, its shim under `erl/http/` and its tests its own. Its last release is 0.3.0, 2026-12-20, on Ernest 0.15.0, whose archive and checksum stand on the repository's releases page for ernest-httpd's manifest to name. The floor `package.conf` names has since risen to Ernest 0.16.0, which refuses 0.3.0. Milestone 4 releases Http on it.

## Milestone 4: Http 0.4.0 on Ernest 0.16.0

1. Done: the rise to Ernest 0.16.0, and the template's v0.15.2 to v0.16.2.
2. Done: the release's review, K alone over the diff since `v0.3.0`, scoped as a patch at the user's word, each finding carried or dropped.
3. Done: the note and `VERSION` 0.4.0.
4. The round, K again over what the review's fixes, the template's v0.16.1 and the note wrote; then the signed tag `v0.4.0` and its archive.
5. Ernest's session checks the release commit and the archive; the push and the release on GitHub wait for the user's word.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| Milestone 1 | the package `http` and its first release, 0.1.0, its archive installed and both examples run from it by Ernest's session | 2026-12-06 | *On the published Ernest 0.13.0*, *The release's review*, *The release's round*, *The module's `since`* |
| Milestone 2 | Http 0.2.0 on Ernest 0.14.0 and the template's v0.14.1, its archive installed and both examples run from it by Ernest's session, and issue #1 closed | 2026-12-13 | *On Ernest 0.14.0*, *The template's v0.13.14 to v0.14.0*, *Four lines answered by Ernest 0.14.0*, *The release 0.2.0's review*, *The release 0.2.0's round*, *The template's v0.14.1* |
| Milestone 3 | Http 0.3.0 on Ernest 0.15.0 and the template's v0.15.1, its archive installed and both examples run from it by Ernest's session | 2026-12-20 | *On Ernest 0.15.0*, *The template's v0.15.0*, *The template's v0.15.1*, *Five lines answered by Ernest 0.14.1 and 0.15.0*, *The release 0.3.0's review*, *The release 0.3.0's round* |
