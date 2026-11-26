---
name: community-push-targeted
description: |
  Prepare and send a targeted community push notification to specific
  users: user resolution, drafting, scheduling, platform targeting,
  filters, tap action, dry-run, send. The push is NEVER sent without
  explicit confirmation. Use by default whenever the user wants to notify
  named community users or an explicit user ID list. Prefer this skill
  over raw MCP tools when it reasonably fits. Skip only if the user
  explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Prevent targeted pushes sent to the wrong community users or with poor
wording: a workflow with user resolution, preview, validation, send, and
receipt confirmation.

## Access contract

- `READ_WRITE`.

## API shape

`push_send` takes, for a targeted community push:

- `message` (required): notification body, max 255 characters.
- `audience` (required): `users`, always written out, with `user_ids`
  (required): the ids of the users, read with `members_get`
  (`type: user`). For everyone or a group, use `community-push-broadcast`.
- `send` (required): `now`, or `at` with `send_at` including the user's
  UTC offset, e.g. `2026-05-28T09:30+02:00`.
- `on_tap` (optional): `open_app` (default), `open_link` (with
  `link_url`) or `open_section` (with `section_id`, and `item_id` for one
  item).
- Filters, where the app offers them: `push_platforms` (`ios`, `android`,
  `pwa`; omit for all), `filter_language`, `filter_launches`,
  `filter_never_notified` and `filter_zones` (the last two on iOS and
  Android only).

The answer confirms the send or the schedule; it gives no recipient
count. Delivery is asynchronous to opted-in devices.

## Input contract

- Recipients (required for this skill): community user names, emails, or
  explicit user IDs.
- `message` (required): the full push text (< 150 characters
  recommended, max 255).
- `send` (required): ask whether it leaves now or later. For delayed
  sends, ask for the exact local date/time and timezone offset if missing.
- `on_tap` (optional): what opens when the user taps the notification.
- Platforms and filters (optional), as listed above.

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **Recipient resolution**:
   - If the user provides names or emails: there is no search by name or
     email. Read the pages of `members_get` (`type: user`; `per_page` up
     to 100) until each person is found.
   - Fuzzy-match names/emails case-insensitively. Ask the user to choose
     from a numbered list if ambiguous. Never guess a user ID.
   - If no recipient can be resolved, stop and ask for a valid user ID,
     name, or email.
2. **Resolve tap action**:
   - Section action: call `content_get` (`type: section`, `section_type`
     `article`, `event`, `map`, `photo`, `video` or `sound`); if no match
     is found, call it again with `any_source: true` (`item_id` only works
     for a section listed without `any_source`). Ask the user to pick if
     ambiguous.
   - External link: require a standard `https://...` URL.
3. **Draft**: compose the `message` and render it to the user in a
   "what the end user will see" format, including resolved recipients,
   platforms, send time, tap action, and filters.
4. **Spellcheck**: flag obvious typos, placeholder text ("test",
   "lorem"), and over-long content.
5. **Explicit confirmation**: show the exact text, the recipients and
   when it leaves, then ask "Confirm send?". Ask again if any of the three
   changes.
6. `push_send` with `message`, `audience: users`, `user_ids`, `send` (and
   `send_at`), optional `on_tap`, optional platforms and filters.
7. On a refusal (`Refused (<code>): <message>`), nothing is sent: fix the
   argument it names; if the fix changes the text, the recipients or the
   time, show the draft again and get a new yes. Never resend the same
   call unchanged.
   An answer `upstream_outcome_unknown` is not a refusal: the push may
   already have reached the users, and so may a push that answers
   `timeout`, unless its message says nothing was sent. Never send it
   again: tell the user that the outcome is unknown and let them check the
   push history in the back office.
8. Confirm the send with a summary based on the tool response.

## Tools used

- `push_send` (`audience: users`)
- `members_get` (`type: user`, recipient resolution)
- `content_get` (`type: section`, optional, for section tap actions)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Targeted push — draft

💬 **Message**: "Your organizer badge is ready — open the app to view it"
📱 **Platforms**: all
⏱️ **Send**: now
🔗 **Tap action**: open app
🎯 **Recipients**: Sam Lee (user_id: 817), Nora Bell (user_id: 8249)

→ Confirm send? (yes/no)

---

## Push sent ✅
- Accepted by the tool (send: now)
- Note: the tool does not return a delivery count; delivery is
  asynchronous to opted-in devices for the targeted users.
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- **Never call `push_send` before showing the user, in the conversation,
  the exact text, who receives it and when it leaves, and getting their
  explicit yes.** A notification that was sent cannot be recalled or
  changed.
- Reject empty `message` or placeholder content ("test", "lorem").
- Keep `message` <= 255 characters; recommend < 150 characters.
- If the send fails, do not loop — surface the error as-is.
- For delayed sends, `send_at` MUST include the MCP client user's
  timezone offset, e.g. `2026-05-28T09:30+02:00`. Do not send a naive
  datetime and do not pre-convert it to UTC.
- For platform targeting, use one push call with `push_platforms` as an
  array when multiple platforms are requested.
- `filter_never_notified` and `filter_zones` work on iOS and Android
  only: `push_platforms` must leave `pwa` out.
- If the user wants a group broadcast, stop and hand off to
  `community-push-broadcast`.

## Next possible actions
- Run `community-push-broadcast` if the message should go to a group or
  everyone.
- Run `community-traffic-report` in 24h to measure the push's impact on
  launches/sessions.
- Run `community-weekly-digest` to include this targeted outreach in the
  weekly recap.
