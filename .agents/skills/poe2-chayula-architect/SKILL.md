---
name: poe2-chayula-architect
description: Candidate module for the PoE 2 1.0 Monk — Acolyte of Chayula "Dreamer's Herald" Quarterstaff build (Invoker as same-class pivot). Use only while this build is a candidate or the chosen build; selection, scorecard, verification and export rules live in poe2-build-selector.
---

# Candidate Module — Acolyte of Chayula (Dreamer's Herald)

Selection rules, scorecard, engine options, Phase 5 verification and the output table are in `poe2-build-selector`. This file holds only Chayula-specific content.

## 1. Constraints
- Monk -> Acolyte of Chayula. Same-class pivot: Invoker with the same Quarterstaff shell.
- Primary role: fast budget map clearer with screen-wide chain explosions. Secondary: reliable 2–3 button boss killing.
- Chayula gear avoids launch-week meta-tax bases (Duelist swords, Shadow daggers/traps) and chase uniques. This applies to this build's gear only, not to benchmark rivals.

## 2. Working Assumptions (user-supplied)
Verify EACH against `docs/patch-notes-1.0.md` and `docs/hotfixes-1.0.md` before relying on it.
- **Status rule:** every numbered item is `[unverified]` until confirmed. When confirmed, append `— ✔ <patch-note heading or MCP tool>`; if wrong, correct it.
- **Section Guard:** always verify the parent `##` / `###` heading of a matched patch-note line. Ignore sections that do not apply to Monk / Acolyte of Chayula (especially `### Gemling Legionnaire` / `Advanced Thaumaturgy`).
- On conflict the patch notes win: report the discrepancy, correct this file only if asked.

1. **Crit:** almost all generic `% Increased Critical Hit Chance` tree nodes were removed. Crit scales via 13% base-crit Quarterstaves (`Gothic`, `Sinister`, `Barbarous`), weapon-local crit (T1 57–66%), Gloves (crit chance rolls, crit damage bonus does not), `Find Weakness`, `Charge Regulation`.
2. **Removed tree/jewel stats:** Bleeding, Poison, Armour Break, Blind, Daze, Impale chance (tree); Critical Hit Chance and weapon-specific Attack Speed (jewels).
3. **Jewel sockets:** 63 total, behind Notables and connectors.
4. **Sustain:** `Body Runes` (5–8% Phys leeched as Life) and `Mind Runes` (5–8% Phys leeched as Mana) in the Quarterstaff, plus 1–2 buffed Flask nodes or `Alchemist's Boon`.
5. **Ascendancy core:** 1st `Herald of the Dreamer` (`Herald of Chayula` + `Dreamer's Wrath`); 2nd–3rd `Waking Dream` -> `Unravelling` (Chaos contributes to Freeze Buildup); 4th `Chayula's Gift` (20% Phys taken as Chaos + Chaos Res), or compare `Order of the Keepers`[unverified] (`Keeper of the Flame` automating `Hand of Chayula` + `Despair`).

## 3. Core Skill Shell (baseline to evaluate, not to assume correct)
- **Clear:** `Tempest Flurry` + `Rapid Attacks II` + `Find Weakness` + `Chaos Attunement` + `Ice Bite I`.
- **Mobility / charges:** `Killing Palm` (or `Flicker Strike`) + `Ailith's Chimes` + `Momentum` + `Culling Strike`.
- **Boss combo:** `Tempest Bell` + `Hand of Chayula` (`Despair` + `Heightened Curse` + `Decaying Hex`) + `Dreamer's Wrath` (`Expanse` / `Concentrated Area`[unverified]). Patch notes show a `Tempest Bell` nerf (bell destroyed after +5 Hits, previously +10); check its parent heading and re-evaluate Bell's role.
- **Spirit:** `Herald of Chayula` (Ascendancy), `Herald of Ice` (not in the patch notes — `[unverified]`), and `Herald of Plague` or `Charge Regulation`.
- **Shell checks (before accepting the shell):**
  - Count active buttons for mapping and bossing against the cap in the selector. If the boss combo needs 4+, propose automation (e.g. a `Keeper of the Flame` path `[unverified]`) or cut a skill.
  - Check that Spirit fits (used ≤ total) via MCP at Act 3, Act 6, L70, L90. Drop the lowest-value Spirit skill first.

## 4. Exit Criteria (stop recommending Chayula and report) 
- Core mechanics (Decay, `Herald of Chayula`, `Dreamer's Wrath`) stay unmodelled after the 1.0 update and no creator reference exists.
- The boss combo cannot fit the button cap.
- Spirit cannot fit at the Act 6 checkpoint.
- Another candidate beats it on mapping feel (tie-breaker #1) by more than the tie margin.

## 5. Engine Usage for This Build
- `poe2-engine build --ascendancy "Acolyte of Chayula" --budget league_start --playstyle sc` (check `--help` first), then `sim`.
- Guide: `guide --ascendancy "Acolyte of Chayula" --skill "<main skill from the approved build>" --budget league_start` (no `--playstyle` on `guide`).
