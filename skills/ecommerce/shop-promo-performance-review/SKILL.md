---
name: shop-promo-performance-review
description: |
  Measure promo impact with a strict pre/during/post comparison: orders,
  revenue, AOV, and estimated lift. Read-only. Use by default whenever the
  user wants to review promo results, discount impact, campaign lift, or
  promo ROI, even indirectly or with approximate wording. Prefer this skill
  over raw MCP tools when it reasonably fits. Skip only if the user
  explicitly asks not to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Tell the user whether a promo changed business outcomes, and by how much,
with enough rigor to decide "repeat, adjust, or stop".

## Access contract

- `READ_ONLY`.

## Input contract

- Promo identifier: code text or promo ID
- Analysis windows:
  - `during`: exact promo active window (required)
  - `pre`: baseline window (default: same duration immediately before)
  - `post`: optional follow-up window (default: same duration immediately after)
- Optional scope filter:
  - product / collection / tag when the promo is scoped

If the user gives relative dates ("last weekend", "this month"), confirm
timezone first.

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **Resolve the promo**:
   - `catalog_get` (`type: promo_code`, no `promo_code_id`): without
     `promo_scope`, one call lists the codes of the four scopes (`ALL`,
     `PRODUCTS`, `COLLECTIONS`, `TAGS`); page by page.
   - If multiple matches on code text, ask the user to pick.
2. **Verify metadata**:
   - `catalog_get` (`type: promo_code`, `promo_code_id`) for the selected
     promo to confirm scope, targets, and active dates.
3. **Load commercial data**:
   - `sales_get` (`type: order`) for pre / during / post windows, with
     `created_from` and `created_to` (exactly `YYYY-MM-DDTHH:MM` in UTC;
     server-side date filters, do not fetch all orders). Leave `CANCELLED`
     orders out of revenue.
   - Each order carries the id of the promo code it used, if any, and the
     amount it took off: count the orders of the window that used this
     code.
   - `catalog_get` (`type: product`) only if needed for label enrichment.
4. **Compute KPIs per window**:
   - Orders
   - Revenue
   - AOV
   - Orders that used the code, and the discount they got
5. **Compute deltas**:
   - During vs pre
   - Post vs pre (if post enabled)
6. **Render decision report**:
   - clear recommendation: keep / tweak / stop.

## Tools used

- `catalog_get` (`type: promo_code`; `type: product` optional)
- `sales_get` (`type: order`)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Promo performance review — CODE_XYZ

### Promo context
- Scope: COLLECTIONS
- Target: "Summer" (42)
- Active dates: 2026-04-20T09:00 → 2026-04-27T23:59 (UTC)

### KPI comparison
| KPI | Pre | During | Delta | Post | Delta vs pre |
|-----|-----|--------|-------|------|---------------|
| Orders | 120 | 158 | +31.7% | 132 | +10.0% |
| Revenue | $9,200 | $11,840 | +28.7% | $9,640 | +4.8% |
| AOV | $76.67 | $74.94 | -2.3% | $73.03 | -4.7% |
| Orders with the code | — | 64 | — | 3 | — |

## Interpretation
- Lift signal: strong / moderate / weak
- Margin pressure signal: low / medium / high (discount granted, and AOV trend)
- Confidence note: sample size and caveats

## Recommended actions
- [ ] Keep same structure for next campaign
- [ ] Tighten duration from 7 days to 4 days
- [ ] Pair with push reminder in final 24h
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- No fabricated attribution: the orders that used the code are counted
  from the orders themselves; the rest of the lift is an **estimate based
  on time-window comparison**, and must be called so. If the orders do
  not show which code they used, the whole comparison is an estimate.
- Do not compare windows with different durations without an explicit warning.
- If any window has fewer than 20 orders, warn about weak confidence.
- Keep this skill read-only. A promo code can be neither changed nor
  deleted with these tools: a "tweak" means a new code (`shop-promo-campaign`).
- On large shops, always filter `sales_get` (`type: order`) server-side by
  date; never full-paginate historical orders.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.

## Next possible actions
- Run `shop-promo-campaign` to launch a revised campaign.
- Run `shop-push-broadcast` to add a final reminder message.
- Run `shop-best-sellers` to see which products captured the lift.
