---
type: plan
description: Give agent-main and every repository that .meta.yaml lists the same Renovate rules, through one preset in agent-main.
stage: done
created: 2026-12-28
completed: 2026-12-29
release: internal
---

# One Renovate standard for every repository

## Context

Without a shared standard, this repository and the repositories that
`.meta.yaml` lists wait for releases, merge updates, pin actions, and refresh
lock files in different ways: some have no release wait, and some copy the same
rules by hand. The backlog task [Plan the shared Renovate
rules](../backlog/plan-shared-renovate-rules.md) asks for one standard.

The first preset, `renovate/default.json`, adds only the shape of the pull
request body to `config:recommended`, so it does not make the rules the same.

## Approach

A second preset, `renovate/standard.json`, holds the whole standard. Each
repository moves to it with a pull request of its own, so a mistake reaches only
the repositories that have moved. `plume-works/images` and
`plume-works/agent-devcontainer` move first. When every repository has moved,
`renovate/default.json` is deleted.

The configuration of a repository then holds only what is true of that
repository alone. The preset's custom managers replace the copies in each
repository. GitHub Actions references to `plume-works/quill-gha` need no custom
manager, because Renovate's own GitHub Actions manager finds them.

Updates merge on their own only where a required check runs the tests, so
`plume-works/quill-as-a-service` and `plume-works/vscode-expo-bridge` get that
check before they move.

The preset adds a digest to every image that has none. Where a repository names
its own image in a file whose change builds that image, the digest would start
the build that replaces it, without end. There, a rule of the repository turns
the digest off. `plume-works/agent-devcontainer` and `Dr-QP/Dr.QP` keep the
digest of their own image in `.devcontainer/docker-compose.pins.yml`, which
Renovate finds by its default pattern and which their image builds leave out.
`plume-works/quill-as-a-service` builds its images on every push to `main`, so
its `compose.yml` names the image by tag alone.

Renovate's wait covers only the releases that it proposes, so uv and Bun hold
the packages of a lock file for 3 days themselves:
[ADR-0002](../../../adr/0002-uv-and-bun-hold-lock-files-for-3-days.md). Every
repository with a `uv.lock` sets `exclude-newer`, and every repository with a
`bun.lock` sets `install.minimumReleaseAge` in `bunfig.toml`. Task 4, Task 8,
and Task 14 add the Bun setting.

## Implementation Steps

### Task 1: Write the standard preset

**Files:** Create: `renovate/standard.json`

