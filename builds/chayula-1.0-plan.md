# Dreamer's Herald — Acolyte of Chayula (PoE 2 1.0 Pre-Launch Plan)

> **Archival Notice (2026-12-12):** Kept for reference only. In PoB 2 `0.25.0` (`Tree 1_0`), `Herald of Chayula` and `Dreamer's Wrath` remained unmodelled in `Data/Skills/*.lua` (`N/A`), so under `poe2-chayula-architect` Exit Criterion #1 we pivoted to **Druid / Shaman — Essence Drain** (`league_start`) → **Detonate Dead** (`mid_game`). See `builds/run-log.md`.
> **Status:** `1.0 NOT LIVE` (PoB 2 is on `0.24.0` / tree `0_5`; 1.0 tree, `Herald of the Dreamer`, and `Dreamer's Wrath` are not yet in PoB 2).
> **Provisional Notice:** All numeric values, gem links, breakpoints, and progression stages below are **provisional** until PoB 2 1.0 data is live and simulated via MCP. Mechanics not explicitly confirmed in `docs/patch-notes-1.0.md` are tagged `[unverified]`.

---

## 1. Acts 1–6 Leveling Progression

### Ascendancy Progression (Acolyte of Chayula)
- **Ascendancy 1 (2 pts):** `Herald of the Dreamer` — grants `Herald of Chayula` (Reservation Skill; non-Herald Attack Hits inflict Decay; Consuming Decay via Killing Blows creates Chaos Damage explosions) and `Dreamer's Wrath` (Active Skill; triggers Herald explosions on living targets that have Decay) (`docs/patch-notes-1.0.md:1814`).
- **Ascendancy 2–3 (4–6 pts):** `Waking Dream` → `Unravelling` — `Unravelling` now requires `Waking Dream` and is a 4-option multi-choice Passive; select **"Your Chaos Damage also contributes to Freeze Buildup"** (`docs/patch-notes-1.0.md:1816-1818`).
- **Ascendancy 4 (8 pts):** `Chayula's Gift` — now also grants **20% of Physical Damage taken as Chaos Damage** (alongside Chaos Resistance scaling) (`docs/patch-notes-1.0.md:1824`).
  - *Alternative to test in PoB once 1.0 is live:* `Order of the Keepers`[unverified] (grants `Keeper of the Flame` Companion that uses socketed Quarterstaff Attacks, `docs/patch-notes-1.0.md:1810`) + `Shared Teachings` (`docs/patch-notes-1.0.md:1812`) `[unverified]`.

### Act-by-Act Milestones
- **Act 1:** Start Monk with Quarterstaff `[unverified]`. Transition into `Alchemist's Boon` once Tier 4 Persistent Buff Gems are available (`docs/patch-notes-1.0.md:2358`, exact Act `[unverified]`).
- **Act 2–3:** Unlock `Tempest Flurry` (third and fourth strikes deal 15% more damage at all levels, `docs/patch-notes-1.0.md:2324`), `Tempest Bell`, and `Killing Palm` (dashes and strikes 2–4 additional valid targets at gem levels 1–20, `docs/patch-notes-1.0.md:2318`) `[exact act availability unverified]`. Take 1st Ascendancy (`Herald of the Dreamer`) when Trial is reached `[unverified]`.
- **Act 4–5:** Add `Hand of Chayula` (100% base Attack Speed, 0.5s Added Attack Time, `docs/patch-notes-1.0.md:2314`) with `Despair` (20% more Area of Effect, `docs/patch-notes-1.0.md:1528`), `Heightened Curse` (Tier 5 Support Gem, `docs/patch-notes-1.0.md:2788`), and `Decaying Hex` (Profane Decay now applies a non-damaging Debuff inflicting Decay over Time, `docs/patch-notes-1.0.md:2710`) `[exact act availability unverified]`.
- **Act 6 / Early Maps:** Complete `Waking Dream` → `Unravelling` (Chaos-to-Freeze) and `Chayula's Gift` `[exact trial timing unverified]`. Transition to 13% base-crit Quarterstaff bases (`Barbarous Quarterstaff`, `Sinister Quarterstaff`, `Gothic Quarterstaff` — all 1.3 APS, 13% base crit, `docs/patch-notes-1.0.md:3165, 3171, 3173`; `Runemastered Gothic Quarterstaff` is 1.5 APS, `docs/patch-notes-1.0.md:3177`) `[level requirements unverified]`.

