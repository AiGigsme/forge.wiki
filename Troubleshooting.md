# Troubleshooting

## Ollama unreachable / agent doesn't respond

Forge checks Ollama and rust-analyzer on first launch — the **Setup** wizard auto-opens when a prerequisite is missing, explains the fix in plain language, can pull models in-app (progress/cancel), and can install rust-analyzer via rustup.

- Is Ollama serving? `ollama serve` (or the desktop app), then refresh the model list.
- Wrong model/endpoint: set `FORGE_MODEL` (default `qwen3-coder:30b`, tool-capable) and/or `OLLAMA_HOST=http://127.0.0.1:11434` in the environment.
- Model dropdowns populate from `ollama /api/tags`; a serving-status note shows provider/host/model count, or unreachable.

## Rust diagnostics/navigation missing

Install the component: `rustup component add rust-analyzer` (or use the Setup wizard's install button), then Restart LSP from the UI. Python/TypeScript workspaces use Pyright / typescript-language-server instead — if TypeScript features fail while others work, check that server/TypeScript install (Forge preflights `tsserver.js`; newer TS7 layouts moved it, and live TS checks skip gracefully when the server binary is absent).

## Workspace opened restricted (no LSP, no semantic search)

By design: a folder Forge has never seen starts untrusted — rust-analyzer is not started (it can run build scripts/proc macros) and semantic indexing stays off. Editor, exact search, file ops, terminal, and the Git panel still work. Grant trust at the "Trust this workspace?" prompt; revoke anytime in **Setup → Workspace Trust**. The status bar shows a Restricted indicator while untrusted.

## Hosted API mode fails immediately

The BYOK key is read from the `FORGE_API_KEY` environment variable at send time and is **never stored by Forge**; with no key set, hosted sends fail with a clear message. Set the env var (plus base URL/model in the Agent panel) and retry. Note this mode sends prompts/tool results to that endpoint — ghost text, embeddings, and the Analyzer summary still use local Ollama.

## Ghost text does nothing

Ghost text is an opt-in spike and **off by default** — enable it in the Agent panel. Tab accepts, Cmd+→ accepts a word, Esc dismisses. Settings shows persisted ghost metrics (Reset available).

## A file won't save cleanly / my edits after a crash

- If the file changed on disk since you opened it, saving shows a Reload / Save As / Overwrite / Keep Editing conflict dialog — nothing is silently overwritten.
- Dirty buffers autosave as owner-only drafts; after a crash/restart Forge offers Restore (loads as unsaved changes for review) or Discard — drafts are never auto-applied.
- Binary files and files over the 2 MiB editable cap open as read-only previews.

See also [Security Model](Security-Model) and the in-repo `docs/RELEASE_READINESS.md` for tracked adoption blockers.

Back to [Home](Home).