- [x] `renovate/standard.json` holds this text:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "description": "The Renovate standard of agent-main and of the repositories that .meta.yaml lists: ADR-0001. An edit reaches every repository on its next Renovate run. The pull request body leaves out Renovate's boilerplate, because squash merges copy it into the commit message.",
  "extends": [
    "config:recommended",
    ":enablePreCommit",
    "docker:pinDigests",
    "helpers:pinGitHubActionDigestsToSemver"
  ],
  "prHeader": "",
  "prBodyTemplate": "{{{table}}}{{{warnings}}}{{{notes}}}{{{changelogs}}}",
  "automerge": true,
  "prHourlyLimit": 0,
  "minimumReleaseAge": "3 days",
  "lockFileMaintenance": {
    "description": "A refresh has no release timestamp. The package manager applies the wait to the packages.",
    "enabled": true,
    "minimumReleaseAge": null
  },
  "customManagers": [
    {
      "customType": "regex",
      "description": "A version below a `# renovate:` comment: an ARG, a YAML value, a Terraform attribute, or a Python constant",
      "managerFilePatterns": [
        "/(^|/)([^/]+\\.)?Dockerfile$/",
        "/^\\.github/.+\\.ya?ml$/",
        "/\\.tf$/",
        "/^tests/.+\\.py$/"
      ],
      "matchStrings": [
        "# renovate: datasource=(?<datasource>[a-z.-]+) depName=(?<depName>\\S+)(?: packageName=(?<packageName>\\S+))?(?: versioning=(?<versioning>\\S+))?(?: extractVersion=(?<extractVersion>\\S+))?[ \\t]*\\n\\s*(?:ARG )?\\w+\\s*[=:]\\s*[\"']?(?<currentValue>[^\\s\"']+)"
      ],
      "versioningTemplate": "{{#if versioning}}{{{versioning}}}{{else}}semver-coerced{{/if}}",
      "extractVersionTemplate": "{{#if extractVersion}}{{{extractVersion}}}{{else}}^v?(?<version>.+)${{/if}}"
    },
    {
      "customType": "regex",
      "description": "A commit below a `# renovate:` comment whose currentValue names the branch the pin follows",
      "managerFilePatterns": ["/(^|/)([^/]+\\.)?Dockerfile$/", "/^\\.github/.+\\.ya?ml$/"],
      "matchStrings": [
        "# renovate: datasource=(?<datasource>git-refs) depName=(?<depName>\\S+) currentValue=(?<currentValue>\\S+)\\s+(?:ARG )?\\w+\\s*[=:]\\s*(?<currentDigest>[0-9a-f]{40})"
      ]
    },
    {
      "customType": "regex",
      "description": "The agent-devcontainer commit whose hooks pre-commit runs. The pin follows main",
      "managerFilePatterns": ["/^\\.pre-commit-config\\.yaml$/"],
      "matchStrings": [
        "repo: (?<depName>https://github\\.com/plume-works/agent-devcontainer)\\s+rev: (?<currentDigest>[0-9a-f]{40})",
        "git\\+(?<depName>https://github\\.com/plume-works/agent-devcontainer)@(?<currentDigest>[0-9a-f]{40})"
      ],
      "currentValueTemplate": "main",
      "datasourceTemplate": "git-refs"
    },
    {
      "customType": "regex",
      "description": "npm packages that pre-commit hooks run through bunx",
      "managerFilePatterns": ["/^\\.pre-commit-config\\.yaml$/"],
      "matchStrings": ["bunx (?:--package )?(?<depName>[@a-z][^\\s@]*)@(?<currentValue>\\d\\S*)"],
      "datasourceTemplate": "npm"
    },
    {
      "customType": "regex",
      "description": "Docker images that pre-commit hooks run",
      "managerFilePatterns": ["/^\\.pre-commit-config\\.yaml$/"],
      "matchStrings": [
        "(?<depName>[a-z0-9./-]+):(?<currentValue>[^\\s@]+)@(?<currentDigest>sha256:[a-f0-9]{64})"
      ],
      "datasourceTemplate": "docker"
    }
  ],
  "packageRules": [
    {
      "description": "An x.y.0 release waits longer, since those usually carry the most bugs. Renovate knows only `version` when it picks a release, and only `newVersion` when it sets the stability check",
      "matchJsonata": [
        "$contains(version, /(^|[^0-9.])\\d+\\.\\d+\\.0($|[^0-9.])/)",
        "$contains(newVersion, /(^|[^0-9.])\\d+\\.\\d+\\.0($|[^0-9.])/)"
      ],
      "minimumReleaseAge": "10 days"
    },
    {
      "description": "These sources publish no release timestamps, so the wait would hold their updates forever. This rule stays below the x.y.0 rule, which would bring the wait back",
      "matchDatasources": ["git-refs", "github-digest", "deb"],
      "minimumReleaseAge": null
    },
    {
      "description": "The Coder registry publishes no release timestamps",
      "matchDatasources": ["terraform-module"],
      "matchPackageNames": ["registry.coder.com/**"],
      "minimumReleaseAge": null
    },
    {
      "description": "GHCR publishes no release timestamps",
      "matchDatasources": ["docker"],
      "matchPackageNames": ["ghcr.io/**"],
      "minimumReleaseAge": null
    },
    {
      "description": "The 1Password CLI is looked up as its Docker image, because its default GitHub repository is not public. mise.toml holds a plain version, so no digest is pinned",
      "matchManagers": ["mise"],
      "matchDepNames": ["op", "aqua:1password/cli"],
      "overrideDatasource": "docker",
      "overridePackageName": "1password/op",
      "versioning": "semver",
      "pinDigests": false
    },
    {
      "description": "The agent-devcontainer hooks have no releases. The custom manager above follows main instead",
      "matchManagers": ["pre-commit"],
      "matchPackageNames": ["plume-works/agent-devcontainer"],
      "enabled": false
    },
    {
      "description": "Every uv pin in a repository moves in one pull request",
      "matchDepNames": ["uv", "astral-sh/uv", "docker.io/astral/uv"],
      "groupName": "uv",
      "separateMajorMinor": false
    },
    {
      "description": "Every bun pin in a repository moves in one pull request",
      "matchDepNames": ["bun", "oven-sh/bun", "@types/bun"],
      "groupName": "bun",
      "separateMajorMinor": false
    },
    {
      "description": "One refresh for all uv.lock files",
      "matchUpdateTypes": ["lockFileMaintenance"],
      "matchManagers": ["pep621"],
      "groupName": "uv lock files"
    },
    {
      "description": "One refresh for all bun.lock files",
      "matchUpdateTypes": ["lockFileMaintenance"],
      "matchManagers": ["bun"],
      "groupName": "bun lock files"
    }
  ]
}
```

### Task 2: Move plume-works/images to the standard

**Files:** Modify, in `plume-works/images`: `renovate.json`

- [x] `renovate.json` extends `github>plume-works/agent-main//renovate/standard`
  and holds only the ignored preset, the `ubuntu-snapshot` datasource and its
  rule with the daily window, the registry of Docker's apt packages, the rule
  that disables the base images of child Dockerfiles, and the group of its own
  images.
