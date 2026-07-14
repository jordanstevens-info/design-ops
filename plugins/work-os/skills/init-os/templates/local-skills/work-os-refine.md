---
name: work-os-refine
description: >
  Use when the user asks to reflect, wrap or close a session, refine Work OS,
  audit or health-check structure, capture/route/synthesize feedback, route
  unregistered work, or graduate repeated signals into durable Work OS
  material.
---

# Work OS Refine

One loop that keeps Work OS matching its own rules: inspect the state, route
loose signals, graduate what earned durability, record what changed.
Proposal-first; write only on approval.

## Read Order

1. Root `AGENTS.md`.
2. `personal/AGENTS.md` when personal state matters.
3. Nearest feedback index; `context/feedback/README.md` for root Work OS,
   agent, system, or eval feedback.
4. Relevant goals, tasks, project `scope.md`, decisions, and logs.
5. `context/knowledge/work-os/graduation-patterns.md` when promotion is
   unclear.
6. `context/knowledge/work-os/manifest.json` when the ask is structural.
7. Recent `Applied Outcome` sections to avoid repeated proposals.

If a routed folder is missing, say it is not populated yet.

## The Loop

Run only the moves the session earned. Read each reference only when its move
is active.

1. **Inspect** - when the user asks whether Work OS is healthy, compliant,
   synced, stale, or version-current, read `references/inspect-checklist.md`
   and gather read-only evidence before proposing anything. Run the checklist;
   do not sweep the whole repo unless a specific finding demands a closer look.
2. **Route** - when the session contains feedback or loose signals, read
   `references/feedback-routing.md` to classify by subject and place it near
   what it is about.
3. **Graduate** - when a signal repeats or a change should become durable,
   read `references/graduation.md` to promote it to the right home; it also
   owns maintenance-pass rules (drop-zone/sandbox, stale, empty, oversized).
4. **Record** - for applied routing, skill, knowledge, scope, or task-state
   changes, create or update the nearest log receipt using
   `context/templates/log.md`, unless the edit is typo-only or explicitly
   temporary.

Inspect-only requests stop after move 1 and report findings; do not write
files, move material, or update feedback entries during an inspect-only pass.

## Boundaries

- Proposal-first. Write only when explicitly asked or approved.
- Never store secrets, tokens, cookies, `.env`, credentials, or private
  config.
- Do not auto-route unregistered work; flag it and ask.
- Do not treat `context/log/` as canonical truth; update routers, scopes,
  tasks, decisions, feedback, or knowledge when they carry real state.
- Do not copy raw sensitive HR detail into tracked files unless the user
  explicitly asks.
- Do not scan every feedback entry by default; start from the nearest index.
- `Nothing worth refining` is a valid outcome.

## Output

When inspect ran, lead with its summary block (shape in
`references/inspect-checklist.md`). Then keep proposals short and numbered:

```text
1. <routing, graduation, or self-improvement item>
   Route: <log | task | scope | feedback | AGENTS | standard | knowledge | template | skill | drop>
   Reason: <why it belongs there>

2. <maintenance item>
   Route: <keep | promote | convert | archive | drop>
   Reason: <why this is the next action>
```

When approved, apply only selected items, keep the nearest feedback index and
`Applied Outcome` sections current, and record the receipt. Orientation
belongs to `work-os-prime`; reports and communication drafts belong to
`work-os-report`.
