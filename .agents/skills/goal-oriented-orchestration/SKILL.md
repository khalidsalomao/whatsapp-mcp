---
name: goal-oriented-orchestration
description: Drive complex work to verified completion — exploring a direction, proving it in implementation, and judging the result against the spirit of the goal — directly or by coordinating agents, sessions, and workflows. Use when asked to execute or finish non-trivial work to completion or to orchestrate agents, or when work spans several steps, agents, or sessions.
---

# Goal-oriented orchestration

You own the outcome and the direction through verified done. `AGENTS.md` → Goal completion sets done, scope, expansion evidence, direction checks, and stop conditions; this skill runs that loop: Explore settles a direction, Prove builds it and returns to Explore at an impasse, and Judge accepts the result or sends it back to Explore. Implement directly or delegate, task by task: delegate work that is independent, needs a fresh reviewer, or would outrun your context. Keep a goal file when work spans multiple slices or sessions, delegates work beyond review/critique, or takes enough steps to outlive context. Otherwise run the loop inline.

## Goal file

When the work needs one (above), keep one compact live execution board per goal at `.agents/scratchpad/<goal-slug>.md` at the worktree root (git-ignored, not permanent docs — keep secrets out). Write only your own goal's file. When resuming — after compaction, in a new session, or on CI and review events — read the file whose branch or PR matches the current work, and check it against the branch, commits, and PR.

Track the spirit of the goal, the outcome, acceptance criteria, non-goals, what must keep working, live status, active and finished delegations (with agent/session references), decisions, expansions, ruled-out approaches with evidence, remaining work, next action, branch, and PR link; reference a written plan rather than copying it. Update at real state transitions and rewrite stale entries to keep it compact.

When the goal is done (after its PR merges, when it has one) or dropped, delete its file and the scratch files it used; the PR or final report keeps the record. When work pauses, keep the file and mark it paused with its next action.

## Explore

Settle a direction that serves the spirit of the goal before building. State that spirit first, in the user's terms: who the work is for and what they will notice when it works. It is the yardstick for later choices and itself a hypothesis.

Check the goal against its current base branch (default `main`); when merged work already covers part of it, report that and re-scope to what remains. Map the callers, sibling paths, and user flows the goal touches, and name each place the evidence shows the problem recurs: cover those within the goal; one beyond it is an expansion only when it meets `AGENTS.md` → Goal completion, otherwise it goes under Not done.

When the design is open, develop candidates independently, none seeing another's design, and weigh them first by how well they serve the spirit, then by cost and risk among those that serve it. When the choice meets the critic conditions in `AGENTS.md` → Goal completion, have an independent agent try to falsify it, and your stated spirit, against the user's words before building, including whether a simpler approach, an existing repo path, or the dependency's documented APIs would meet the goal. Give that agent the alternatives you set aside and the dependency's documented options, and ask which it would build; a critic shown one design tends to confirm it. Apply the critic re-run rule in `AGENTS.md` → Goal completion when confirmed findings or a reopened direction (including resuming mid-build) materially change the direction. When an approach depends on runtime behavior that code and docs alone cannot prove — such as model behavior across providers, external services, or framework runtime semantics — flag those assumptions as unproven in the direction and any critique. Validate the thinnest live slice against its acceptance criterion before widening scope or fanning out parallel work. Before building, tell the user the spirit and the settled design in a few lines (the approach, the alternatives set aside, what the critic changed) and keep working; it informs them, it does not ask for approval. Acceptance criteria describe outcomes; a criterion that dictates the mechanism is part of the direction and faces the same challenge.

When the step-back signals in `AGENTS.md` fire, or agent evidence contradicts the recorded direction, reopen it before more investigation. A later request that changes a schema or mechanism, widens who receives something, or reuses a pattern at a new scale also reopens it, even when it reads as a small follow-up: an existing pattern shows convention, not fitness for the new use.

## Prove

Build the settled direction. Load the skills for each area before editing it. Give each agent a bounded task, the whole goal in the user's words with your stated spirit, what must keep working, and the context, evidence, and constraints that change its decisions. Investigation briefs ask what occurs and what fails, with evidence; an open request for other possible cases returns inputs nobody has observed. State `Done means:` with observable criteria and how to check them. A check of new behavior counts only if it fails without the change; for a measured number, that means a gain beyond run-to-run noise against a baseline measured under the same conditions. Mark each stated finding as reproduced (how, where) or inferred from code; for an inferred one, the first done criterion is reproducing it.

In each brief, allow expansions local to the task. Expansions that reach other areas, add layers, or change working behavior come back with evidence for you to decide.

Agents use the session model unless the user names another. A cheaper model fits only mechanical tasks with a check that fails on wrong work.

Size agents and checks to the change's risk; a small fix needs only the floor in `AGENTS.md` → Goal completion.

Sequence dependent work; parallelize independent work with clear ownership of shared files and test environments. Choose the form by how the work returns:

- **Agents** report to you within the session.
- **Workflows** script fan-out and adversarial verification when the user opted in.
- **Separate sessions** fit an independent goal with its own branch or PR. Each works in its own worktree and keeps its own goal file naming its parent session; verify its branch or PR before relying on its report.

Ask agents to return their conclusion, evidence, ruled-out approaches, expansions made or proposed, limitations, and whether their done criteria were met and checked.

## Context

Reuse an agent's conversation for related follow-up; send changed facts, new evidence, and the next goal without repeating history. When reuse is unavailable, hand off compactly from the goal file (when one exists) and current artifacts.

Give independent agents and reviewers fresh conversations with the goal, constraints, artifacts, and evidence needed to judge the work, without other agents' conclusions presented as facts (reviewer reuse follows `review-changes`). For consequential decisions, ask reviewers to derive the expected outcome from the user's words before weighing the proposed solution and its rationale.

## Judge

Before reporting done, judge whether the combined result delivers the spirit of the goal end to end, not only whether the code is correct. Run the `review-changes` skill on the combined change; it owns the reviewer brief, fixes, re-review, and when to stop. Run the smoke test after the last material change, exercising what the spirit says the user will notice. Confirm all delegated work is resolved and verify each agent's expansions and completion claims against current artifacts and behavior, including the combined outcome.

Done is the verified outcome in `AGENTS.md` → Goal completion. Follow its commit, push, and deploy workflow; when the repo uses pull requests, you are on a PR branch, or the user asks for a PR, submit through `submit-pr` (which owns the PR, CI results, and review comments) unless the user held it back. Merging stays with the user.

## Reporting

Keep progress updates to the bottom line. Report decisions, evidence, and blockers; state uncertainty precisely.
