# Run Log

One entry per phase. Values come from tool output, never from memory.

## Template
### YYYY-MM-DD HH:mm — Phase X
- Engine git HEAD:
- Engine-embedded PoB 2 version / tree ID:
- Desktop PoB 2 version:
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows):
- `poe2-engine update` watchlist (verbatim):
- Archives available (tier / playstyle / date):
- Key outputs / decision:
- Open `[unverified]` items:

### 2026-12-12 — Phase 0 (manual, user terminal output)
- Engine git HEAD: c5182153951d7fdd052c70963b495707f8668c49 (v1.0.0-6-gc518215); equals origin/main after `git fetch`
- Engine-embedded PoB 2 version / tree ID: not recorded yet (read from the `poe2-engine audit` title)
- Desktop PoB 2 version: not recorded yet
- `poe2-engine audit` result: not run yet
- `poe2-engine update` watchlist: not run yet
- Archives available: not listed yet (`mcp\poe2-build-engine\data\cache`)
- Upstream engine skill: identical to local copy (SHA256 D4B8A604…2C84), no re-sync needed
- Execution Policy: CurrentUser RemoteSigned; venv activation works
- `--playstyle`: present on `build`, absent on `guide`
- `.agents\mcp_config.json`: points to `mcp\poe2-build-engine\.venv\Scripts\poe2-engine-mcp.exe`
- Open `[unverified]` items: agy loads GEMINI.md + skills (STEP 0 test), PoB 2 1.0 data (Phase 1)

### 2026-12-12 08:45 — Phase 0 (Inventory)
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`, equal to `origin/main`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0` (`pob2_ready: true`, `cache_ready: true`, extracted `2026-12-12 08:35:00`)
- Desktop PoB 2 version: pending user check (About/Help screen)
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL (Tree `1_0`)
- `poe2-engine update` watchlist (verbatim): not run yet (Phase 0 read-only)
- Archives available (tier / playstyle / date): none (`trained_archives: {}`; `data\cache` has only 6 extracted JSONs from `2026-12-12 08:35:00`)
- Key outputs / decision: `1_0` data is already extracted (`classes: 10, ascendancies: 27, passive_nodes: 4987, active_gems: 586, support_gems: 618, uniques: 443`); awaiting desktop PoB 2 version and Phase 1 decision.
- Open `[unverified]` items: Desktop PoB 2 version; whether `vendor\PathOfBuilding-PoE2` has newer upstream commits beyond `v0.25.0-28-g63297b1`.


### 2026-12-12 08:50 — Phase 2 (Verify 1.0 data — Checkpoint 4)
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `[unverified — pending user check]`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Archives available (tier / playstyle / date): none (`trained_archives: {}`)
- Key outputs / decision: All 9 target names exist in `tree.json`/`gems.json` (with `Unravelling` as variant index 4 of `Threads of Chaos` id `3781`, and `Dreamer's Wrath` as `statSets[0].label` on `Herald of Chayula`). However, `HeraldOfChayulaPlayer`, `HeraldOfChayulaActivePlayer` (`Dreamer's Wrath`), and `ChayulaClonePlayer` (`Keeper of the Flame`) are absent from `vendor/PathOfBuilding-PoE2/src/Data/Skills/*.lua` (empty `#mods` stubs in `Export/Skills/other.txt`), so PoB2 `0.25.0` does not model their damage/Decay. `Weaving Fire` and `Shared Teachings` (`Flame Training` / `Dreamer's Path`) are unparsed in `ModCache.lua`.
- Open `[unverified]` items: Desktop PoB 2 version; `Herald of Chayula` / `Dreamer's Wrath` / `Keeper of the Flame` unmodelled in PoB2 `0.25.0`; `Weaving Fire` & `Shared Teachings` unparsed in `ModCache.lua`.


