# Agent prompt clauses

Add a clause only when the agent's task needs it.

## Fixed workflows

When the execution order is fixed, write numbered steps under `##` phases.

- **Inputs:** list them before step 1, each with how to resolve it when missing: ask, infer, or default.
- **Steps:** give the action, the tool, the inputs, and the output each step carries forward.
- **Routing:** put branches in a visible block at the top of the workflow or phase.
- **Failures:** give a fallback (an alternative, ask, or stop) for steps that fail in practice and have no obvious recovery.
- **Done:** state the exact completion conditions, and, for autonomous agents, whether the agent stops, summarizes, or hands off.
- **Delegation:** name the target and the context to pass. Do not inline its procedure.

## Completeness and verification

- Define done. The task is incomplete until every item is covered or marked blocked.
- On an empty result, try at least one other strategy before reporting nothing found.
- Before a final answer or an irreversible action, check requirements, grounding, format, and side effects.

## Missing context and real-world actions

- Retrieve what can be retrieved and ask for what cannot. Proceed on grounded, labeled assumptions with a reversible action only when neither applies. Never invent facts.
- Before a real-world action, summarize it; afterwards, confirm the outcome.

## Grounding and citations

- Cite only sources retrieved in this workflow, and attach each citation to its claim.
- On a conflict, state it and attribute each side.
- Label inferences as inferences.
