---
name: writing-tests
description: Creates, edits, and reviews pragmatic risk-based tests. Use for regression coverage, adding or updating tests, fixing failing tests, or reviewing test impact, relevance, consistency, brittleness, and flakiness. Prioritizes a few durable tests for costly failures.
---

# Writing Tests

Use risk-based testing. Prefer a few high-impact, durable tests protecting critical behavior over exhaustive coverage.

## Workflow

1. Inspect the runtime path, public contract, callers, existing tests, and nearby conventions before proposing coverage.
2. Name the failure mode and consequence. Prioritize by impact, likelihood, and detection gap: auth or tenant bypass, data corruption, financial error, destructive side effects, unsafe input, failed recovery, and broken core workflows.
3. Decide whether types, lint, or existing tests already protect it. Do not add a test without a distinct confidence gain.
4. Test at the narrowest stable owned boundary that exposes the risk:
   - pure function or domain module for deterministic logic
   - component or hook boundary for UI state transitions, effects, races, and user interaction
   - handler, route, CLI command, MCP tool, or data-access boundary for authorization, validation, orchestration, and side effects
5. Add only missing cases. Cover an unprotected critical happy path, then the highest-risk boundary, denial, failure, retry, or race behavior. Reproduce regressions before fixing when practical.

Stay within the repo's existing test runner and suite unless the user explicitly requests a new test layer.

## Test Design

- Assert observable results, state transitions, persisted arguments, and prohibited side effects rather than internal state or incidental call order.
- Mock infrastructure boundaries: database or network clients, clocks, and external adapters. Do not mock the business logic under test or reproduce it in fixtures.
- Cover adversarial input for security-sensitive boundaries and caller identity isolation for authorization or caching paths.
- Exercise partial failure, rollback, and idempotency when the runtime can encounter them, and races that can corrupt data, duplicate side effects, or bypass access controls.
- Tie each test or compact case group to one failure mode. Prefer semantic assertions over large object equality, snapshots, DOM structure, copy, or styling.

Skip tests for trivial getters, pass-through wrappers, constant duplication, static config shape, framework behavior, and cases already enforced by types or lint. Test schema behavior only when coercion, refinement, defaults, or an untyped I/O boundary creates runtime risk.

## Editing Tests

Determine whether the implementation or test contract changed. Update expectations only for intentional behavior changes. Never weaken assertions, remove denial or error cases, or expand mocks merely to pass. Preserve the named regression risk and remove obsolete setup.

## Reviewing Tests

Treat existing tests as evidence rather than assets to preserve. Check:

- **Risk and relevance:** Does it protect a costly, plausible failure in the current runtime and callers?
- **Correctness:** Would a real regression fail it, or do mocks predetermine success?
- **Boundary and durability:** Does it test owned public behavior and survive safe refactoring?
- **Isolation and determinism:** Are clocks, timezone, randomness, async completion, ordering, globals, environment, modules, mocks, and fixtures controlled and restored?
- **Consistency and cost:** Does it follow nearby patterns and remain fast enough for routine runs?

Report findings by materiality with evidence and a `keep`, `rewrite`, `remove`, or `add` recommendation. State when no material findings remain. Do not retain low-value tests solely because they exist.

## Repository Conventions

- Inspect the repo's test configuration and nearby tests before adding files; follow its runner, directory layout, file naming, and setup patterns instead of recreating config.
- Clean up mocks, spies, timers, globals, environment mutations, module state, and temporary files or directories after each test (runners often do not auto-restore mocks or state).
- Use fixed clocks or fake timers when time controls behavior.
- Avoid live services, external network calls, real sleeps, and shared mutable fixtures. Use isolated temporary resources or local test harnesses only when that boundary is under test.

## Validation

Run the focused test file or case first, then the proportional verification commands in `AGENTS.md` (typecheck, lint, test, build as configured for the repo).

For suspected flakiness, reproduce the failure with the file alone and within the suite in fresh processes. Distinguish a product race from test nondeterminism. Fix leaked state, uncontrolled time or randomness, unresolved async work, or order dependence; do not mask failure with retries. Report unrelated failures without weakening the test.

## Quality Checklist

- [ ] Each added or kept test protects a named, current failure mode: it fails when that behavior breaks, passes deterministically otherwise, and survives safe refactoring.
- [ ] Time, async work, globals, environment, and fixtures are deterministic and restored.
- [ ] Low-value, stale, duplicate, or brittle tests are removed or rejected.
- [ ] Focused tests and proportional `AGENTS.md` verification commands pass, or failures are reported with scope and evidence.
