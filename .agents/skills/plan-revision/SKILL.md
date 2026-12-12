---
name: plan-revision
description: Audits and improves an existing plan or blueprint before execution. Use for plan review, revision, audit, critique, or /plan-revision. Use plan-builder for a new plan and review-changes for implemented work.
---

# Plan Revision

Keep a sound plan intact. Change its direction only when evidence shows it fails the goal or a constraint.

## Verify

Verify the plan's goal, scope, claims, assumptions, and affected paths against the request and current evidence. Label assumptions and unverified claims per `plan-builder` → Investigate. Check the base branch (`main` unless specified) and remove work already merged.

## Challenge

Judge the direction using `plan-builder` → Decide. Keep the plan's depth unless it conflicts with the request. Apply the corresponding Write the Plan criteria. Per `AGENTS.md` → Reviews and Findings, report only material errors, gaps, or excess. Check whether missing evidence, decisions, dependencies, or acceptance criteria prevent the reader from acting or verifying the outcome. Flag prescribed implementation choices that lack a reason under the plan's depth criteria.

## Review

Apply `plan-builder` → Review to the original plan and material revisions. Reuse an existing `plan-builder` critique only while it covers the current approach, boundaries, and every current choice that meets the critic conditions.

## Output

Lead with material findings and the verdict on direction. Return the complete plan at the appropriate depth when you revise it, unless the user requests a different form. Include questions only when the answer blocks direction.

## Quality Checklist

- [ ] Each finding has evidence and a consequence for the outcome or handoff.
- [ ] The plan is ready at the requested depth, or the remaining blocker is clear.
