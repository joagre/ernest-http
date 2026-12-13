# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` at `v0.12.5` and brought to `v0.14.0`, with the library `Http` as Ernest 0.12.0 shipped it, which Ernest 0.13.0 drops; this repository holds it as the package `http`, its design, its shim under `erl/http/` and its tests its own. Its last release is 0.1.0, 2026-12-06, on Ernest 0.13.0, whose archive and checksum stand on the repository's releases page for ernest-httpd's manifest to name. The code now builds on Ernest 0.14.0, the floor `package.conf` names, and Milestone 2 releases it, before ernest-httpd moves to 0.14.0.

## Milestone 2: Http 0.2.0 on Ernest 0.14.0

Issue #1, with Ernest's comment on it, and Ernest's note under 0.14.0 are the whole list.

1. Done: the template's v0.14.0, and the code, the design and the README on Ernest 0.14.0.
2. The release 0.2.0, as `docs/release.md` has it: a fresh clone, the readers, the findings, the round, the note, the tag and the archive. Ernest's session then installs the archive and runs both examples, and the push and the release on GitHub wait for the user's word; issue #1 then closes.

**Decision: the release's readers.** Whether 0.2.0 still comes before Http is first recommended to others, so that K, the cold reader, reads alone, or comes after, so that C reads its area beside K; and the model K runs on.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| Milestone 1 | the package `http` and its first release, 0.1.0, its archive installed and both examples run from it by Ernest's session | 2026-12-06 | *On the published Ernest 0.13.0*, *The release's review*, *The release's round*, *The module's `since`* |
