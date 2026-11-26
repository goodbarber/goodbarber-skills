---
name: shop-promo-campaign
description: |
  End-to-end shop promo campaign design: pick the promocode type (amount,
  product, collection, tag), create the code, and send the announcement
  push broadcast. Dry-run required before creation — the user sees exactly
  what will be created. Use by default whenever the user wants to plan or
  launch a promo, discount, sale, offer, or code-based campaign, even
  indirectly or with approximate wording. Prefer this skill over raw MCP
  tools when it reasonably fits. Skip only if the user explicitly asks not
  to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Deliver a coherent campaign: the right promocode type + well-targeted
announcement push, without date format errors or missing targets.

## Access contract

- `READ_WRITE`.

## Input contract

- Promo scope (`promo_scope`): `ALL` (whole order) | `PRODUCTS` (one
  product) | `COLLECTIONS` | `TAGS`
- Discount: `discount_type` `PERCENT` or `ABSOLUTE`, and `discount_value`
  as a decimal string (`15` for 15 % or for 15 in the shop currency)
- Target per scope:
  - `PRODUCTS` → one `product_id` (a code applies to one product; for
    several products, use a collection or a tag)
  - `COLLECTIONS` → `collection_ids`
  - `TAGS` → `tags` (the tag labels)
  - `ALL` → none (global)
- `name` (required) and the `code` customers will type
- `valid_from` (required) and `valid_until` (omit for no end), exactly
  `YYYY-MM-DDTHH:MM` in UTC
- Optional limits: `max_uses`; `registered_only`; `specific_users_only`
  with `specific_user_ids` (not with `PRODUCTS`); `conditions`
  `PRICE_RANGE` (with `min_price`) or `NUMBER_OF_PRODUCTS` (with
  `min_quantity`)
- Send a push? (yes/no + text + optional web URL — a standard
  `https://...` address, never a custom scheme)

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. **Discovery** (required before creation):
   - If `PRODUCTS`: `catalog_get` (`type: product`, `keyword`) to confirm
     the id
   - If `COLLECTIONS`: `catalog_get` (`type: collection`)
   - If `TAGS`: `catalog_get` (`type: tag`)
   - **Name → ID resolution**: if the user gives a product/collection/tag
     name instead of an ID, fuzzy-match on the list. If ambiguous, ask
     them to pick from a numbered list. Never guess.
2. **Dry-run**: show every setting of the code to the user and request
   confirmation. A promo code can be neither changed nor deleted after
   its creation.
3. **Create the code**: `shop_commit` (`type: promo_code`) with
   `promo_scope`, its target, `name`, `code`, `discount_type`,
   `discount_value`, `valid_from` and the optional settings.
4. **Verify**: `catalog_get` (`type: promo_code`, `promo_code_id`) to
   confirm.
5. **Push** (if requested):
   - `push_send` with `message` (the code in the text), `audience`
     (`everyone`, or `users` with `user_ids` on a shop), `send` (`now`, or
     `at` with `send_at`) and an optional `on_tap` (`open_product` with
     `product_slug`, `open_link` with `link_url`, `open_section` with
     `section_id`)
   - Show the exact text, who receives it and when it leaves, and get the
     user's explicit yes before calling it
6. **Summary**: the created code, its settings, the push send time.

## Tools used

- Discovery: `catalog_get` (`type: product`, `collection`, `tag`)
- Creation: `shop_commit` (`type: promo_code`)
- Verification: `catalog_get` (`type: promo_code`)
- Communication: `push_send`

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Promo campaign — SPRING_SALE_2026

- Scope: COLLECTIONS
- Discount: -20%
- Target: collection "Summer" (ID: 42)
- Dates: 2026-04-20T09:00 → 2026-04-27T23:59 (UTC)
- Max uses: 500
- Code created: SPRING20 ✅
- Push sent: "Summer sale starts now!" → everyone, now ✅
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- **Never** send the push before the promocode is created and verified
  (otherwise we announce a nonexistent code).
- **Never call `push_send` before showing the user the exact text, who
  receives it and when it leaves, and getting their explicit yes.** Ask
  again if any of the three changes. A sent notification cannot be
  recalled.
- An answer `upstream_outcome_unknown` to `push_send` is not a refusal:
  the push may already have reached the users, and so may a push that
  answers `timeout`, unless its message says nothing was sent. Never send
  it again: tell the user that the outcome is unknown and let them check
  the push history in the back office.
- **Date format**: `valid_from` and `valid_until` must be exactly
  `YYYY-MM-DDTHH:MM`, in UTC. Reject invalid formats before hitting the
  API. Omit `valid_until` for a promo with no expiry. `send_at` of a push
  is `YYYY-MM-DDTHH:MM+HH:MM`, with the user's UTC offset.
- **Timezone**: if the user gives relative dates ("this weekend", "next
  Friday"), confirm the intended timezone and convert to UTC for the code.
- If `valid_until` is in the past, block and ask for confirmation.
- **Code text**: when `code` is omitted, the generated code holds an em
  dash (`XXXX-XXXX—XXXX`) that is hard to type at checkout: propose a code
  chosen with the user, without that dash.
- **Once per person**: do not promise a once-per-person limit.
  `one_use_per_user` is stored, but the checkout applies it only to a code
  reserved to registered or listed people, which cannot be combined with
  it here. With `promo_scope` `PRODUCTS`, a code cannot be reserved to
  listed people (`specific_users_only` and `specific_user_ids` are
  refused): use `registered_only`, or another scope.
- **Conditions**: `PRICE_RANGE` takes `min_price` only (`max_price` is
  refused by the shop at the moment).
- The number of people a push reaches cannot be read with these tools:
  do not estimate it.
- Dry-run every mutation.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.
- An answer `upstream_outcome_unknown` to `shop_commit` is not a refusal:
  the code may have been created; so may a code whose creation answers
  `timeout`, unless its message says nothing was sent. Never call it again
  as it is: read the codes with `catalog_get` (`type: promo_code`) first
  and create the code only if it is absent; a code cannot be deleted.

## Next possible actions
- Run `shop-push-broadcast` for a standalone follow-up reminder before the
  promo expires.
- Run `shop-customer-insights` to target dormants with the new code.
- Run `shop-best-sellers` at the end of the promo to measure impact.
