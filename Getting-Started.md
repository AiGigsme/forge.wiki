# Getting Started

## Install (prebuilt)

Download the latest release from https://github.com/AiGigsme/forge/releases and verify it against `SHA256SUMS.txt`:

- **macOS:** unzip, open `Forge.app`. Release builds signed locally are notarized (Developer ID + stapled ticket) and open silently; CI-built assets are ad-hoc signed and may show a Gatekeeper warning on first launch — right-click the app → Open, or run `xattr -dr com.apple.quarantine /Applications/Forge.app` once. To build a notarized copy yourself: `NOTARIZE=1 NOTARY_PROFILE=<profile> ./scripts/make_app.sh --zip`.
- **Linux:** extract `forge-linux-x86_64.tar.gz`, run `./forge`. Needs GTK/Wayland or X11 runtime libraries.
- **Windows:** extract `forge-windows-x86_64.zip`, run `forge.exe`. SmartScreen may warn (unsigned) — More info → Run anyway.

## Build from source

Requirements: Rust 1.95+ (`rustup`), and for the agent a running [Ollama](https://ollama.com) (`ollama serve`) with a tool-capable model pulled. The default agent model is `qwen3-coder:30b` (large download — override with `FORGE_MODEL`, e.g. `qwen3:8b`).

```bash
git clone https://github.com/AiGigsme/forge.git
cd forge
cargo build --release
./target/release/forge . src/main.rs
```

Linux build dependencies (for egui/wgpu + file dialogs): `libgtk-3-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libwayland-dev` (see `.github/workflows/ci.yml`).

Run the tests:

```bash
cargo test
```

Opt-in live integration tests (Ollama, rust-analyzer, Pyright, TypeScript server, hosted API key, REA MCP) are `#[ignore]`d — run individually, e.g. `cargo test --test lsp_integration -- --ignored`. See `docs/SESSION_HANDOFF.md` in the repo for the full list.

## First launch

1. **Workspace:** pass a folder explicitly the first time (`./target/release/forge . src/main.rs`). Bare launches restore the last workspace from `session.json`; a Finder/.app launch (cwd `/`) falls back to your home directory, never the filesystem root.
2. **Trust prompt:** a workspace Forge has never seen opens in **restricted mode** — no language server starts and no semantic indexing runs until you click **Trust Workspace** (or stay restricted and use editor + exact search + terminal + Git panel). Revoke anytime in Setup → Workspace Trust.
3. **Setup wizard:** auto-opens when Ollama or rust-analyzer is missing; it can pull models and install rust-analyzer for you.
4. **Language servers:** detected per workspace — rust-analyzer (`Cargo.toml`), Pyright (Python markers), typescript-language-server (`package.json`/`tsconfig.json`). TypeScript workspaces need a local `typescript@5` install (`npm install -D typescript@5`; TS 7 dropped `tsserver.js`).

## Environment overrides

- `OLLAMA_HOST` — Ollama endpoint (default `http://127.0.0.1:11434`)
- `FORGE_MODEL` — default agent model
- `FORGE_API_KEY` / `OPENAI_API_KEY` — hosted-provider key (never stored by Forge)
- `FORGE_DATA_DIR` — app-data directory (session, trust list, drafts, run/MCP configs)