- [x] `renovate-config-validator --strict --no-global renovate.json` exits 0.

### Task 3: plume-works/images runs the standard

**Closed by:** the merge of the pull request of Task 2, and the first Renovate
run there after it

- [x] The Dependency Dashboard of `plume-works/images` reports no configuration
  problem.

### Task 4: Move plume-works/agent-devcontainer to the standard

**Files:** Modify, in `plume-works/agent-devcontainer`: `.github/renovate.json`,
`.github/workflows/ci.yml`, `.github/workflows/primary-checks.yml`,
`.github/workflows/validate-renovate-config.yml`,
`.devcontainer/devcontainer.json`, `.devcontainer/docker-compose.yml`,
`scripts/pre-commit-ci-range.py`,
`scripts/tests/test_agentdev_devcontainer_repository.py`,
`.agents/plugins/agentdev/skills/devcontainer-sandbox/SKILL.md`,
`pyproject.toml`, `py_packages/agentdev_runtime/pyproject.toml`,
`docker/devcontainer/agentdev-devcontainer.Dockerfile`,
`docs/knowledge/data/product.md`,
`docs/knowledge/data/guides/drqp-devcontainer-testing.md`,
`docs/knowledge/data/adr/0098-renovate-keeps-pins-current-after-a-wait.md`;
Rename: `devcontainer-compose-pins.yml` to
`.devcontainer/docker-compose.pins.yml`; Create: `bunfig.toml`

- [x] `.github/renovate.json` extends
  `github>plume-works/agent-main//renovate/standard` and holds only the custom
  manager of `scripts/install-toolchain` and this rule:

```json
{
  "description": "CI builds this image when the file changes, so a digest here would trigger the build that replaces it, forever. docker-compose.pins.yml holds the digest",
  "matchFileNames": [".devcontainer/docker-compose.yml"],
  "matchPackageNames": ["ghcr.io/plume-works/agentdev-devcontainer"],
  "pinDigests": false
}
```

- [x] `renovate-config-validator --strict --no-global .github/renovate.json`
  exits 0.
- [x] `devcontainer-compose-pins.yml` is renamed to
  `.devcontainer/docker-compose.pins.yml`.
- [x] No file that the `**Files:**` line of this task lists names
  `devcontainer-compose-pins.yml`.
- [x] The path filter of `.github/workflows/ci.yml` has these lines in place of
  `- .devcontainer/**`:

```yaml
# Every file but the digest pin: a build on its update would replace the digest, forever.
- .devcontainer/**/!(docker-compose.pins.yml)
```

- [x] The `devcontainer-sandbox` skill takes the Compose files from
  `dockerComposeFile` in `devcontainer.json`, so it holds whatever names a
  repository gives those files.
- [x] `bunfig.toml` sets `install.minimumReleaseAge` to `259200` seconds.
- [x] ADR-0098 of that repository is at `stage: deprecated` in its archive.
- [x] Each comment on Renovate's wait that named ADR-0098 names ADR-0001 of
  `plume-works/agent-main`.
- [x] Each comment on `exclude-newer` that named ADR-0098 names ADR-0002 of
  `plume-works/agent-main`.

### Task 5: plume-works/agent-devcontainer runs the standard

**Closed by:** the merge of the pull request of Task 4, and the first Renovate
run there after it

- [x] The Dependency Dashboard of `plume-works/agent-devcontainer` reports no
  configuration problem.
- [x] That dashboard lists `plume-works/quill-gha` once.
- [x] A Renovate pull request pins the GitHub actions of the repository by
  commit.

### Task 6: Require the tests of plume-works/quill-as-a-service

**Closed by:** the user, or a session that the user allows to change the
repository settings

- [x] The `main` ruleset of `plume-works/quill-as-a-service` requires the `test`
  check.

