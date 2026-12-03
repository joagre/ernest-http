# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` at `v0.12.5`, with the library `Http` as Ernest 0.12.0 shipped it, which Ernest 0.13.0 drops; this repository holds it as the package `http`, on Ernest 0.13.0. The library is a package, its design, its shim under `erl/http/` and its tests its own, its examples run themselves, and `make test` passes. What remains is the first release, which waits on Ernest's.

## Milestone 1: the package `http`

1. **The first release, 0.1.0**, on Ernest 0.13.0, once Ernest's release is published and before ernest-httpd's, whose manifest will name `http`. Where the release answers joagre/ernest#46, `web_server.ern` stops its server by `Tcp.closeListener` alone, its acceptor ending quietly at `Left(Io.Closed)`, and the line of `docs/language_feedback.md` goes, the log citing the number. `ern install` of its archive is tried first, which a candidate `ern` cannot make, since `make release` refuses a development build; then Ernest's session is told the commit and the archive's path, and runs the examples as the README says.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
