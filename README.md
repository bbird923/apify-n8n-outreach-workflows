# Free n8n Outreach Audit Workflows (Apify + Clay + MCP)

A collection of ready-to-import n8n workflow templates for B2B lead qualification, website compliance auditing, and cold-email personalization without burning LLM tokens on basic page checks.

Every workflow below pairs standard n8n nodes (`Manual Trigger`, `Schedule Trigger`, `HTTP Request`, `Filter`, `IF`, `Set`) with zero-browser HTTP/DNS Apify Actors so you can audit thousands of domains for $4 to $6 per 1,000 sites and split hot prospects from warm leads automatically.

## Included Workflows

| Use Case | Workflow JSON | Direct Gist | Underlying Apify Actor | Typical Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Shopify Revenue-Leak & Web Pixels Audit** | [`workflows/shopify-revenue-leak-audit.json`](workflows/shopify-revenue-leak-audit.json) | [Gist](https://gist.github.com/bbird923/da907032fcdb5568b5fb340b18cfc1d5) | [shopify-outreach-audit-engine](https://apify.com/bbird923/shopify-outreach-audit-engine) | $5 / 1k stores |
| **EU EAA & US ADA Accessibility + Anti-Overlay Audit** | [`workflows/eaa-ada-accessibility-audit.json`](workflows/eaa-ada-accessibility-audit.json) | [Gist](https://gist.github.com/bbird923/78f14e835dceff5a235df2ba7bb2b8d2) | [eaa-accessibility-outreach-auditor](https://apify.com/bbird923/eaa-accessibility-outreach-auditor) | $5 / 1k sites |
| **GEO & AI Search Readiness (14 AI Bots + llms.txt)** | [`workflows/geo-ai-readiness-audit.json`](workflows/geo-ai-readiness-audit.json) | [Gist](https://gist.github.com/bbird923/901ac251e33c34aa46d9c921a9c65f25) | [geo-ai-readiness-batch-auditor](https://apify.com/bbird923/geo-ai-readiness-batch-auditor) | $4 / 1k sites |
| **B2B Domain Enrichment (DNS SaaS Stack + 5 ATS APIs)** | [`workflows/b2b-dns-ats-intent-enrichment.json`](workflows/b2b-dns-ats-intent-enrichment.json) | [Gist](https://gist.github.com/bbird923/8269b86f996baa7414ba9b18a214fbd6) | [b2b-gtm-intent-dns-ats-enricher](https://apify.com/bbird923/b2b-gtm-intent-dns-ats-enricher) | $6 / 1k domains |
| **WordPress & WooCommerce Outdated Plugin Audit** | [`workflows/woocommerce-wp-plugin-audit.json`](workflows/woocommerce-wp-plugin-audit.json) | [Gist](https://gist.github.com/bbird923/1d9d41c06245b02d873d3d5c76b51013) | [woocommerce-wordpress-leak-auditor](https://apify.com/bbird923/woocommerce-wordpress-leak-auditor) | $5 / 1k sites |

## Why Deterministic Audits Instead of Prompting an LLM?

1. **No hallucinated tech stacks**: Shopify's official Meta/TikTok/Google/Reddit ad channels now live inside the sandboxed `webPixelsConfigList` JSON blob, and enterprise B2B SaaS tools often only appear in DNS TXT/SPF records or public ATS boards (Greenhouse, Lever, Ashby, SmartRecruiters, Workable). Deterministic parsers pull verifiable facts instead of guessing from homepage copy.
2. **Flat schemas for Clay, Sheets, and Instantly/Smartlead**: Every Actor outputs single-level JSON columns (`primaryEmail`, `outreachHook`, `leakFlags`, `icpScore` / `buyingIntentScore`, `hasDmarc`, etc.) with zero nested array cleanup.
3. **Skip charges on blocked sites**: Domains behind strict Cloudflare 403 bot walls or dead DNS records are returned as unreachable and excluded from pay-per-event charges.

## Quick Setup in n8n (2 Minutes)

1. Open any `.json` file in [`workflows/`](workflows/) and copy the raw JSON (or import directly from the linked Gist).
2. In n8n, create a new workflow and press `Ctrl+V` / `Cmd+V` on the canvas.
3. Create an Apify account (the free monthly tier covers testing) and copy your API token.
4. Open the **HTTP Request** node and configure a **Header Auth** credential:
   - Header Name: `Authorization`
   - Header Value: `Bearer YOUR_APIFY_API_TOKEN`
5. Replace the sample domains in the **Set** node (or connect Google Sheets, HubSpot, Airtable, or Clay) and wire the Hot / Warm output branches to your CRM or email sender.

## Using Directly Over MCP (Claude Desktop / Cursor / AI Agents)

All five Actors work out of the box over Apify's hosted MCP server without writing wrapper code:

```text
https://mcp.apify.com/?tools=bbird923/shopify-outreach-audit-engine,bbird923/eaa-accessibility-outreach-auditor,bbird923/geo-ai-readiness-batch-auditor,bbird923/b2b-gtm-intent-dns-ats-enricher,bbird923/woocommerce-wordpress-leak-auditor
```

## Notes and Caveats

- These workflows rely on public HTTP responses, public JSON endpoints (`/products.json`, `/wp-json`, public ATS APIs, WordPress.org Plugin Registry), and public DNS records (MX/TXT/SPF/DMARC).
- Websites running strict WAF challenges (Cloudflare 403) or firing ad pixels strictly server-side behind GTM may have partial visibility.

## License

The workflow JSON files and documentation in this repository are released under the MIT License.
