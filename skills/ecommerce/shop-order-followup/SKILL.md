---
name: shop-order-followup
description: |
  Produce the todo list of orders needing action: unshipped, incomplete
  shipping, awaiting tracking. Sorted by age and urgency. Proposes shipping
  updates but only applies them after validation. Use by default whenever
  the user wants to review pending orders, shipping follow-up, fulfillment
  backlog, or what still needs action, even indirectly or with approximate
  wording. Prefer this skill over raw MCP tools when it reasonably fits.
  Skip only if the user explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Eliminate the time spent manually scanning the orders list to find the
ones needing action. The user gets a prioritized list.

## Access contract

- `READ_ONLY` for the report.
- `READ_WRITE` only if the user then requests a shipping update.

## Default urgency buckets

- **Critical**: order in `PENDING` status > 48h after creation, no shipment
- **High**: tracking expected but no tracking number for > 24h
- **Medium**: tracking set but the order not marked `FULFILLED`
- **Info**: recent orders to monitor

(Thresholds user-tunable. Status enum: `PENDING`, `FULFILLED`, `DELIVERED`,
`CANCELLED`. There is no separate "paid" state — unshipped = `PENDING`.)

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **List orders** via `sales_get` (`type: order`) filtered
   **server-side** on `order_status: ["PENDING"]` and a `created_from` /
   `created_to` window (exactly `YYYY-MM-DDTHH:MM` in UTC). Never
   full-paginate the whole order table — a busy shop can have 200k+
   orders.
2. **For each suspect order**, `sales_get` (`type: order`, `order_id`):
   one call gives the order with its lines, amounts, customer and
   shipping tracking.
3. **Bucket** into critical / high / medium / info.
4. **If the user requests action** on a specific order, with `shop_commit`
   (`type: order`, `order_id`):
   - `order_status` moves the order one step: `FULFILLED` (shipped) for a
     `PENDING` order, `DELIVERED` for a `FULFILLED` one. It never goes
     back and never skips a step: a pending order to mark as delivered
     takes two calls.
   - `tracking_number` and `tracking_url` set its tracking (they can be
     set again later).
   - Show exactly what will change, get the user's yes for that order,
     call, then read the order again with `sales_get` (`order_id`).

## Tools used

- `sales_get` (`type: order`; `type: customer` optional, to enrich a row)
- `shop_commit` (`type: order`, only on explicit action)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Orders to process — N orders pending

### 🔴 Critical (>48h, no shipment)
| # | Customer | Total | Date | Age | Action |
|---|----------|-------|------|-----|--------|
| 1034 | ... | $89 | 2026-04-14 | 3 d | Mark as shipped |

### 🟠 High (no tracking yet)
...

### 🟡 Monitor
...

## Batch processing suggestions
- 5 "standard home delivery" orders ready → batch process
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- Never modify an order without explicit user confirmation for that
  specific order: a status change cannot be undone.
- Batch updates are proposed but remain a series of individually-validated
  `shop_commit` calls, one order per call — no blind "apply to all".
- Not possible with these tools: cancelling or refunding an order,
  changing what it holds or its address, choosing a carrier. Say so.
- **Large datasets**: always filter server-side (status, date). If the
  dataset still exceeds a sane threshold, narrow the window further
  rather than paginating deep.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.
- An answer `upstream_outcome_unknown`, alone or as the `cause` of a
  `partially_done`, is not a refusal: the write was sent and may have been
  applied; so may a write that answers `timeout`, unless its message says
  nothing was sent. Never call it again as it is: read the current state
  with `sales_get` first, then write only what is still missing.

## Next possible actions
- Run `shop-customer-insights` to see whether the flagged orders come
  from VIPs (priority) or one-shots.
- Run `shop-weekly-digest` to track order-processing SLA over time.
