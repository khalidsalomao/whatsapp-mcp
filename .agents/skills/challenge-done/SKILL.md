---
name: challenge-done
description: Challenges work already reported done so the user can decide whether to accept it. Use for "/challenge-done", a pasted done checklist (spirit of the goal, hacky architecture, overcorrection), or a question about whether finished work is really done. Tests the outcome, fixes confirmed gaps and answers four questions with a verdict first. Use only after a completion claim.
---

# Challenge Done

Try to disprove the claim that the work is done, even when checks and earlier reviews passed. Judge the outcome against the user's original goal and `AGENTS.md` → Goal completion.

Challenge the work this session last reported done, across the whole branch or PR and relevant local changes, unless the user sets another scope. For another session's work, send it this challenge if reachable and check its answer against the evidence. Otherwise assess the available artifacts and identify any missing context.

## Four questions

1. **What is missing to reach the spirit of the goal and consider the work done?** Can the user achieve the intended outcome end to end? Look for a literal reading, an unverified premise, a proxy for success or a detour that displaced the goal.
2. **Are the architectural decisions sound?** Any hacky architecture? Does YAGNI hold for the design itself? Would a simpler approach or an existing path meet the need? Does the implementation fit the intent and project conventions in `AGENTS.md`, the relevant skills and neighboring code? Which decisions remain open?
3. **How well does the work hold up?** Any overengineering, gaps, regressions or weaknesses? Did accumulated fixes overcorrect or guard against unevidenced cases? What can be simplified or cleaned up? How is the UI/UX? What did validation and the final smoke test establish? Are docs, skills and instructions current?
4. **Which follow-ups matter?** Identify remaining product needs such as capability gaps, inconsistencies, UX problems or bugs. Skip routine chores.

## Independent challenge

Reconstruct the result from the session, goal file, commits and PR threads. Trace each fix prompted by a reviewer, bot or CI to its finding and evidence. Examine their combined effect on the goal and on working behavior.

Check what was actually verified on the final state. If you can safely exercise the changed behavior and no smoke test covers that state, run one before briefing reviewers.

Get a fresh independent assessment, scaling the review to the risks. Include a critic for decisions that meet the criteria in `AGENTS.md` → Goal completion. Give every reviewer the four questions and the following context, including on subsequent passes.

- Every user message that shaped the request, verbatim. Ask them to derive success from those words before weighing the session's rationale.
- Significant decisions as open questions, with evidence for and against and alternatives set aside. Include the approach, premise, acceptance criteria, inferred exclusions and readings of ambiguous requests. Respect exclusions the user actually set.
- Each fix, the finding it addresses and the evidence, including fixes made during this challenge. Starting with the second round of fixes, include the diff before the first fix alongside the current diff so reviewers can spot fixes that became redundant.
- Checks and smoke tests on the final state, their results and gaps, and screenshots of key UI states when applicable.

## Resolve and verify

Validate each finding against the goal and current work. Apply `AGENTS.md` → Reviews and Findings and the evidence rules and exceptions in Goal completion. Reject unsupported restrictions with reasons and assess any underlying defect separately. Reopen a mistaken direction before patching.

Fix confirmed issues within scope at their cause. Check trivial post-review corrections directly. For substantive fixes, rerun affected checks, repeat applicable final smoke tests and obtain targeted independent review in fresh context. Check that the fixes together solve the problem without introducing excess.

Follow the project’s shipping policy for fixes. Update an open PR through `submit-pr` when authorized. Whenever the work changes, including during submission, revisit the conclusions and evidence affected by that change. Keep valid evidence. Finish when the final outcome is demonstrated and independent review is clean. If blocked, finish unblocked work and say what still prevents acceptance.

## Report

Lead with a one-line verdict saying whether the user can accept the work and what still stands in the way. Answer the four questions in order, covering each item explicitly, with evidence or a reason it does not apply.

Include fixes and removals, checks and their limits, and a recommendation for each open decision. Explain any missing smoke test. Distinguish declined findings from outstanding work and explain each rejection.

## Quality Checklist

- [ ] Independent reviewers got the original request, open decisions, accumulated fixes and evidence for the version they assessed.
- [ ] The verdict and all four answers reflect the final state, including any unresolved risks or gaps.
