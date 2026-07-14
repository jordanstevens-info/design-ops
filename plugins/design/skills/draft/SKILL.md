---
name: draft
description: >
  Draft a deliverable design artifact for an audience or destination, then hand
  it off for the user to review and publish. Use to draft a backlog/Jira ticket,
  an MR/PR package, an async demo package, a design-story presentation or deck, a
  report or doc (for example in Confluence), or a team/Slack update — from design
  artifacts, branches, prototypes, Figma links, changelog entries, or notes.
  Works across destinations (Jira, GitLab/GitHub, Figma, Confluence, Slack, local
  files). Draft-first: never auto-publishes, merges, deploys, or sends. Do not use
  for design scoping, prototyping, production code, eval, review, or processing C4
  data.
---

# Draft

Turn finished design work into a deliverable artifact for a specific audience and
destination. Draft it, hand it back for review; the user publishes.

Path resolution: resolve relative reference and template paths from the directory
containing this `SKILL.md`. If a host installs or exposes this skill from a
rewritten location, locate the nearest parent that contains both `references/`
and `templates/`, then resolve shared assets from that plugin root.

## Classify First

- **Target:** `ticket | mr | demo | preso | doc | update`.
- **Audience:** developers, reviewers, stakeholders, or the team.
- **Destination:** Jira, GitLab/GitHub, Figma, Confluence, Slack, or a local file.
- **Data class:** stop as `Prohibited` on known or suspected C4.
- **Mode:** draft by default; publishing is a separate, explicitly-approved step.

## Read

Always read `../../references/artifact-loop.md` and
`../../references/data-handling.md`. Then read the target's reference:

| Target | Reference | Template |
|---|---|---|
| ticket | `../../references/ticket-work.md` | `../../templates/ticket/jira-ticket.md` |
| mr | `../../references/mr-package.md` (+ `../../references/codebase-work.md`) | `../../templates/mr/mr-description.md` |
| demo | `../../references/demo-work.md` + `../../references/communication-work.md` | `../../templates/demo/` |
| preso | `../../references/design-story.md` | `../../templates/preso/` |
| doc | `../../references/doc-work.md` | `../../templates/doc/report.md` |
| update | `../../references/communication-work.md` | inline (see destination policy) |

Conditional:

- `../../references/resonant-frequency.md` when the artifact should carry a
  decision thread, success metric, guardrail, or decision rule.
- `../../references/capability-discovery.md` when the destination tool (Figma,
  Confluence, Jira, GitLab/GitHub, Slack) must be reachable to draft or publish.
- `../../references/context-bootstrap.md` only in repo-backed mode.

Also use `../../templates/output/output-contract.md` for lineage on non-trivial
outputs, and `../../templates/destination/destination-policy.md` before persisting
or publishing anything.

## Destination Model

Draft first, always. Then treat publishing as a distinct, gated action:

- When the user names a destination (Confluence, Figma, Jira, GitLab, Slack),
  consult `capability-discovery` and state whether that tool is reachable, so
  the publish handoff is clear even while the output stays a draft.
- Publish only on an explicit request in the current run, after
  `destination-policy` checks, and only if `capability-discovery` confirms the
  destination tool is connected. Never invent tool results.
- Publish actions and their gates: create a Jira/backlog ticket; push a review
  branch and return a prefilled MR/PR URL (never merge, deploy, or API-create the
  MR); create or update a Confluence page; create a Figma file; post a Slack
  message. Each requires explicit approval; degrade to a copy-pasteable draft
  when the tool is unavailable.

## Boundaries

- Draft-first. Never auto-publish, send, post, merge, deploy, or upload.
- Keep any source design branch intact; never rewrite it when packaging an MR.
- Do not include the output-contract footer inside a ticket, MR, Slack, or doc
  body; keep lineage metadata separate.
- Refer to this skill as `draft`; do not name the former skills it replaced
  (`create-backlog`, `create-mr`, `create-demo`, `create-preso`, `slack-update`)
  in output or reasoning.
- Never store secrets, tokens, credentials, or private config in an artifact.
- If source material is known or suspected C4, stop as `Prohibited`; do not
  summarize, quote, redact, transform, infer from, or generate from the source.

## Output

State the target, destination, and mode (draft vs. approved publish). Produce the
drafted artifact using the target template, plus coverage gaps and open questions
that affect it. Keep lineage separate from copy-pasteable bodies: destination
decision, actor/authority fields, stop condition, feedback/rerun path, and next
action. Scoping belongs to `scope`; evaluation to `eval`; acceptance to `review`.
