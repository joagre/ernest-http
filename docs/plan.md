# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` at `v0.12.5` and brought to `v0.13.4`, with the library `Http` as Ernest 0.12.0 shipped it, which Ernest 0.13.0 drops; this repository holds it as the package `http`, on Ernest 0.13.0, which is published. The library is a package, its design, its shim under `erl/http/` and its tests its own, its examples run themselves, and `make test` passes. The first release, 0.1.0, is reviewed and tagged; its push waits on Ernest's session's run of the examples from its archive, and on the user's word.

## Milestone 1: the package `http`

1. **The first release, 0.1.0**, on Ernest 0.13.0, before ernest-httpd's, whose manifest will name `http`. `ern install` of its archive is tried first; then Ernest's session is told the commit and the archive's path, and runs the examples as the README says, each in both its ways, before the release is pushed.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
