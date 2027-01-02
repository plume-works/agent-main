---
type: tracker
description: What the product is, who it is for, and the decisions every plan and ADR derives from.
stage: living
---

# Product

## What is it

The shared LLM wiki of the plume-works repositories, `Dr-QP/Dr.QP`,
`anton-matosov/homelab-deployments`, and `anton-matosov/actions`: the home for
the decisions and knowledge that affect more than one of them. `.meta.yaml`
lists these repositories.

An agent or a maintainer who works in any of these repositories reads here what
holds across all of them. Knowledge that affects one repository stays in that
repository.

## Users

- **Coding agents that work in these repositories** — the primary users. They
  look up the shared decisions that bind their work, and they record new ones.
- **The maintainers of these repositories** — make the shared decisions.

It is not written for other people. They can read it, because the repository is
public.

## Platforms

A public GitHub repository, `plume-works/agent-main`, read from a git checkout.
It has no package, image, or release artifact.

## Stack

- **Content**: Markdown documents in `docs/knowledge/data/`, managed as a graph
  by the `iwe` CLI. `.iwe/` holds its configuration and the document schemas.
- **Tools**: `mise.toml` pins `iwe`, `meta`, `uv`, and `pre-commit`.
- **Workspace**: `.meta.yaml` lists the repositories that `meta` checks out into
  `repos/`, which git ignores.
- **Checks**: the hooks in `.pre-commit-config.yaml` run `iwe normalize`,
  `iwe schema validate`, and `validate_agent_files`. There is no application
  code and no test suite.

## Constraints

- **Scope**: only decisions and knowledge that affect more than one of the
  repositories that `.meta.yaml` lists. Shared knowledge is the primary purpose;
  a shared configuration file is an exception.
- **Precedence**: a shared decision takes precedence over a decision of a single
  repository, unless that repository records an explicit exception.
- **Public content**: no secrets, personal data, internal hostnames, or details
  of private repositories. The name of a private repository is permitted.
- **Changes**: changes go directly to `main`. The pre-commit hooks are
  mandatory; never bypass them.
- **Names**: the prefix of a new name is `pluwe`, not `plume`. The organization
  name changes from `plume-works` to Pluwe-HQ. An address on GitHub keeps
  `plume-works` until the organization is renamed there.
- **License**: MIT.

## Authoring rules

- Record only durable knowledge: what is settled, not the path taken to settle
  it.
- Never record a line number. `docs/knowledge/schema/code-anchors.md` gives the
  forms of an anchor.
- Never force-push, and never rebase a pushed branch. Bring in other history
  with a merge.
