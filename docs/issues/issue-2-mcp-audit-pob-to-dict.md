# Issue 2: MCP tool `poe2_audit_pob` raises `AttributeError: 'PoBDiffReport' object has no attribute 'to_dict'`

**Target repository:** `https://github.com/JoeMarsh/Pathofexile2BuildEngine/issues/new`  
**Suggested title:** `[Bug] MCP poe2_audit_pob fails with AttributeError: 'PoBDiffReport' object has no attribute 'to_dict'`

---

## Body (copy everything below this line)

### Summary
Calling the `poe2_audit_pob` MCP tool (`mcp_server.py`) crashes with `AttributeError: 'PoBDiffReport' object has no attribute 'to_dict'` because `audit_reference_pob()` returns a `PoBDiffReport` dataclass that does not implement `.to_dict()`.

### Environment
- **Repository:** `JoeMarsh/Pathofexile2BuildEngine`
- **Commit:** `6a6e75522916f829da2730df8c7c411719acb465` (`v1.0.0-17-g6a6e7552`, clean working tree on `main` and `poe2-1.0-prep`)
- **PoB2 / Tree:** `0.25.0` (`v0.25.0-28-g63297b1`) / Tree `1_0`
- **OS:** Windows

### Steps to Reproduce
Invoke `poe2_audit_pob` via MCP with any valid PoB2 XML/code, or reproduce the exact isolated call from Python inside the engine `.venv`:

```powershell
.\.venv\Scripts\python.exe -c "from poe2_engine.audit import audit_reference_pob, PoBDiffReport; print('PoBDiffReport has to_dict:', hasattr(PoBDiffReport, 'to_dict')); diff = audit_reference_pob('<path_to_pob.xml>', budget_tier='league_start'); diff.to_dict()"
```

### Actual Output (Traceback)
```text
PoBDiffReport has to_dict: False
Traceback (most recent call last):
  File "<string>", line 1, in <module>
    ...
AttributeError: 'PoBDiffReport' object has no attribute 'to_dict'
```

### Root Cause
- `src/poe2_engine/mcp_server.py:439-448` (`poe2_audit_pob`) dispatches `"audit_pob"` to the worker handler at `mcp_server.py:175-180`:
  ```python
  if op == "audit_pob":
      diff = audit_reference_pob(
          str(payload["source"]),
          budget_tier=str(payload.get("budget_tier", "endgame")),
      )
      return {"ok": True, "audit": diff.to_dict()}
  ```
- `audit_reference_pob()` (`src/poe2_engine/audit.py:516-527`) returns `PoBDiffReport` (`src/poe2_engine/audit.py:76-87`):
  ```python
  @dataclass
  class PoBDiffReport:
      reference_class: str
      reference_ascendancy: str
      reference_skill: str
      reference_level: int
      reference_stats: dict[str, Any]
      reference_inspection: dict[str, Any]
      potential_padding_flags: list[str]
      engine_match_tier: str | None
      engine_stats: dict[str, Any] | None
      gaps_detected: list[str]
  ```
- Unlike `SimReport` (`sim.py:197`), `ComboDiscoveryReport` (`combo_discovery.py:101`), `TrainingSummary` (`trainer.py:186`), etc., `PoBDiffReport` has no `to_dict()` method, so `mcp_server.py:180` always raises `AttributeError`.

### Suggested Fix
Implement `to_dict(self) -> dict[str, Any]` on `PoBDiffReport` in `src/poe2_engine/audit.py` (or serialize with `dataclasses.asdict(diff)` in `mcp_server.py:180`).

### Current Workaround
Use the CLI command instead (`poe2-engine audit-pob <code_or_xml>`), which formats `PoBDiffReport` directly in Rich without calling `.to_dict()`.
