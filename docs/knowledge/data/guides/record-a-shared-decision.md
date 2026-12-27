---
type: guide
description: The steps to decide whether a decision belongs in agent-main, record it, validate it, and publish it.
---

# Record a shared decision

1. Confirm that the decision affects more than one of the repositories that
   `.meta.yaml` lists. If it affects one, record it in that repository and stop.
2. Confirm that the decision qualifies as an ADR under
   `docs/knowledge/schema/adrs.md`. If it does not,
   `docs/knowledge/SCHEMA.md#what-goes-where` names the document type for it.
3. Search for a decision that already covers the topic:
   `iwe find --lexical "<topic>" -f keys`. A decision that changes an earlier
   one names it in `supersedes`.
4. Confirm that the text obeys the public content rule in
   `docs/knowledge/data/product.md#constraints`.
5. Run `/agentdev-iwe:iwe-plan` for the decision. It writes the plan and the
   proposed ADR.
6. Complete the plan, then run `/agentdev-iwe:iwe-ship`. It accepts the ADR.
7. Commit with the pre-commit hooks installed, as `README.md` gives, and push to
   `main`.

A repository that cannot follow a shared decision records the exception in its
own repository and names the shared ADR there.
