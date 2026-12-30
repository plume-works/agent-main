---
type: plan
description: Confirm in agent-devcontainer that Renovate refreshes the uv lock files and the Bun lock file apart from each other.
stage: done
created: 2026-12-29
completed: 2026-12-30
release: internal
---

# The weekly lock file refresh is one pull request for each package manager

## Context

[One Renovate standard for every repository](20261228-one-renovate-standard.md)
groups the refresh of lock files by package manager. The pull requests and the
dashboard of Renovate show whether the groups work.
`plume-works/agent-devcontainer` has lock files of both managers: two `uv.lock`
files and a `bun.lock`.

## Approach

A refresh changes only the lock files that have an update, and Renovate opens no
pull request when none has one. So the check is that uv and Bun refresh on
separate branches and that a refresh pull request does not mix them. Only a pull
request that Renovate opened after `plume-works/agent-devcontainer` moved to the
standard, in its pull request 1139, counts. A checkbox on the Dependency
Dashboard starts a refresh before its schedule.

## Implementation Steps

### Task 1: The uv refresh leaves Bun out

**Closed by:** the first Renovate refresh of the uv lock files in
`plume-works/agent-devcontainer`

- [x] The Renovate pull request in `plume-works/agent-devcontainer` that
  refreshes the uv lock files changes no `bun.lock`.

### Task 2: The Bun refresh has its own branch

**Closed by:** the first Renovate run in `plume-works/agent-devcontainer` after
it moved to the standard

- [x] The Dependency Dashboard of `plume-works/agent-devcontainer` lists the
  refresh of the Bun lock files on a branch other than that of the uv lock
  files.

## Acceptance

None — no behavioral change

## Verification

- `mise exec node@24 -- npx --yes --package renovate -- renovate-config-validator --strict --no-global renovate/standard.json`
  exits 0.
- `mise exec -- iwe schema validate` exits 0.

## Out of scope

- The refresh in the other repositories.

## Key references

- `renovate/standard.json#packageRules` — the two rules that group the refresh
  of lock files by package manager.

## Ship review

`iwe-ship-reviewer` did this review on 2026-12-30.

- [x] Verify found no CRITICAL problem — correct: **Ready to ship** —
  `data/plans/20261229-weekly-lock-file-refresh` (zero CRITICAL, zero WARNING,
  zero SUGGESTION)
- [x] Every ADR that the plan proposed is `stage: accepted` — not applicable:
  the plan proposed no ADR
- [x] Every ADR that the plan superseded is `stage: superseded` and in the
  archive — not applicable: the plan superseded no ADR
- [x] The plan is `stage: done` with `completed` and no `rank` — correct:
  2026-12-30
- [x] Every bug in `release` is `stage: done` with no `rank` — not applicable:
  `release` lists no bug
- [x] Every bug in `release` has a `## Fix` that links this plan — not
  applicable: `release` lists no bug
- [x] The plan and every bug that it completed are in the archive — correct:
  `data/archive/next-release/plans/20261229-weekly-lock-file-refresh`
