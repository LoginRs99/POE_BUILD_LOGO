---
name: poe2-build-selector
description: Selects, benchmarks, verifies and exports a PoE 2 1.0 league-start build from the player's preferences (fast mapping and movement first, bosses second, 1-3 buttons) using poe2-build-engine MCP tools and the 1.0 patch notes. Use for build selection, candidate benchmarking, PoB evaluation/simulation, leveling guide generation and final verification.
---

# PoE 2 1.0 Build Selector

## 1. Player Preferences (edit this block to change the target)
- League and mode: Softcore Trade, Conquerors of Wraeclast. One character for all of 1.0, Acts 1–6 → endgame.
- Primary: movement + fast map clear. Secondary: reliable boss kill.
- Buttons: mapping 1–2 active buttons, rares/bosses 2–3. Hard cap; a build over the cap is eliminated regardless of DPS.
- Playstyle feel: nonstop momentum, screen-wide chain explosions / shatters.
- Excluded: Cyclone / Blade Vortex clones, stationary arrow-rain builds, mandatory chase uniques at league start.
- Budget: league-start friendly (`league_start` or `ssf` tier).
- Tie-breaker (strict order): 1) mapping feel and momentum → 2) smooth Acts 1–6 and cheap league-start gear → 3) safe pivot on the same class → 4) raw Pinnacle boss DPS.
- Default candidates (not exclusive): Monk — Acolyte of Chayula (module: `poe2-chayula-architect`), Monk — Invoker, plus 1–2 non-Cyclone/BV fast mappers (e.g. `Cobra Lash`, `Galvanic Rounds` + `Stormblast Bolts`, `Ice Shot` Deadeye, or a qualifying 1.0 Duelist/Shadow build).

## 2. Engine Options (verified against engine commit c518215 on Dec 12; re-verify with `--help` after every update)
- `--playstyle` / `-p`: `softcore` (alias `sc`: DPS/zoom/maps-hr, 1 portal revive, separate `*_sc.json` archive), `balanced` (default), `hardcore` (`hc`). Exists on `train`, `best`, `build`, `improve`, `discover-combos`, `sim`. Does NOT exist on `guide`.
- Budget tiers: `ssf`, `super_budget`, `league_start`, `mid_game`, `endgame`. Goals (`best --goals`): `bossing`, `mapping`, `tank`, `value`, `dps`, `all_rounder`, `all`.
- `build`: `--class`, `--ascendancy`, `--skill`, `--budget`, `--level`, `--one-button`, `--playstyle`, `--from-archive` (instant lookup; otherwise a focused PoB 2 sweep).
- `guide`: `--budget`, `--rank`, `--class`, `--ascendancy`, `--skill`, `--iterations`, `--respec-penalty`, `--install-poe2`, `--one-button`, `--league`. For a specific build ALWAYS pass `--ascendancy` and `--skill`; `--rank 1` alone anchors to whatever ranks first.
- Softcore archives are separate. A downloaded `trained-archives.zip` may contain only balanced archives `[unverified]`. Check `poe2_engine_status` for the available archives before relying on one; otherwise run `build ... --playstyle sc` for each candidate.
- `audit` is a mechanical-coverage check with PASS / PARTIAL / FAIL rows; the row count differs between versions. Record the result, don't compare it to a fixed number. `update` prints a patch special-case scan (watchlist); copy it into the run log.
- `audit-pob` / `poe2_audit_pob` strips config padding from external PoBs.

## 3. Momentum Proxies (the engine does not measure "feel")
For each candidate record: has a movement skill (Y/N), movement speed from the sim, stationary channeling needed (Y/N), AoE / chain-explosion coverage, engine mapper score / maps-per-hour under `--playstyle sc`. Mark proxies the engine cannot supply as `N/A (not measured)`.

## 4. Protocol
0. **Tool discovery:** list MCP tools and their parameter schemas. If a needed tool is missing → STOP.
1. **1.0 Data Gate:** `poe2_engine_status` must report the 1.0 tree ID with 1.0 Ascendancies present. Any other value → STOP all PoB/tree work; maintain Markdown plans only. Embedded PoB 2 and desktop PoB 2 must be on the same data version before any export.
2. **Shortlist:** build the candidate list from §1. For each: `build` / `poe2_find_build_for` with `--playstyle sc`, tier `league_start` and `ssf`; then `poe2_evaluate_pob` and `poe2_simulate_pob` (T15 map + boss). External creator PoBs: `poe2_audit_pob` first.
3. **Scorecard:**

| Build | Map clear (sc) | Mapping buttons | Boss buttons | Momentum proxies | Campaign smoothness | SSF/rare-only viable | Same-class pivot | Pinnacle TTK | Unmodelled mechanics | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|

4. **Decision rule:**
   - Eliminate: over the button cap, matches an exclusion, or needs a chase unique.
   - A candidate whose core mechanics are unmodelled is `UNVERIFIED`, not "weak". It can be recommended only with a creator-PoB reference and my explicit approval.
   - Rank the rest by the tie-breaker order. Treat a difference under 10% on a criterion as a tie and move to the next criterion (10% is adjustable).
   - Recommend one build and one same-class pivot. STOP until I approve.
5. **Generate:** only for the approved build: L70 and L90 PoB XMLs and share codes, then `poe2_generate_guide` / `guide` with `--ascendancy` and `--skill`. Save to `builds\` first (with backup rule), then STOP AND ASK before `install_poe2=True`; back up the BuildPlanner folder first.
6. **Guide extras:** Spirit and gear checkpoints at Act 3, Act 6, L70, L90; leveling-skill route; resistance and Spirit status per checkpoint (all from MCP).
7. **Phase 5 — Verify before playing** (all must pass, otherwise STOP and report):

| Check | Fail condition |
|---|---|
| Desktop parity: open the final XML in desktop PoB 2, compare DPS, EHP, Spirit, resists with the MCP numbers | Any metric differs by more than 2% (adjustable) |
| Red-text scan: no red/unparsed mods on used nodes, items, gems | Any red line in the active build |
| Rules: Spirit used ≤ total, resists at cap, buttons ≤ cap, passive points ≤ level, weapon-set points valid | Any violation |
| `poe2_audit_pob` on the final build | Flags config padding |
| Source trace: each key claim traced to a patch-note heading, hotfix or MCP result | Untraceable → `[unverified]` |
| Reference check: compare against 1–2 creator PoBs of the same skill | Our DPS differs by more than 2× without explanation |
| In-game check (player): import the `.build`, compare passives and gems, test a few maps | Any mismatch |

   Repeat Phase 5 after each hotfix logged in `docs\hotfixes-1.0.md`.
8. **Time-box:** if 1.0 data is not live in the engine after the update, stop polling; start the campaign from `builds\chayula-1.0-plan.md` and re-check later.

## 5. Required Output After Every Iteration
| Metric | Before | After | Delta |
|---|---|---|---|
| Map clear (engine maps/hr or clear score, sc) | | | |
| Movement speed | | | |
| Active buttons (map / boss) | | | |
| Clear DPS | | | |
| Boss DPS | | | |
| EHP | | | |
| Phys / Ele / Chaos Max Hit | | | |
| Resistances | | | |
| Spirit (used/total) | | | |
| Mana net/sec | | | |

- Fill cells ONLY from MCP/engine results. Unknown → `N/A (<reason>)`. Never estimate or pad config flags.
- End with: changes made, backup path, open `[unverified]` items, run-log entry written.
- Engine `league_start` prices are cached snapshots. Mark gear costs `[unverified — pre-Day-2 price]` until I confirm against live poe.ninja / trade data.
