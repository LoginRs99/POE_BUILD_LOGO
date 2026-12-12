# Project Instructions

## Scope
- Workspace root: D:\github\poe2-chayula-1.0. Write only inside it.
- Read-only outside the workspace: `D:\Path of Building Community (PoE2)` (version check only) and `Documents\My Games\Path of Exile 2\BuildPlanner\` (listing only).
- Writable: `builds\`, `docs\`, `.backups\`, `.agents\skills\poe2-chayula-architect\`.
- `mcp\poe2-build-engine\`: only the approved update sequence (`git pull`, `pip install -e .`, `poe2-engine update`). NEVER edit anything in `mcp\poe2-build-engine\src\`.
- `.agents\skills\poe2-build-engine\`: re-sync from `mcp\poe2-build-engine\skills\` only. NEVER hand-edit.
- `.agents\mcp_config.json`: change only after approval.

## Skill
- ALWAYS activate `poe2-chayula-architect` for PoE 2 build planning, PoB editing, or gear comparison.

## Ground Truth (priority order)
1. `docs/patch-notes-1.0.md` + `docs/hotfixes-1.0.md`. On the same item, the later hotfix wins.
2. Real PoB MCP calculation results
- Training knowledge of PoE 2 mechanics is NOT a source. If a mechanic is not covered by 1 or 2, mark it `[unverified]` and do not build on it.
- When citing patch notes, ALWAYS name the parent `##` / `###` heading. Class/ascendancy-specific sections apply only to that class/ascendancy.
- A value of 0 or red unparsed text from PoB 2 means "not modelled", never "weak". Report it as `N/A (not modelled)`.
- NEVER invent gem, node, mod, or item names or values. Look them up via MCP; if not found, say so.
- Numbers (DPS, EHP, resists, Spirit, mana, maps/hr) come ONLY from MCP calculations. Never estimate.

## Safety
- Backups: PoB XMLs → `builds\<yyyyMMdd-HHmmss>_<short-label>.xml`; any other file → `.backups\<yyyyMMdd-HHmmss>_<filename>`. NEVER overwrite or delete existing backups.
- Stop and ask before: deleting files, overwriting non-backup files, installing or updating packages, `git pull`, `poe2-engine update` / `poe2_update_pob2`, `poe2_generate_guide` with install-to-game enabled, running commands outside the workspace, changing MCP config.
- Do not start `/swarm`, `/goal` or subagents unless I explicitly ask.
- Commands: PowerShell 7 (`pwsh`) only. NEVER invent CLI flags, cmdlets or MCP parameters; check `--help` or the tool schema first.

## Progress Reporting
- After each step output: ✅ <what was completed>. List any new `[unverified]` items.
