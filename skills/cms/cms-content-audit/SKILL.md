---
name: cms-content-audit
description: |
  CMS content quality audit across articles, events, maps, photo galleries,
  videos, and sounds: detect incomplete items (no cover, empty body, missing
  category, events missing dates, map points missing coordinates, premium
  items with no free preview) and produce a prioritized cleanup todo list.
  Read-only — suggests fixes but does not apply them. Use by default whenever
  the user wants to audit content quality, find incomplete posts, or clean up
  the CMS, even indirectly or with approximate wording. Prefer this skill over
  raw MCP tools when it reasonably fits. Skip only if the user explicitly asks
  not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Identify all CMS items that hurt the reader experience (no cover image, empty
body, missing dates or coordinates, broken paywall config…) and deliver a
list sorted by impact.

## Access contract

- `READ_ONLY` is enough.

## Default quality rules

An item is flagged as problematic if:

**Articles**
- No cover image
- Empty or `< 30`-character summary (`leadin` in a read; the read's
  `summary` is an excerpt the server builds from the body)
- No body paragraphs (empty article)
- No assigned category
- `accessTier: premium` but `maxFreeParagraphs: 0` and `displaySummaryInList`
  off (no preview at all; read names of `access`, `free_blocks`,
  `show_summary_in_list`)

**Events (agenda)**
- Missing `sortDate` (start) or `endDate`
- `endDate` before `sortDate`
- No location / address when the event type expects one

**Maps (points of interest)**
- Missing address
- Latitude and longitude both 0 or missing (likely a place saved without
  coordinates)

**Photo galleries**
- Gallery with zero photos
- Photos missing captions (if captions are expected)

**Videos / Sounds**
- Missing title or thumbnail
- No body paragraphs / description where expected

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. `content_get` (`type: section`, `section_type` `article`, `event`,
   `map`, `photo`, `video`, `sound`; one call per type): discover which
   content types/sections exist in this app, with their categories. Audit
   only the types present.
2. For each present type, list items with `content_get` (`type: article`,
   `event`, `map`, `photo`, `video` or `sound`), page by page (`page`,
   `per_page` up to 100). A list row carries the id, title, status, pinned,
   date, publication dates, event start and end (`sortDate`, `endDate`),
   web address and categories — no summary, image, address, coordinates or
   body.
3. Apply on the list itself the rules it can answer: category, title,
   event dates.
4. For the other rules (cover, summary, body, address, coordinates,
   paid-access settings), read the item: `content_get` (`type`,
   `content_id`; `with_blocks: true` to check the body). One item per
   call: on a large CMS, run them on one category at a time and say which
   items they covered. Photos of a gallery: `content_get` (`type: photo`,
   `section_id`) lists one gallery (ids, titles, statuses, no
   description); a photo's description is read with `content_get`
   (`type: photo`, `content_id`), without `with_blocks`: a photo has no
   blocks.
5. Group issues by type so the user can fix in batches (e.g. "add a cover to
   these 9 articles").

## Tools used

- `content_get` (`type: section`, one call per content type)
- `content_get` (`type: article`, `event`, `map`, `photo`, `video`, `sound`: lists)
- `content_get` with `content_id` (targeted; `with_blocks` for body presence checks)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## CMS quality score: X/10 (N items, M problematic)

### 🔴 Critical (fix first)
- Articles with no body: N [IDs...]
- Events missing dates: N [IDs...]
- Map points missing coordinates: N [IDs...]

### 🟡 To improve
- Articles with no cover: N
- Summary too short: N
- Empty galleries: N

### 🟢 Minor
- No category assigned: N
- Premium item without free preview: N

## Top 10 items to fix first
| Type | Item | Issues | Recommended action |
|------|------|--------|---------------------|
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- Never apply an edit — the skill is read-only by design. Suggest fixes only.
- If the user wants to fix, redirect to `cms-article-publish` (for articles) or
  `content_change` (only the fields passed change).
- Quality thresholds are tunable (the user can say "a 20-char summary is fine");
  adjust without restarting the audit.
- **Large CMS**: if a type has 500+ items, warn about the cost. Prefer filtering
  by category (`category_ids`, ids read with `content_get`, `type: section`)
  to audit in chunks rather than fetching everything.
- Items of a section fed by an external source (a feed, a channel) cannot be
  read with these tools: say so instead of auditing them.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.
- An answer `upstream_outcome_unknown`, alone or as the `cause` of a
  `partially_done`, is not a refusal: the write was sent and may have been
  applied; so may a write that answers `timeout`, unless its message says
  nothing was sent. Never call it again as it is: read the current state
  with `content_get` first, then write only what is still missing.
- Audit only content types that actually exist in the app — do not report a type
  as "missing content" if the app has no section of that type.

## Next possible actions
- Run `cms-article-publish` to fix or recreate a specific incomplete article.
- Run `cms-editorial-calendar` to check whether flagged items are scheduled or live.
- Re-run this audit after fixes to confirm the quality score improved.
