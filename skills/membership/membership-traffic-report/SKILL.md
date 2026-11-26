---
name: membership-traffic-report
description: |
  Consolidated membership app analytics: page views, launches, sessions,
  devices, OS distribution, weekday patterns, downloads. Read-only. Use
  by default whenever the user wants traffic, analytics, usage, visits,
  engagement, or an app-performance snapshot, even indirectly or with
  approximate wording. Prefer this skill over raw MCP-tool handling when
  it reasonably fits. Skip only if the user explicitly asks not to use
  this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

One command → a full traffic overview of the membership app, ready to
paste into a report or share in a meeting.

## Access contract

- `READ_ONLY`.

## Input contract

- `period_days`: 7 / 30 / 90 (default 30)
- `compare_previous`: true to show the delta vs previous period
  (default true)

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **Parallel analytics calls**, one `metric` per `stats_get` call:
   - Day by day over a period (`start_date`, `end_date` as `YYYY-MM-DD`;
     the last 30 days when omitted), for the current and the previous
     period: `stats_get` (`metric: page_views`), (`metric: launches`),
     (`metric: unique_launches`), (`metric: session_times`),
     (`metric: downloads`).
   - Over the whole life of the app, without dates: `stats_get`
     (`metric: downloads_all_time`), (`metric: devices`),
     (`metric: mobile_os_distribution`), (`metric: os_versions`, with
     `platform` `android`, `html5`, `ipad` or `iphone`, one call per
     platform) and (`metric: page_views_per_weekday`).
   - On these apps, the figures of a period count every platform together
     and cannot be split by platform, and `page_views_per_weekday` cannot
     be limited to a period: say so in the report instead of answering
     with another figure.
2. **Aggregation**: totals, daily averages, peak day, and daily active
   users (`unique_launches` per day); the total of a period adds up daily
   figures, so it is not a number of distinct users: no MAU.
3. **Delta vs previous period** if requested.
4. **Markdown report**.

## Tools used

- `stats_get` (`metric`: `page_views`, `launches`, `unique_launches`,
  `session_times`, `downloads`, `downloads_all_time`, `devices`,
  `mobile_os_distribution`, `os_versions`, `page_views_per_weekday`)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Traffic report — last 30 days (vs previous 30 d)

### 📊 Volumes
| Metric | Period | Prev. | Delta |
|--------|--------|-------|-------|
| Page views | 124,320 | 108,445 | +14.6% |
| Launches | 18,200 | 17,002 | +7.0% |
| Unique launches | 4,210 | 3,988 | +5.6% |
| Sessions of 3 min or more | 38% | 35% | +3 pts |

### 📅 Weekday patterns (whole life of the app)
- Busiest day: Tuesday (21% of traffic)
- Quietest day: Sunday

### 📱 Platforms (installations)
- iOS: 62% — Android: 38%
- Most common OS: iOS 17 (44%)

### 📥 Downloads
- New downloads in period: N (+X% vs prev.)
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- **No per-page breakdown**: `stats_get` (`metric: page_views`) returns a
  global daily aggregate only. Do not invent a "most viewed pages" or
  "most read content" table; report totals and trends, not per-page
  numbers.
- `session_times` gives, day by day, the number of sessions in each
  duration band (1 to 10 seconds … more than 30 minutes), not an average:
  report the share of each band, or of the sessions of 3 minutes or more,
  never an average duration.
- If a metric is unavailable (the tool returns nothing, or says the
  figure cannot be read on this app), render it as "n/a" instead of
  inventing a number or answering with another figure.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.
- Never compare windows of different sizes without warning.

## Next possible actions
- Run `membership-weekly-digest` to publish the numbers as part of the
  weekly recap.
- Run `membership-subscription-audit` if a session-time drop correlates
  with churn.
- Run `membership-push-broadcast` to re-engage on a traffic dip.
