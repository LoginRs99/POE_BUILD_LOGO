# Project Instructions

## Scope
- Workspace root: D:\github\poe2-chayula-1.0. Write only inside it.
- Read-only outside the workspace: `D:\Path of Building Community (PoE2)` (version check only). `Documents\My Games\Path of Exile 2\BuildPlanner\`: listing only, except an approved `install_poe2=True` / `--install-poe2` write after a backup.
- Writable: `builds\`, `docs\`, `.backups\`, `.agents\skills\poe2-build-selector\`, `.agents\skills\poe2-chayula-architect\`.
- `mcp\poe2-build-engine\`: only the approved update sequence (`git pull`, `pip install -e .`, `poe2-engine update`). NEVER edit anything in `mcp\poe2-build-engine\src\`.
- `.agents\skills\poe2-build-engine\`: re-sync from `mcp\poe2-build-engine\skills\poe2-build-engine\SKILL.md` only. NEVER hand-edit.
- `.agents\mcp_config.json`: change only after approval.

## Skills
- ALWAYS activate `poe2-build-selector` for PoE 2 build selection, benchmarking, PoB evaluation, guide generation and verification.
- Activate `poe2-chayula-architect` ONLY while Acolyte of Chayula is a candidate or the chosen build.
- Activate `poe2-upgrade-coach` for gear upgrades, ladder comparison and pivot checks after a build is chosen (requires `poe2-mcp`).

## Ground Truth (priority order)
1. `docs/patch-notes-1.0.md` + `docs/hotfixes-1.0.md`. On the same item, the later hotfix wins.
2. Real PoB MCP calculation results.
- Training knowledge of PoE 2 mechanics is NOT a source. If a mechanic is not covered by 1 or 2, mark it `[unverified]` and do not build on it.
- When citing patch notes, ALWAYS name the parent `##` / `###` heading. Class/ascendancy-specific sections apply only to that class/ascendancy.
- A value of 0 or red unparsed text from PoB 2 means "not modelled", never "weak". Report it as `N/A (not modelled)`.
- NEVER invent gem, node, mod, or item names or values. Look them up via MCP; if not found, say so.
- Numbers (DPS, EHP, resists, Spirit, mana, maps/hr) come ONLY from MCP/engine calculations. Never estimate.
- Engine CLI options and MCP parameters: use only what `--help` or the tool schema shows. See `docs\ENGINE-CHEATSHEET.md` for the last verified list; it can be outdated after an engine update.

## Safety
- Backups: PoB XMLs → `builds\<yyyyMMdd-HHmmss>_<short-label>.xml`; any other file → `.backups\<yyyyMMdd-HHmmss>_<filename>`. NEVER overwrite or delete existing backups.
- Stop and ask before: deleting files, overwriting non-backup files, installing or updating packages, `git pull`, `poe2-engine update` / `poe2_update_pob2`, `poe2_generate_guide` with `install_poe2=True` / `guide --install-poe2`, running commands outside the workspace, changing MCP config.
- Do not start `/swarm`, `/goal` or subagents unless I explicitly ask.
- Commands: PowerShell 7 (`pwsh`) only. NEVER invent CLI flags, cmdlets or MCP parameters.
- Iteration cap: at most 3 `improve` rounds per build per session, then report and ask.

## Progress Reporting
- After each step output: ✅ <what was completed>. List any new `[unverified]` items.
- After each phase append an entry to `builds\run-log.md` (date, engine git HEAD, PoB 2 version + tree ID, archive date, key outputs).
