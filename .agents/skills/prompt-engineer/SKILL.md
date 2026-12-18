---
name: prompt-engineer
description: Creates, reviews, and debugs model-visible instructions, including system prompts, agent instructions, skills, tool or schema descriptions, and prompts the product hands users for their AI tools. Use when writing, changing, reviewing, or debugging such text, including a prompt string inside a feature.
---

# Prompt Engineering

Judge a prompt by the decisions and results it produces in the context the model actually receives. Use concise, direct language to make the right behavior easier.

## Intent and reader

For a new prompt, define the outcome and what makes a response or action valid. Give the model the context it needs, including unfamiliar terms and acronyms. Account for gaps in its training and what it can see at runtime.

When revising, use the request, available history, callers and past failures to recover the original intent. Identify the decisions it should change, when it applies and when it should stay out of the way. Distinguish what the agent must do, may do and should initiate on its own.

When asked to optimize an existing prompt, review it as a whole. Reconsider its structure, organization, wording and the value of each instruction. Make it clear, direct and concise, free of noise, conflicts, empty hedges and filler. Preserve the knowledge and distinctions that improve decisions.

Separate the requirements that still apply from the techniques used to elicit them. Preserve domain knowledge, decision criteria, contracts, safety boundaries, required procedures, exceptions and valid alternatives. A step or list once used to encourage exploration can now narrow the search. Check whether it still helps the target models.

## Ownership

Identify what each instruction governs, who needs it and when.

- **Kind.** Distinguish behavior, facts, procedures, interface meaning and configuration.
- **Placement.** Choose the narrowest surface every intended reader can use at the decision point. Keep universal guidance in root or harness instructions and load specialized guidance on demand.
- **Source.** Keep one authoritative source for a rule. Reference it where the reader can reach it or generate dependent text from it. Before removing a repetition, check what each agent actually loads. Keep essential guidance visible to readers that receive different layers.

In coding-agent instructions, leave a code rule to its linter and fix message only when the linter enforces it on every path the prose covers.

Read the composed prompt, including system and root instructions, skills, tools, schemas, runtime context, agent instructions and parameters. Respect each layer's scope, priority and ownership, including user-configurable instructions. After editing, reread the whole file and the assembled result for conflicts, duplication and changes to when other rules fire.

Where `AGENTS.md` or a domain skill defines surface ownership for a prompt layer, it overrides this skill where the two differ.

## Writing

- **Direct.** Use active sentences that state the trigger, the action, and its limits. Use plain conditionals ("Use X when…") instead of `CRITICAL`, `MUST`, "if in doubt", or "default to X", which overweight a rule beyond its scope.
- **One decision per sentence.** Split chains of conditions and exceptions apart.
- **Positive first.** State the desired behavior. Prohibit where a violation causes real harm: destructive actions, security boundaries, or dangerous ambiguity.
- **Committed.** State requirements clearly. Preserve genuine uncertainty and cut empty hedges.
- **Goals over steps.** When several paths work, state the desired result and how to choose. Require a specific procedure only when the task, a contract, safety or a dependency calls for it.
- **One topic, one place.** Group related guidance. In the same context, repeated instructions can give a rule unintended weight.
- **Consistent delimiters:** within one composed prompt, each delimiter means one thing. XML tags, headings, and section titles all work; syntax may differ between independently maintained surfaces.
- **Output contracts.** Define the format or schema on the surface that owns the procedure.
- **Explicit priority.** When instructions can change mid-conversation, define what carries forward, what gets overridden, and the scope.

## Conciseness

- **Cut before adding.** Remove filler, redundant wording and incidental detail. Keep facts, caveats, constraints and next actions the reader needs. Fix unclear or misplaced guidance before adding an instruction for a demonstrated gap.
- **Slop.** Question instructions that sound useful but offer no actionable guidance or have no practical effect on the intended behavior.
- **Generalize fixes.** State the principle without incident details. Give decision criteria when a list would make valid approaches look out of scope. Keep exact lists where they define a contract.
- **Rationale.** Explain why when it helps the model generalize or keeps an important rule from looking arbitrary.
- **Examples as a last resort.** State the rule or decision criteria directly. Use an example only when essential knowledge cannot be conveyed adequately otherwise. Models can overfit to an example, treating incidental details as requirements or overlooking valid alternatives. Use fictional details and show only what matters. Vary the case to check that the model generalizes beyond the example without copying incidental wording, length or choices. For a real contract, reference its source or test the example against it. Never copy eval wording, fixtures, case IDs or expected answers into a prompt.

## Check behavior

Match verification to the risk. For consequential revisions, compare the original and proposed wording under the same conditions. To test a questionable prescription, try stating the goal and decision criteria more openly or, where safe, removing the prescription.

Identify what the instruction should improve and what should remain unaffected. Check for unintended changes to other decisions and outcomes, including when the instruction is followed correctly.

Choose cases that distinguish the alternatives. Revisit the original failure, check a nearby case where the rule should stay inactive or try a new situation where another approach works better. Judge the overall result, including gains in the intended behavior, regressions elsewhere and any unnecessary narrowing of valid approaches. Run existing evals that cover the behavior.

Retire a workaround when evidence shows it no longer helps. Narrow it if only some conditions still need it. Age, length and a newer model alone cannot establish redundancy. A passing run says nothing about a rule it never exercised.

## Tools and schemas

Check when the model sees the tool catalog, descriptions and schemas. For deferred tools, keep discovery cues visible before selection.

- **Tool description:** lead with the action. Then cover when to use and when not to, prerequisites, side effects, constraints, and output. Put critical constraints near the top and keep the pattern the same across sibling tools.
- **Field descriptions:** only where they settle format, units, allowed values, or domain meaning. The schema already carries the type.
- **Placement.** Describe when to choose the tool. Use a skill the caller can load for multi-step procedures when available. Prescribe order only where correctness or safety depends on it. Run steps in parallel only when no result determines another step.
- **Controlled values:** for IDs, enums, statuses, categories, and any other controlled vocabulary, say where to look up allowed values and to use them exactly. Allow new values only when creating them is in scope. Ask the user only when several plausible values remain.
- **Prerequisites.** State what must be resolved or verified before acting.
- **Contract fields:** include only fields the tool or its caller uses; each extra field adds ambiguity and tokens.
- **Request parameters:** where the provider and harness expose reasoning effort and verbosity, set them there. Never restate any parameter setting in prose. Keep task-specific completeness and output requirements in the prompt.

## Debugging

For a factual mistake, first check that the correct fact was visible, authoritative, and not competing with stale context; add an instruction only after ruling that out. For any failure, check the composed stack before rewriting the surface in front of you.

## Task prompts

When the text directs a model through a task, read [references/agent-clauses.md](references/agent-clauses.md) for the clauses it may need: fixed workflows, completeness and verification, missing context, real-world actions, and grounding and citations.

## Checklist

- [ ] Checked ownership, visibility and interactions in the edited file and each affected context.
- [ ] Changed wording is direct and committed; hedges remain only for real uncertainty.
- [ ] Preserved required behavior, including conditions, exceptions and the freedom to choose valid alternatives.
- [ ] Verified the decisions at risk and identified any gaps in the evidence.
