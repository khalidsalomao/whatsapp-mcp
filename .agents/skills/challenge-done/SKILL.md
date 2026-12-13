---
name: challenge-done
description: Challenges work a session reported done, before the user accepts it. Finds where it falls short of the spirit of the goal, reviews architecture and work, fixes confirmed gaps, and answers the done checklist verdict-first. Use for "/challenge-done", when the user pastes the done checklist (spirit of the goal, hacky architecture, overcorrection), or asks whether finished work is really done. Do not use inside the implementation loop; use `review-changes`.
---

# Challenge Done

The work was reported done; try to prove it is not, fix what holds up, and answer the checklist so the user can accept the work or decide what remains. `AGENTS.md` → Goal completion defines done.

## Challenge

Challenge the work this session last reported done, across its whole branch or PR, unless the user names another scope. When the work belongs to another session, send it this challenge and check its answer against the checklist before relaying it.

From the session's record, its goal file, commits, and the PR's review threads, gather which checks and smoke tests ran on the final state, what was decided and why, which changes answered reviewer, bot, or CI findings (each with its finding and the evidence that the case it handles occurs), and what remains. When the change is observable and no smoke test covers the final state, run one before briefing reviewers.

Run `review-changes` on the work; it owns reviewer sizing, fixes, re-review, and when to stop. Brief every reviewer it runs, re-reviews included, with:

- the checklist below;
- every user message that shaped the request, verbatim, asking reviewers to infer what success looks like for the user before weighing the session's rationale;
- the review-driven changes, adding those this run makes;
- the checks and smoke tests run on the final state and what they showed (with screenshots of key UI states when UI applies);
- each significant decision the session made, as an open question with the evidence for and against it and the alternatives set aside. The approach counts, and so does the session's reading of the goal: its premise, acceptance criteria, non-goals it set, and interpretations of ambiguous wording. Reviewers handed settled decisions confirm them.

When validating findings, a guard a finding proposes needs the evidence `AGENTS.md` → Goal completion requires, exemptions included; without it, it goes under Not done. When the work drifted, reopen the direction per `AGENTS.md` → Keep the direction before patching. When the work has an open PR, update it through `submit-pr`. If the PR changed during submission, recheck only the conclusions affected by those changes before giving the final verdict.

Checklist:

1. **What is missing to reach the spirit of the goal and consider done?** Reread the request as its user would: does the result deliver that outcome end to end, or did the work drift through a literal reading, an unverified premise, a proxy criterion, or a detour justified along the way?
2. **Architectural decisions.** Hacky architecture? YAGNI, down to the design itself: would a simpler approach or an existing path have met the request? Implementation aligned with the spirit of the goal? Project conventions followed or disregarded (`AGENTS.md`, the skills that own the touched areas, neighboring code)? Open decisions (bottom lines)?
3. **The work.** Overengineering? Overcorrection: review-driven fixes beyond their problem, or guards for a case with no evidence it occurs? Gaps? Regressions? Simplify? Cleanup? Poor UI/UX or usability? Smoke test on the final state when observable? Documentation up to date, including skills and instructions?
4. **Follow-ups.** Product work the goal leaves: capability gaps, consistency, UX, bugs. YAGNI, no chores.

## Report

This report replaces `review-changes` → Report. Lead with a one-line verdict: done, or what still stands between the work and done. Answer the four questions in order, every item explicitly ("none" when nothing applies), with evidence, placing under them everything `review-changes` → Report lists, plus Not done (unevidenced cases) when any.

## Quality Checklist

- [ ] Every reviewer, re-reviews included, got every shaping user message, the decisions as open questions, the review-driven changes with their evidence, and the checks run on the final state.
- [ ] Every checklist item has an explicit answer backed by evidence or a stated reason.
