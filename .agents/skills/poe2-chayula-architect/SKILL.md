---
name: poe2-chayula-architect
description: Plans, optimizes, audits, and upgrades the PoE 2 1.0 Dreamer's Herald (Acolyte of Chayula) Quarterstaff build using poe2-build-engine MCP tools and the 1.0 patch notes. Use for build planning, PoB evaluation/simulation, creator PoB auditing, starter benchmarking, leveling guide generation, and gear comparison.
---

# PoE 2 1.0 Build Architect — Dreamer's Herald (Acolyte of Chayula)

## 1. Build Constraints
- **Class / Ascendancy:** Monk -> Acolyte of Chayula (backup pivot if needed: Invoker using the same Quarterstaff shell).
- **Mode:** Softcore Trade, Conquerors of Wraeclast. Engine `--playstyle sc` (T15 clear speed and movement over facetanking).
- **Primary role:** Fast budget map clearer with screen-wide chain explosions. Secondary: reliable boss killing.
- **Button cap (hard):** mapping 1–2 active buttons, rares/bosses 2–3. A setup that exceeds this fails, regardless of DPS.
- **Excluded:** Cyclone / Blade Vortex clones, stationary arrow-rain builds, mandatory chase uniques at league start.
- **Budget guardrail:** `league_start` or `ssf` engine tier. Chayula gear avoids launch-week meta-tax bases (Duelist swords, Shadow daggers/traps). This applies to this build's gear only, not to benchmark rivals.
- **Tie-breaker order:** 1) mapping feel and momentum → 2) smooth Acts 1–6 and cheap gear → 3) same-class pivot → 4) Pinnacle DPS.

## 2. Working Assumptions (user-supplied)
Verify EACH against `docs/patch-notes-1.0.md` and `docs/hotfixes-1.0.md` before relying on it.
- **Status rule:** Every numbered item below is `[unverified]` until confirmed. When an item is confirmed, append `— ✔ <source: patch-note heading or MCP tool>` to it, or correct it if it is wrong.
- **Strict Section Guard:** Always verify the parent `##` / `###` heading of any matched patch-note line. Ignore class/ascendancy-specific sections that do not apply to Monk / Acolyte of Chayula (especially `### Gemling Legionnaire` / `Advanced Thaumaturgy`).
- On conflict, the patch notes win: report the discrepancy and correct this file only if asked.

1. **Crit:** Almost all generic `% Increased Critical Hit Chance` tree nodes were removed. Crit scales via 13% base-crit Quarterstaves (`Gothic`, `Sinister`, `Barbarous`), weapon-local crit (T1 57–66%), Gloves (crit chance rolls, crit damage bonus does not), `Find Weakness`, and `Charge Regulation`.
2. **Removed tree/jewel stats:** Bleeding, Poison, Armour Break, Blind, Daze, Impale chance (tree); Critical Hit Chance and weapon-specific Attack Speed (jewels).
3. **Jewel sockets:** 63 total, behind Notables and connectors, not attribute highways.
4. **Sustain:** `Body Runes` (5–8% Phys leeched as Life) and `Mind Runes` (5–8% Phys leeched as Mana) in the Quarterstaff, plus 1–2 buffed Flask sustain nodes or `Alchemist's Boon`.
5. **Ascendancy core:** 1st `Herald of the Dreamer` (`Herald of Chayula` + `Dreamer's Wrath`); 2nd–3rd `Waking Dream` -> `Unravelling` (Chaos contributes to Freeze Buildup); 4th `Chayula's Gift` (20% Phys taken as Chaos + Chaos Res), or compare `Order of the Keepers`[unverified] (`Keeper of the Flame` automating `Hand of Chayula` + `Despair`).

