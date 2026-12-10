---
name: plan-revision
description: Audit, challenge, and improve an existing plan or blueprint before execution. Use for "review plan", "revise plan", "audit plan", "improve plan", "critique plan", `/plan-revision`, or pre-implementation plan review. Do not author a new plan; use `plan-builder`. Do not review implemented code; use `review-changes`.
---

# Plan Revision

Leave the plan correct and ready for its reader: serving the spirit of the goal, grounded in current code. Keep what works and change what is wrong, missing, or extra. Confirming the plan unchanged is a valid outcome; replace its approach only when it is wrong, not when it differs from what you would write.

## Verify

State the spirit of the goal in the user's terms. Check the plan's reading of it, scope, and non-goals; its claims, assumptions, and named code against code, tests, docs, and runtime evidence; and the callers and user flows it affects. Check the goal against its base branch (default `main`) and drop steps merged work already covers. Label non-blocking assumptions; ask only when the answer changes the direction.

## Challenge

Judge the approach first, as `plan-builder` → Decide weighs approaches. Then audit against `AGENTS.md` → Reviews and Findings for:

- **Wrong:** a misread goal, a depth that misfits its request (depths per `plan-builder` → Write the Plan), unsupported findings, or stale state.
- **Missing:** requirements the plan does not cover; reuse; places within the goal where the evidence shows the problem recurs; in an executable plan, failure, migration, or rollout on changed paths, high-impact checks, and steps too vague to act on without reinvestigation.
- **Extra:** steps, layers, guards, or tests neither the goal nor named evidence needs, and premature detail in a blueprint.

## Review

Review as `plan-builder` → Review directs, with the original plan and each revision as open questions. When the revised plan meets the critic conditions, skip the critic only when the plan carries a `plan-builder` critique that still covers the revised approach, boundaries, and critic-triggering choices.

## Output

1. Material findings and the approach decision.
2. The complete revised plan at its own depth, unless that misfits its request or the user asks for another depth or form (revised sections, a diff, or an in-place edit). Remove stale or contradicted content; add nothing the task does not need.
3. Blocking questions, only if any.

## Quality Checklist

- [ ] Findings, the reading of the goal, and the approach are verified against current code and the base branch.
- [ ] The revised plan is at the depth its request or the user calls for, preserves ownership, and traces every step, guard, and test to the goal or named evidence.
- [ ] Critique was sought only under the critic conditions.
