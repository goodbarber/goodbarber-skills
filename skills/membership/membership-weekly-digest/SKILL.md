---
name: membership-weekly-digest
description: |
  Weekly membership business digest ready to paste into Slack/Notion:
  active vs expired subscriptions, net subscriber delta, traffic, pushes
  sent, at-risk subscribers. Read-only. Use by default whenever the user
  wants a weekly recap, business summary, team update, or ready-to-share
  membership report, even indirectly or with approximate wording. Prefer
  this skill over raw MCP-tool handling when it reasonably fits. Skip
  only if the user explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

A single membership report to publish every Monday morning, without
having to open the back-office.

## Access contract

- `READ_ONLY`.
- Default window: rolling last 7 days.

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **Subscriptions**:
   - `members_get` (`type: active_subscription`) +
     `members_get` (`type: expired_subscription`), page by page (10
     records per page) → net subscriber delta from their start and
     expiration dates. The pages are sorted by last transaction, the most
     recent first, not by expiration date: read them all, or say that a
     sample of the first pages misses expirations.
2. **Traffic** (`start_date`, `end_date` as `YYYY-MM-DD`, for the week
   and the week before):
   - `stats_get` (`metric: launches`), `stats_get` (`metric: unique_launches`)
   - `stats_get` (`metric: session_times`)
3. **At-risk** (delegate to `membership-subscription-audit` for details).
4. **Alerts**: at-risk subscriptions (expiration < 7 d), recent churn.
5. Final markdown report.

## Tools used

- `members_get` (`type: active_subscription`, `type: expired_subscription`)
- `stats_get` (`metric`: `launches`, `unique_launches`, `session_times`)
- Delegates to `membership-traffic-report`, `membership-subscription-audit`
  if the user wants to drill into a section.

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
# Membership weekly digest — week of 2026-04-14 to 2026-04-20

## 👥 Subscriptions
- Active: 1,204 (+18 net)
- New: 42 — Churn: 24
- At risk within 14 d: 31

## 📈 Traffic
- Launches: 18,200 (+7%)
- Sessions of 3 min or more: 38% (+3 pts)

## ⚠️ Alerts
- 5 subscriptions expire within 3 d
```

> Note: sent notifications cannot be listed with these tools, so a
> "pushes sent this week" section cannot be produced from them alone.
> Omit it, or ask the user to track sends externally if they want it.

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- Digest is 100% read-only. No side effects.
- If data is too sparse (launch week, not enough data), say so.
- **Large datasets**: filter server-side on the 7-day window where a list
  call allows it (`stats_get` dates); the subscription lists have no
  server-side filter: page through them and say if the count is partial.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.

## Next possible actions
- Run `membership-subscription-audit` to drill into the at-risk list.
- Run `membership-traffic-report` for the full analytics view.
- Run `membership-push-targeted` (`audience: expired_subscribers`, or
  `users` with their `user_id`) if the digest surfaces an actionable churn
  signal.
