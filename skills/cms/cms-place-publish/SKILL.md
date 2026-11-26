---
name: cms-place-publish
description: |
  Guided workflow to create a full CMS map point of interest: map item
  (address + latitude/longitude, category, status, scheduling, paywall) +
  structured body paragraphs (text, photo, quote, embed). Dry-run by default —
  the user validates before any mutation. Verifies each mutation with a get to
  confirm. Use by default whenever the user wants to add a place, location,
  venue, store, point of interest, or map pin, even indirectly or with
  approximate wording. Prefer this skill over raw MCP tools when it reasonably
  fits. Skip only if the user explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Create a complete, correctly geolocated map point with its description in one
guided pass, so the place is never published without valid coordinates.

## Access contract

- `READ_WRITE`.

## Input contract

Before starting, gather from the user:
- Title (required, 250 characters at most)
- Target category (required — resolved to a category id)
- `address` (required — postal/text address)
- `latitude` and `longitude` (required — finite decimal coordinates)
- Optional `email`, `phone`, `website`, `summary`, `pin_icon` (1 marker,
  2 flag, 3 star, 4 pushpin, 5 circle, or a custom image), `pin_color`
  (`#RGB` or `#RRGGBB`), `thumbnail_as_pin`
- Optional body blocks (ordered): `text`, `quote` (their `text`), `photo`
  (its `image`; `is_thumbnail: true` for the thumbnail), `embed` (its
  `embed`: iframe HTML or embed code; a bare link works only for YouTube
  or Vimeo)
- Optional publication control: `status` (`published` / `draft` / `stock`),
  `publish_at` (future, **only with `status: stock`**), `unpublish_at`
- Optional `access` (`free` / `premium`) — **apps that sell access only**

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **Pre-flight discovery**:
   - `content_get` (`type: section`, `section_type: map`) → resolve the
     target category ids.
   - **Name → ID resolution**: fuzzy-match a named category on the list; if
     ambiguous, ask the user to pick from a numbered list. Never guess.
2. **Coordinate check**:
   - If the user gives only an address (no lat/lng), **ask for the coordinates**
     — the tools do not geocode. Do not invent coordinates.
3. **Preview (dry-run)**:
   - Show a full summary: title, category, address, latitude/longitude, status
     (a new place is published at once unless `status` says otherwise), and
     the ordered body blocks.
   - **Require explicit confirmation** before any mutation.
4. **Create the map point with its body**:
   - `content_add` (`type: map`, no `content_id`) with `title`,
     `category_ids`, `address`, `latitude`, `longitude`, `status`, the
     optional fields, and `blocks`: up to 10 blocks in reading order, in
     the same call.
   - Keep the `content_id` the answer gives. More blocks: `content_add`
     (`type: map`, `content_id`, `blocks`), up to 10 per call.
5. **Reorder if needed**:
   - `content_get` (`type: map`, `content_id`, `with_blocks: true`) then
     `content_change` (`type: map`, `content_id`, `block_order`) with
     **every block id of the place, once each**.
6. **Final verification**:
   - `content_get` (`type: map`, `content_id`, `with_blocks: true`) → show
     the full state. When a write's answer carries `verification_tools`,
     read with them before saying it is done.

## Tools used

- `content_get` (`type: section`, `type: map`)
- `content_add` (`type: map`)
- `content_change` (`type: map`, to reorder or fix a field)

## Guardrails (hard rules)

- **Coordinates are mandatory and must be finite decimals**: latitude in
  [-90, 90], longitude in [-180, 180]. Never guess them from an address — ask.
- **No rollback**: if the map point is created but a block call fails, leave it
  as-is and list what's missing so the user can resume.
- **Scheduling**: `publish_at` is valid only with `status: stock` and must be
  in the future, RFC 3339 with an offset; confirm the timezone for relative
  dates.
- **Image inputs**: photo blocks accept a public http(s) URL, a data URI or
  base64; local paths are not readable by the server.
- **Paid access**: only set `access` (`free`/`premium`) when the app sells
  access.
- **Refusals**: a refused call reads `Refused (<code>): <message>`; fix the
  argument it names and call again; never resend the same call unchanged.
- An answer `upstream_outcome_unknown`, alone or as the `cause` of a
  `partially_done`, is not a refusal: the write was sent and may have been
  applied; so may a write that answers `timeout`, unless its message says
  nothing was sent. Never call it again as it is: read the current state
  with `content_get` first, then write only what is still missing.

## Output contract (exact sections required)

At each step, log ✅ / ❌, the created id, and the verification result.

Final summary:
```
Place "X" created — ID: 123
- Category: Y
- Address: ... · Coordinates: lat, lng
- Status: published (or: scheduled for YYYY-MM-DDTHH:MM:SS±HH:MM)
- 1 body block ✅
```

## Next possible actions
- Run `cms-content-audit` to confirm the place has no missing fields.
- Run `cms-editorial-calendar` if the place was scheduled to publish later.
- Send a push (`*-push-broadcast`) to highlight the new location.
