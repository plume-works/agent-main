# agent-main

The shared LLM wiki of the plume-works repositories and [Dr.QP](https://github.com/Dr-QP/Dr.QP): decisions and knowledge that affect more than one of them. `.meta.yaml` lists the repositories.

Start with [the product document](docs/knowledge/data/product.md). Agents follow [the operating manual](docs/knowledge/AGENTS.md).

## Set up a clone

Install [mise](https://mise.jdx.dev), then run:

```bash
mise trust
mise install
mise exec -- pre-commit install
```

The pre-commit hooks are mandatory. They normalize and validate the knowledge base and validate agent and skill files.

## Check out the repositories

[meta](https://github.com/gitkb/meta) checks out the repositories that `.meta.yaml` lists into `repos/`, which git ignores.

```bash
meta git update          # clone the repositories that are missing
meta git pull --ff-only  # update this repository and the cloned ones
```
