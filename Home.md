# Forge Wiki

Forge is a **local-first, native Rust AI code editor** (egui/eframe + wgpu): a review-first coding agent (Ollama by default, optional hosted BYOK provider) that stages every edit for your approval, verifies changes with approval-gated `cargo check`/`cargo test`, and never gets a shell of its own.

## Start here

- [Getting Started](Getting-Started) — install, build from source, first launch, and the trust prompt
- [Security Model](Security-Model) — trust gate, agent invariants, save-conflict and draft recovery
- [Architecture](Architecture) — module map and how the pieces fit
- [Troubleshooting](Troubleshooting) — Ollama/LSP/trust-mode/BYOK/ghost-text fixes

## Highlights

- Review-first agent: staged diffs/batches, checkpoints with restore, separate command approval
- rust-analyzer + Pyright + TypeScript LSP (concurrent multi-server), incremental sync
- Git panel (status/diff/stage/commit), integrated PTY terminal, user-run configurations
- Workspace trust gate: untrusted folders open restricted — no LSP, no semantic indexing
- Hash-checked saves (external-change conflicts) and autosaved drafts with crash recovery
- Local-first by default; optional OpenAI-compatible hosted provider with an env-only API key

## Project links

- Repository: https://github.com/AiGigsme/forge
- Releases: https://github.com/AiGigsme/forge/releases
- License: MIT (see LICENSE in the repo)

_In-repo docs: `docs/ARCHITECTURE.md`, `docs/RELEASE_READINESS.md`, `docs/CURSOR_ROI_BLUEPRINT.md`, `docs/ANALYZER_WIZARD.md`, `docs/SESSION_HANDOFF.md`._