### Task 7: Require the build of plume-works/vscode-expo-bridge

**Closed by:** the user, or a session that the user allows to change the
repository settings

- [x] The `main` ruleset of `plume-works/vscode-expo-bridge`, which requires the
  `build` check, is active.

### Task 8: Move plume-works/vscode-expo-bridge to the standard

**Files:** Modify, in `plume-works/vscode-expo-bridge`: `renovate.json`,
`bunfig.toml`, `AGENTS.md`, `README.md`, `docs/knowledge/data/product.md`

- [x] `renovate.json` extends `github>plume-works/agent-main//renovate/standard`
  and disables updates of `@types/vscode`, whose version must match the oldest
  VS Code that `engines.vscode` supports.
- [x] `renovate-config-validator --strict --no-global renovate.json` exits 0.
- [x] `bunfig.toml` sets `install.minimumReleaseAge` to `259200` seconds.
- [x] `AGENTS.md`, `README.md`, and `docs/knowledge/data/product.md` exempt
  Renovate's pull requests from the version bump that every change makes.

### Task 9: plume-works/vscode-expo-bridge runs the standard

**Closed by:** the merge of the pull request of Task 8, and the first Renovate
run there after it

- [x] The Dependency Dashboard of `plume-works/vscode-expo-bridge` reports no
  configuration problem.
- [x] Pull request 33 of the repository, which updates `@types/vscode`, is
  closed without a merge.

### Task 10: Move Dr-QP/Dr.QP to the standard

**Files:** Modify, in `Dr-QP/Dr.QP`: `.github/renovate.json`,
`.github/actions/paths-filter/action.yml`, `.github/workflows/ci.yml`,
`.github/workflows/validate-renovate-config.yml`,
`.devcontainer/devcontainer.json`, `.devcontainer/docker-compose.yml`,
`.agent.metadata.json`, `docker/ros/desktop/ros-desktop.Dockerfile`,
`pyproject.toml`, `docs/knowledge/data/architecture/renovate-release-age.md`,
`docs/knowledge/data/architecture/hosted-renovate-app.md`; Rename:
`devcontainer-compose-pins.yml` to `.devcontainer/docker-compose.pins.yml`

- [x] `.github/renovate.json` extends
  `github>plume-works/agent-main//renovate/standard` and holds only the rule
  that leaves `build123d` and `nanocct` to a person, and this rule:

```json
{
  "description": "CI builds this image when the file changes, so a digest here would trigger the build that replaces it, forever. docker-compose.pins.yml holds the digest",
  "matchFileNames": [".devcontainer/docker-compose.yml"],
  "matchPackageNames": ["ghcr.io/dr-qp/lyrical-ros-desktop"],
  "pinDigests": false
}
```

- [x] `renovate-config-validator --strict --no-global .github/renovate.json`
  exits 0.
- [x] `devcontainer-compose-pins.yml` is renamed to
  `.devcontainer/docker-compose.pins.yml`.
- [x] No file that the `**Files:**` line of this task lists names
  `devcontainer-compose-pins.yml`.
- [x] The `ros` filter of `.github/actions/paths-filter/action.yml` has these
  lines in place of `- .devcontainer/**`:

```yaml
# Every file but the digest pin: a build on its update would replace the digest, forever.
- .devcontainer/**/!(docker-compose.pins.yml)
```

- [x] `renovate-release-age.md` names ADR-0001 and ADR-0002 of
  `plume-works/agent-main` as the decisions, and describes no daily window.
- [x] `hosted-renovate-app.md` describes no group of mise tools.

### Task 11: Dr-QP/Dr.QP runs the standard

**Closed by:** the merge of the pull request of Task 10, and the first Renovate
run there after it

- [x] The Dependency Dashboard of `Dr-QP/Dr.QP` reports no configuration
  problem.

### Task 12: Move plume-works/quill-gha to the standard

**Files:** Modify, in `plume-works/quill-gha`: `renovate.json`

- [x] `renovate.json` extends `github>plume-works/agent-main//renovate/standard`
  and holds no rule of its own.
- [x] `renovate-config-validator --strict --no-global renovate.json` exits 0.

### Task 13: plume-works/quill-gha runs the standard

**Closed by:** the merge of the pull request of Task 12, and the first Renovate
run there after it

- [x] The Dependency Dashboard of `plume-works/quill-gha` reports no
  configuration problem.

### Task 14: Move plume-works/quill-as-a-service to the standard

