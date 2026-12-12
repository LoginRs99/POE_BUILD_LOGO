# Setup & Workspace Guide

## Prerequisites
- **Path of Building Community (PoE2)** (`0.25.0+`, Tree `1_0`)
- **Upstream MCP engines** cloned into git-ignored `mcp\`:
  - `mcp\poe2-build-engine\` (`JoeMarsh/Pathofexile2BuildEngine`, `.venv` with `pip install -e .`, and `poe2-engine update` run for Tree `1_0`)
  - `mcp\poe2-mcp\` (optional, for live `poe.ninja` / Trade2 queries via `poe2-upgrade-coach`)

## Local MCP Configuration
`.agents\mcp_config.json` is git-ignored because it contains machine-specific paths.
1. Copy `.agents\mcp_config.example.json` to `.agents\mcp_config.json`.
2. Replace `<WORKSPACE_ROOT>` with your local checkout path (e.g. `D:\\github\\poe2-chayula-1.0`).

## Verification & Usage
1. Check engine mechanical coverage (expected: all `audit` rows `PASS` on `Tree 1_0`; row count varies by engine version):
   ```powershell
   .\mcp\poe2-build-engine\.venv\Scripts\poe2-engine.exe audit
   ```
2. Start `agy` in the workspace root with per-command approval and follow [docs/prompts/agy-master-prompt.md](docs/prompts/agy-master-prompt.md) and [GEMINI.md](GEMINI.md).
3. Before committing/pushing, verify `git status` and `git ls-files` do not track `mcp/`, `.venv/`, `.backups/`, `*.bak`, or `.agents/mcp_config.json`.
