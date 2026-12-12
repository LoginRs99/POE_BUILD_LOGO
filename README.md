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
- **`20261212-202500` Automated Phase 5 Checks:** `unified_guide.xml` (all 6 stages on Tree `1_0`), `L92.xml` (`66,379` ED DPS, `26,724` EHP, `204` Spirit / `44` unreserved), `L65.xml` (`11,012` DPS, `20,709` EHP, `188` Spirit / `98` unreserved), and `detonate_dead_mid_game.xml` (`784,797` DPS, `24,866` EHP, `204` Spirit / `23` unreserved) all pass with `0` missing nodes, `0` `unlockConstraint` ghost nodes, `0` missing gems in `Data/Skills/*.lua`, `75/75/75/75%` resists, and `Potential Stat-Padding Flags: None` (`audit-pob` on `L92` and `Detonate Dead`).
- **Explicit Unparsed-Line Exceptions & `0 Uniques` Verification:** All Essence Drain XMLs (`104000`, `unified_guide`, `L65`, `L92`) have **`0` unique items** (`Uniques in Items: []`); only `detonate_dead_mid_game.xml` uses 1 unique (`The Taming`). The 6 red/unparsed lines in PoB 2 `0.25.0` (`Data/ModCache.lua`) are all regular/ascendancy passives or Magic Charms whose unparsed mechanics underestimate mitigation/utility and never inflate DPS or EHP:
  - `Bhatair's Storm` (Node `15825`, regular Notable, Stages 5–6 / `L92`): `"Archon recovery period expires 10% faster"` (`+12% Armour to Ele`, `8% faster start of ES Recharge`, `10% Archon Buff effect` parse normally).
  - `Morgana, the Storm Seer` (Node `64770`, regular Notable, Stages 4–6 / `L65`, `L92`): `"You cannot be Electrocuted"` (`+8% Armour to Ele`, `10% faster start of ES Recharge`, `50% reduced Shock effect` parse normally).
  - `Bashing Beast` (Node `8916`, regular Notable, Stage 3 Lv45 Maul only): `"Enemies you Heavy Stun while Shapeshifted are Intimidated for 6 seconds"`.
  - `Reactive Growth` (Node `58646`, Shaman Ascendancy Notable, Stages 3 & 6 / `L92` / `DD`): `"Adapt to the highest Elemental Damage Type of each Hit you take"` (`10% less Elemental Damage taken` parses).
  - `Avatar of Evolution` (Node `61983`, Shaman Ascendancy Notable, Stages 3 & 6 / `L92` / `DD`): `"Adaptations have a duration of 5 seconds"` (`5% Phys taken as Fire/Cold/Lightning` and `Double Adaptation Effect` parse).
  - Magic Charms (`Experimenter's Thawing/Stone/Staunching Charm of the Brewer`, `Rarity: MAGIC`): trigger conditions (`Used when you become Frozen/Stunned/Bleeding`).
- **Desktop vs Headless Parity & Configuration Scope:** Tested on one build (`20261212-104000_shaman_essence_drain_league_start.xml`), Headless `v0.25.0-28-g63297b1` outputs `77,387` Full DPS (`46,260` ED DoT) and `45,985` EHP (`9,834` ES) vs Desktop `0.25.0-9a094f8` (`Guardian/Pinnacle Boss`) `70,656` Full DPS (`40,453` ED DoT + `30,203` Dark Effigy) and `48,390` EHP (`10,124` ES) (`-8.70%` DPS, `+5.23%` EHP). Do **not** generalize that single-point delta across `20261212-202500` or other builds. `ENGINE_EVAL_XML` (`lua/engine_bridge.lua`) calls `loadBuildFromXML()` directly without extra overrides; `enemyIsBoss="Pinnacle"`, `resistancePenalty=-60`, `inDemonForm=true` (`ifSkill="Demon Form"`), and 9 `quest*` flags (`defaultState=true`) come from PoB 2's own `Modules/ConfigOptions.lua` defaults. Note that `leveling.py` evaluates Act 1–6 stages with `campaign_config_for_level(level)` (`enemyIsBoss="Boss"`, act-appropriate `resistancePenalty` `0..-50`, `quest*=False` below `AreaLevel`), while `unified_guide.xml` exports one shared `<ConfigSet id="1">` (`L65.xml` explicitly sets `enemyLevel=65`, `resistancePenalty=-50`). When running Desktop parity checks, match **Configuration** (boss tier, resistance penalty, and quest checkboxes) explicitly to separate config effects from PoB 2 version differences.
- **Pending Manual Checks:** Desktop PoB 2 parity check on `20261212-202500` (`unified_guide` / `detonate_dead_mid_game`) with matched Configuration, user sign-off on the unparsed-line exceptions above (or rebuild without `Bhatair's Storm`/`Morgana`/`Bashing Beast`), in-game `.build` import & map test, live `poe.ninja` 1.0 pricing, and creator-PoB reference check.

## Workspace Layout
- `GEMINI.md` — Ground truth, safety gates, backup rules, and progress reporting
- `.agents/skills/` — Agent skills (`poe2-build-selector`, `poe2-chayula-architect`, `poe2-build-engine`, `poe2-upgrade-coach`)
- `.agents/mcp_config.example.json` — Sanitized MCP server config template (copy to `.agents/mcp_config.json` with local paths)
- `docs/` — Hotfixes (`hotfixes-1.0.md`), verified CLI/MCP reference (`ENGINE-CHEATSHEET.md`), upstream issue drafts (`issues/`), and master prompt (`prompts/agy-master-prompt.md`); keep local `patch-notes-1.0.md` (git-ignored) here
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