**Files:** Modify, in `plume-works/quill-as-a-service`: `renovate.json`,
`pyproject.toml`; Create: `bunfig.toml`

- [x] `renovate.json` extends `github>plume-works/agent-main//renovate/standard`
  and holds only this rule:

```json
{
  "description": "CI builds this image on every push to main, so a digest here would trigger the build that replaces it, forever",
  "matchFileNames": ["compose.yml"],
  "matchPackageNames": ["ghcr.io/plume-works/quill-as-a-service"],
  "pinDigests": false
}
```

- [x] `renovate-config-validator --strict --no-global renovate.json` exits 0.
- [x] `bunfig.toml` sets `install.minimumReleaseAge` to `259200` seconds.

### Task 15: plume-works/quill-as-a-service runs the standard

**Closed by:** the merge of the pull request of Task 14, and the first Renovate
run there after it

- [x] The Dependency Dashboard of `plume-works/quill-as-a-service` reports no
  configuration problem.

### Task 16: Move homelab-deployments to the standard

**Files:** Modify, in `anton-matosov/homelab-deployments`: `renovate.json`,
`pyproject.toml`

- [x] `renovate.json` extends
  `github>plume-works/agent-main//renovate/standard`, turns automerge off, and
  keeps only the rules that select its updates or are true of it alone.
- [x] The description in `renovate.json` names ADR-0001 of
  `plume-works/agent-main` as the shared decision that its selective automerge
  is an exception to.
- [x] `renovate-config-validator --strict --no-global renovate.json` exits 0.

### Task 17: homelab-deployments runs the standard

**Closed by:** the merge of the pull request of Task 16, and the first Renovate
run there after it

- [x] The Dependency Dashboard of `anton-matosov/homelab-deployments` reports no
  configuration problem.

### Task 18: Move agent-main to the standard

**Files:** Modify: `renovate.json`

- [x] `renovate.json` extends `github>plume-works/agent-main//renovate/standard`
  and turns automerge off, because this repository has no CI.

### Task 19: agent-main runs the standard

**Closed by:** the push of Task 18, and the first Renovate run there after it

- [x] The Dependency Dashboard of `plume-works/agent-main` reports no
  configuration problem.
- [x] That dashboard lists `https://github.com/plume-works/agent-devcontainer`.

### Task 20: Delete the first preset

**Files:** Delete: `renovate/default.json`

- [x] `renovate/default.json` does not exist.

## Acceptance

### Scenario: A new release waits

- **WHEN** a dependency publishes a release that is not an `x.y.0` release
- **THEN** Renovate proposes it once it is 3 days old
- **Checked at ship:** `renovate/standard.json`

### Scenario: An x.y.0 release waits longer

- **WHEN** a dependency publishes an `x.y.0` release
- **THEN** Renovate proposes it once it is 10 days old
- **Checked at ship:** `renovate/standard.json`

### Scenario: A lock file refresh waits 3 days for every release

- **WHEN** Renovate refreshes a `uv.lock` or a `bun.lock`
- **THEN** the lock file takes no registry release younger than 3 days. An
  `x.y.0` release that a version range allows waits 3 days there, not 10
- **Checked at ship:**
  `docs/knowledge/data/adr/0002-uv-and-bun-hold-lock-files-for-3-days.md`, and
  the `pyproject.toml` or `bunfig.toml` beside each lock file

### Scenario: A source without timestamps does not wait

- **WHEN** an update comes from GHCR, a followed git commit, an apt repository,
  or the Coder module registry
- **THEN** Renovate proposes it on its next run
- **Checked at ship:** `renovate/standard.json`

### Scenario: An update merges on its own

- **WHEN** the required checks of a Renovate pull request pass, in a repository
  other than `homelab-deployments` and `agent-main`
- **THEN** the pull request merges without a person, a major version included
- **Checked at ship:** `renovate/standard.json`

### Scenario: agent-main waits for a person

- **WHEN** Renovate opens a pull request in `agent-main`
- **THEN** it stays open until a person merges it
- **Checked at ship:** `renovate.json`

### Scenario: Updates come in any run

- **WHEN** an update has passed its wait, other than the Ubuntu snapshot of
  `plume-works/images` or a lock file refresh
- **THEN** the next Renovate run proposes it at any hour, up to Renovate's
  default limit of 10 open pull requests
- **Checked at ship:** `renovate/standard.json`

### Scenario: Tools move alone, and uv and Bun move as groups

