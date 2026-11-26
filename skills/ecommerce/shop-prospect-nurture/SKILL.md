---
name: shop-prospect-nurture
description: |
  Analyze shop prospects (non-converted visitors), prioritize follow-ups
  from the reminders in their notes. Produces a call queue sorted by
  urgency. Read-only: prospect notes are read, never written. Use by
  default whenever the user wants to
  review shop leads, prospects, follow-ups, or who to contact next, even
  indirectly or with approximate wording. Prefer this skill over raw MCP
  tools when it reasonably fits. Skip only if the user explicitly asks not
  to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Get prospects out of the silo: know who to call first, from the follow-up
reminders kept in their internal notes.

## Access contract

- `READ_ONLY` for analysis and prospect reads.
- Writing a prospect's note is not possible with these tools (see
  Guardrails).

## What a prospect record holds

A shop prospect (a person with an account and no order yet) carries its
user id, client number, name, email, phone, birthday, shipping addresses,
an internal note and whether it has become a customer (`is_customer`). It
carries **no sign-up date and no source**: the queue cannot be sorted by
sign-up age. It is sorted by the dated reminders the user keeps in the
internal notes.

## Default prioritization rules

- **Due**: a reminder date in the note is today, past, or within 48h
- **Upcoming**: a reminder date later than 48h
- **No reminder**: no dated reminder in the note (or no note)
- **Converted**: `is_customer` is true — out of the queue

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

### "Produce the queue" mode
1. `sales_get` (`type: prospect`, no `user_id`), page by page (`page`
   from 1, `per_page`). The list has no server-side filter: on large
   bases, stop after a reasonable number of pages and say how many
   prospects the queue covers.
2. Read the internal note of each prospect from the list; read one
   prospect (`sales_get`, `type: prospect`, `user_id`) only when the list
   does not show it.
3. Parse notes to detect dated reminders (user convention).
4. Render the sorted list.

### "Update a note" mode
Not possible with these tools: they read a shop prospect's internal note
but cannot write it. Show the current note (`sales_get`, `type: prospect`,
`user_id`), propose the amended text (timestamped append, history kept)
for the user to paste where they manage notes, and say that it was not
saved.

## Tools used

- `sales_get` (`type: prospect`)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Shop prospects — follow-up queue (N prospects read)

### 🔥 Due (call within 48h) — N prospects
| Name | Reminder | Existing notes |
|------|----------|-----------------|

### 🌡️ Upcoming — N prospects
...

### ❄️ No reminder — re-engage via push/email
N prospects → suggestion: "discover offer -10%" push

### ✅ Converted since the note
N prospects → now customers
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- No note is modified by this skill: say so whenever the user asks for an
  update, and never claim a note was saved.
- Do not export emails to an unrequested output (GDPR).
- Never invent a sign-up date, a source or an activity date: the records
  do not hold them.
- **Name → ID resolution**: people cannot be searched by name or email;
  if the user refers to a prospect by name, read the pages until the
  person is found, and ask them to pick if ambiguous.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.

## Next possible actions
- Run `shop-push-targeted` to send the "discover us" push to the prospects
  without a reminder.
- Run `shop-promo-campaign` to generate a welcome code for the Due
  bucket.
- Run `shop-customer-insights` to see whether any prospects have in fact
  converted.
