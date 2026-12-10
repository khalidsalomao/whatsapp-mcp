---
name: plan-builder
description: Investigate, decide, and write a plan before code, as a high-level blueprint or an executable implementation plan. Use when asked, in any wording, for a plan, blueprint, high-level plan, architecture, feature design, issue-remediation or refactor plan, or design tradeoff. Do not use to revise an existing plan; use `plan-revision`.
---

# Plan Builder

Write a plan that serves the spirit of the goal at the depth its reader needs, so whoever acts on it does not repeat the investigation. The deliverable is the plan; do not implement it.

## Investigate

State the spirit of the goal in the user's terms: who the work is for and what they will notice when it works. Treat it as a hypothesis. Confirm scope, non-goals, and constraints. Check the goal against its base branch (default `main`); note what merged work already covers, and plan the rest.

Trace current behavior through code, tests, docs, and runtime evidence: owners, callers, sibling paths that share the concept, contracts, conventions, and what to reuse. Mark unsupported claims and non-blocking assumptions. Ask only questions that change the direction, with options and a recommendation.

## Decide

When a real design choice exists, compare 2-3 materially distinct approaches: first by how well each serves the spirit, then by correctness, blast radius, reuse, maintainability, testability, and risk among those that do. Otherwise state the obvious approach. Recommend the change that meets the goal at its cause, fits existing boundaries, keeps working paths working, and stays consistent where callers or users meet the paths it extends; rearchitect only when a boundary causes the problem. Cover each place within the goal where the evidence shows the problem recurs; list those beyond it as expansions or Not done per `AGENTS.md` → Goal completion.

## Review

When the plan meets the critic conditions in `AGENTS.md` → Goal completion, have an independent critic try to falsify it, and re-run the critic per that section. When the design rests on a dependency, give the critic the dependency's documented options and ask which approach it would build. Add capability reviewers (UI/UX, callers, security) when the plan's risk calls for them. Brief each as `review-changes` → Review directs, with the plan and its verified current state in place of a diff.

## Write the Plan

Write at the depth the user asks for. Otherwise, write a blueprint while the user is still exploring or the direction turns on a choice only they can make, and an executable plan in every other case. Use no fixed template.

- **Blueprint** (high-level, no premature detail): in plain language, the outcome and the approach; for a real design choice, the options with their trade-offs and what decides between them. No files, APIs, or implementation steps.
- **Executable plan:** requirements and where each is met; current state, ownership boundaries, and reuse; architecture, data flow, state transitions, failure behavior, auth, privacy, security, migration, or rollout where relevant; ordered steps naming affected files, APIs, or data, with expected behavior and dependencies; risk-based tests and checks.

Both include a text wireframe when a new screen or open layout does not extend an existing UI pattern. Both state non-goals and end with the recommendation, why it wins, each significant decision's risk with its evidence, what must keep working, and blocking questions only.

## Quality Checklist

- [ ] Opens from the spirit of the goal and verified current state on the base branch.
- [ ] Depth fits the request: a blueprint carries no implementation detail; an executable plan maps every requirement to a step and a check, or to a blocker.
- [ ] Recommends one approach; alternatives only for a real design choice, critique only under the critic conditions.
- [ ] Every step, guard, and test traces to the goal or named evidence; nothing handles states the design cannot reach.
