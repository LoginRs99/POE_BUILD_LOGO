# PoE 2 1.0 Build Workspace

Path of Exile 2 (1.0 — *Conquerors of Wraeclast*) build selection, evaluation, and BuildPlanner export workspace powered by headless Path of Building 2 (`poe2-build-engine`, Tree `1_0` / PoB 2 `0.25.0`).

## Current Chosen Build
- **League Start (`~1–2 Div`, 0 uniques):** **Druid / Shaman — Essence Drain** (`CI` + ES/Evasion, `16.2` `sc` maps/hr, `100%` T15 clear, `45,985` EHP, `77,387` MCP / `70,656` Desktop PoB 2 Full DPS)
- **Mid-Game Transition (same character, Gold respec at Lv 80–90+):** **Druid / Shaman — Detonate Dead** (`784,797` DPS, `24,866` EHP, `100%` T15 clear & survival at `18.1` `sc` maps/hr, `100%` Pinnacle kill in `20.0s` TTK, `The Taming`)
- **Same-Class Pivot:** **Druid / Oracle** (or respec within **Shaman** to `Oil Barrage`)
- *(Original candidate **Monk — Acolyte of Chayula** was dropped under `poe2-chayula-architect` Exit Criterion #1 because `Herald of Chayula` and `Dreamer's Wrath` lacked calculation support in PoB 2 `0.25.0`.)*

## Latest Deliverables (`20261212-202500`, Engine `v1.0.0-17-g6a6e7552`)
- **In-game BuildPlanner `.build` pack (6 stages, Act 1 Lv14 → Lv92):** [builds/20261212-202500_poe2_build_planner/](builds/20261212-202500_poe2_build_planner/)
- **Leveling roadmap:** [builds/20261212-202500_shaman_essence_drain_leveling_report.md](builds/20261212-202500_shaman_essence_drain_leveling_report.md)
- **Unified 6-stage PoB 2 import:** [builds/20261212-202500_shaman_essence_drain_unified_guide.pob.txt](builds/20261212-202500_shaman_essence_drain_unified_guide.pob.txt)
- **`league_start` `Essence Drain` (`Lv 88` CI):** [builds/20261212-104000_shaman_essence_drain_league_start.pob.txt](builds/20261212-104000_shaman_essence_drain_league_start.pob.txt)
- **`mid_game` `Detonate Dead` (`Lv 92`):** [builds/20261212-202500_shaman_detonate_dead_mid_game.pob.txt](builds/20261212-202500_shaman_detonate_dead_mid_game.pob.txt)

## Workspace Layout
- `GEMINI.md` — Ground truth, safety gates, backup rules, and progress reporting
- `.agents/skills/` — Agent skills (`poe2-build-selector`, `poe2-chayula-architect`, `poe2-build-engine`, `poe2-upgrade-coach`)
- `.agents/mcp_config.example.json` — Sanitized MCP server config template (copy to `.agents/mcp_config.json` with local paths)
- `docs/` — Patch notes (`patch-notes-1.0.md`), hotfixes (`hotfixes-1.0.md`), verified CLI/MCP reference (`ENGINE-CHEATSHEET.md`), and master prompt (`prompts/agy-master-prompt.md`)
- `builds/` — Timestamped PoB XMLs, share codes, `.build` packs, historical plans, and `run-log.md`
- `mcp/` — Git-ignored upstream MCP engine checkouts (`poe2-build-engine`, `poe2-mcp`)
- `.backups/` — Git-ignored local backups of overwritten configs/files and `BuildPlanner/`

## Setup & Commands (PowerShell 7)
1. Copy `.agents\mcp_config.example.json` to `.agents\mcp_config.json` and replace `<WORKSPACE_ROOT>` with your repo path.
2. Verify the engine & PoB 2 mechanical coverage (`Tree 1_0`):
   ```powershell
   .\mcp\poe2-build-engine\.venv\Scripts\poe2-engine.exe audit
   ```
3. Run a Softcore simulation on any exported XML or share code:
   ```powershell
   .\mcp\poe2-build-engine\.venv\Scripts\poe2-engine.exe sim builds\20261212-202500_shaman_detonate_dead_mid_game.xml --playstyle sc
   ```
4. Strip/check config padding on an external PoB 2 XML or share code:
   ```powershell
   .\mcp\poe2-build-engine\.venv\Scripts\poe2-engine.exe audit-pob builds\20261212-104000_shaman_essence_drain_league_start.xml
   ```
