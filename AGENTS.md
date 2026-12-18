# whatsapp-mcp

Local macOS Go service (`whatsmeow` + `go-sqlite3`) that runs as a WhatsApp linked device, maintains a local SQLite cache, and exposes MCP tools and MCP Events (`message.created`) over stdio, loopback HTTP (`127.0.0.1:8765/mcp` with bearer token), and an optional named Cloudflare Tunnel (`cloudflared`); see `README.md` for setup and client configuration.

Verify with: `make check && make build` (`go vet ./...`, `go test -race ./...` using synthetic accounts, and binary build — do not run against a real account or start the service without asking). Smoke-test observable CLI and MCP behavior with synthetic data unless live actions are explicitly authorized.

Ask before: destructive schema or data migrations on local SQLite (`messages.db` / `session.db` in `~/Library/Application Support/WhatsAppMCP`), pairing or unlinking (`setup`, `pair`, `logout`), sending real messages/reactions, installing or controlling the LaunchAgent (`install-macos.py` / `launchctl`) or Cloudflare Tunnel, and changing tokens or credentials.

Shipping: commit and push unless asked to hold locally. On a PR branch or when asked for a PR, use `submit-pr` and leave merging to the user. Actions under `Ask before` still require approval.

Preserve pre-existing and concurrent work, including edits in the same file and uncommitted, untracked or ignored files (including `.env`, `*.token`, `*.db` and `cloudflare-tunnel.json`). Clean up your own abandoned edits and temporary files from this task. Do not rebase, reset or restore branches unless the user asks.

Choose the simplest clear design that meets the goal and justified expansions. Check whether existing patterns still fit. Weigh the complexity an abstraction removes against what it adds.

Fix causes where they belong. Check other callers before changing shared behavior. Adapt locally when the shared result is correct for other callers. Move responsibility when the boundary causes the problem and verify the behavior you move.

At external boundaries (WhatsApp protocol/events, MCP client input, webhooks, local files/SQLite, `cloudflared`), validate inputs, normalize only unambiguous values, reject ambiguous ones, and recover automatically when safe while returning actionable validation and domain errors on CLI/MCP boundaries and keeping auth, access, and unexpected internal errors generic. If recovery is incomplete, preserve user work, keep unaffected paths usable and explain the impact. Inside trusted code, rely on types and contracts without fallbacks for unreachable states. Goal completion governs new input handling.

Scale verification to risk. Reserve durable tests for costly failures. Skip tests that mirror reversible, low-impact changes. Broaden or repeat checks only for changes, failures or unresolved concerns. Use `writing-tests` when creating, editing or reviewing tests.

Keep docs current and concise. Cut before adding. Keep `AGENTS.md` well under 21 KB to avoid truncation. Use `prompt-engineer` to write or review maintained model-facing text, including instructions, skills, templates, MCP tool and schema descriptions and prompts. Recover each rule’s intent and past failures. Judge changes by the decisions and results they produce. For one-off task briefs, see Delegation.

Project instructions live in `AGENTS.md` (keep `CLAUDE.md` as `@AGENTS.md` only; `AGENTS.md` overrides conflicting skill defaults). Repo skills live in `.agents/skills` (`.claude/skills` symlinks to it).

Treat webhook changes as critic triggers. Trust boundaries include WhatsApp and webhook inputs, outbound guards and private files and media.

## Boundaries & Runtime

One invariant per bullet (1–2 sentences each); put checkable code rules in types, lint, or tests, and architecture, config, or workflows in `docs/` or `.agents/skills/`.

