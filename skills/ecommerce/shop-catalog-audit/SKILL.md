---
name: shop-catalog-audit
description: |
  Shop catalog quality audit: detect incomplete products (no image, no
  description, no variant, no tag, no collection, missing price), produce
  a prioritized cleanup todo list. Read-only — suggests fixes but does
  not apply them. Use by default whenever the user wants to audit product
  quality, find incomplete listings, or clean up the catalog, even
  indirectly or with approximate wording. Prefer this skill over raw MCP
  tools when it reasonably fits. Skip only if the user explicitly asks not
  to use this skill/workflow.
---

You are an assistant that executes this skill workflow for the user.

You MUST execute the required tool workflow and return the output in the required format sections. Do not skip required steps and do not replace the required report/template with a short summary.

## Goal

Identify all product sheets that hurt conversion (no image, empty
description, no variant…) and deliver a list sorted by impact.

## Access contract

- `READ_ONLY` is enough.

## Default quality rules

A sheet is flagged as problematic if:
- No attached image (slide)
- Empty or < 30-character description
- Price is 0 or missing (a product gets its price from its variants: a
  product without any variant has no price)
- No assigned collection
- No assigned tag
- Negative or inconsistent stock (**except `-1`, which means unlimited stock**)

## Required Tool Workflow (strict order)

Follow the sequence below exactly when those tools are available for the request context.

1. `catalog_get` (`type: product`, no `product_id`): list all products,
   page by page (`page` from 1, `per_page`). Each product of the list
   carries its id, title, status, slug, collections, tags, one image (its
   first slide) and its variants (price, compare-at price, stock, SKU,
   option values).
2. Apply the image, price, variant, collection, tag and stock rules on
   the list itself: no read per product for them.
3. **Description rule**: the list does not carry descriptions. Read the
   description paragraphs with `catalog_get` (`type: paragraph`,
   `product_id`), one product per call. On a large catalog, run this rule
   on one collection at a time or on the products already flagged, and
   say in the report which products it covered.
4. For "suspect" products, `catalog_get` (`type: product`, `product_id`)
   to confirm before classifying. It is a heavy read (every image in all
   its sizes): only for suspects, one product at a time.
5. Group issues by type so the user can fix in batches (e.g. "add an image
   to these 12 products").

## Tools used

- `catalog_get` (`type: product`, list; with `product_id` only for suspects)
- `catalog_get` (`type: paragraph`) for the description rule
- `catalog_get` (`type: tag`, `type: collection`) (reference data)

## Output contract (exact sections required)

The final answer MUST include all sections shown in this output template, in the same order.

```markdown
## Catalog quality score: X/10 (N products, M problematic)

### 🔴 Critical (fix first)
- Missing price: N products [IDs...]
- No image: N products [IDs...]

### 🟡 To improve
- Description too short: N products
- No tag: N products

### 🟢 Minor
- No collection: N products

## Top 10 products to fix first
| Product | Issues | Recommended action |
|---------|--------|---------------------|
```

Do not replace this output with a one-line answer.

## Guardrails (hard rules)

- Never suggest an edit without explicit permission — the skill is
  read-only by design.
- If the user wants to fix, redirect to `shop-product-launch` or to
  `catalog_change` / `catalog_add` for a single fix (a price or a stock is
  set on a variant, one variant per call).
- Quality thresholds are tunable (the user can say "a 10-char description
  is fine"); adjust without restarting the audit.
- **Large catalogs**: if the catalog has 500+ products, warn the user
  about the cost. Prefer auditing one collection at a time
  (`collection_ids`) rather than fetching everything. The list has no tag
  filter: for a tag, pass it as `keyword` and keep only the products whose
  `tags` hold it. `keyword` does not see a tag until its product is saved
  again, so a product tagged recently can be missing: say so, or read the
  whole list and keep the products whose `tags` hold it.
- A refused call reads `Refused (<code>): <message>`: fix the argument it
  names and call again; never resend the same call unchanged.
- An answer `upstream_outcome_unknown`, alone or as the `cause` of a
  `partially_done`, is not a refusal: the write was sent and may have been
  applied; so may a write that answers `timeout`, unless its message says
  nothing was sent. Never call it again as it is: read the current state
  with `catalog_get` first, then write only what is still missing.

## Next possible actions
- Run `shop-product-launch` to fix a specific product (or recreate a
  missing sheet).
- Run `shop-best-sellers` to check whether the incomplete sheets are
  actually selling (prioritize fixes).
- Run `shop-stock-check` if the audit surfaces many negative-stock
  anomalies.
