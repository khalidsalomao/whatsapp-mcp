---
name: submit-pr
description: Creates, updates, or watches a GitHub pull request and resolves review comments, failing checks, and merge conflicts. Use on `/submit-pr`, when asked to submit, open, create, update, or watch a PR or address its comments, checks, or conflicts, or on PR events. For findings only, use `review-changes` for implemented work or `plan-revision` for a plan.
---

# Submit Pull Request

Deliver one pull request per goal unless asked otherwise, and handle its checks and reviews. Exclude unrelated files and likely secrets; ask only when a change's ownership is genuinely ambiguous. Never force-push or skip hooks. Do not rebase, reset, restore, amend commits, merge the PR, or switch branches away from uncommitted work unless asked.

## 1. Inspect

Run in parallel: `git status --short --branch`, `gh pr view` for an open PR (on the current branch or recorded in the goal file), and any matching `.agents/scratchpad/` goal file. If an open PR's branch is not the current branch, stop and report before merging, editing, committing, or pushing.

- **Watch, PR comments/checks/conflicts, or PR event:** stop and report if no open PR exists; otherwise go to step 5.
- **Submit or update:** inspect staged/unstaged diffs and recent commit subjects. Set `<base>` (branch name without `origin/`) from the user request, else the open PR, goal file, or branch merge-base config, else `main`; fetch `origin <base>` when missing or stale, and inspect `origin/<base>..HEAD` commits and the `origin/<base>...HEAD` diff. With an open PR and nothing in scope to commit, push, or update on its title or body, go to step 5. With no open PR and no in-scope working-tree changes or `origin/<base>...HEAD` diff, stop and report.

## 2. Prepare the branch

On `main`, `<base>`, or detached `HEAD`, create a lowercase `<prefix>/<slug>` branch (`feat/`, `fix/`, `refactor/`, `docs/`, `test/`, or `chore/`) from `HEAD` without pulling or switching branches first. Otherwise keep the current branch.

## 3. Verify and commit

1. Before the first push of this work, finish `review-changes` on the in-scope changes unless it already ran on the current state.
2. Run the required verification commands and proportional tests in `AGENTS.md` unless already passing on the current tree; reinspect the diff if formatting changed files. Fix caused failures; disclose unrelated or environment failures in the PR verification section.
3. Commit uncommitted in-scope files as conventional commits — one per expansion (`AGENTS.md` → Goal completion), the rest together — staging each group right before its commit. Match recent outcome-focused commit style via heredoc; if a commit hook rejects a commit, fix the cause and create a new commit.

## 4. Push and publish

Confirm all `origin/<base>..HEAD` commits and the full `origin/<base>...HEAD` diff form one cohesive change with only intentional formatted or generated edits.

Push with `git push -u origin HEAD`. Use a conventional-commit title covering the complete PR, and write a clear PR body (honoring `.github/PULL_REQUEST_TEMPLATE.md` when present) covering what changed and why, exact verification commands run and their results, visual or smoke-test evidence when observable behavior changed, and any caveats or follow-ups:

- **New PR:** `gh pr create --base <base> --title <title> --body-file <path>`.
- **Open PR:** update with `gh pr edit` (`--title` / `--body-file`) when scope, evidence, or verification changed, or when asked.

## 5. Watch and address feedback

When this repo has configured CI checks or review bots, follow CI and reviews through existing PR monitoring when active, or watch the PR yourself — handling each round below as it lands — until nothing you wait on is still due: the head commit's checks (`gh pr checks --watch`; they do not start while the PR has merge conflicts) and configured review bots' work on that commit. A review bot that reports outside checks may finish or skip a push without posting; give it about 10 minutes before reporting it as pending. Then report what remains until the PR is ready.

Handle review comments, failing checks, and merge conflicts in batches (`<base>` is the PR's base branch). Any edits made while verifying a push start a new batch under the same rules, even if GitHub is green.

- **Conflicts:** fetch `origin <base>`, merge `origin/<base>` in, resolve conflicts, run `AGENTS.md` verification commands, and complete the merge commit before staging separate fix commits.
- **Triage:** validate every thread and failing check against current code and `AGENTS.md` → Reviews and Findings. Decline issues on unaffected paths (PR-caused regressions stay in scope); do not reopen declined findings without new evidence. Adding or tightening validation needs the evidence in `AGENTS.md` → Goal completion; check first for an upstream cause (contract, default, or prompt text).
- **Fix and push:** if a finding invalidates the approach or the reading of the goal, reopen the direction before patching per `AGENTS.md` → Goal completion. Fix confirmed material issues at the cause. For fixes or conflict merges, run steps 3.2–3.3 and repeat invalidated smoke tests and any required checks PR reviews miss (`prompt-engineer` for substantive instruction edits, doc fact-checks). Publish the fixes in one push per batch using step 4.
- **Verify the result:** verify trivial fixes directly. For substantive changes, apply `review-changes` → Fix before reporting ready. Count independent PR reviews where they covered the revised diff with the required context. Request targeted review only for gaps.
- **Threads:** reply on every thread with what changed or why it is declined, with evidence, and resolve addressed threads.

## 6. Close out

Return the PR URL and outcome. If GitHub auth, permissions, or branch protection blocks a push or PR command, stop, report the exact blocker, and leave the local branch and commits intact.

## Quality Checklist

- [ ] `origin/<base>...HEAD` is cohesive and verified, leaving unrelated local work untouched.
- [ ] One open PR covers the goal, with a conventional-commit title and accurate body, evidence, and verification disclosures matching the full diff and commands run.
- [ ] Configured checks and review threads on the head commit are monitored or resolved, and the PR URL is returned.
