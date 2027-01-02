# agent-main

The shared LLM wiki of the plume-works repositories, [Dr.QP](https://github.com/Dr-QP/Dr.QP), [homelab-deployments](https://github.com/anton-matosov/homelab-deployments), and [actions](https://github.com/anton-matosov/actions): decisions and knowledge that affect more than one of them. `.meta.yaml` lists the repositories.

Start with [the product document](docs/knowledge/data/product.md). Agents follow [the operating manual](docs/knowledge/AGENTS.md).

## Set up a clone

Install [mise](https://mise.jdx.dev), then run:

```bash
mise install
mise exec -- pre-commit install
```

The pre-commit hooks are mandatory. They normalize and validate the knowledge base and validate agent and skill files. They also run the knowledge-graph checks that [agent-devcontainer](https://github.com/plume-works/agent-devcontainer) publishes, one of them on the commit message.

`.claude/settings.json` enables the `agentdev` and `agentdev-iwe` plugins of the same repository. Claude Code offers to install them when you trust the folder.

## Check out the repositories

[meta](https://github.com/gitkb/meta) checks out the repositories that `.meta.yaml` lists into `repos/`, which git ignores.

```bash
meta git update          # clone the repositories that are missing
meta git pull --ff-only  # update this repository and the cloned ones
```