- **WHEN** several mise tools have an update
- **THEN** each has its own pull request, except that all uv pins of a
  repository share one and all Bun pins share one
- **Checked at ship:** `renovate/standard.json`

### Scenario: The lock files of one package manager refresh together

- **WHEN** Renovate refreshes the lock files of a repository that has a
  `uv.lock` and a `bun.lock`
- **THEN** all its `uv.lock` files share one pull request, and its `bun.lock`
  files share another
- **Checked at ship:** `renovate/standard.json`

### Scenario: Images and actions are pinned to content

- **WHEN** a repository uses a Docker image or a GitHub action by its tag alone,
  and the image is not the repository's own image in a file whose change builds
  it
- **THEN** Renovate proposes its digest or its commit
- **Checked at ship:** `renovate/standard.json`

### Scenario: A digest update of a repository's own image does not rebuild it

- **WHEN** Renovate moves the digest of `agentdev-devcontainer` in
  `plume-works/agent-devcontainer`, or of `lyrical-ros-desktop` in `Dr-QP/Dr.QP`
- **THEN** the merge starts no build of that image
- **Checked at ship:** `.github/workflows/ci.yml` of
  `plume-works/agent-devcontainer`, and
  `.github/actions/paths-filter/action.yml` of `Dr-QP/Dr.QP`

### Scenario: An own image stays without a digest where a digest would rebuild it

- **WHEN** `.devcontainer/docker-compose.yml` of
  `plume-works/agent-devcontainer` or `Dr-QP/Dr.QP`, or `compose.yml` of
  `plume-works/quill-as-a-service`, names the repository's own image by its tag
- **THEN** Renovate proposes no digest for it
- **Checked at ship:** `.github/renovate.json` of
  `plume-works/agent-devcontainer` and of `Dr-QP/Dr.QP`, and `renovate.json` of
  `plume-works/quill-as-a-service`

### Scenario: agent-main follows the hooks of agent-devcontainer

- **WHEN** `main` of `plume-works/agent-devcontainer` moves
- **THEN** Renovate proposes the new commit for each pin in
  `.pre-commit-config.yaml`
- **Checked at ship:** `renovate/standard.json`

## ADRs

- [One Renovate standard for every
  repository](../../../adr/0001-one-renovate-standard-for-every-repository.md)
- [uv and Bun hold the packages of a lock file for 3
  days](../../../adr/0002-uv-and-bun-hold-lock-files-for-3-days.md)

## Verification

- `mise exec node@24 -- npx --yes --package renovate -- renovate-config-validator --strict --no-global renovate/standard.json renovate.json`
  exits 0.
- `test ! -e renovate/default.json` exits 0.
- `grep -c 'renovate/standard' renovate.json` prints 1.
- `mise exec -- iwe schema validate` exits 0.

## Out of scope

- CI for `agent-main`.
- The check of the first weekly refresh in `plume-works/agent-devcontainer`:
  [The weekly lock file refresh is one pull request for each package
  manager](../../../plans/20261229-weekly-lock-file-refresh.md).
- A pre-commit hook that validates the preset.
- Different update rules for `homelab-deployments`.
- A window or a commit limit for the updates of our own images.

## Key references

- `renovate.json#extends` — the preset that this repository uses.
- `.pre-commit-config.yaml#repos` — the two `agent-devcontainer` pins that the
  preset's custom manager follows.
- `.meta.yaml#projects` — the repositories that the standard covers, with this
  one.

## Ship review

`iwe-ship-reviewer` did this review on 2026-12-29.

- [x] Verify found no CRITICAL problem — correct: **Ready to ship**:
  `data/plans/20261228-one-renovate-standard` (zero CRITICAL, 1 WARNING, 1
  SUGGESTION)
- [x] Every ADR that the plan proposed is `stage: accepted` — correct:
  `data/adr/0001-one-renovate-standard-for-every-repository`,
  `data/adr/0002-uv-and-bun-hold-lock-files-for-3-days`
- [x] Every ADR that the plan superseded is `stage: superseded` and in the
  archive — not applicable: the plan superseded no ADR
- [x] The plan is `stage: done` with `completed` and no `rank` — correct:
  2026-12-29
- [x] Every bug in `release` is `stage: done` with no `rank` — not applicable:
  `release` lists no bug
- [x] Every bug in `release` has a `## Fix` that links this plan — not
  applicable: `release` lists no bug
- [x] The plan and every bug that it completed are in the archive — correct:
  `data/archive/next-release/plans/20261228-one-renovate-standard`
