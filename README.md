# Dropshipping Alternative Suppliers for DSers

Find alternative dropshipping suppliers with DSers when a product runs out of stock, costs more, or ships too slowly: compare look-alike AliExpress suppliers on cost, stock, and shipping, match every variant, and switch suppliers or add a backup.

A supplier runs out of stock, raises the price, or starts shipping slowly, and the product keeps selling. Replacing it means finding the same item from another supplier, making sure it really is the same, and linking every color and size to the new listing, where the names rarely line up: "SkyBlue" against "SKY BLUE", "37" against "37-38", "For iPhone 15 Pro" against "iPhone 15 Pro". This plugin does it in one Claude conversation, with your own DSers account:

- **Find look-alike suppliers**: search by the product's images, a keyword, or a supplier link, and compare cost, shipping to your main countries, delivery time, stock, and rating with your current supplier.
- **Check it is the same product**: compare images and titles, and see which of your variants each candidate covers.
- **Match every variant**: pair each of your variants with the supplier's across different spellings, size ranges, and units. When more than one supplier variant could fit, Claude lists them for you to choose.
- **Switch or add a backup**: save the new supplier as the main one, or as a backup that takes over when the main one is out of stock, or set suppliers by country with Advanced mapping. Claude then reads the saved mapping back.
- **Keep mappings working**: find products with no supplier or a broken supplier link, and see which supplier price, stock, and SKU changes affect your products.

Before Claude changes anything in DSers or in your store, it shows what will change and waits for you to agree in the chat.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and its skill is based on the supplier-mapping skill of the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skill**:

| Skill | What it helps with |
| --- | --- |
| supplier-mapping | Products with no supplier or a broken link, bringing store products into DSers, look-alike suppliers, matching variants, main and backup suppliers, suppliers by country or bundle, supplier changes, and live stock |

The DSers connection also gives Claude the DSers tools for the rest of a dropship store's daily work, such as product research, listings, pricing rules, orders, and tracking. This plugin adds a skill only for suppliers and mapping.

## Try it

- "Review this product’s supplier mapping. Compare visual alternatives by product fit, price, freight, and ratings, then show me the proposed mapping before applying it."
- "The supplier of my yoga leggings is out of stock in Navy. Find the same leggings from another supplier that ships to the US and match all colors and sizes."
- "Add a backup supplier for my best-selling phone case, so orders still go out when the main one runs out."
- "Which of my products have no supplier, and which orders are they holding up?"

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Dropshipping Alternative Suppliers for DSers, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**

```text
/plugin install dropshipping-alternative-supplier-for-dsers --marketplace lofder/dropshipping-alternative-supplier-for-dsers
```

On Claude Code versions before 2.1.275, add the marketplace first:

```text
/plugin marketplace add lofder/dropshipping-alternative-supplier-for-dsers
/plugin install dropshipping-alternative-supplier-for-dsers@dropshipping-alternative-supplier-for-dsers
```

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_alternative_supplier&utm_content=readme)
- A DSers Advanced, Pro, or Enterprise plan. These plans include MCP Connection; Basic does not ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)).
- At least one Shopify or Wix store connected in DSers.
- No AI Credits: Claude matches the variants itself and does not run DSers AI Mapping.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).

## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)

## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)

## Data, network, and approvals

- The plugin contains one skill and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: dropshipping-alternative-supplier-for-dsers@0.1.5`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The DSers connection gives Claude all DSers tools, including write operations such as placing supplier orders, changing prices, and publishing listings. The skill in this plugin changes supplier mappings, brings store products you choose into DSers, and sets the stock of live variants. Claude shows each change first and makes it only after you agree in the chat. New orders use the new mapping; orders not yet placed may switch too, unless their supplier was set by hand. Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall dropshipping-alternative-supplier-for-dsers@dropshipping-alternative-supplier-for-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/dropshipping-alternative-supplier-for-dsers/issues)

## License

[MIT](LICENSE)
