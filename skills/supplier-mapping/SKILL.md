---
name: supplier-mapping
description: "Links a dropshipping seller's store products to suppliers in DSers (Supplier Mapping) and keeps those links working: finds unmapped or broken products, brings existing store products into DSers, maps variants to a supplier, adds a backup supplier for stockouts, sets different suppliers by country or bundle quantities, replaces a supplier whose price, stock, or SKUs changed, and updates live variants' stock. Use when the user asks which products have no supplier, wants to change or add a supplier for a product, sees Mapping Lost or unmapped items, gets supplier change notices, asks whether suppliers changed prices, stock, or products, or wants products already in their store managed by DSers. Not for finding new products to sell, changing the supplier on one order only, or prices."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: DSers
  version: "0.1.9"
---

# Supplier mapping

Every product the store sells needs a working link to a supplier variant, or its orders cannot be placed. This skill builds those links, repairs them, and swaps suppliers when one stops working.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, stock level, status, or result.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- Reading changes nothing, so make the reads a task needs without asking. Then ask for every decision the user has to make in one reply, with the options you found and the one you recommend. If a preview has open points, show it with those points marked instead of waiting for answers.
- Send each change once. If the outcome is unclear, read the current state again instead of resending.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. Make a call only when the reply needs its result, and read the whole result before calling again: a list also returns its counts for every status, which often answers what the next call would ask. An empty result is an answer. When a list comes back with nothing, do not ask again per status, per store, or with other filters to make sure; say what DSers shows and for which stores, and what the user can do next.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again. Finish the reply with what the earlier calls returned, say which part is missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, no DSers tool will answer until the plan changes, so make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything; give a link when the user has to finish a step in DSers.

## Tools

| Step | Tool | Use |
|---|---|---|
| Find | `DSers:list_managed_store_products` | Store products in DSers, with mapping status and unmapped counts |
| Find | `DSers:search_store_products`, `DSers:import_store_products_to_dsers` | Store products not yet in DSers, and bringing them in |
| Inspect | `DSers:get_managed_store_product`, `DSers:get_store_product_mapping` | Variants, current suppliers, stock, saved mapping |
| Candidates | `DSers:search_supplier_products`, `DSers:get_supplier_product`, `DSers:list_supplier_product_shipping_methods_and_cost` | Replacement suppliers, their variants, and shipping |
| Map | `DSers:apply_product_mapping` | Save Basic or Advanced mapping for chosen variants |
| Candidates | `DSers:search_ai_mapping_candidates` | Supplier products that look like the store product, found by image |
| Changes | `DSers:list_supplier_product_change_notifications` | Supplier cost, stock, SKU, and availability changes in the last 30 days |
| Stock | `DSers:update_managed_store_product` | Set live variants' stock |

## Workflows

### Mapping health: "Which products have no supplier?"

1. `DSers:list_managed_store_products` for each store the user cares about, with the mapping status unmapped for products with no supplier, and with the supplier product status (not available, not found, out of stock, SKU changed) for products whose supplier link broke.
2. `DSers:list_orders` with `supplier_platform_id` 0 lists orders waiting on unmapped items. Match them to the products.
3. Report the total, each group with its products, and the orders each product is holding up. Offer to map the products with waiting orders first.

### Bring store products into DSers

1. `DSers:search_store_products` for the store. Each result says whether it is already in DSers.
2. Show the products not yet in DSers and let the user choose. Import up to five per call with `DSers:import_store_products_to_dsers`.
3. Imported products have no supplier yet. Continue with "Map a product".

### Map a product, or change its supplier

1. Read the product with `DSers:get_managed_store_product` and its mapping with `DSers:get_store_product_mapping`.
2. Get the supplier product: one the user names (a link or ID), or candidates from `DSers:search_ai_mapping_candidates` (look-alikes by image) or `DSers:search_supplier_products` (keyword or image link). For a replacement, check each candidate is the same product, then compare how many store variants it covers, cost, shipping cost and time to the store's main countries, stock, and rating against the current supplier.
3. Read the supplier's variants with `DSers:get_supplier_product` and match each store variant to exactly one supplier variant by its options (color, size, and so on), checked against images, following [references/matching-variants.md](references/matching-variants.md). Names alone are not enough.
4. Preview a table of every store variant: current supplier variant → new supplier variant with its variant ID and cost, and the Ships From value you picked when the supplier ships from more than one place. Mark a variant "to confirm" when the match is unclear, with each supplier variant that could fit, and "no match" when nothing fits. Show the table in the same reply as your questions about those rows, so the user decides with every variant in view. Say what the change affects: future orders, and existing unplaced orders that allow mapping updates. If prices depend on supplier cost, say they may change with the pricing rule.
5. Save with `DSers:apply_product_mapping`, using the variant IDs from the preview, then read the mapping again and report what was saved, what was not, and why.

Choose the mapping type with [references/mapping-types.md](references/mapping-types.md): Basic for one supplier with an optional backup, Advanced for suppliers by country or bundle quantities.

### A supplier changed

1. `DSers:list_supplier_product_change_notifications`, filtered by store or change type if the user asks. Group by type: cost changed, variant out of stock, SKU changed, product unavailable.
2. For each affected store product:
   - **Cost changed**: show old and new cost; find a cheaper supplier, or check the price with `DSers:simulate_pricing_rule`.
   - **Out of stock or unavailable**: find a replacement (candidates above), switch to the backup supplier, or set the variant's stock to zero so the store stops selling it.
   - **SKU changed**: the supplier's variants changed, so the mapping may point to variants that no longer exist. Read the mapping and re-map the affected variants.
3. Orders already waiting for the affected variant switch only as described in [references/mapping-types.md](references/mapping-types.md); one order's supplier is changed with `DSers:update_order_supplier`.

### Set stock on live variants

Read the product with `DSers:get_managed_store_product`, show each variant's current and new stock, and ask whether automatic stock updates should stay on (so supplier stock can overwrite the number later) or be turned off for this product. After agreement, save with `DSers:update_managed_store_product`. The number replaces the current stock; it is not added to it.

## Guardrails

- A mapping decides what the supplier ships. Never map variants on a guess; unmatched variants stay unmatched until the user decides.
- Saving mapping for some variants leaves the others as they are. Say which variants the change covers.
- A saved mapping and a mapping confirmed by reading it back are two different states. Report which one you reached.
- Match the variants yourself as above. Do not start AI Mapping (`DSers:start_ai_product_mapping`): it spends the seller's AI Credits.
- For one order only, use `DSers:update_order_supplier`; mapping changes the product for future orders.

## References

- [references/mapping-types.md](references/mapping-types.md): Basic and Advanced mapping, backup suppliers, country rules, bundles, and how changes reach orders.
- [references/matching-variants.md](references/matching-variants.md): choosing the replacement product, pairing options, and which value pairs are the same, different, or need the user.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, tasks, stores and currencies.
