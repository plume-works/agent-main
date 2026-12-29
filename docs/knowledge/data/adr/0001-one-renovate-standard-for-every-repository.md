---
type: adr
stage: accepted
---

# One Renovate standard for every repository

This repository and every repository that `.meta.yaml` lists take their
dependency rules from one preset in this repository, so that a dependency waits,
merges, and is pinned the same way everywhere. A release waits 3 days, and an
`x.y.0` release waits 10 days, because the checks of a repository cannot tell a
bad release from a good one and an `x.y.0` release usually has the most bugs. A
source that publishes no release timestamps skips the wait, which would
otherwise hold its updates forever. An update of any size then merges on its own
once the required checks pass. Docker images are pinned by digest and GitHub
actions by commit. Renovate proposes an update in any run, with no hourly limit:
the wait already spreads the updates out, and a daily window opens pull requests
together, so that each merge rebases the others and runs their checks again.

## Considered Options

- A daily window for every update. Rejected: it moves the work and does not
  reduce it. It stays right for a source that changes several times a day, such
  as the Ubuntu archive snapshot in `plume-works/images`, where it joins the
  changes of one day.
- A daily window for our own images. Rejected: a fix would take up to a day to
  reach each repository downstream.
- One pull request for all mise tools. Rejected: one bad tool holds the others
  back.
- A repository of its own for the preset. Rejected: the decision and the file
  that applies it belong together.

## Consequences

- An edit of the preset reaches every repository on its next Renovate run,
  without a pull request there.
- `homelab-deployments` is an exception: only the updates that its own ADR
  selects merge on their own.
- A repository without required checks cannot let updates merge on their own.
  `agent-main` has no CI, so a person merges its updates.
- A repository's own image has no digest in a file whose change builds that
  image: each digest would start the build that replaces it, without end. The
  repository's own configuration makes that exception.
- Renovate applies the wait only to the releases that it proposes.
  [ADR-0002](0002-uv-and-bun-hold-lock-files-for-3-days.md) gives the wait of
  the packages inside a lock file.