### Tree & Sustain Guidelines (Provisional)
- **Crit:** Almost all generic `% Increased Critical Hit Chance` passive tree nodes were removed (`docs/patch-notes-1.0.md:1923`). Scale Crit via 13% base-crit Quarterstaves, local Crit on weapon, Crit Chance on Gloves (`docs/patch-notes-1.0.md:3271`), `Find Weakness`, and `Charge Regulation`.
- **Jewels:** 63 Jewel Sockets total, located behind Notables and connectors rather than attribute highways (`docs/patch-notes-1.0.md:1873`). Do **not** plan around Critical Hit Chance or weapon-specific Attack Speed on jewels — both can no longer roll on jewels (`docs/patch-notes-1.0.md:3313, 3315`).
- **Sustain:** Socket `Body Runes` (5–8% Phys leeched as Life, `docs/patch-notes-1.0.md:3085`) and `Mind Runes` (5–8% Phys leeched as Mana, `docs/patch-notes-1.0.md:3095`) in Quarterstaff; pick up buffed Flask nodes (Life Recovery from Flasks ~2x / 20%, Mana Flask Recovery Rate ~2.5x / 25%, Flask charges/sec ~2.5x / 0.25, fixed duration, `docs/patch-notes-1.0.md:1929-1935`).

---

## 2. Gem Links per Stage

> **Note:** Exact Act/level availability for each gem is `[unverified]` unless explicitly stated in `docs/patch-notes-1.0.md`. Support counts and Spirit totals are **provisional** until simulated in PoB 2 1.0.

### Stage A — Early Campaign (Acts 1–3 `[unverified]`)
- **Primary Clear:** `Tempest Flurry` + `Rapid Attacks II` (20% increased Attack Speed, `docs/patch-notes-1.0.md:2896`, `[act availability unverified]`) + `Momentum` `[unverified]`
- **Boss / Single Target:** `Tempest Bell` `[unverified]` + `Concentrated Area` `[unverified]`
- **Mobility / Cull:** `Killing Palm` (`docs/patch-notes-1.0.md:2318`) + `Culling Strike` `[unverified]`
- **Persistent Buffs (Spirit):** `Alchemist's Boon` (Tier 4 Persistent Buff Gem, 0.40–0.67 Flask Charges/sec at levels 4–20, `docs/patch-notes-1.0.md:2358`), `Herald of Chayula` (via `Herald of the Dreamer`, `docs/patch-notes-1.0.md:1814`)

### Stage B — Mid Campaign to Endgame Transition (Acts 4–6 `[unverified]`)
- **Primary Clear:** `Tempest Flurry` + `Rapid Attacks II` + `Find Weakness` (inflicts 5 Critical Weakness on Hit against Enemies on Full Life, `docs/patch-notes-1.0.md:2600`) + `Chaos Attunement` (20% of Damage as extra Chaos Damage, no longer has 50% less non-Chaos Damage, `docs/patch-notes-1.0.md:2672`) + `Ice Bite I` (25% of Damage as Cold Damage for 6s on Freezing an Enemy, `docs/patch-notes-1.0.md:2794`)
- **Boss / Curse Setup:** `Hand of Chayula` + `Despair` + `Heightened Curse` (Tier 5 Support Gem, `docs/patch-notes-1.0.md:2788`) + `Decaying Hex` (inflicts Decay over Time, `docs/patch-notes-1.0.md:2710`)
- **Decay Detonator:** `Dreamer's Wrath` (granted by `Herald of the Dreamer`, `docs/patch-notes-1.0.md:1814`) + `Expanse` (100% increased AoE, Increased AoE Support Family, `docs/patch-notes-1.0.md:2750`) / `Concentrated Area` `[unverified]`
- **Bell:** `Tempest Bell` `[unverified]` + `Concentrated Area` `[unverified]`
- **Mobility / Power Charges:** `Killing Palm` (or `Flicker Strike`: 35% reduced target-find distance beyond first flicker, `docs/patch-notes-1.0.md:2308`) + `Ailith's Chimes` (grants a Power Charge when expending Combo, `docs/patch-notes-1.0.md:2594`) + `Momentum` `[unverified]` + `Culling Strike` `[unverified]`
- **Spirit Setup (Provisional):** `Herald of Chayula` + `Herald of Ice` `[unverified]` + `Charge Regulation` (27–30% increased Crit Chance with Power Charge at gem levels 14–20, 18–19% increased Skill Speed with Frenzy Charge, `docs/patch-notes-1.0.md:2368`) or `Herald of Plague` (`docs/patch-notes-1.0.md:2378`).

---

## 3. Budget Rare Gear Affixes per Slot (Priority Order)

> **Guardrail:** Rare / low-cost gear only, no mandatory uniques. Affix tiers and exact numeric roll ranges not in `docs/patch-notes-1.0.md` are marked `[unverified]`.

