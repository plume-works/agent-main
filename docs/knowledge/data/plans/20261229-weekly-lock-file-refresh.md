---
type: plan
description: Confirm in agent-devcontainer that Renovate's weekly refresh opens one pull request for uv and one for Bun.
created: 2026-12-29
release: internal
---

# The weekly lock file refresh is one pull request for each package manager

## Context

[One Renovate standard for every
repository](../archive/next-release/plans/20261228-one-renovate-standard.md)
groups the refresh of lock files by package manager. The standard sets no
schedule for the refresh, so Renovate's default applies: before 4am on Monday.
The first scheduled run shows that the groups work.
`plume-works/agent-devcontainer` shows both groups, because it has two `uv.lock`
files and a `bun.lock`.

## Approach

The files that each refresh pull request changes show the groups. Only a pull
request that Renovate opened after 2026-12-29 counts, because the repository
moved to the standard on that day. One that has already merged counts too.

## Implementation Steps

### Task 1: The uv refresh is one pull request

**Closed by:** the first Monday Renovate run in
`plume-works/agent-devcontainer`, 2027-01-04

- [ ] A Renovate pull request in `plume-works/agent-devcontainer` refreshes both
  `uv.lock` files and no `bun.lock`.

### Task 2: The Bun refresh is one pull request

**Closed by:** the first Monday Renovate run in
`plume-works/agent-devcontainer`, 2027-01-04

- [ ] A Renovate pull request in `plume-works/agent-devcontainer` refreshes
  `bun.lock` and no `uv.lock`.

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
