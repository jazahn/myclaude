---
name: release-preference
description: JaZahn cuts releases by creating a github.com release with a new vX.Y.Z tag; CI should publish on that tag push and confirm the artifact landed, with build-only dry runs on every push to main
metadata:
  type: user
---

JaZahn's preferred release mechanics (stated 2026-12-09 while simplifying
aais-django's build.yml, harvard-huit/aais-django#8):

- Cut a release on github.com (release + new tag `vX.Y.Z`), not with a
  manual `workflow_dispatch` or a hand-pushed tag.
- The publish workflow triggers on that tag push, guards that the tag equals
  the package version and the commit is on `main`, uploads, then **confirms
  the landing** itself (e.g. `pip download` from the index) rather than
  leaving a laptop-side check in the README.
- Every push to `main` is a build-only dry run of the same workflow.
- The version is bumped when the first change after a release starts, not
  at release time, so `main` already carries the next version.

**How to apply:** when a repo's release process comes up, propose this shape
first; a six-step manual list is the thing to simplify away.
