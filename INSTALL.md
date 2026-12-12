# Install Guide

Package layout mirrors `D:\github\poe2-chayula-1.0`. Files below are NEW or REPLACED. Unchanged files (`builds\chayula-1.0-plan.md`, `docs\patch-notes-1.0.md`, `.agents\mcp_config.json`, the upstream engine skill) are not in the package.

| File | Action |
|---|---|
| `GEMINI.md` | replaces your current one |
| `.agents\skills\poe2-build-selector\SKILL.md` | new |
| `.agents\skills\poe2-chayula-architect\SKILL.md` | replaces your current one |
| `docs\hotfixes-1.0.md` | replaces (fixes the broken comment block) |
| `docs\ENGINE-CHEATSHEET.md` | new |
| `docs\prompts\gemini-launch-prompt.md` | new (for Gemini chat) |
| `docs\prompts\agy-run-prompt.md` | new (for `agy`) |
| `builds\run-log.md` | new |
| `.gitignore`, `.backups\.gitkeep` | new |

## Step 1 — Compare (read-only)
```powershell
$dst = 'D:\github\poe2-chayula-1.0'
Expand-Archive "$HOME\Downloads\poe2-chayula-1.0-final-v2.zip" "$env:TEMP\poe2-pkg-v2" -Force
$src = "$env:TEMP\poe2-pkg-v2\poe2-chayula-1.0\"
Get-ChildItem $src -Recurse -File -Force | ForEach-Object {
  $rel = $_.FullName.Substring($src.Length); $t = Join-Path $dst $rel
  $st = if (-not (Test-Path $t)) { 'Missing' } elseif ((Get-FileHash $t).Hash -eq (Get-FileHash $_.FullName).Hash) { 'Same' } else { 'Different' }
  [pscustomobject]@{ File = $rel; Status = $st }
}
```
Expected: a `Status` of `Missing`, `Same` or `Different` for each of the 11 files. `Different` means your copy is an older or edited version. `builds\run-log.md`: if you have added your own entries, do not overwrite it; copy only the Phase 0 entry by hand.

## Step 2 — Copy (only after you accept the list above; backs up every file it replaces)
```powershell
$ts = Get-Date -Format 'yyyyMMdd-HHmmss'
New-Item -ItemType Directory -Force "$dst\.backups" | Out-Null
Get-ChildItem $src -Recurse -File -Force | ForEach-Object {
  $rel = $_.FullName.Substring($src.Length); $t = Join-Path $dst $rel
  $same = (Test-Path $t) -and ((Get-FileHash $t).Hash -eq (Get-FileHash $_.FullName).Hash)
  if (-not $same) {
    if (Test-Path $t) { Copy-Item $t (Join-Path "$dst\.backups" ("${ts}_" + ($rel -replace '[\\/]', '_'))) }
    New-Item -ItemType Directory -Force (Split-Path $t) | Out-Null
    Copy-Item $_.FullName $t -Force
  }
}
```
Verify by re-running Step 1. Expected: every file `Same`.

## Use
- Gemini chat: paste `docs\prompts\gemini-launch-prompt.md`. Attach `GEMINI.md`, both skill files, `docs\ENGINE-CHEATSHEET.md` and `docs\patch-notes-1.0.md`.
- `agy`: start it in the workspace root in per-command approval mode and paste `docs\prompts\agy-run-prompt.md`. Step 0 proves it loaded `GEMINI.md` and the skills; if it fails, fix that before anything else.
- Use one or the other for a given phase, not both at once.

## Optional: private GitHub
Run `git init`, check `git ls-files` for `mcp\`, `.venv` or `Documents\` paths, then scan for secrets before the first push.
