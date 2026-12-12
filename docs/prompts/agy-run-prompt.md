GOAL: Select, verify and export a PoE 2 1.0 league-start build for me, phase by phase. Softcore Trade, Conquerors of Wraeclast. Fast mapping and movement first, bosses second.

RUN MODE: interactive, approval per command. Do NOT use /goal or /swarm. Do NOT start subagents.

STEP 0 — Load test (read-only):
- Follow GEMINI.md. Activate poe2-build-selector. Activate poe2-chayula-architect only while Acolyte of Chayula is a candidate.
- Quote the first rule of the Safety section of GEMINI.md and name the skills you have loaded. If you cannot, STOP and report. → ✅ Step 0: <quote>, <skills>
- List MCP tools with their parameter schemas. If poe2_engine_status is missing → STOP.

PHASE 0 — Inventory (read-only):
- One table: agy CLI, engine git HEAD + latest upstream tag, engine-embedded PoB 2 version + tree ID, desktop PoB 2 version, upstream-skill diff (.agents\skills\poe2-build-engine\ vs mcp\poe2-build-engine\skills\poe2-build-engine\SKILL.md), MCP connection status.
- Record engine git HEAD as the rollback point in builds\run-log.md.
- Flag a version mismatch between the two PoB 2 copies and any upstream breaking changes.
→ ✅ Phase 0: <table>. STOP: I approve updates per row.

PHASE 1 — Update (approved rows only; backup first): git pull → pip install -e . → skill re-sync → poe2-engine update → desktop PoB 2 → poe2-engine audit.
- Run `--help` before using any option you have not verified. Paste the update watchlist and audit table into builds\run-log.md.
- If 1.0 data is not live in the engine, STOP and tell me to start the campaign from builds\chayula-1.0-plan.md.
→ ✅ Phase 1: <tree IDs, audit rows>. STOP.

PHASE 2 — Verify 1.0 data: poe2_engine_status; confirm Acolyte of Chayula, Invoker, Herald of the Dreamer, Herald of Chayula, Dreamer's Wrath, Unravelling, Tempest Flurry, Tempest Bell exist; list archives (tier / playstyle / date) and unparsed or 0-score mechanics. → ✅ Phase 2: <PASS/FAIL>. STOP.

PHASE 3 — Benchmark per poe2-build-selector §4: shortlist, scorecard, decision rule. Recommend ONE build plus a same-class pivot. → ✅ Phase 3: <scorecard>. STOP until I approve the pick.

PHASE 4 — Generate for the approved build only: L70 and L90 XMLs, share codes, guide with --ascendancy and --skill. Write to builds\ first. → ✅ Phase 4: <files>. STOP AND ASK before any install-to-game, and back up the BuildPlanner folder first.

PHASE 5 — Verify before playing per poe2-build-selector §4 step 7. All checks must pass, otherwise STOP and report. → ✅ Phase 5: <check table>.

RULES:
- Numbers only from tool output. Anything not confirmed by a tool → [unverified]. A 0 or red text means "not modelled", not "weak".
- Max 3 improve rounds per build.
- Append a run-log entry after every phase.

STOP AND ASK BEFORE: any update, install, git pull, poe2-engine update, overwrite of a non-backup file, delete, MCP-config change, install_poe2=True / --install-poe2, or any command outside the workspace.

FINAL OUTPUT: approved build, same-class pivot, Phase 5 table, file paths, open [unverified] items, and the in-game check I must do myself.
