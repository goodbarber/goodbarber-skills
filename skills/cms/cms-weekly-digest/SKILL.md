---
name: cms-weekly-digest
description: |
  Automated weekly CMS recap: what was published in the last 7 days across
  articles, events, maps, photo galleries, videos, and sounds, plus what is
  scheduled to go live in the next 7 days. Read-only. Use by default whenever
  the user wants a content recap, an editorial weekly summary, or a "what
  shipped this week" view of the CMS, even indirectly or with approximate
  wording. Prefer this skill over raw MCP tools when it reasonably fits. Skip
  only if the user explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Give the user a one-glance recap of editorial output: what published this week,
broken down by content type, and what is queued for next week.

## Access contract

- `READ_ONLY`.

## Input contract

- `lookback_days`: published-window size (default 7)
- `lookahead_days`: scheduled-window size (default 7)
- `top_n`: maximum rows in the highlights table (default 10)

If the user names an explicit week ("week of June 2"), convert it to date
boundaries and use those instead of the rolling windows.

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. `content_get` (`type: section`, `section_type` `article`, `event`,
   `map`, `photo`, `video`, `sound`; one call per type): discover which
   content types exist. Only report on types present in the app.
2. **Published this week** — for each present type, list with recent sort:
   - `content_get` (`type: article`, `event`, `map`, `photo`, `video` or
     `sound`, `status: published`, `sort: recent`)
   - Keep items whose `date` falls within the lookback window: a published
     row has no `publishedDate` (only scheduled rows do), and `date` is
     the editorial date shown on the item, not the moment it went live. A
     photo or a map place carries no date: say so instead of counting it.
     `sort: recent` orders by creation, so read past the first row older
     than the window.
3. **Scheduled next week** — list each schedulable type (article, event,
   map, video, sound) with `status: scheduled` only, and keep items whose
   `publishedDate` falls within the lookahead window (reuse
   `cms-editorial-calendar` logic); the `stock` filter leaves scheduled
   items out.
4. Aggregate counts per type and pick the highlights (most recent / pinned).

## Tools used

- `content_get` (`type: section`; `type: article`, `event`, `map`, `photo`, `video`, `sound` lists)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## CMS weekly digest — week of YYYY-MM-DD

### Published this week (N items)
| Type | Count |
|------|-------|
| Articles | N |
| Events | N |
| Galleries | N |
| Videos | N |
| ... | ... |

### ⭐ Highlights
| Type | Title | Published | Category |
|------|-------|-----------|----------|

### 🚀 Scheduled next week (N items)
| Publish date | Type | Title |
|--------------|------|-------|

### Takeaway
- One-line read on publishing pace vs. the previous period (if known).
```

Display at most `top_n` rows in Highlights unless the user asks for more.

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- Read-only skill: never publish or change content.
- Only count items whose date is actually inside the window; exclude undated rows.
- Report only content types the app actually has — no empty type sections.
- On large datasets, paginate safely and state if output is partial.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.
- This is the CMS digest; for shop/membership/community business recaps use the
  respective `weekly-digest` skill (names are intentionally namespaced by prefix).

## Next possible actions
- Run `cms-editorial-calendar` for the full forward-looking schedule.
- Run `cms-draft-review` to see unfinished content that didn't ship this week.
- Send a push (`*-push-broadcast`) to highlight the week's best new content.
