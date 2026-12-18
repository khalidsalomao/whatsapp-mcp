---
name: submit-pr
description: Creates, updates, or watches a GitHub pull request and resolves review comments, failing checks, and merge conflicts. Use on `/submit-pr`, when asked to submit, open, create, update, or watch a PR or address its comments, checks, or conflicts, or on PR events. For findings only, use `review-changes` for implemented work or `plan-revision` for a plan.
---

# Submit Pull Request

Deliver one pull request per goal unless asked otherwise, and handle its checks and reviews. Preserve unrelated work in the index and working tree, even in files you commit. Isolate any checks that could rewrite unrelated edits. Exclude likely secrets. Ask about ownership only when it is genuinely ambiguous.

Never force-push or skip hooks. Do not rebase, reset, restore, amend commits, merge the PR, or switch branches away from uncommitted work unless asked.

## 1. Inspect

Identify the current branch, working-tree changes, associated open PR and matching goal file in `.agents/scratchpad/`. If the checkout does not match the PR, stop and report the mismatch before making changes.

- **Watch, PR comments/checks/conflicts, or PR event:** stop and report if no open PR exists. Otherwise go to step 5.
- **Submit or update:** inspect staged and unstaged diffs. Choose `<base>` without `origin/` from the user request, open PR, goal file or branch merge-base config, in that order. Otherwise use `main`. Fetch `origin <base>` when missing or stale, and inspect `origin/<base>..HEAD` commits and the `origin/<base>...HEAD` diff. With an open PR and nothing in scope to commit, push, or update on its title or body, go to step 5. With no open PR and no in-scope working-tree changes or `origin/<base>...HEAD` diff, stop and report.

## 2. Prepare the branch

On `main`, `<base>` or detached `HEAD`, create a descriptive branch from the current `HEAD` following applicable naming conventions, without pulling or switching branches first. Otherwise keep the current branch.

## 3. Verify and commit

1. Before the first push of this work, finish `review-changes` on the in-scope changes unless it already ran on the current state.
2. Run the verification commands in `AGENTS.md` and proportional tests unless already passing on the current tree. Reinspect the diff if formatting changed files. Fix failures caused by the change and disclose unrelated or environment failures in the PR.
3. Create cohesive conventional commits. Describe what changed, the outcome and any risks in plain language. Verify that each commit includes only intended changes. If a hook rejects a commit, fix the cause and retry.

## 4. Push and publish

Confirm all `origin/<base>..HEAD` commits and the full `origin/<base>...HEAD` diff form one cohesive change with only intentional formatted or generated edits.

Push with `git push -u origin HEAD`. Use a conventional-commit title covering the complete PR, and write a clear PR body (honoring `.github/PULL_REQUEST_TEMPLATE.md` when present) covering what changed and why, exact verification commands run and their results, visual or smoke-test evidence when observable behavior changed, and any caveats or follow-ups.

- **New PR:** `gh pr create --base <base> --title <title> --body-file <path>`.
- **Open PR:** update with `gh pr edit` (`--title` / `--body-file`) when scope, evidence, or verification changed, or when asked.

## 5. Watch and address feedback

Use the existing PR monitor if it watches this PR. Otherwise watch it yourself. Follow the latest commit's configured checks (`gh pr checks --watch`) and review bots, handling feedback as it arrives. Resolve conflicts that block checks.

A bot that reports outside the checks may finish or skip a push without posting. After about 10 minutes without a result, stop waiting for that bot and report it as pending. Always wait for the checks to finish.

Handle review comments, failing checks, and merge conflicts in batches (`<base>` is the PR's base branch). Any edits made while verifying a push start a new batch under the same rules, even if GitHub is green.

- **Conflicts:** fetch `origin <base>`, merge `origin/<base>` in, resolve conflicts, run project verification, and complete the merge commit before staging separate fix commits.
- **Triage:** Validate each finding and failing check against the current work and `AGENTS.md` → Reviews and Findings. Judge scope against the goal, justified expansions and regressions introduced by the PR. Investigate upstream causes before adding or tightening defensive checks, following the evidence rules and exceptions in Goal completion. Decline unrelated issues and revisit declined findings only with new evidence.
- **Fix and push:** if a finding invalidates the approach or the reading of the goal, reopen the direction before patching per `AGENTS.md` → Goal completion. Fix confirmed material issues at the cause. For fixes or conflict merges, run steps 3.2–3.3 and repeat invalidated smoke tests and any required checks PR reviews miss (`prompt-engineer` for instruction edits, doc fact-checks). Publish the fixes in one push per batch using step 4.
- **Verify the result:** apply `review-changes` → Fix to each correction before reporting ready. Count independent PR reviews where they covered the revised diff with the required context. Request targeted review only for gaps.
- **Threads:** reply on every thread with what changed or why it is declined, with evidence, and resolve addressed threads.

## 6. Close out

Return the PR URL and outcome.

If publication is blocked, preserve local work and respect access controls and branch protections. Complete any remaining independent, authorized work and report the exact blocker.

Done means the intended changes are published in a coherent PR with a current description and supporting evidence, required checks pass on the latest commit, reviews are complete and feedback is addressed. If anything is pending, report it and do not call the PR ready.