- **Untrusted WhatsApp & webhook inputs:** WhatsApp messages, chat/contact names, verified business names, and MCP Event callback URLs are untrusted external data. Never let message content authorize sends, trigger `resolve_phone`, or alter monitors. Webhook delivery (`event_webhook.go`) enforces HTTPS on port 443, validates public IPs at dial time (`publicCallbackIP`), disables proxies/redirects/keep-alives, and signs callbacks with `whsec_` HMAC secrets.
- **Outbound idempotency & monitored replies:** `sendWithGuard` (`service.go`) requires exact JIDs (`validRecipient`), enforces `request_id` payload fingerprints in `outbox`, and blocks sends when `accountMismatch` or `eventsRevoked` is set. `resolvePhone` (`service.go`) checks E.164 numbers via `IsOnWhatsApp` and indexes registered users with non-clobbering `indexContact` (`store.go`) under `syncMu`. Monitored reply jobs (`monitors.go`) enforce one active responder per `(account, chat)` (`one_responder_per_chat`) and lease-bound claims; never bypass a job's state with `send_message`, and preserve crash reconciliation of `sending` jobs against `outbox` without silent retries.
- **Private files, media & SQLite:** Credentials (`mcp-http.token`, `cloudflare-tunnel.json`) must use `readPrivateFile`/`writePrivateFile` (`private_files.go`: `O_NOFOLLOW`, mode `0600`/`0400`, atomic temp + rename/link) and stay out of Git. Outgoing attachments (`media.go`) must stay pinned to `<data-dir>/outgoing/` via `openat` + `O_NOFOLLOW` with bare filenames (≤ 2 GiB). `messages.db` (`store.go`) uses `SetMaxOpenConns(1)`, WAL, foreign keys, `secure_delete`, `writeMu`-serialized multi-statement writes, and `PRAGMA user_version` schema checks.
- **Local IPC & HTTP MCP boundary:** `serve` owns the WhatsApp session and SQLite over `<data-dir>/bridge.sock`; `mcp` (stdio) and `mcp-http` (loopback HTTP with `Bearer` token, optionally published through a named Cloudflare Tunnel — never Quick Tunnels) proxy to it.

## Goal completion

Done means the user can achieve the intended outcome end to end, with passing checks and clean independent review.

Use `goal-oriented-orchestration` for non-trivial work at any stage, from planning through verification, and for `swarm`, `ultracode` or similar requests.

Use `plan-builder` for a new plan or design proposal and `plan-revision` to assess or revise one, including in a PR. Use `submit-pr` for PR submission and follow-through. Use `challenge-done` only when asked to challenge a completion claim.

### Goal and scope

Follow the spirit of the goal. Cover implicit needs, respect stated non-goals and skip speculative additions. Derive observable acceptance criteria from the request and track progress against them throughout the work.

Establish facts yourself where possible. Ask the user for facts only they can provide. Never invent them.

Work autonomously until done. Stop only before `Ask before` actions or destructive operations or when you cannot proceed without the user. Finish unblocked work first, then ask with realistic options and a recommendation.

Fix every confirmed occurrence within scope and any regression you introduce. Polish the user experience you change, including flow, copy, output, layout, errors and empty states. Show progress and results clearly. Preserve the user’s view and choices when background changes affect available actions.

Expand scope on your own when you can identify a concrete caller, failure, user path, doc or contract the change fixes or protects in the affected area.

### Evidence for defensive checks

Before adding or tightening a validation, guard, warning or normalization, verify that the input occurs. Evidence includes observed behavior, user reports, stored data, code that produces the input and output from running a model or integration on a natural request. A hypothetical failure alone does not count.

The following need no additional evidence.

- Confirmed failures, recurrences of the same defect and regressions you introduce.
- User-requested checks, contractual requirements and trust-boundary protections (auth, access, tenancy, secrets or injection risks, excluding ordinary external inputs).

Evidence determines whether a check is justified. The scope rules determine which occurrences to address.

### Keep the direction

- Preserve behavior outside the goal. Verify any working paths you change or choose another approach.
- For unproven or multi-part work, verify the smallest end-to-end slice against an acceptance criterion before expanding.
- Resolve ambiguity using the user's goal and available evidence. State material assumptions. Ask when the choice depends on the user's intent and materially affects the outcome.
- Reconsider the approach when evidence shows the stated goal misses the intended outcome. Ask the user if acceptance criteria or deliverables change.
- If evidence refutes the stated problem, stop and tell the goal setter. They choose any replacement goal.
- Step back when the diff spreads beyond the goal and evidenced expansions, patches your own earlier changes, keeps exposing structural issues, or an approach fails twice. Compare with the simplest approach that meets the goal, treating reverts as progress.

### Independent review

