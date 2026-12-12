---
name: skill-creator
description: Creates, reviews, improves, and tests project coding-agent skills in `.agents/skills/`. Prefer this guide over a general skill creator for repo skills, including turning a recurring task into one.
---

# Skill Creator

Help a fresh agent recognize the right task and deliver a better result with less guesswork. Use `prompt-engineer` for the wording of descriptions and instructions.

## Find the gap

Start with a real request. Who needs the result, what would they accept, and where does an agent fall short today? Look for decisions and corrections in the conversation, existing skills, and project sources. Ask only for missing facts the user can supply.

Check what already handles the request. Improve the skill that owns it in place, keeping its name and directory unless asked to rename it. For a new skill, try the request without it before drafting. Use the comparison below to identify what the agent misses or repeatedly has to reconstruct. If the baseline already works reliably at comparable cost and no requirement is missing, report that result and skip the extra instructions.

## Write for the next task

Lead a task skill with the outcome and how to recognize completion. Give the agent the constraints, sources of truth, and criteria it needs to choose a path. Include when to stop or ask if a decision needs human input. Reference and routing skills can go straight to the lookup or decision.

When turning a successful session into a skill, capture which cues changed the expert's decision and why. For a non-obvious failure, capture how to recognize it and what worked. Drop incidental tool calls and one-off details. Prescribe a sequence only where changing the order would break correctness, safety, or a required workflow. Give the concrete procedure or command when precision matters.

## Make it discoverable

Put the task and its natural triggers early in `description`. The body loads after selection. Compare nearby project and plugin descriptions. When two skills compete, check that both descriptions distinguish their tasks. Clarify each misleading description you control and point to the right neighbor. Complementary skills can work together. Add an `AGENTS.md` pointer only for required recurring work.

## Repository conventions

These apply to project-authored skills. Use a local core skill like `plan-revision` or `review-changes` for style. Imported third-party skills are exempt.

- Use `.agents/skills/<name>/SKILL.md` with only the resources it uses. No nesting, scaffolding, or packaging step.
- Parse the YAML frontmatter and check it contains just two strings. Quote values containing `: `.
  - `name` matches the directory and is 1–64 characters long. Use lowercase letters and digits, with single hyphens between words. Exclude the reserved words `anthropic` and `claude`.
  - `description` is nonempty, third person, at most 768 characters, with no XML tags. This project cap helps keep descriptions visible in clients like Claude Code that omit some when the shared listing budget fills up.
- Keep the body under 500 lines and references one level deep. Put shared decisions in `SKILL.md` and link each file in `references/` there with the condition for reading it. Split variants so an agent can load just the one it needs. Give long references a contents list or search terms to locate specific sections. Point to maintained sources instead of copying them.
- Put reusable output templates in `assets/`.
- Bundle repeated deterministic work in `scripts/` when it saves effort or prevents errors. Say whether to run or read each script, document dependencies, handle expected failures, and verify added scripts and their outputs in a safe setting. Qualify MCP tool names for the target runtime.

## Check what changed

Choose checks by what the edit can affect. For wording alone, reread the composed instructions with `prompt-engineer` and check any changed frontmatter against the conventions above. For changes to routing or behavior, use the relevant checks below. Broaden coverage for common or costly tasks and repeat uncertain comparisons. For runs with side effects, use isolated test targets or stop before the live action and report the unverified part.

**Discovery.** Try natural requests and close misses in fresh sessions without naming the skill. Stop once you can tell which skills actually load. On a miss, verify the runtime sees the edited path and description and check competing instructions before rewriting triggers. If discovery cannot see the edit, give a fresh agent only the request and candidate descriptions and report that live selection remains unverified.

**Outcome.** Compare fresh agents on the same realistic task, model, tools, and starting state. Point one at the edited skill. For the baseline, use the previous version including its resources, or no target skill for a new one. Keep the edited copy out of baseline runs. Verify the loaded versions and resource paths in the traces. Discard mixed runs. Keep any run artifacts in `.agents/scratchpad/`.

Judge results against the user's acceptance criteria. Look for missed work, regressions, unnecessary effort, and whether the agent found the right resources. Treat success that depended on a temporary clue like a recent commit as inconclusive. Rerun without that clue before relying on the result. Try a variation beyond the example that prompted the change. Check another runtime when the behavior depends on it.

Fix the cause and rerun affected checks. Remove stale or redundant advice while preserving required constraints. Low usage alone is no reason to cut guidance. When judging redundancy from runs, require consistent results without the instruction on tasks that reach its condition.

A skill is ready when the affected checks show the intended change and preserve working behavior. Report what improved, what stayed the same, and what you could not verify.
