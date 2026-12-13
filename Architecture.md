# Architecture

Forge is a single Rust crate (`forge-ai-editor`, binary + library both named `forge`): an egui/eframe 0.38 + wgpu native editor with a rope buffer, tree-sitter highlighting (Rust/Python/JS/TS/TSX/JSON), concurrent multi-server LSP, and a review-first Ollama/hosted agent. The canonical deep-dive is [`docs/ARCHITECTURE.md`](https://github.com/AiGigsme/forge/blob/main/docs/ARCHITECTURE.md) in the repo; this page is the map.

## Module map (`src/`)

| Area | Modules |
|---|---|
| App/UI | `app.rs` (panels, editor, palette, settings), `main.rs` |
| Editor | `document.rs` (rope + tree-sitter + disk-hash saves + read-only previews), `text_position.rs` |
| LSP | `lsp/` (multi-server lifecycle, incremental sync, routing), `diagnostics.rs` |
| Agent | `agent.rs` (Ollama NDJSON + OpenAI-compatible SSE streaming, tool loop), `task.rs`, `workspace.rs` (tools, file ops) |
| Safety | `batch.rs` (validate-first batches + rollback), `checkpoint.rs`, `command.rs` (approval-gated cargo), `trust.rs`, `drafts.rs` |
| AI extras | `completion.rs` (FIM ghost text, opt-in), `retrieval.rs` (hash-incremental embeddings), `analyzer.rs` (Wizard + trends + conversion planner), `setup.rs`, `find.rs` |
| Execution surfaces | `terminal.rs` (user PTY), `run.rs` (user-run configs), `git.rs` (user Git panel), `mcp.rs` (generic MCP client), `session.rs` |

## Key flows

- **Edit:** agent stages a proposal → human reviews the diff → batch validates disk+buffer bases → atomic writes (best-effort rollback) → checkpoint captured → save-time hash rebase.
- **Verify:** accept & verify / `request_command` → exact-command approval → constrained cargo run → real output back to the agent.
- **Language intelligence:** detected servers (rust-analyzer/Pyright/TypeScript) run concurrently; document sync is incremental with full-sync fallback; every async result is generation/revision-bound so stale results are discarded.
- **Trust:** unknown workspaces open restricted (no servers, no indexing) until explicitly trusted; see [Security Model](Security-Model).

## Product strategy

See [`docs/CURSOR_ROI_BLUEPRINT.md`](https://github.com/AiGigsme/forge/blob/main/docs/CURSOR_ROI_BLUEPRINT.md) (why Forge is not a Cursor clone, ROI-ranked investment order) and [`docs/RELEASE_READINESS.md`](https://github.com/AiGigsme/forge/blob/main/docs/RELEASE_READINESS.md) (readiness assessment; P0/P1/P2 status). `docs/SESSION_HANDOFF.md` is the canonical resume point for a fresh coding session on this repo.