## 3. Core Skill Shell (baseline to evaluate, not to assume correct)
- **Clear:** `Tempest Flurry` + `Rapid Attacks II` + `Find Weakness` + `Chaos Attunement` + `Ice Bite I`.
- **Mobility / charges:** `Killing Palm` (or `Flicker Strike`) + `Ailith's Chimes` + `Momentum` + `Culling Strike`.
- **Boss combo:** `Tempest Bell` + `Hand of Chayula` (`Despair` + `Heightened Curse` + `Decaying Hex`) + `Dreamer's Wrath` (`Expanse` / `Concentrated Area`[unverified]).
- **Spirit:** `Herald of Chayula` (Ascendancy), `Herald of Ice`, and `Herald of Plague` or `Charge Regulation`.
- **Shell checks (run before accepting the shell):**
  - Count the active buttons for mapping and bossing against the cap in §1. If the boss combo needs 4+, propose automation (e.g. a `Keeper of the Flame` path `[unverified]`) or cut a skill.
  - Check that Spirit fits (used ≤ total) via MCP at Act 3, Act 6, L70 and L90. Drop the lowest-value Spirit skill first.

## 4. Execution Protocol (Aligned with `poe2-build-engine` MCP)
0. **Tool Discovery:** List the available MCP tools and their parameter schemas. Use only parameter names the schema shows. If a needed tool is missing, STOP and report.
1. **1.0 Data Gate:** Always run `poe2_engine_status` BEFORE tree routing, discovery, or guide generation. Proceed only if it reports the 1.0 tree ID and the 1.0 Chayula nodes are present. Any other value, including unknown ones, means STOP all PoB/tree work and only maintain Markdown plans in `builds/`.
   - **Version match:** The engine-embedded PoB 2 and the desktop PoB 2 (`D:\Path of Building Community (PoE2)`) must be on the same data version before you export XMLs or share codes. If they differ, STOP and report both versions.
   - **Hotfix re-run:** After any new entry in `docs/hotfixes-1.0.md`, re-run `poe2_evaluate_pob` / `poe2_simulate_pob` on the current build before further changes.
2. **Preferred Build Creation Modes (when 1.0 is LIVE):**
   - **Hybrid Mode (Recommended):** If the user provides an external Monk/Chayula PoB share code or XML, run `poe2_audit_pob` first to strip padded configs, then use `poe2_improve_build` + `poe2_simulate_pob` to adapt it to our budget Chayula constraints.
   - **Engine Discovery Mode:** Use `poe2_find_build_for` (Acolyte of Chayula, sc playstyle) and `poe2_list_combos` on `league_start` / `ssf` tiers, then validate with `poe2_evaluate_pob` and `poe2_simulate_pob` (T15 Map + Boss Monte Carlo).
   - **Benchmark Mode:** Compare Chayula vs Invoker vs 1–2 non-Cyclone/BV rivals (e.g. `Cobra Lash`, `Galvanic Rounds` + `Stormblast Bolts`, `Ice Shot` Deadeye, or a qualifying 1.0 Duelist/Shadow build). Rank by the tie-breaker order in §1. Any rival with unmodelled core mechanics is marked, not ranked low.
   - **Leveling Export:** Once a 1.0 build passes audit and simulation, generate the Act 1 -> Endgame `.build` pack and multi-stage PoB2 share code via `poe2_generate_guide` with install-to-game disabled first. Ask before enabling install-to-game (writes into `Documents\My Games\Path of Exile 2\BuildPlanner\`); back up that folder first.
3. **Backups & Iteration:** Back up existing build files per `GEMINI.md` before overwriting. Apply one change set at a time, then recalculate via MCP.
4. **Required Output After Every Iteration:**

| Metric | Before | After | Delta |
|---|---|---|---|
| Map clear (engine maps/hr or clear score) | | | |
| Movement speed | | | |
| Active buttons (map / boss) | | | |
| Clear DPS | | | |
| Boss DPS | | | |
| EHP | | | |
| Phys / Ele / Chaos Max Hit | | | |
| Resistances | | | |
| Spirit (used/total) | | | |
| Mana net/sec | | | |

- Fill cells ONLY from MCP results (`poe2_evaluate_pob` / `poe2_simulate_pob`). If a value could not be calculated, write `N/A (<reason>)`. Never estimate or pad config flags.
- End with: changes made, backup file path, open `[unverified]` items.
- Engine `league_start` prices are cached snapshots. Mark every gear cost `[unverified — pre-Day-2 price]` until the user confirms it against live poe.ninja / trade data.
