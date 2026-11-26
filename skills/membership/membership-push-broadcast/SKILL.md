---
name: membership-push-broadcast
description: |
  Prepare and send a membership push notification broadcast: drafting,
  scheduling, tap action, filters, dry-run, send. The push is NEVER sent
  without explicit confirmation. Membership broadcasts do not support
  group targeting. Use by default whenever the user wants to notify every
  app user, announce something in the app, or send a push to everyone,
  even indirectly or with approximate wording; to notify all subscribers,
  use `membership-push-targeted` (`audience: active_subscribers`). Prefer
  this skill over raw MCP-tool handling when it reasonably fits. Skip only
  if the user explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Prevent pushes sent by mistake or poorly written: a workflow with preview,
review, validation, send, and receipt confirmation. This skill is for
membership-wide broadcasts.

## Access contract

- `READ_WRITE`.

## API shape

`push_send` takes, for a membership-wide broadcast:

- `message` (required): notification body, max 255 characters.
- `audience` (required): `everyone`, always written out — every person
  who installed the app.
- `send` (required): `now`, or `at` with `send_at` including the user's
  UTC offset, e.g. `2026-05-28T09:30+02:00`. `use_local_time: true`
  delivers at that clock time in each person's own time zone, only when
  the user asks for it.
- `on_tap` (optional): `open_app` (default), `open_link` (with
  `link_url`) or `open_section` (with `section_id`, and `item_id` for one
  item).
- Filters that narrow `everyone`, where the app offers them:
  `push_platforms` (`ios`, `android`, `pwa` for the web app; omit for all),
  `filter_language`, `filter_launches` (number of launches over the last
  30 days, as `[minimum, maximum]`), `filter_never_notified` and
  `filter_zones` (the last two on iOS and Android only: `push_platforms`
  must leave `pwa` out).

The answer confirms the send or the schedule; it gives no recipient
count. Delivery is asynchronous to opted-in devices.

For pushes to specific users or subscription-status audiences, use
`membership-push-targeted` instead.

## Input contract

- `message` (required): the full push text (< 150 characters
  recommended, max 255).
- `send` (required): ask whether it leaves now or later. For delayed
  sends, require a timezone offset in `send_at`.
- `on_tap` (optional): what opens when the user taps the notification.
- Platforms and filters (optional), as listed above. Group targeting is
  not available on membership apps.

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **Resolve tap action**:
   - Section action: call `content_get` (`type: section`, `section_type`
     `article`, `event`, `map`, `photo`, `video` or `sound`); if no match
     is found, call it again with `any_source: true` (sections fed by an
     external source; `item_id` only works for a section listed without
     `any_source`). One item: its `content_id`, as `item_id`. Ask the
     user to pick if ambiguous.
   - External link: require a standard `https://...` URL.
2. **Draft**: compose the `message` and render it to the user in a
   "what the end user will see" format, with the platforms and filters.
3. **Spellcheck**: flag obvious typos, placeholder text ("test",
   "lorem"), and over-long content.
4. **Explicit confirmation**: show the exact text, who receives it
   (everyone, narrowed by the filters) and when it leaves, then ask
   "Confirm send?". Ask again if any of the three changes.
5. `push_send` with `message`, `audience: everyone`, `send` (and
   `send_at`), optional `on_tap`, optional platforms and filters.
6. On a refusal (`Refused (<code>): <message>`), nothing is sent: fix the
   argument it names; if the fix changes the text, the audience or the
   time, show the draft again and get a new yes. Never resend the same
   call unchanged.
   An answer `upstream_outcome_unknown` is not a refusal: the push may
   already have reached the users, and so may a push that answers
   `timeout`, unless its message says nothing was sent. Never send it
   again: tell the user that the outcome is unknown and let them check the
   push history in the back office.
7. Confirm the send with a summary based on the tool response.

## Tools used

- `push_send`
- `content_get` (`type: section`, optional, for section tap actions)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Push broadcast — draft

💬 **Message**: "Season 3 is out — 8 new episodes now in the app"
📱 **Platforms**: all
⏱️ **Send**: now
🔗 **Tap action**: open app
🎯 **Target**: everyone who installed the app

→ Confirm send? (yes/no)

---

## Push sent ✅
- Accepted by the tool (send: now)
- Note: the tool does not return a delivery count; delivery is
  asynchronous to opted-in devices.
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
- The number of people a notification will reach cannot be read with
  these tools: do not estimate it from the subscription lists.
- For delayed sends, `send_at` MUST include the MCP client user's
  timezone offset, e.g. `2026-05-28T09:30+02:00`. Do not send a naive
  datetime and do not pre-convert it to UTC.
- For platform targeting, use one push call with `push_platforms` as an
  array when multiple platforms are requested.
- `filter_never_notified` and `filter_zones` work on iOS and Android
  only: `push_platforms` must leave `pwa` out.
- **No group targeting on membership apps**: if the user asks to target
  a group, say it is not supported; never send to everyone instead.

## Next possible actions
- Run `membership-traffic-report` in 24h to measure the push's impact on
  launches/sessions.
- Run `membership-subscription-audit` a few days later to see whether
  churn changed after the broadcast.