1. **Weapon (Quarterstaff — `Gothic`, `Sinister`, or `Barbarous` 13% base crit, `docs/patch-notes-1.0.md:3165, 3171, 3173`)**
   1. Increased Local Critical Hit Chance (T1: 57–66%, `docs/patch-notes-1.0.md:3265`)
   2. Local Physical Damage (`% Increased Physical Damage` / `Adds Physical Damage`, noting 2H added mods reduced ~9%, `docs/patch-notes-1.0.md:3129`) `[tier/values unverified]`
   3. Attack Speed `[tier/values unverified]`
   4. Critical Damage Bonus `[tier/values unverified]`
   5. Rune Sockets: `Body Rune` (5–8% Phys leeched as Life, `docs/patch-notes-1.0.md:3085`) + `Mind Rune` (5–8% Phys leeched as Mana, `docs/patch-notes-1.0.md:3095`)
2. **Gloves**
   1. Critical Hit Chance (newly rollable on Gloves in 1.0, `docs/patch-notes-1.0.md:3271`; Critical Damage Bonus can **no longer** roll on Gloves, `docs/patch-notes-1.0.md:3269`)
   2. Attack Speed `[unverified]`
   3. Flat Added Physical / Elemental Damage to Attacks `[unverified]`
   4. Maximum Life / Energy Shield / Evasion `[unverified]`
   5. Elemental / Chaos Resistances `[unverified]`
3. **Body Armour**
   1. Spirit (if needed for `Herald of Chayula` + `Herald of Ice` + `Charge Regulation` `[unverified]`)
   2. Maximum Life (T1 Body Armour Life buffed to +225–250, `docs/patch-notes-1.0.md:3273`)
   3. Evasion / Energy Shield `[unverified]`
   4. Elemental / Chaos Resistances `[unverified]`
4. **Helmet**
   1. Maximum Life / Energy Shield / Evasion `[unverified]`
   2. Elemental / Chaos Resistances `[unverified]`
   3. Critical Hit Chance / Accuracy / Attributes `[unverified]`
5. **Boots**
   1. Movement Speed `[unverified]`
   2. Maximum Life / Energy Shield / Evasion `[unverified]`
   3. Elemental / Chaos Resistances `[unverified]`
6. **Amulet**
   1. Spirit `[unverified]`
   2. `+Level of Melee / Attack Skills` `[unverified]`
   3. Critical Damage Bonus / Critical Hit Chance `[unverified]`
   4. Maximum Life & Attributes (Dex/Int) `[unverified]`
7. **Rings (x2)**
   1. Flat Added Physical / Chaos / Cold Damage to Attacks `[unverified]`
   2. Elemental / Chaos Resistances `[unverified]`
   3. Maximum Life & Attributes `[unverified]`
8. **Belt**
   1. Maximum Life `[unverified]`
   2. Elemental / Chaos Resistances `[unverified]`
   3. Flask Recovery / Charges `[unverified]`

---

## 4. Trade Filter Checklist (Stat Filters & Breakpoints — No Prices)

> **Provisional:** Breakpoints below are pre-PoB targets and must be verified once PoB 2 1.0 is live.

- **Quarterstaff:**
  - Base Type: `Barbarous Quarterstaff`, `Sinister Quarterstaff`, `Gothic Quarterstaff`, `Runeforged Gothic Quarterstaff`, or `Runemastered Gothic Quarterstaff` (13% base Critical Hit Chance, `docs/patch-notes-1.0.md:3165, 3171, 3173-3177`).
  - Local `Increased Critical Hit Chance` (target ≥ 40% `[provisional]`; T1 is 57–66%, `docs/patch-notes-1.0.md:3265`).
  - Physical DPS `[provisional]` + at least 2 Rune Sockets (for `Body Rune` + `Mind Rune`, `docs/patch-notes-1.0.md:3085, 3095`).
- **Gloves:**
  - `Increased Critical Hit Chance` (`docs/patch-notes-1.0.md:3271`) — do **not** search for Critical Damage Bonus on Gloves (removed, `docs/patch-notes-1.0.md:3269`).
  - `Increased Attack Speed` `[unverified]` + Life / Resistances.
- **Jewels:**
  - Search `Increased Critical Damage Bonus`, `Increased Effect of Ailments from Critical Hits` (`docs/patch-notes-1.0.md:3279`), and generic `Increased Attack Speed` (`docs/patch-notes-1.0.md:3313`).
  - Do **not** filter for `Critical Hit Chance`, weapon-specific `Attack Speed`, or weapon/skill-specific `Critical Damage Bonus` (all removed from jewels, `docs/patch-notes-1.0.md:3277, 3313, 3315`).
- **Resistances & Life (Armor/Jewellery):**
  - Elemental Resistances: cap at 75% `[unverified]` across Helmet, Body Armour, Boots, Rings, Belt.
  - Chaos Resistance: leverage `Chayula's Gift` (20% Phys taken as Chaos + Chaos Res, `docs/patch-notes-1.0.md:1824`) `[exact cap/value unverified]`.
  - Spirit: enough on Amulet / Body Armour to run `Herald of Chayula` + `Herald of Ice` + `Charge Regulation` (or `Alchemist's Boon`) `[exact Spirit cost unverified]`.
