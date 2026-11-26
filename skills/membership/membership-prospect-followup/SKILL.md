---
name: membership-prospect-followup
description: |
  Prioritize membership prospects and update their sales notes after
  interaction. Read for analysis, write only note-by-note. Use by
  default whenever the user wants a follow-up queue, lead triage,
  prospect tracking, outreach planning, or prospect-note updates, even
  indirectly or with approximate wording. Prefer this skill over raw
  MCP-tool handling when it reasonably fits. Skip only if the user
  explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Give the sales team a prioritized call queue and an easy way to enrich
notes as interactions happen.

## Access contract

- `READ_ONLY` for analysis.
- `READ_WRITE` for `members_change` (`type: prospect`, the note).

## Prioritization rules

- **Hot**: signed up < 7 d, never contacted
- **Warm**: last note > 7 d ago and no follow-up
- **Follow-up due**: note exists with a reminder date now past
- **Cold**: > 30 d without interaction
- **Archive**: > 90 d without interaction

## API shape — what the tools return

- `members_get` (`type: prospect`) accepts **only** `page` (10 records per
  page; no server-side filtering by email, name, signup date, or status).
- The list rows already carry `user_id`, `created_at` (sign-up date),
  `email`, `first_name`, `last_name` and `internal_note`: the queue is
  built from the pages alone; `members_get` (`type: prospect`, `user_id`)
  reads one prospect again, for example before changing its note.
- **Always confirm the total prospect count with the user up front** and
  cap the scan (e.g. last N pages) rather than iterating the whole base
  silently.

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

### "Produce the queue" mode
1. Ask the user for a scan budget: how many pages / prospects to cover.
2. `members_get` (`type: prospect`) page-by-page (10 records per page) up
   to that budget.
3. Read the notes and the sign-up date (`created_at`) from the rows; no
   call per prospect is needed.
4. Bucket client-side into Hot / Warm / Follow-up / Cold / Archive.
5. Parse notes to detect dated reminders (user convention).
6. Render the sorted list.

### "Update a note" mode
1. Resolve the prospect ID.
   - If the user gives an ID, use it directly.
   - If the user gives a name or email, warn that resolution requires
     scanning (no server-side filter). Scan within the agreed budget and
     fuzzy-match on the returned `first_name` / `last_name` / `email`.
     Ask the user to pick from a numbered shortlist if ambiguous.
2. `members_get` (`type: prospect`, `user_id`) to show the current note.
3. Propose the amended note (timestamped append, don't overwrite history).
4. Confirm.
5. `members_change` (`type: prospect`, `user_id`, `internal_note`).
   `internal_note` replaces the whole note: send the old text followed by
   the new line.
6. Re-get to verify.

## Tools used

- `members_get` (`type: prospect`)
- `members_change` (`type: prospect`)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Prospects queue — sorted by priority

### 🔥 Hot (< 7 d, never contacted)
| Name | Email | Signed up |

### 🔁 Follow-up due
| Name | Last note | Reminder date | Days overdue |

### 🌡️ Warm
...

### ❄️ Cold — re-engage via campaign
N prospects → candidates for "we haven't forgotten you" push
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- Notes: timestamped append, format `[YYYY-MM-DD HH:MM] content`, never
  overwrite.
- No bulk edits — one note = one confirmation.
- GDPR: do not export emails without an explicit request.
- **Name → ID resolution**: server-side filtering is not available on
  `members_get` (`type: prospect`). Fuzzy-match only within the pages
  scanned; warn the user when the match surface is partial and ask them
  to pick from a numbered shortlist if ambiguous.
- The internal note is a private memo, never shown in the app, and the
  same note whichever record of that person it is written through.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.
- An answer `upstream_outcome_unknown`, alone or as the `cause` of a
  `partially_done`, is not a refusal: the write was sent and may have been
  applied; so may a write that answers `timeout`, unless its message says
  nothing was sent. Never call it again as it is: read the current state
  with `members_get` first, then write only what is still missing.

## Next possible actions
- Run `membership-push-targeted` (`audience: users`, with the `user_id` of
  the Cold prospects) to re-engage them.
- Run `membership-internal-subscription-grant` if a hot prospect
  converts (manual gift flow).
- Run `membership-subscription-audit` to see whether prospects who
  converted are still active.
