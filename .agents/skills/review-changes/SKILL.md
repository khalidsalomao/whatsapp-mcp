---
name: review-changes
description: Reviews implemented changes against their goal, including findings-only reviews of PRs and local changes. Checks for gaps, regressions, excess, duplication, and inefficiency. Use when asked to review or simplify changes, "/review-changes", or after completing a feature or fix. Do not use to review a plan before code exists; use `plan-revision`. To challenge work already reported done, use `challenge-done`.
---

# Review Changes

Judge the whole change against the user’s goal and `AGENTS.md` → Reviews and Findings. Leave it correct, complete and as simple as the goal allows.

## Scope

Review the branch diff against its merge base plus uncommitted work, unless the user names another scope. Establish the goal, non-goals, intended behavior, and significant decisions with their evidence from the request, commits, conversation, and goal file, and trace affected callers, contracts, data and newly reachable code.

For findings-only requests, validate and report material findings or confirm none. Leave files and PRs untouched.

## Review

Check the direction, then look for what is wrong, missing or unnecessary.

- **Direction.** Does the approach serve the goal and fit the architecture without hacks, misplaced ownership or overcorrection? Which decisions remain open? Exercise observable behavior as a user would. Check flow, copy, output, layout, errors and empty states using screenshots for UI or realistic CLI, API or MCP requests as appropriate.
- **Defects.** Check for wrong behavior and regressions, including those introduced by fixes. In instructions, look for misplaced triggers, dropped conditions and contradictions.
- **Gaps.** Check for recoverable failures under the project's external-boundary and Goal completion rules, missed occurrences within scope and outcomes verified only through mocks, proxies or narrower paths than users take.
- **Excess.** Look for changes broader than the problem, speculative abstractions or safeguards, duplication, redundant state or logic, and avoidable computation, I/O or resource consumption. Check for N+1 queries even in sequential code, and for unbounded fan-out to databases or APIs even when every call is necessary. Question plausible-looking additions that contribute little to correctness, usability, clarity or maintainability.

Scale reviewers to risk. Use one for a small, contained change. For larger changes, give independent reviewers distinct focuses and freedom to follow evidence beyond them. Include a critic to challenge the diff when the change meets the critic conditions in `AGENTS.md` → Goal completion.

Give reviewers the user's original request, the affected surface, relevant constraints and evidence, including what verification actually covered.

Present significant decisions and your interpretation of the goal as open questions, with supporting and contrary evidence and alternatives considered. Distinguish explicit user constraints from inferred ones. Encourage reviewers to challenge assumptions and propose simpler approaches when warranted.

When the diff changes model-visible instructions, review that text with `prompt-engineer` in its composed context. Check technical claims and diagrams in new or updated docs and specs against the code.

## Fix

The review is complete when no confirmed material findings remain and each fix resolves its finding without introducing new problems or unnecessary complexity.

- **Validate** each finding once every reviewer finishes, against the current code, callers, contracts, and runtime behavior. Decline each finding that is unconfirmed or not material, with a reason.
- **Reopen** the direction per `AGENTS.md` → Keep the direction, before any patch, when a confirmed finding shows the approach or the reading of the goal is wrong.
- **Fix** other confirmed material findings at the cause. Remove the offending change when that is the simplest fix. Verify each fix and rerun invalidated checks and smoke tests. Check whether it goes beyond the finding or restricts valid behavior, even when tests pass.
- **Re-review.** Obtain targeted independent review of any effects the previous review no longer covers. Include a critic when those effects meet the critic conditions in `AGENTS.md` → Goal completion.
- **Step back** per `AGENTS.md` → Keep the direction before patching again when a pass still hits structural bugs or patches your earlier fixes.

Use a fresh reviewer for independent judgment. Reuse the original reviewer only to confirm a localized correction with no broader effects.

Give re-reviewers the original review brief and link each fix to its finding and evidence. From the second round onward, include the diff before the first fix alongside the current diff. Assess whether the fixes, individually and together, resolve the findings without overcorrection or redundancy.

## Report

State your verdict. Summarize material findings, fixes, declined findings with reasons, and verification coverage, including smoke tests where applicable. Surface unresolved risks, open decisions with recommendations, and worthwhile follow-ups.
