GOAL: Select, verify and export my PoE 2 1.0 league-start build, phase by phase. Softcore Trade, Conquerors of Wraeclast. Fast mapping and movement first, bosses second.

RUN MODE
- Interactive `agy` with approval per command. Do NOT use /goal or /swarm. Do NOT start subagents.
- You run read-only commands yourself. At every ⏸ CHECKPOINT you STOP, send the report below, and wait for my reply. Never continue past a checkpoint on your own.
- English. No greetings, preamble or closing summaries. Tables over prose.

BINDING FILES (read them now)
- GEMINI.md (scope, ground truth, safety, stop-and-ask list, run log). Follow it.
- .agents\skills\poe2-build-selector\SKILL.md (my preferences, hard filters, engine options, scorecard, decision rule, Phase 5). Activate it.
- .agents\skills\poe2-chayula-architect\SKILL.md. Activate it ONLY while Acolyte of Chayula is a candidate or the pick.
- docs\ENGINE-CHEATSHEET.md (options verified Dec 12; re-verify with --help after any update), docs\patch-notes-1.0.md, docs\hotfixes-1.0.md, builds\chayula-1.0-plan.md, builds\run-log.md.
If these files and this prompt conflict, report the conflict at the next checkpoint; do not pick silently.

ALREADY VERIFIED BY ME (Dec 12, do not re-run; report only if a new output contradicts it)
- Engine git HEAD c5182153951d7fdd052c70963b495707f8668c49 (v1.0.0-6-gc518215), equal to origin/main after `git fetch`.
- Local upstream engine skill is identical (SHA256 D4B8A604…) to the engine's copy. No skill re-sync needed.
- Execution Policy CurrentUser RemoteSigned; venv activation works. `.agents\mcp_config.json` points to the venv `poe2-engine-mcp.exe`.
- `--playstyle/-p` exists on `build`; `guide` has none. Workspace is a git repo (commit v0.1 plus uncommitted v2 files).

HARD RULES
1. Numbers (DPS, EHP, Spirit, resists, maps/hr) only from tool output. Anything unconfirmed → [unverified]. A 0 or red unparsed text means "not modelled", never "weak".
2. NEVER invent CLI flags, MCP parameters, cmdlets, mechanics or names. Run `--help` / read the tool schema before using an option for the first time.
3. STOP AND ASK BEFORE: any update or install, `git pull`, `poe2-engine update`, overwriting a non-backup file, deleting anything, changing MCP config, `install_poe2=True` / `--install-poe2`, any command outside the workspace. Back up first (GEMINI.md backup rules).
4. A failed command: STOP, report the exact error. Retry at most once with a corrected form; never work around it by editing engine source.
5. Long-running commands (sweeps, simulations): before starting, state the command, the number of candidates and what you expect; print a one-line ✅ progress after each candidate; if one produces no output for 10 minutes (adjustable), stop and report.
6. Max 3 `improve` rounds per build. Append a run-log entry (builds\run-log.md) at every checkpoint.
7. Commands are PowerShell 7 (`pwsh`) only.

CHECKPOINT REPORT FORMAT (use at every ⏸)
```text
⏸ CHECKPOINT <n> — <title>
Done: ✅ <step> … (one line each)
Results: <table, from tool output only>
Problems / [unverified]: <list or "none">
Decision needed: <what I must approve, with options A/B, or "none">
Next if approved: <exact next step and commands>
```
My replies: "approve" / "approve with changes: …" / "stop" / pasted data.

STEP 0 — Load test (read-only)
- Quote the first rule of the Safety section of GEMINI.md and name the skills you have loaded. If you cannot, STOP and report.
- List the MCP tools with their parameter schemas. If poe2_engine_status is missing → STOP.
- Check that these files exist: the 7 files above plus .agents\skills\poe2-build-selector\SKILL.md. Use Test-Path; do not rely on a search tool.
⏸ CHECKPOINT 0 — Load test result. Then wait.

PHASE 0 — Inventory (read-only)
- Run `git -C mcp\poe2-build-engine fetch` and `git log --oneline HEAD..origin/main` (cheap re-check; empty = still current).
- Activate the venv; read the PoB 2 tree version from the title of `poe2-engine audit` (read-only); record the full PASS/PARTIAL/FAIL table.
- List archives in mcp\poe2-build-engine\data\cache (name, size, date). Call poe2_engine_status and compare tree ID and archives with the CLI output.
- Ask me for: the desktop PoB 2 version (from its About/Help screen; you cannot read it).
⏸ CHECKPOINT 1 — Inventory table: Component | Current | Latest | Update needed | Risk (rows: engine, engine-embedded PoB 2 + tree ID, desktop PoB 2, archives, MCP connection). Mark "update needed" only for rows with a real difference. Ask me for the desktop PoB 2 version here.