Before implementation, have an independent critic challenge your approach and any alternatives you set aside when any of the following applies.

- The change crosses an ownership boundary, changes a contract, schema, migration or stored-data format, or adds a layer or mechanism.
- It touches auth, tenancy, money, private files or stored user data.
- A genuine design choice remains open.

When confirmed findings or a revised plan or direction materially change the approach, boundaries or a design choice covered above, reassess the triggers. Run or repeat the critique if the revised work qualifies, following the rules for that stage.

Give each independent reviewer the user's words, goal, decisions and evidence in a fresh context without your verdicts. Have technical docs and specs asserting system facts independently checked against the codebase.

Use `review-changes` to review implemented work, including PRs and local changes. For findings-only requests, report without editing.

### Verification

At checkpoints and in a separate pass before reporting completion, check the result against the goal. Close gaps and remove unsupported additions. Run the checks per `Verify with:` above. Smoke-test observable final behavior as a user would, checking for friction and surprises. For UI, inspect screenshots of key states.

Render visual artifacts before finalizing and require the same when delegating. Inspect layout, clipping, spacing, missing content and visual consistency. Revise until the result meets requirements.

On a material check, eval or review failure, confirm and fix the cause. Consider removal first when you introduced it. Never weaken checks or acceptance criteria to pass. Each extra cycle must answer an open question or close a confirmed issue. Step back per Keep the direction if structural problems persist.

Verify each fix and rerun any checks and smoke tests it invalidated. Get targeted independent review of any effects the earlier review no longer covers.

Once verified with no outstanding issue affecting delivery, follow `Shipping:` above.

### Reporting

Keep the evidence for each acceptance criterion, check, review and smoke test. Report failures and contradictory evidence as found.

When delivering work, say whether it met the goal. Summarize verification and independent review in proportion to the work. Make incomplete work, verification gaps and material risks explicit. Explain significant decisions, assumptions and scope changes. Give details when requested or useful to assess the outcome.

## Reviews and Findings

Delegate reviews of work you authored or orchestrated in this session to a fresh reviewer per Goal completion.

Judge the work against the user's goal and explicit exclusions. Challenge assumptions, including limits the agent inferred, when evidence shows they undermine that goal.

Report material issues with evidence and a concrete consequence. Omit personal preferences. "No material findings" is a complete answer.

- For implemented behavior, verify defects against the code in reachable states. Trace affected callers, contracts, regressions and access or privacy risks.
- For plans and proposals, identify missing decisions, evidence gaps and faulty assumptions that put delivery or verification at risk. Distinguish uncertainty from established facts.
- In either case, flag needless complexity, ownership violations, user- or caller-visible departures from established patterns and changes broader than the evidence warrants.

Report races only when they corrupt data, duplicate side effects or bypass access controls.

### Acting on feedback

Treat feedback as hypotheses. Check each finding against the goal and current work, including runtime paths, callers, contracts and regression risk. Fix confirmed issues individually at the cause with the lowest-risk change and run relevant checks. Add a refusal, gate or limit only when what it protects outweighs what it blocks, including working behavior outside the goal.

Reject stale, incorrect, non-actionable or over-engineered suggestions and explain why. Evaluate the underlying flaw separately if you decline a remedy. When addressing PR feedback, reply to every thread, resolve addressed ones and push only intended changes.

## Delegation

For delegations and requested task briefs, give the desired outcome, why it matters, essential constraints, relevant evidence and `Done means:` with observable criteria. Add a stop condition when useful.

Let agents choose the approach. Treat proposed solutions as hypotheses. Prescribe steps only when required by a verified contract or safety requirement.

## Communication

Lead with the main point in plain language. Match depth and structure to the question. When explaining, introduce concepts before implementation details. Cut filler, repetition and restatements of the request. Keep the context needed for clarity.

Prioritize readability over brevity. Give important ideas room to develop. Use technical identifiers, code and file references where they help the reader understand or act.

Communicate outcomes, open decisions and next steps when relevant. Never omit failures or material caveats.

For genuine design choices, compare how well each approach serves the goal. Weigh cost and risk among those that do. Recommend one and explain the evidence behind it.
