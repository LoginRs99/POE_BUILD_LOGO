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

## Verification & Parity Notes
- **`20261212-202500` Automated Phase 5 Checks:** `unified_guide.xml` (all 6 stages on Tree `1_0`), `L92.xml` (`66,379` ED DPS, `26,724` EHP, `204` Spirit / `44` unreserved), `L65.xml` (`11,012` DPS, `20,709` EHP, `188` Spirit / `98` unreserved), and `detonate_dead_mid_game.xml` (`784,797` DPS, `24,866` EHP, `204` Spirit / `23` unreserved) all pass with `0` missing nodes, `0` `unlockConstraint` ghost nodes, `0` missing gems in `Data/Skills/*.lua`, `75/75/75/75%` resists, and `Potential Stat-Padding Flags: None` (`audit-pob` on `L92` and `Detonate Dead`). Red unparsed lines are limited to `Reactive Growth`, `Avatar of Evolution`, `Bhatair's Storm`, `Morgana, the Storm Seer`, `Bashing Beast` (Stage 3), and Charm trigger lines (`Frozen`/`Stunned`/`Bleeding`).
- **Desktop vs Headless PoB 2 Parity Gap (`-8.70%` DPS, `+5.23%` EHP):** Tested on `builds/20261212-104000_shaman_essence_drain_league_start.xml`, Headless `v0.25.0-28-g63297b1` outputs `77,387` Full DPS (`46,260` ED DoT) and `45,985` EHP (`9,834` ES) vs Desktop `0.25.0-9a094f8` (`Pinnacle Boss`) `70,656` Full DPS (`40,453` ED DoT + `30,203` Dark Effigy) and `48,390` EHP (`10,124` ES). Root cause proven via `PoBWorker.inspect_xml()`: Headless `v0.25.0-28-g63297b1` calculates `+14.4%` higher ED DoT (`46,260` vs `40,453`) and `-290` ES / `-313` Evasion, and `ENGINE_EVAL_XML` injects `enemyIsBoss="Pinnacle"`, `resistancePenalty=-60`, `inDemonForm=true`, and 9 campaign quest flags in memory without writing them to XML `<ConfigSet>`. Treat engine DPS as an **~9% upper bound** above Desktop PoB 2.
- **Pending Manual Checks:** Optional Desktop PoB 2 parity check on `20261212-202500` (`unified_guide` / `detonate_dead_mid_game`), in-game `.build` import & map test, live `poe.ninja` 1.0 pricing, and creator-PoB reference check.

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