PHASE 1 — Update (approved rows only)
Expected scope: only `poe2-engine update` (PoB 2 data pull) and my desktop PoB 2 update. `git pull`, `pip install -e .` and skill re-sync only if CHECKPOINT 1 showed a real difference.
- Back up per GEMINI.md, record the rollback point (engine git HEAD) in run-log.
⏸ CHECKPOINT 2 — Update approval: list the exact commands, what they write, and the rollback. Wait for my "approve".
- After approval: run `poe2-engine update`; copy its tree version, counts and patch watchlist verbatim into run-log; run `poe2-engine audit`.
- My task (tell me): update desktop PoB 2 and tell you its version afterwards.
⏸ CHECKPOINT 3 — Post-update report. Table: engine-embedded tree ID, desktop PoB 2 version, audit rows, watchlist, archives (tier / playstyle / date). Verdict: "1.0 LIVE in engine" PASS/FAIL, using the Data Gate in the selector skill (tree_version not `0_5` AND the 1.0 Chayula nodes exist). If FAIL: STOP, tell me to start the campaign from builds\chayula-1.0-plan.md, and give a re-check command. Do not force anything.

PHASE 2 — Verify 1.0 data (only if Checkpoint 3 = PASS)
- Confirm these exist in the engine data: Acolyte of Chayula, Invoker, Herald of the Dreamer, Herald of Chayula, Dreamer's Wrath, Unravelling, Herald of Ice, Tempest Flurry, Tempest Bell. List unparsed or 0-score mechanics.
⏸ CHECKPOINT 4 — Table: name | found Y/N | source; unmodelled mechanics. Wait.

PHASE 3 — Benchmark (selector skill §4, steps 2–4)
- Candidates: Chayula, Invoker, plus 1–2 non-Cyclone/BV fast mappers from selector §1. Check `--help` for `build`, `sim`, `best` before use. Use `--playstyle sc`, tier league_start (and ssf).
- Softcore archives may be missing: if poe2_engine_status shows no `sc` archives, a `build` sweep per candidate is needed. Report the expected cost at CHECKPOINT 5a first.
⏸ CHECKPOINT 5a — Plan: candidate list, exact commands, expected duration/cost. Wait for "approve".
- Then run per rule 5 (progress line after each candidate).
⏸ CHECKPOINT 5b — The scorecard from selector §4 step 3, momentum proxies, decision rule applied step by step. Recommend ONE build plus a same-class pivot. Wait for my approval of the pick. If you recommend Chayula, state which exit criteria in its skill were checked.

PHASE 4 — Generate (approved build only)
- Produce L70 and L90 PoB XMLs and share codes, then `guide` / poe2_generate_guide with `--ascendancy` and `--skill` (no --rank 1 alone; `guide` has no --playstyle). Write to builds\ with a timestamped backup name. Spirit and gear checkpoints at Act 3, Act 6, L70, L90 and a leveling-skill route, all from MCP.
⏸ CHECKPOINT 6 — Files written (paths), the metrics table from selector §5, and the exact install command. Ask approval and tell me to confirm a BuildPlanner backup. Do NOT install yet.
- After my "approve": back up Documents\My Games\Path of Exile 2\BuildPlanner\ (timestamped copy inside the workspace .backups), then install (`install_poe2=True` / `--install-poe2`).

PHASE 5 — Verify before playing (selector §4 step 7)
- Run every check you can (red-text scan, rules, `poe2_audit_pob` on the final build, source trace, reference check). My tasks: desktop PoB 2 parity check (I open the final XML and send you DPS, EHP, Spirit, resists) and the in-game check.
⏸ CHECKPOINT 7 — Check table: Check | Result | Evidence | PASS/FAIL. Any FAIL: stop and propose the fix; do not edit anything without approval.

FINAL OUTPUT (after CHECKPOINT 7 passes)
- Approved build and same-class pivot, Phase 5 table, file paths, open [unverified] items, my remaining tasks (in-game check, loot filter FilterBlade/NeverSink, re-price gear once poe.ninja has 1.0 data, repeat Phase 5 after each hotfix logged in docs\hotfixes-1.0.md).

START NOW: run STEP 0, send CHECKPOINT 0, and wait for my reply. Do not start PHASE 0 before I answer.
