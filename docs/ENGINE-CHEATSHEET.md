# poe2-build-engine Cheat Sheet

Verified against `JoeMarsh/Pathofexile2BuildEngine` commit `6a6e7552` (`v1.0.0-17-g6a6e7552`) on Dec 12–13, 2026, from its README and `cli.py` / `mcp_server.py`. The repo changes fast: re-check with `poe2-engine <command> --help` after every update. Anything not listed here is unverified.

## CLI commands present
extract, economy, catalog, evaluate, optimize, leveling, guide, sim, train, best, combos, discover-combos, build, improve, ui, audit, audit-exports, audit-pob, setup, update, mcp-config, export-site.
Run from `mcp\poe2-build-engine` as `.\.venv\Scripts\poe2-engine <command>`.

## Options that matter for this project
| Command | Options (verified) |
|---|---|
| `update` | No options. Pulls PoB 2 data, prints tree version, counts and a patch special-case watchlist. |
| `audit` | `--league`. Mechanical coverage table with PASS / PARTIAL / FAIL. |
| `audit-pob <code_or_xml>` | Strips config padding from external PoBs. |
| `sim <source>` | `--boss-runs` (12), `--map-runs` (8), `--playstyle/-p`. |
| `best` | `--budgets`, `--goals` (bossing, mapping, tank, value, dps, all_rounder, all), `--top`, `--class`, `--ascendancy`, `--skill`, `--unique-skills`, `--one-button/--lazy`, `--playstyle/-p`. |
| `build` | `--class`, `--ascendancy`, `--skill`, `--budget`, `--level` (50–100), `--one-button/--lazy`, `--playstyle`, `--from-archive`, `--top`, `--iterations`. |
| `improve` | `--rank`, `--unique-skills`, `--budget`, `--playstyle`, `--one-button`. |
| `train` | `--budget`, `--episodes`, `--iterations`, `--workers`, `--top`, `--reset`, `--playstyle/-p`, `--one-button/--lazy`. |
| `guide` | `--budget`, `--rank`, `--class`, `--ascendancy`, `--skill`, `--iterations`, `--respec-penalty`, `--install-poe2`, `--one-button/--lazy`, `--league`. NO `--playstyle`. |
| `ui` | Web GUI at `http://127.0.0.1:8765` (also `Launch_UI.bat`). |

- `--playstyle` values: `softcore` / `sc`, `balanced` (default), `hardcore` / `hc`. Softcore uses separate `*_sc.json` archives.
- Budget tiers: `ssf`, `super_budget`, `league_start`, `mid_game`, `endgame`.

## MCP tools (12, from the README)
`poe2_engine_status`, `poe2_update_pob2`, `poe2_best_builds`, `poe2_find_build_for`, `poe2_improve_build`, `poe2_list_combos`, `poe2_evaluate_pob`, `poe2_simulate_pob`, `poe2_audit_pob`, `poe2_generate_guide` (`install_poe2` writes into `Documents\My Games\Path of Exile 2\BuildPlanner\`), `poe2_start_discovery`, `poe2_discovery_status`.
Several tools accept `playstyle`; confirm per tool in the schema.

## Verified on the user's install (Dec 12)
- Engine HEAD `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`); `git fetch` showed nothing newer on origin/main.
- `poe2-engine --help` lists the 22 commands above. `build --help` shows `--playstyle/-p`; `guide --help` has no `--playstyle`.
- Local upstream skill file is byte-identical (SHA256 D4B8A604…) to the engine's `skills\poe2-build-engine\SKILL.md`.
- Console shows mojibake (`Ôöé`) for box characters; harmless. Optional fix per session: `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`.

## Known gaps
- `poe2-engine build` CLI (without `--from-archive`) throws `NameError: name 'use_combos' is not defined` at `cli.py:1100` (`c518215`–`6a6e7552`). Use `poe2-engine train` or MCP `poe2_find_build_for(from_archive=False)` instead.
- `poe2_audit_pob` MCP wrapper throws `AttributeError: 'PoBDiffReport' object has no attribute 'to_dict'` (`c518215`–`6a6e7552`). Use CLI `.\.venv\Scripts\poe2-engine.exe audit-pob <code_or_xml>` instead.
- `audit` row count varies by version (`9` rows on `Tree 1_0`).
