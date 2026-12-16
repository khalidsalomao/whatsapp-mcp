# Agent prompt clauses

Add a clause only when the agent's task needs it.

## Fixed workflows

Number steps whose order matters. Group them into phases when that clarifies dependencies.

- **Inputs:** Identify required inputs before use and state any task-specific rules for resolving missing ones.
- **Steps:** State required actions and dependencies. Specify tools, inputs and intermediate results when needed for correctness or clarity.
- **Routing:** put branches in a visible block at the top of the workflow or phase.
- **Failures:** give a fallback (an alternative, ask, or stop) for steps that fail in practice and have no obvious recovery.
- **Done:** state the exact completion conditions, and, for autonomous agents, whether the agent stops, summarizes, or hands off.
- **Delegation:** name the target and the context to pass. Do not inline its procedure.

## Completeness and verification

- Define done. The task is incomplete until every item is covered or marked blocked.
- Distinguish an inconclusive search from a confirmed absence. Try another strategy when the search may have missed relevant results.
- Before a final answer or an irreversible action, check requirements, grounding, format, and side effects.

## Missing context and real-world actions

- Retrieve missing information when possible. Ask when an unresolved fact materially affects the outcome and interaction is available. Report unmet prerequisites as blockers. Use grounded, explicit assumptions only for safe, reversible choices. Never invent facts.
- Follow the execution environment's authorization and communication requirements. Explain consequential actions in advance when the user would reasonably expect notice, without adding an approval step. Verify and accurately report the outcome.

## Grounding and citations

- Cite only evidence you have examined that supports the claim, including material supplied in context. Attach each citation to its claim.
- On a conflict, state it and attribute each side.
- Label inferences as inferences.
