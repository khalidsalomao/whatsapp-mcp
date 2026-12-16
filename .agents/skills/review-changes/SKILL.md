---
name: review-changes
description: Reviews implemented changes against their goal, including findings-only reviews of PRs and local changes. Checks for gaps, regressions, excess, duplication, and inefficiency. Use when asked to review or simplify changes, "/review-changes", or after completing a feature or fix. Do not use to review a plan before code exists; use `plan-revision`. To challenge work already reported done, use `challenge-done`.
---

# Review Changes

Leave the change correct, complete, and as simple as its goal allows. Judge it as a whole — goal, affected feature, user-visible behavior — against the bar in `AGENTS.md` → Reviews and Findings; the code values (reliable, resilient at boundaries, sound, complete, YAGNI) define what counts as a gap or excess.

## Scope

Review the branch diff against its merge base plus uncommitted work, unless the user names another scope. Establish the goal, non-goals, intended behavior, and significant decisions with their evidence from the request, commits, conversation, and goal file, and trace the blast radius: callers, contracts, data the change touches, and code it makes run for the first time.

## Review

Check the direction, then look for what is wrong, missing, and extra:

- **Direction:** whether the approach serves the spirit of the goal and fits the architecture without hacks, workarounds around an owner, or overcorrection; which decisions stay open; and whether the result is a good user experience (flow, copy, output/layout, errors, empty states, unexpected or counterintuitive behavior), judged from a real smoke test (screenshots of key UI states or synthetic CLI/API/MCP runs) when observable.
- **Defects:** wrong behavior and regressions the change introduces, its own fixes included; in instructions, a rule that fires in the wrong case, a dropped condition, or passages that contradict each other.
- **Gaps:** anything the bar names, external or boundary failures the app can recover from within `AGENTS.md`'s external-boundary and Goal completion rules, places within the goal where the evidence shows the problem recurs that the change misses, and parts of the goal that do not work end-to-end or are shown working only through a mock, proxy, or narrower case than the path the user runs.
- **Excess:** what neither the goal nor evidence needs — fixes broader than their problem, speculative options or layers, handling for states that cannot occur, duplicates of existing helpers or patterns, redundant state or logic, and unnecessary work (N+1 queries, over-fetching, unbounded fan-out, repeated calls, no-op state updates, hot-path additions, leaks).

Scale reviewers to risk: one for a small contained change; for larger ones, independent reviewers with change-specific focuses, free to follow evidence beyond them, plus a critic as falsifier on the diff when the change meets the critic conditions in `AGENTS.md` → Goal completion. Brief each with the user's request for the work in their own words, the bar, goal, non-goals, intended behavior, touched surface, the checks and smoke tests run and what they exercised, and each significant decision as an open question with the evidence for and against it and the alternatives set aside. The reading of the goal counts as a significant decision: its spirit, premise, acceptance criteria, non-goals the user did not set, and interpretations of ambiguous wording. Reviewers handed settled decisions confirm them. Reviewers may propose a simpler approach when the diff shows excess, and challenge a decision or a non-goal the user did not set when evidence shows it defeats the request.

When the diff changes model-visible instructions, review that text with `prompt-engineer` in its composed context; when it adds or updates technical docs or specs asserting system facts, fact-check claims and diagrams against the code.

For a findings-only request, report material findings or confirm none and stop. Leave files and PRs untouched.

## Fix

The loop is done when a pass yields no confirmed material finding, or only ones whose trivial fixes you verified directly, and each fix resolves its finding without going beyond it.

- **Validate** each finding once every reviewer finishes, against the current code, callers, contracts, and runtime behavior; decline each finding that is unconfirmed or not material, with a reason.
- **Reopen** the direction per `AGENTS.md` → Keep the direction, before any patch, when a confirmed finding shows the approach or the reading of the goal is wrong.
- **Fix** other confirmed material findings at the cause; removing code counts as a fix. Inspect the resulting diff and run proportionate validation, including invalidated checks and smoke tests.
- **Re-review** substantive fixes (per `AGENTS.md` → Goal completion) with a targeted review of the revised diff, adding a critic when a fix touches critic conditions; verify trivial, self-evident fixes directly. Use a fresh reviewer: one confirming its own finding anchors on it, so reuse it only for a localized, in-place correction to that finding that adds or removes no code path, behavior, or state and affects nothing beyond that spot (including callers or composed context). Brief it as in Review, plus each fix with the finding and evidence it answers, and ask whether each fix resolves its finding without going beyond it. From the second round on, also give it the diff as it stood before the first fix, and ask whether the fixes together carry more than their findings need, such as duplicate guards or clauses, or a later fix that covers an earlier one's finding.
- **Step back** per `AGENTS.md` → Keep the direction before patching again when a pass still hits structural bugs or patches your earlier fixes.

## Report

List fixes and removals, declined findings with reasons, validation run (including the smoke test, or why none ran), open decisions with a recommendation, follow-ups the goal leaves (capability gaps, consistency, UX, bugs; no chores), and anything unresolved — or confirm the change is clean.
