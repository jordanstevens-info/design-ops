# Inspect Checklist

Read-only structural and rule compliance inspection. Gather evidence with
`rg`; keep the scan scoped to the target Work OS and do not inspect unrelated
repositories unless the user asks.

## Checks

- Manifest (`context/knowledge/work-os/manifest.json`) exists and is valid
  JSON.
- Manifest `workOsVersion` and skill list match installed local skills.
- Every live `AGENTS.md` has a sibling `CLAUDE.md`.
- `AGENTS.md`, `memory.md`, and feedback indexes are under 4,500 characters.
- `.agents/skills/` and `.claude/skills/` are present and synced
  (`diff -qr .agents/skills .claude/skills`).
- Required local skills exist: prime, report, refine.
- `drop-zone/` and `sandbox/` contain only temporary registered material.
- Structural Work OS changes have nearby log receipts.
- No obvious secret-bearing files are stored in Work OS.
- Unregistered work is flagged, not auto-routed.

If a routed folder is missing, report it as missing only when current Work OS
rules require it.

## Inspect Summary Shape

```text
Inspect Summary
- Scope: <root | personal | workspace:<area> | project:<area>/<slug>>
- Result: <pass | needs attention | fail>
- Upgrade: <current | upgrade available | manifest missing | unknown>

Findings
1. <finding>
   Severity: <high | medium | low>
   Evidence: <path or command result>
   Fix route: <graduate | init upgrade | feedback routing | user decision>

Suggested Next Step
<one concise next action>
```

Drop empty sections. During an inspect-only pass, do not write files, create
branches, move or archive material, or update feedback entries; version drift
or missing bundled skills route to `work-os:init upgrade`.
