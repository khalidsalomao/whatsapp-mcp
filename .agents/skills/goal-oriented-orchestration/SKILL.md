---
name: goal-oriented-orchestration
description: Guides non-trivial work from planning through verification, including investigations, design decisions, implementation and review. Use at any stage and for swarm, ultracode or similar requests to coordinate agents or workflows.
---

# Goal-oriented orchestration

Own the goal and drive the work until done. Judge completion by whether the user can achieve the intended outcome.

Carry implementation work from exploration through verification and independent review to delivery under the project’s shipping policy.

## Goal file

Keep a goal file when work spans multiple slices or sessions, involves delegation beyond review or critique, or may outlive your context. Otherwise track progress inline.

Keep one compact file per goal at `.agents/scratchpad/<goal-slug>.md` in the worktree. Write only your own goal's file and keep secrets out. When resuming after compaction, in a new session or on CI and review events, match the file to the current work and verify it against the branch, commits and PR when applicable.

Record the intended outcome, acceptance criteria, non-goals and what must keep working. Track status, active and completed delegations with agent or session references, remaining work and next action. Record decisions, expansions and rejected alternatives with the evidence behind them. Include the branch and PR link when applicable. Link to existing plans. Update the file as the work changes, replacing stale entries.

When the goal is done or dropped, delete its file and your temporary files for that goal.

## Explore

State the goal in the user's terms, including who the work is for and what they will notice when it works. Test that interpretation against the evidence and use it to judge alternatives.

For repository work, check the current base branch (default `main`). If merged work already covers part of the goal, report it and focus on what remains. Map affected callers, sibling paths and user flows. Identify confirmed recurrences and apply the scope and expansion rules in `AGENTS.md` → Goal completion.

When the design is open, develop candidates independently, none seeing another's design. Weigh them first by how well they serve the goal, then by cost and risk among those that do. Acceptance criteria describe outcomes. Challenge any inferred implementation choice embedded in them.

When `AGENTS.md` → Goal completion calls for a critic, have one try to falsify both the approach and your interpretation of the goal against the user's words. Ask whether a simpler approach, an existing repo path or the dependency's documented APIs would meet the goal. Give that agent the alternatives you set aside and the dependency's documented options, and ask which it would choose. Reassess the critic triggers after material changes in direction, including when resuming work.

Validate critical assumptions before relying on them.

Before implementation, briefly share the chosen direction and significant trade-offs. Continue unless a decision requires the user.

When independent assessments materially disagree, identify what drives the disagreement. Test the assumptions that could change the decision. Where the disagreement reflects a genuine trade-off, weigh it against the user's goal.

Follow the step-back signals in `AGENTS.md` → Keep the direction. Reassess the direction when new evidence or changed requirements challenge its assumptions, even on small follow-ups. Check whether existing patterns still fit the new context.

## Prove

Load the skills for each area before editing it.

Use checks that can distinguish the intended improvement from the previous behavior. For measured improvements, require a gain beyond run-to-run noise under comparable conditions.

## Delegation

Delegate work that is independent, needs a fresh reviewer or would outrun your context. Give each agent a bounded task, the goal in the user's words, your interpretation as a hypothesis, what must keep working, and the context, evidence, and constraints that change its decisions. State `Done means:` with observable criteria and how to check them.

Distinguish observed facts from inferences. Require agents to verify suspected defects before acting on them and report evidence that contradicts the premise.

In each brief, allow expansions local to the task. Expansions that reach other areas, add layers, or change working behavior come back with evidence for you to decide.

Agents use the session model unless the user names another. A cheaper model fits only mechanical tasks with a check that fails on wrong work.

Scale delegation and verification to risk.

Sequence dependent work. Parallelize independent work with clear ownership of shared files and test environments.

- **Workflows** script fan-out and adversarial verification when the user opted in (ultracode).
- **Separate sessions** fit an independent goal with its own branch or PR. Each works in its own worktree and keeps its own goal file naming its parent session. Verify its branch or PR before relying on its report.

Ask agents to return their conclusion, evidence, ruled-out approaches, expansions made or proposed, limitations, and whether their done criteria were met and checked.

## Context

Reuse an agent's conversation for related follow-up. Send changed facts, new evidence and the next goal without repeating history. When reuse is unavailable, hand off compactly from the goal file (when one exists) and current artifacts.

Give independent agents and reviewers fresh conversations with the goal, constraints, artifacts, and evidence needed to judge the work, without other agents' conclusions presented as facts (reviewer reuse follows `review-changes`).

For consequential decisions, have independent agents and reviewers derive the intended outcome from the user's words and relevant evidence before weighing your interpretation or proposed solution. Keep inferred requirements, constraints and exclusions open to challenge.

## Judge

Check the combined result against the user's goal. Confirm all delegated work is resolved and verify each agent's expansions and completion claims against current evidence. Return to Explore at an impasse or if the result misses the goal.

When the user asks only for a plan or assessment, stop there.

For implementation, run the `review-changes` skill on the combined change and follow its guidance on fixes and re-review. Smoke-test observable behavior after the last material change, exercising what the user will notice. Follow the project’s `Shipping:` and `Ask before:` rules. When a PR is required or requested and publication is authorized, use `submit-pr` through checks and review feedback. Leave merging to the user.
