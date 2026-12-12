---
name: prompt-engineer
description: Creates, reviews, and debugs model-visible instructions, including system prompts, agent instructions, skills, tool or schema descriptions, and prompts the product hands users for their AI tools. Use when writing, changing, reviewing, or debugging such text, including a prompt string inside a feature.
---

# Prompt Engineering

Write instructions that are clear, direct, and concise, free of noise, conflicts, empty hedges, and filler. Each instruction has one owner, is stated once, and exists for a measurable reason.

## Reader

The reader is a model with no product, team, or terminology context, and a fixed knowledge cutoff. It guesses at unclear text and spends effort arbitrating contradictions. Check that each term is clear in the composed prompt and relevant to the task; define product terms and acronyms the task needs, and state expectations explicitly.

## Ownership

Before adding text, decide:

- **Kind:** behavior, fact, procedure, interface meaning, or configuration.
- **Owner and load time:** the narrowest surface that every agent needing the text loads, and whether it must be resident or can load on demand. Root and harness surfaces hold only what is universal across agents and tasks. In repository instructions for coding agents, a code rule a linter checks (an import, an API call, a naming pattern) is owned by that lint rule, whose message states the fix; drop prose only where the rule runs on every path the prose covers.
- **Source:** what would make the text wrong. A copy that someone must edit by hand when its source changes is a defect; reference the source or generate the copy instead.

A prompt is the composed stack: root, system layers, skills, tool descriptions, schemas, runtime context, agent instructions, and parameters. A part that is correct on its own can still restate, contradict, or re-specify another part. After an edit, reread the whole file it lands in and the assembled result, not only the changed passage: an edit can duplicate, contradict, or change when another passage fires. Know each layer's intent, scope, and priority before editing one, and respect each layer's owner: some are fixed contracts, others user-configurable.

Where `AGENTS.md` or a domain skill defines surface ownership for a prompt layer, it overrides this skill where the two differ.

## Writing

- **Direct.** Use active sentences that state the trigger, the action, and its limits. Use plain conditionals ("Use X when…") instead of `CRITICAL`, `MUST`, "if in doubt", or "default to X", which overweight a rule beyond its scope.
- **One decision per sentence.** Split chains of conditions and exceptions apart.
- **Positive first.** State the desired behavior. Prohibit where a violation causes real harm: destructive actions, security boundaries, or dangerous ambiguity.
- **Committed.** Instructions commit to the best approach rather than listing options. Cut hedges ("generally", "might want to", "consider") unless the uncertainty is real.
- **Goals over steps.** When several paths can meet the outcome, state what a good result is and how to choose between paths.
- **One topic, one place.** Group related rules under a label. Repeating a rule inflates its weight; it does not reinforce it.
- **Consistent delimiters:** within one composed prompt, each delimiter means one thing. XML tags, headings, and section titles all work; syntax may differ between independently maintained surfaces.
- **Output contracts only where owned.** State a format or schema once, on the surface that owns the procedure.
- **Explicit priority.** When instructions can change mid-conversation, define what carries forward, what gets overridden, and the scope.

## Conciseness

- **Start from the smallest text that works.** Add a block only to fix a measured failure.
- **Cut before adding.** Remove, move, or clarify existing text before writing a new rule.
- **Cut in this order:** preambles, restated requests, repetition, reassurance, empty hedges, filler, optional background, and implementation detail that does not change behavior. Keep required facts, decisions, caveats, constraints, and next actions.
- **Cut without changing behavior.** Keep every condition, required procedure, permitted alternative, uncertainty, and safety boundary. Preserve the non-obvious domain knowledge, decision criteria, and lessons from real failures a fresh agent needs to exercise judgment. Cut steps that constrain the approach without improving the outcome. A run that never exercised a rule cannot show it is redundant.
- **Delete old-model workarounds.** Remove instructions that only compensate for older models, such as verification nudges and aggressive tool triggers; do not reword them.
- **Generalize fixes.** State a fix as the general rule. Never name the incident, its symbols, or its numbers. List cases only when the list is a contract.
- **Rationale only when it extends the rule** to cases you did not list, or keeps a rule that looks arbitrary from being discounted.
- **Examples as a last resort.** An example usually means the rule is underspecified, so state the rule instead. Examples steer strongly, drift, and get copied in length and wording. When one is warranted, for a tacit target that resists statement, make it free of real referents and show shape only. When an example must carry a real contract, reference the symbol or cover it with a test against the source. Never copy eval wording, fixtures, case ids, or expected answers into a prompt.
- **Validate cuts.** A cut counts only if quality holds. Where evals cover the behavior, run them as a regression signal.

## Tools and schemas

Tool descriptions and schemas ship in context on every turn.

- **Tool description:** lead with the action. Then cover when to use and when not to, prerequisites, side effects, constraints, and output. Put critical constraints near the top and keep the pattern the same across sibling tools.
- **Field descriptions:** only where they settle format, units, allowed values, or domain meaning. The schema already carries the type.
- **Placement:** tool choice goes in tool descriptions; multi-step chains go in skills. Prescribe order only when correctness or safety depends on it. Run steps in parallel only when no result decides the next step.
- **Controlled values:** for IDs, enums, statuses, categories, and any other controlled vocabulary, say where to look up allowed values and to use them exactly. Allow new values only when creating them is in scope. Ask the user only when several plausible values remain.
- **Prerequisites:** name the prerequisites the task needs before it acts; skipping a required lookup is the most common failure.
- **Contract fields:** include only fields the tool or its caller uses; each extra field adds ambiguity and tokens.
- **Request parameters:** where the provider and harness expose reasoning effort and verbosity, set them there. Never restate any parameter setting in prose. Keep task-specific completeness and output requirements in the prompt.

## Debugging

For a factual mistake, first check that the correct fact was visible, authoritative, and not competing with stale context; add an instruction only after ruling that out. For any failure, check the composed stack before rewriting the surface in front of you.

## Task prompts

When the text directs a model through a task, read [references/agent-clauses.md](references/agent-clauses.md) for the clauses it may need: fixed workflows, completeness and verification, missing context, real-world actions, and grounding and citations.

## Checklist

- [ ] Owner chosen; no hand-maintained copy; file and composed stack reread after the edit for contradiction, duplication, and changes to when another passage fires.
- [ ] Changed wording is direct and committed; hedges remain only for real uncertainty.
- [ ] No cut or merge lost required behavior, dropped a condition, or broadened when a rule fires.
- [ ] Cuts validated where evals cover the behavior.
