# Feedback Routing

Process the signal, place it near the subject it is about, and propose action
only when the feedback earns it. Source gives context and credibility; subject
decides where the feedback lives.

## Route By Subject

- agent, system, eval, or Work OS behavior -> `context/feedback/`
- personal growth, manager, peer, 360, or performance feedback ->
  `personal/feedback/`
- raw review source material -> `personal/references/hr/`
- project or stakeholder feedback -> nearest project `scope.md`; create
  project `feedback/` only when repeated or multi-entry feedback earns it
- workspace/team feedback -> nearest workspace `feedback/` or scope

## Feedback Loop

1. Identify source: user, manager, peer, 360, stakeholder, self, agent,
   subagent, eval, or other.
2. Identify subject: personal growth, project, workspace/team, agent/system,
   or Work OS.
3. Decide outcome: drop, capture, synthesize, route, apply, merge, or update.
4. Choose template:
   - `context/templates/feedback.md` for system, agent, eval, or Work OS
     feedback.
   - `context/templates/received-feedback.md` for manager, peer, 360, or
     review-cycle feedback.
   - `context/templates/project-feedback.md` for stakeholder or project
     feedback.
5. Propose the route and next action before writing unless the user
   explicitly asked to save, capture, apply, update, or write.
6. If action is earned, route via the graduation move (see
   `graduation.md`).

If the signal is about structural health or rule compliance, run the inspect
move first for read-only evidence.

## Action Bar

- One-off and unclear -> keep as captured feedback or drop.
- Repeated or high-signal -> synthesize into a theme.
- Concrete next step -> propose a task.
- Strategic growth signal -> propose a goal or career-vision update.
- Project impact -> update project `scope.md`, decision, or feedback entry.
- Repeated agent behavior -> route to `context/feedback/`, `AGENTS.md`,
  `context/knowledge/`, or a skill.

Do not turn every feedback item into a task. Feedback is an evidence and
interpretation layer; tasks, goals, and scope updates are downstream outcomes.

## Lifecycle

Status values:

- `captured` - saved as evidence, no action yet.
- `proposed` - a route or action is suggested, not accepted yet.
- `active` - load-bearing guidance or theme agents should notice.
- `applied` - a change was made because of the feedback.
- `graduated` - another artifact now owns the behavior or truth.
- `archived` - kept for history, no longer active guidance.
- `dropped` - intentionally not useful enough to keep active.
- `superseded` - replaced by newer feedback, synthesis, or doctrine.

Applied is not the end state. Feedback stays active while it changes future
behavior, graduates when another artifact owns that behavior, and archives
only when no longer load-bearing.

Index placement:

- Active guidance/themes can include `active` or still-load-bearing
  `applied`.
- Pending sections are for `captured` or `proposed`.
- Recently applied is temporary visibility, not an archive.
- Graduated or historical sections mean canonical behavior lives elsewhere.

For "latest feedback" queries, search the nearest relevant feedback homes and
distinguish feedback entries from `README.md` indexes. Unless the user asks
for indexes, report the latest actual feedback entry with scope, status,
route, and modified time when available.

## Intake Output

```text
1. <feedback signal>
   Subject: <personal | project | workspace | agent/system | Work OS>
   Route: <path or drop>
   Action: <capture | synthesize | task | goal | scope | knowledge | skill | drop>
   Reason: <why>
```

When writing an entry, include a short `Applied Outcome` only after the route
or behavior actually changed.
