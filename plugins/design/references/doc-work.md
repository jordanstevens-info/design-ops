# Doc Work

`draft` (doc target) turns design work into a structured written report or
document — a decision record, a research writeup, a status or readout doc, or a
durable shared plan. The common destination is Confluence, but a doc can also
land in `.design/`, a shared drive, or an inline draft.

Final authorship stays with the user. Never auto-publish; draft inline first and
publish only on explicit approval (see `destination-policy.md`). If Confluence or
another doc tool is the destination, use `capability-discovery.md` to confirm it
is reachable before offering to publish.

## When To Use

- A report or readout that needs to persist and be shared (not a quick Slack
  update, not a slide deck).
- A decision record capturing what was decided, why, and the alternatives.
- A research or findings writeup that others will reference later.

For a live/async narrative use the preso target; for a copy-pasteable team note
use the update target; for backlog work use the ticket target.

## Structure

Use `../templates/doc/report.md`. Adapt sections to the doc's purpose:

- Title and one-line summary
- Context: what prompted this and who it is for
- Body: findings, options, or the substantive content, in scannable sections
- Recommendation or decision, with rationale
- Evidence and references: link source systems (Figma, Jira, branches,
  research); link, do not duplicate
- Open questions and next steps
- Owners and decision authority when a decision is involved

## Principles

- Link to living sources instead of copying them into the doc.
- Lead with the summary and the decision; put detail below.
- Keep it scannable: headings, short sections, tables over prose walls.
- Tie the doc to a resonant frequency (thread, metric, guardrail) when the work
  is directional; consume it as normal prose, not a labeled section.
- Do not embed secrets, credentials, or C4 material.
