---
name: plan-builder
description: Creates a blueprint or executable plan before implementation. Use for a new plan, architecture proposal, feature design, fix or refactor plan, or design tradeoff. To review or revise an existing plan, use plan-revision.
---

# Plan Builder

Deliver a plan grounded in the user's goal and the evidence an executor needs to act. Stop at the plan.

## Investigate

State who the work serves and what they will notice when it works. Test that reading against the request, scope, and constraints. Check the base branch (`main` unless specified), state what already meets the goal, and plan the rest.

Trace affected paths, owners, callers, contracts, and what can be reused. Use code, tests, docs, and runtime evidence as needed. Label assumptions and material claims you could not verify. Ask only for decisions that block direction, with options and a recommendation.

## Decide

Recommend a direction that addresses the cause, fits ownership boundaries, and preserves working paths. For a real design choice, compare two or three distinct approaches by how well they meet the goal, then by cost and risk. Give the evidence and tradeoffs behind consequential decisions. Cover confirmed recurrences within scope and handle expansions per `AGENTS.md` → Goal completion.

## Review

Run and repeat independent critique under the conditions in `AGENTS.md` → Goal completion. Brief reviewers per `review-changes` → Review and give them the plan and its verified starting state as the review scope. Where a dependency shapes the design, give the critic its documented options and ask which it would build. Add reviewers for risks that need separate expertise.

## Write the Plan

Match the requested depth. Otherwise use a blueprint while the user is exploring or a decision only they can make blocks direction. Use an executable plan for a settled direction. Choose a format that fits the work.

- **Blueprint** covers the outcome, recommended direction, and what would settle any open design choice. Cite implementation evidence when it informs a decision. Keep the proposal at the design level.
- **Executable plan** gives the executor the verified starting point, settled decisions, relevant contracts and dependencies, and enough evidence to act. Where relevant, explain how the change handles failures, partial completion, migration, and rollout while preserving existing behavior. Give each requirement an observable acceptance criterion and a proportionate check, or identify its blocker. Separate evidence and suggested starting points from requirements. Require specific edits, mechanisms, or order only when the user asks or correctness, safety, or a dependency requires it.

At either depth, state scope limits and what must keep working. Include a text wireframe for a new screen or open layout without an existing UI pattern.

## Quality Checklist

- [ ] The reader can see which user outcome the direction serves and why it fits the verified state.
- [ ] An executable plan makes each promised outcome verifiable and shows which choices the executor owns.
