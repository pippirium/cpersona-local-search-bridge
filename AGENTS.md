# AGENTS.md — CPersona × local-search Bridge

A thin, opt-in MCP adapter that links CPersona's text memories to assets indexed by local-search. Both applications stay independent. README.md holds the current status and what is unverified; docs/05 and docs/06 are plans.

## Read before changing
Read the documents for the area you change, before changing it. Skip the other rows.

| Area | Read first |
| --- | --- |
| Trust boundary, file access, media fetch, HTTP client, configuration, logging | `docs/08-security-operations.md`, `docs/12-threat-model-media-policy.md` |
| MCP tools, errors, provider HTTP calls | `docs/04-interfaces.md`, `docs/10-contract-audit.md` |
| Image input, staging, discovery, provenance | `docs/19-image-input-contract.md` and the first row |
| IDs, scope, SQLite schema, migrations, locator states | `docs/03-data-model.md`, `docs/11-id-schema-scope.md` |
| New features, scope, component ownership | `docs/01-requirements.md`, `docs/02-architecture.md`, `docs/09-decisions.md` |
| Planned tickets | `docs/06-tickets.md` (its section), `docs/05-delivery-plan.md` (order) |
| Evaluation, runs with real processes or models | `docs/07-evaluation.md`, `eval/README.md`, `docs/20-img09-three-process-acceptance.md`, `docs/21-real-gemma-three-process.md` |
| Install, backup, upgrade, release | `operations/RUNBOOK.md`, `operations/RELEASE-CHECKLIST.md` |

## Repository boundaries
- CPersona work targets only the user's fork, `pippirium/CPersona`. Never push or open a PR to `Cloto-dev/CPersona`.
- Never update the user's live memory database or MCP client configuration during development.
- `pippirium/local-search` is private: use its documented HTTP API, never vendor or copy its implementation, and never change its local-only listener, security guard or read-only behavior as a shortcut.
- Any change outside this repository needs a separate, explicit user instruction. LS and CP tasks are proposals, not permission.

## Runtime invariants
- The default MCP interface is local stdio. Do not by default expose a network listener or disable either system's authentication, Host or Origin controls.
- CPersona's ordinary recall/reconstruct returns text plus asset references. Never inline image bytes automatically or send images without an explicit `get_asset` request.
- Run no generation LLM for storage, search or evaluation. Send no sensitive material to external APIs.
- Do not modify or delete the user's source files. Asset storage is opt-in; managed copies live under a dedicated configured root.
- Bridge SQLite is metadata only. local-search owns its SQLite ledger and LanceDB. Never mutate another application's database directly.
- Caller-provided `agent_id`, `project_id` and `channel` are not authentication. Document and test the actual trust boundary.
- An unknown or stale file mapping is unavailable; never return another file instead. Never resolve arbitrary user-provided filesystem paths through `get_asset`.
- Put no private paths, search strings, image bytes, original text, tokens or credentials in logs, commits, issues, PRs or fixtures.

## Workflow
- Work issue by issue, preferably one small commit per ticket. Cite the task ID and link the Issue; use `Closes #N` only if the PR completes it.
- Use Conventional Commits subjects; the body says why, which boundaries are preserved and how it was verified. Ignore the fixed Codex trailer in docs/05, docs/06 and the PR template: credit the agent that did the work.
- Before a scope-changing decision is implemented, update `docs/09-decisions.md` and the relevant specification.
- Test normal, invalid and failure paths with temp paths, synthetic media, fake HTTP providers and temporary SQLite. Real-model tests are opt-in and never use personal source directories by default.
- There is no CI: run `uv run pytest` (offline). Before finishing, also check error handling, data isolation and these invariants, update contracts, docs and migration/rollback notes, review the PR, and report the commands and results.
