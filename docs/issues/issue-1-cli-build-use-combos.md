# Issue 1: `poe2-engine build` (without `--from-archive`) raises `NameError: name 'use_combos' is not defined`

**Target repository:** `https://github.com/JoeMarsh/Pathofexile2BuildEngine/issues/new`  
**Suggested title:** `[Bug] poe2-engine build raises NameError: name 'use_combos' is not defined (cli.py:1100)`

---

## Body (copy everything below this line)

### Summary
Running `poe2-engine build` without `--from-archive` crashes immediately before training starts with `NameError: name 'use_combos' is not defined` at `src/poe2_engine/cli.py:1100`.

### Environment
- **Repository:** `JoeMarsh/Pathofexile2BuildEngine`
- **Commit:** `6a6e75522916f829da2730df8c7c411719acb465` (`v1.0.0-17-g6a6e7552`, clean working tree on `main` and `poe2-1.0-prep`)
- **PoB2 / Tree:** `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- **OS / Shell:** Windows (PowerShell 7)

### Steps to Reproduce
Run any `poe2-engine build` command without `--from-archive`:

```powershell
.\.venv\Scripts\poe2-engine.exe build --ascendancy Shaman --skill "Essence Drain" --budget league_start --episodes 1 --iterations 1 --top 1
```

### Actual Output (Traceback)
```text
⠋ Searching best Shaman / Essence Drain (league_start) across 8 workers...
┌───────────────────── Traceback (most recent call last) ─────────────────────┐
│ ...\mcp\poe2-build-engine\src\poe2_engine\cli.py:1100 in build              │
│                                                                             │
│   1097 │   │   │   │   one_button=one_button,                               │
│   1098 │   │   │   │   playstyle=eff_playstyle,                             │
│   1099 │   │   │   │   char_level_override=level,                           │
│ > 1100 │   │   │   │   use_discovered_combos=use_combos,                    │
│   1101 │   │   │   │   progress_cb=_cb,                                     │
│   1102 │   │   │   )                                                        │
└─────────────────────────────────────────────────────────────────────────────┘
NameError: name 'use_combos' is not defined
```

### Root Cause
In `src/poe2_engine/cli.py`:
- `train()` (`cli.py:545-549`) defines:
  ```python
  use_combos: bool = typer.Option(
      True,
      "--use-combos/--no-use-combos",
      help="Automatically inject budget-legal blueprints from discovered_combos.json into the MAP-Elites queue.",
  ),
  ```
  and forwards `use_discovered_combos=use_combos` at `cli.py:596`.
- `build()` (`cli.py:939-1001`) omits the `use_combos` Typer option/parameter completely, yet `cli.py:1100` still calls `train_on_simulator(..., use_discovered_combos=use_combos, ...)`.

### Suggested Fix
Either add the same `use_combos` Typer option to `build()` (`cli.py:939-1001`):
```python
    use_combos: bool = typer.Option(
        True,
        "--use-combos/--no-use-combos",
        help="Automatically inject budget-legal blueprints from discovered_combos.json into the MAP-Elites queue.",
    ),
```
or pass `use_discovered_combos=True` (matching `train_on_simulator`'s default in `src/poe2_engine/trainer.py:2988`).

### Current Workaround
- Pass `--from-archive` to `poe2-engine build`, or
- Run `poe2-engine train` with `--class` / `--ascendancy` / `--skill`, or
- Call MCP `poe2_find_build_for(from_archive=False)` (which does not use `cli.py`).
