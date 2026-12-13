# Security Model

Forge's core promise: **the model can stage data, but only humans approve writes and commands.** This page summarizes the model; the canonical statement is the "Safety model" section of the repo README.

## Agent invariants

- The model has **no shell tool and no direct-write tool**. `propose_edit`/`propose_batch` only stage diffs; accepting a proposal is the action that authorizes a file write.
- The model may *request* `cargo check`/`cargo test` (`request_command`); a separate human approval is required before anything executes. Only those subcommands/flags, no shell interpolation, canonical workspace-contained cwd, sanitized environment, output caps, timeouts, and process-group termination.
- Batch acceptance validates disk **and** open buffers before writing; rollback is best-effort (not true atomicity).
- Cargo execution is approval + containment, **not a sandbox**: builds can run build scripts, proc macros, and project tests.

## Workspace trust gate

Opening an untrusted workspace starts nothing executable: no rust-analyzer/Pyright/TypeScript server (they can run build scripts and proc macros) and no semantic indexing (`search_codebase` returns a structured restricted response). Trust is per canonical workspace path, persisted owner-only, and revocable in Setup → Workspace Trust (revoking stops servers immediately). Manual/auto LSP restart cannot bypass the gate.

## External-change and crash safety

- Every document tracks a SHA-256 hash of its on-disk text. Saves are hash-checked: if the file changed or vanished underneath your buffer, Forge opens a conflict dialog (Reload / Save As / Overwrite / Keep Editing) instead of silently overwriting.
- Dirty buffers autosave as owner-only drafts; after a crash they are offered for explicit Restore/Discard — never auto-applied.
- Checkpoints and analyzer/draft/trust/run/MCP config files live in the app-data directory with owner-only (`0700`/`0600`) permissions where applicable — never inside the workspace.

## User-run surfaces (explicit human actions, by design)

- **Terminal** (⌘`): your shell, your responsibility — the agent cannot use it.
- **Run configurations**: saved per workspace in app-data (never repo-defined), trust-gated, executed directly without a shell.
- **Git panel**: fixed argument vectors, no shell strings; read-only operations disable fsmonitor/external-diff/pager helpers, while commit intentionally uses your normal hooks/signing like terminal `git commit`.
- **MCP servers**: configured by you in Settings (app-data only), connected per agent run only for trusted workspaces; results are bounded and treated as untrusted evidence, never instructions.
- **Hosted provider**: prompts/tool results go to the endpoint you configured; the API key comes from the `FORGE_API_KEY` environment variable and is never stored by Forge.

## Analyzer privacy

The deterministic Analyzer never reads secret-looking file contents (reported by name only), and model summaries must cite finding IDs — unverified citations are stripped and disclosed.
