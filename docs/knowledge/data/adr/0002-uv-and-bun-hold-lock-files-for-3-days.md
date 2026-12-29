---
type: adr
stage: accepted
---

# uv and Bun hold the packages of a lock file for 3 days

Renovate's release wait of
[ADR-0001](0001-one-renovate-standard-for-every-repository.md) covers only the
releases that Renovate proposes. It does not cover the packages that those
depend on, nor the weekly refresh of a lock file, which moves many packages and
has no release date of its own. So the package manager applies the wait itself:
every repository with a `uv.lock` sets `exclude-newer = "3 days"` under
`[tool.uv]` in the `pyproject.toml` of that lock file, and every repository with
a `bun.lock` sets `minimumReleaseAge = 259200`, which is 3 days in seconds,
under `[install]` in `bunfig.toml`. Renovate's own wait is off for the refresh,
because it would hold the refresh forever. uv and Bun have one wait for all
versions, so an `x.y.0` release that enters through a lock file waits 3 days and
not 10. That exception is accepted: 3 days already keep out most bad releases.

## Considered Options

- Renovate's wait alone. Rejected: a refresh could take a package minutes after
  its release.
- 10 days for every package of a lock file. Rejected: it holds every bug fix and
  security fix as long as an `x.y.0` release.
- An exact pin for every direct dependency, so that Renovate's 10 days always
  apply to it. Rejected: it does not reach the packages that those depend on.
- `UV_EXCLUDE_NEWER` in Renovate's environment. Rejected: uv records the wait in
  `uv.lock`, so a check of the lock file fails wherever the variable is not set.

## Consequences

- The exception reaches a direct dependency too, when its version range allows
  the `x.y.0` release. An exact pin moves only through Renovate, after 10 days.
- The wait also binds a person who updates a lock file by hand.
- A security fix waits 3 days. To take one sooner in uv, set
  `exclude-newer-package = { <name> = false }`, and remove it once the release
  is 3 days old. In Bun, name the package in `minimumReleaseAgeExcludes`.
- A new repository with a `uv.lock` or a `bun.lock` needs the setting, because
  the shared Renovate preset cannot supply it.