### 2026-12-12 08:56 — Phase 3 Plan (Checkpoint 5a)
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0` (user-confirmed match)
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Archives available (tier / playstyle / date): none (`trained_archives: {}`)
- Key outputs / decision: Verified `--help` for `build`, `sim`, `best`; confirmed all candidate skills (`Tempest Flurry`, `Tempest Bell`, `Herald of Ice`, `Cobra Lash`, `Galvanic Rounds`, `Stormblast Bolts`, `Ice Shot`, `Lightning Arrow`) exist in `gems.json` + `Data/Skills/*.lua`. Prepared Checkpoint 5a sweep plan (`--playstyle sc`, `league_start` + `ssf`), awaiting approval.
- Open `[unverified]` items: `Herald of Chayula` / `Dreamer's Wrath` / `Keeper of the Flame` unmodelled in PoB2 `0.25.0`; sweep runtime (~1s/ep `[unverified]`).


### 2026-12-12 09:43 — Phase 3 Benchmark (Checkpoint 5b)
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Archives available (tier / playstyle / date): `map_elites_league_start_sc.json` (`2026-12-12 09:35:18`, 400 eps, 309 archetypes), `map_elites_ssf_sc.json` (`2026-12-12 09:41:56`, 12 eps `Shaman / Skeletal Storm Mage`)
- Key outputs / decision:
  - Chayula dropped per Exit Criterion #1 (`Herald of Chayula` / `Dreamer's Wrath` unmodelled in PoB2 `0.25.0`; Monk `Invoker` best was `Flameblast` 3.7 maps/hr).
  - Top modelled Softcore `league_start` builds simulated (`sim --playstyle sc`):
    1. `Druid / Shaman — Skeletal Storm Mage`: 737,901 DPS, 10,852 EHP, 100% T15 clear / 19.5 sim maps/hr (22.3 archive), 75% boss kill / 39.0s TTK, 100% mana uptime, Combined Sim 72.5; SSF (0 Div, 0 uniques): 588,608 DPS, 13,693 EHP, 90% boss kill / 22.9s TTK, 22.3 maps/hr.
    2. `Druid / Shaman — Skeletal Sniper`: 716,908 DPS, 8,911 EHP, 88% T15 clear / 15.7 sim maps/hr, 42% boss kill / 75.0s TTK, Combined Sim 52.6.
    3. `Druid / Shaman — Oil Barrage`: 372,282 DPS, 17,262 EHP, 75% T15 clear / 14.4 sim maps/hr, 58% boss kill / 61.5s TTK, Combined Sim 56.8 (channelling).
    4. `Huntress / Amazon — Ancestral Warrior Totem`: 363,417 DPS, 18,473 EHP, 62% T15 clear / 13.2 sim maps/hr, 33% boss kill / 92.1s TTK, 64% mana bottleneck, Combined Sim 37.8.
    5. `Ranger / Deadeye — Galvanic Rounds`: eliminated (4 boss buttons; 17% boss kill, 62% T15 clear, Combined Sim 32.6).
  - Recommending `Druid / Shaman — Skeletal Storm Mage` (same-class pivot: `Druid / Oracle` or `Shaman — Oil Barrage`), awaiting user approval before Phase 4.
- Open `[unverified]` items: `Enfolding Dawn` & rare `league_start` prices (`~1.24 Div` `[unverified — pre-Day-2 price]`); `poe2-engine build` CLI threw `NameError: name 'use_combos' is not defined` at `cli.py:1100` (used `poe2_find_build_for` / `train` instead).


### 2026-12-12 10:08 — Phase 3 Re-Rank (Non-Minion / Non-Totem + Transitions — Checkpoint 5c)
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - Excluded all minion and totem builds per user instruction.
  - Simulated `league_start → mid_game → endgame` transition exports in `--playstyle sc`:
    1. `Druid / Shaman — Oil Barrage` (1 map / 2–3 boss buttons, channelling): `league_start` (`sc` sweep): `372k` DPS, `17.3k` EHP, `75%` T15 / `14.4` sim (`22.5` arch) maps/hr, `58%` boss (`61.5s` TTK), `0` uniques → `endgame` (`sc` sim): `457k` DPS, `16.2k` EHP, `100%` T15 / `26.3` maps/hr, `75%` boss (`42.3s` TTK). Same-character `Shaman` transitions: `Detonate Dead` (`mid_game` `877k` DPS / `100%` kill), `Snap` (`endgame` `688k` DPS / `100%` kill), `Arc` (`endgame` `1.26M` DPS / `100%` kill / `10.3s` TTK).
    2. `Ranger / Deadeye — Fragmentation Rounds` (non-channelling Crossbow, T1/L1 unlock, 2 map / 5 boss buttons as exported): `league_start` (`balanced` export in `sc` sim): `145k` DPS, `34.6k` EHP, `100%` T15 / `20.7` maps/hr, `67%` boss (`74.9s` TTK) → `mid_game`: `565k` DPS, `19.5` maps/hr, `80%` boss (`36.1s` TTK) → `endgame` (`sc` sim): `855k` DPS, `28.1k` EHP, `100%` T15 / `34.5` maps/hr, `83%` boss (`29.3s` TTK). Same-character `Deadeye` swaps: `Rapid Shot` (`endgame` `sc` sim: `644k` DPS, `26.6` maps/hr, `100%` boss / `11.9s` TTK, `0` uniques, `1–3` buttons) or `Oil Barrage` (`endgame` `1.94M` DPS, `29.4` maps/hr).
  - Awaiting user pick between `Druid / Shaman — Oil Barrage` (strictly `<=3` buttons, `0` uniques at start) vs `Ranger / Deadeye — Fragmentation Rounds → Rapid Shot` (non-channelling crossbow, faster endgame clear, `Frag Rounds` export has 5 boss buttons).
- Open `[unverified]` items: `Deadeye — Fragmentation Rounds` has not yet been swept directly with `--playstyle sc` at `league_start` (simulated from `site/data` `balanced` export under `sc`); all item prices `[unverified — pre-Day-2 price]`.

- Additional `mid_game` (`sc` sim) checks on `Ranger / Deadeye`:
  - `Deadeye — Fragmentation Rounds` (`mid_game`): `581,127` DPS, `23,372` EHP, `100%` T15 / `27.0` maps/hr, `67%` boss (`48.7s` TTK), Combined `73.3`.
  - `Deadeye — Lightning Arrow` (`mid_game`): `165,135` DPS, `91,966` EHP (`73%` Deflect), `100%` T15 / `25.0` maps/hr, `100%` boss / `100%` survival (`28.9s` TTK), Combined `87.5` (`Painter's Servant`, 5 boss buttons as exported).


### 2026-12-12 10:42 — Phase 4 (Generate — Checkpoint 6)
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - Generated Act 1 → Endgame leveling pack (`poe2_generate_guide`: `leveling_shaman_essence_drain_20261212_102915`) and saved timestamped copies into `builds\20261212-104000_*`.
  - Saved `league_start` `Shaman — Essence Drain` (`builds\20261212-104000_shaman_essence_drain_league_start.xml`: 77,387 DPS, 45,985 EHP, 16.2 `sc` maps/hr, `Chaos Inoculation`, 0 uniques) and `mid_game` transition `Shaman — Detonate Dead` (`builds\20261212-104000_shaman_detonate_dead_mid_game.xml`: 876,619 DPS, 24,866 EHP, 18.2 maps/hr, 91.7% boss kill / 25.0s TTK, `The Taming`).
  - CLI `audit-pob` on both final XMLs: `Potential Stat-Padding Flags: None`. (`poe2_audit_pob` MCP wrapper threw `AttributeError: 'PoBDiffReport' object has no attribute 'to_dict'`.)
  - `%USERPROFILE%\Documents\My Games\Path of Exile 2\BuildPlanner` does not exist yet (`Test-Path: False`); awaiting approval before installing `.build` files.
- Open `[unverified]` items: `The Taming` and rare prices `[unverified — pre-Day-2 price]`; Desktop PoB 2 parity & in-game check pending Phase 5.


### 2026-12-12 10:50 — Phase 4 Install & Phase 5 Automated Checks (Checkpoint 7)
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - Backed up `%USERPROFILE%\Documents\My Games\Path of Exile 2\BuildPlanner\` to `.backups\20261212-104800_BuildPlanner\` and installed all 6 `.build` loadouts (`Shaman Essence Drain - 01..06`).
  - Phase 5 automated checks:
    - Red-text scan: 0 unparsed gems/weapon/armour/jewellery lines; only `Reactive Growth` (`Adapt to the highest Elemental Damage Type...`), `Avatar of Evolution` (`Adaptations have a duration of 5 seconds`), and Charm trigger lines (`Frozen/Stunned/Bleeding`) are unparsed in `ModCache.lua` (underestimates mitigation).
    - Rules: Spirit (`110/150` ED, `181/204` DD), Resists (`75/75/75/CI` ED, `75/75/75/75` DD), Passives/Ascendancy/WS (`111/6/24-23` ED, `115/8/0` DD) all legal; note optional `Dark Effigy` (ED) / `Flame Wall` (DD) can be omitted to stay strictly `<= 3` boss buttons.
    - `audit-pob`: `Potential Stat-Padding Flags: None` on both XMLs.
  - Awaiting user Desktop PoB 2 parity check (DPS, EHP, Spirit, resists) + approval to remove 6 stray `.build` copies from repo root.
- Open `[unverified]` items: Desktop PoB 2 parity check; in-game `.build` import check; external creator PoB reference check; live poe.ninja gear pricing.

- Desktop PoB 2 (`0.25.0`, Tree `1_0`) parity check on `20261212-104000_shaman_essence_drain_league_start`:
  - Spirit: `150` (`40` unreserved) vs MCP `150` (`40` unreserved) — `0.0%` diff (PASS).
  - Resists: `75/75/75/-7% (Immune)` vs MCP `75/75/75/-7%` — `0.0%` diff (PASS).
  - Mana Regen: `213.8/s` vs MCP `213.8/s` — `0.0%` diff (PASS).
  - EHP: `48,390` (`ES 10,124`) vs MCP `45,985` (`ES 9,834`) — `+5.23%` diff (`> 2%` threshold).
  - Full DPS: `70,656.2` (`Essence Drain 40,453` + `Dark Effigy Vile Effusion 30,203`) vs MCP `77,387.2` — `-8.70%` diff (`> 2%` threshold).
  - Warning: `1 Warnings` (`23/24` Weapon Set 2 passives used; harmless). Likely cause of >2% DPS/EHP delta: Desktop `0.25.0` vs embedded `v0.25.0-28-g63297b1` and/or `Configuration` boss preset. Awaiting user decision on parity & root `.build` cleanup.


### 2026-12-12 11:05 — Phase 5 Approved & Finalized
- Engine git HEAD: `c5182153951d7fdd052c70963b495707f8668c49` (`v1.0.0-6-gc518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0-9a094f8` (beta, Tree `1_0`)
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - User approved Phase 5 parity (`0.25.0-9a094f8` vs `v0.25.0-28-g63297b1`, 1 harmless WS2 passive warning) and cleanup.
  - Deleted 6 stray root `.build` copies; verified 6 backup `.build` files remain in `builds\20261212-104000_poe2_build_planner\` and 6 installed copies in `%USERPROFILE%\Documents\My Games\Path of Exile 2\BuildPlanner\`.
  - Final build: `Druid / Shaman — Essence Drain` (`league_start`, `0` uniques) → `Druid / Shaman — Detonate Dead` (`mid_game` transition); same-class pivot `Druid / Oracle` (or `Shaman — Oil Barrage`).
- Open `[unverified]` items: In-game `.build` import & map test; live poe.ninja 1.0 pricing; external creator PoB reference; Acts 5–6 Spirit/resist quest locations; `Reactive Growth` unparsed `10% less Elemental Damage taken` in `ModCache.lua`.


### 2026-12-12 14:52 — Engine Re-Check (`v1.0.0-11-g276824a2`)
- Engine git HEAD: `276824a29188d3e24033fc6dfdf92ea333a96734` (`v1.0.0-11-g276824a2`, 5 commits ahead of `c518215`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0-9a094f8`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Archives available (tier / playstyle / date): local `map_elites_{league_start,mid_game,ssf}_sc.json`; `site/data/builds_index.json` updated to `2,325` builds (`10,820` sims).
- Key outputs / decision:
  - Skill sync check: `SKILL.md` SHA256 `d4b8a6043c58c554` matches upstream (no sync needed).
  - Re-checked `2,325`-build `site/data` (non-minion, non-totem, non-channelling, non-reload):
    - `league_start`: `Druid / Shaman — Essence Drain` remains #1 (`77,387` DPS, `45,985` EHP, `0` uniques).
    - `mid_game` new contenders: `Shadow / Assassin — Poison Trap` (`856,572` DPS, `21.5` m/hr, `100%` kill `9.8s` TTK, `Constricting Command` + `Ming's Heart`) and `Witch / Blood Mage — Firestorm` (`652,754` DPS, `23.1` m/hr, `100%` kill `11.1s` TTK, `0` uniques).
  - Kept current `Druid / Shaman — Essence Drain → Detonate Dead` unless user requests switching to `Blood Mage — Firestorm` or `Assassin — Poison Trap`.


### 2026-12-12 20:26 — Regenerated Builds (`v1.0.0-17-g6a6e7552`)
- Engine git HEAD: `6a6e75522916f829da2730df8c7c411719acb465` (`v1.0.0-17-g6a6e7552`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0-9a094f8`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - Re-ran `poe2-engine guide --budget league_start --ascendancy Shaman --skill "Essence Drain" --iterations 12` after `fe4808e6` (`unlockConstraint` ghost-path fix) and `d519e71c` (Steiner solver).
  - Saved new timestamped artifacts (`builds\20261212-202500_*`) without overwriting `20261212-104000_*`:
    - Guide Stage 6 (`L92` ED): DPS improved `55,295` → `66,379` (`+20%`), EHP `26,035` → `26,724`, total respecs `61` → `56`, `sc` sim `92%` Pinnacle kill (`89.8s` TTK) & `100%` T15 clear (`15.1` maps/hr).
    - `mid_game` `Detonate Dead` (`Steiner` re-optimized): `784,797` DPS, `24,866` EHP, `100%` Pinnacle kill (`20.0s` TTK, `0` 1-shots), `100%` T15 clear & survival (`18.1` maps/hr), `Potential Stat-Padding Flags: None`.
    - `league_start` `Essence Drain` (`77,387` DPS, `45,985` EHP) unchanged from `20261212-104000`.
  - Zero `unlockConstraint` ghost nodes in all regenerated XMLs. Awaiting approval to overwrite `BuildPlanner\` `.build` files after backup.
- Open `[unverified]` items: In-game check of updated `.build` loadouts; live poe.ninja 1.0 pricing.

- Installed updated `20261212-202500` `.build` pack (6 files, `20:23:04`) into `%USERPROFILE%\Documents\My Games\Path of Exile 2\BuildPlanner\` after backing up to `.backups\20261212-202600_BuildPlanner\`.


### 2026-12-13 00:25 — Pre-Push Audit & Docs Cleanup
- Engine git HEAD: `6a6e75522916f829da2730df8c7c411719acb465` (`v1.0.0-17-g6a6e7552`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0-9a094f8`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - Backed up `.gitignore`, `docs\ENGINE-CHEATSHEET.md`, `INSTALL.md`, `builds\chayula-1.0-plan.md` to `.backups\20261213-002500_*`.
  - Updated `.gitignore` (OS/IDE/temp/secrets/`Pob2_image/`/`*.zip`/`*.bak`), added sanitized `.agents\mcp_config.example.json`, added `README.md`, updated `INSTALL.md` and `docs\ENGINE-CHEATSHEET.md`, and archived `builds\chayula-1.0-plan.md` notice.
  - Restored `docs\patch-notes-1.0.md` in git index (`git reset HEAD`); kept `.agents\mcp_config.json.bak` and `.backups\20261212-202600_BuildPlanner\*` unstaged/untracked from git while keeping files on disk.
  - Secret scan: 0 matches. Ready for commit & push to `origin/main`.

### 2026-12-13 00:35 — Review Findings & Phase 5 Re-Verification
- Engine git HEAD: `6a6e75522916f829da2730df8c7c411719acb465` (`v1.0.0-17-g6a6e7552`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0-9a094f8`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - Completed automated Phase 5 verification across `20261212-202500` artifacts (`unified_guide`, `L92`, `L65`, `detonate_dead_mid_game`): `0` bad nodes, `0` ghost nodes, `0` missing gems, `75/75/75/75%` resists, positive unreserved Spirit (`44`/`98`/`23`), `Potential Stat-Padding Flags: None` (`L92` and `DD`). Unparsed red lines limited to `Reactive Growth`, `Avatar of Evolution`, `Bhatair's Storm`, `Morgana, the Storm Seer`, `Bashing Beast` (Stage 3), and Charm triggers.
  - Proven Desktop vs Headless parity root cause on `104000_shaman_essence_drain_league_start.xml`: Headless `v0.25.0-28-g63297b1` computes `46,260.44` ED DoT (`+14.4%` vs Desktop `0.25.0-9a094f8` `40,452.9`), `9,834` ES (`-290`), `6,577` Evasion (`-313`). Corrected earlier note: `ENGINE_EVAL_XML` calls `loadBuildFromXML()` without extra injection; `enemyIsBoss="Pinnacle"`, `resistancePenalty=-60`, `inDemonForm=true` (`ifSkill="Demon Form"`), and 9 `quest*` (`defaultState=true`) flags come from PoB 2 `Modules/ConfigOptions.lua` defaults. Single data point only — do not apply `-8.70%` across `20261212-202500` or other builds.
  - Cosmetic cleanup: moved `## Template` to top of `builds\run-log.md`, redacted `%USERPROFILE%\` paths in `builds\run-log.md`, standardized `docs\ENGINE-CHEATSHEET.md` to `6a6e7552`, and updated `INSTALL.md` audit expectation wording.
- Open `[unverified]` items: Decision on `docs\patch-notes-1.0.md` (private repo vs untrack); optional Desktop PoB 2 check of `20261212-202500`; in-game `.build` import & map test; live `poe.ninja` pricing; creator-PoB reference check.

### 2026-12-13 00:50 — Untrack Patch Notes & Resolve Second Review Findings
- Engine git HEAD: `6a6e75522916f829da2730df8c7c411719acb465` (`v1.0.0-17-g6a6e7552`)
- Engine-embedded PoB 2 version / tree ID: `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- Desktop PoB 2 version: `0.25.0-9a094f8`
- `poe2-engine audit` result (PASS/PARTIAL/FAIL rows): 9 PASS, 0 PARTIAL, 0 FAIL
- Key outputs / decision:
  - Added `docs/patch-notes-1.0.md` to `.gitignore` and untracked via `git rm --cached` (local copy preserved on disk; earlier commits `a303292`..`9f1c570` retain history unless rewritten).
  - Verified all 6 unparsed items in XML + `GameData.nodes` + `ModCache.lua`: `Bhatair's Storm` (`15825`, regular Notable, Stages 5–6/`L92`), `Morgana, the Storm Seer` (`64770`, regular Notable, Stages 4–6/`L65`/`L92`), `Bashing Beast` (`8916`, regular Notable, Stage 3 only), `Reactive Growth` (`58646`, Shaman Ascendancy Notable), `Avatar of Evolution` (`61983`, Shaman Ascendancy Notable), and 3 `Rarity: MAGIC` Charms. Confirmed `0` unique items in all Essence Drain XMLs (`1` unique `The Taming` only in `detonate_dead_mid_game.xml`). Documented explicit accepted-exception candidates in `README.md`.
  - Documented accurate `ConfigOptions.lua` vs `leveling.py` `campaign_config_for_level()` behavior (`unified_guide.xml` shares one `<ConfigSet id="1">`, `L65.xml` writes `enemyLevel=65`, `resistancePenalty=-50`) and removed sweeping `~9%` generalization.
- Open `[unverified]` items: User sign-off on unparsed-line exceptions (or tree rebuild without regular notables); Desktop PoB 2 parity check of `20261212-202500` with matched Config/Quest flags; in-game `.build` import & map test; live `poe.ninja` pricing; creator-PoB reference check.