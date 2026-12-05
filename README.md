# 10 Free n8n Outreach Audit Workflows (Apify + Clay + MCP)

A collection of 10 ready-to-import n8n workflow templates for B2B lead qualification, local business auditing (ideal downstream of Google Maps Scraper), compliance checking, and cold-email personalization without burning LLM tokens on basic site checks.

Every workflow pairs standard n8n nodes (`Manual Trigger`, `Schedule Trigger`, `HTTP Request`, `Filter`, `IF`, `Set`) with zero-browser HTTP/DNS Apify Actors so you can audit thousands of domains for $4 to $6 per 1,000 sites and split hot prospects from warm leads automatically.

## Included Workflows (10 Verticals)

### E-commerce, SaaS, SEO & Compliance
| Use Case | Workflow JSON | Direct Gist | Underlying Apify Actor | Typical Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Shopify Revenue-Leak & Web Pixels Audit** | [`shopify-revenue-leak-audit.json`](workflows/shopify-revenue-leak-audit.json) | [Gist](https://gist.github.com/bbird923/da907032fcdb5568b5fb340b18cfc1d5) | [shopify-outreach-audit-engine](https://apify.com/bbird923/shopify-outreach-audit-engine) | $5 / 1k stores |
| **EU EAA & US ADA Accessibility + Anti-Overlay Audit** | [`eaa-ada-accessibility-audit.json`](workflows/eaa-ada-accessibility-audit.json) | [Gist](https://gist.github.com/bbird923/78f14e835dceff5a235df2ba7bb2b8d2) | [eaa-accessibility-outreach-auditor](https://apify.com/bbird923/eaa-accessibility-outreach-auditor) | $5 / 1k sites |
| **GEO & AI Search Readiness (14 AI Bots + llms.txt)** | [`geo-ai-readiness-audit.json`](workflows/geo-ai-readiness-audit.json) | [Gist](https://gist.github.com/bbird923/901ac251e33c34aa46d9c921a9c65f25) | [geo-ai-readiness-batch-auditor](https://apify.com/bbird923/geo-ai-readiness-batch-auditor) | $4 / 1k sites |
| **B2B Domain Enrichment (DNS SaaS Stack + 5 ATS APIs)** | [`b2b-dns-ats-intent-enrichment.json`](workflows/b2b-dns-ats-intent-enrichment.json) | [Gist](https://gist.github.com/bbird923/8269b86f996baa7414ba9b18a214fbd6) | [b2b-gtm-intent-dns-ats-enricher](https://apify.com/bbird923/b2b-gtm-intent-dns-ats-enricher) | $6 / 1k domains |
| **WordPress & WooCommerce Outdated Plugin Audit** | [`woocommerce-wp-plugin-audit.json`](workflows/woocommerce-wp-plugin-audit.json) | [Gist](https://gist.github.com/bbird923/1d9d41c06245b02d873d3d5c76b51013) | [woocommerce-wordpress-leak-auditor](https://apify.com/bbird923/woocommerce-wordpress-leak-auditor) | $5 / 1k sites |

### High-Ticket Local Verticals (Chain Directly After Google Maps Scraper)
| Use Case | Workflow JSON | Direct Gist | Underlying Apify Actor | Typical Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Boutique Hotel & STR Direct-Booking Audit** | [`hotel-str-direct-booking-audit.json`](workflows/hotel-str-direct-booking-audit.json) | [Gist](https://gist.github.com/bbird923/dbc0fd4b3f530b3cc8f7f5a6c79302d4) | [boutique-hotel-str-direct-booking-auditor](https://apify.com/bbird923/boutique-hotel-str-direct-booking-auditor) | $5 / 1k sites |
| **Real Estate IDX, MLS & Brokerage Lead-Leak Audit** | [`real-estate-idx-brokerage-audit.json`](workflows/real-estate-idx-brokerage-audit.json) | [Gist](https://gist.github.com/bbird923/cb7158dec0af1fe13033a451152ab168) | [real-estate-idx-brokerage-auditor](https://apify.com/bbird923/real-estate-idx-brokerage-auditor) | $5 / 1k sites |
| **MedSpa & Dental Clinic 24/7 Booking & Financing Audit** | [`medspa-dental-booking-leak-audit.json`](workflows/medspa-dental-booking-leak-audit.json) | [Gist](https://gist.github.com/bbird923/a17df11d80dafe81742ce87f907331b8) | [medspa-clinic-booking-leak-auditor](https://apify.com/bbird923/medspa-clinic-booking-leak-auditor) | $5 / 1k clinics |
| **US Law Firm 24/7 Intake & PPC Ad-Leak Audit** | [`law-firm-intake-leak-audit.json`](workflows/law-firm-intake-leak-audit.json) | [Gist](https://gist.github.com/bbird923/975b1531e89814551f5cf7354165e8e9) | [law-firm-intake-leak-auditor](https://apify.com/bbird923/law-firm-intake-leak-auditor) | $6 / 1k firms |
| **HVAC, Roofing, Plumbing & Solar Conversion Audit** | [`home-services-conversion-audit.json`](workflows/home-services-conversion-audit.json) | [Gist](https://gist.github.com/bbird923/89725fda324f22c239273674a607e99d) | [home-services-conversion-auditor](https://apify.com/bbird923/home-services-conversion-auditor) | $5 / 1k sites |

## Quick Setup in n8n (2 Minutes)

1. Open any `.json` file in [`workflows/`](workflows/) and copy the raw JSON (or import from the linked Gist).
2. In n8n, create a new workflow and press `Ctrl+V` / `Cmd+V` on the canvas.
3. Create an Apify account (the free monthly tier covers testing) and copy your API token.
4. Open the **HTTP Request** node and configure a **Header Auth** credential:
   - Header Name: `Authorization`
   - Header Value: `Bearer YOUR_APIFY_API_TOKEN`
5. Replace the sample domains in the **Set** node (or connect Google Maps Scraper, Google Sheets, HubSpot, Airtable, or Clay) and wire the Hot / Warm branches to your CRM or email sender.

## Using Directly Over MCP (Claude Desktop / Cursor / AI Agents)

All 10 Actors work out of the box over Apify's hosted MCP server without writing wrapper code:

```text
https://mcp.apify.com/?tools=bbird923/shopify-outreach-audit-engine,bbird923/eaa-accessibility-outreach-auditor,bbird923/geo-ai-readiness-batch-auditor,bbird923/b2b-gtm-intent-dns-ats-enricher,bbird923/woocommerce-wordpress-leak-auditor,bbird923/boutique-hotel-str-direct-booking-auditor,bbird923/real-estate-idx-brokerage-auditor,bbird923/medspa-clinic-booking-leak-auditor,bbird923/law-firm-intake-leak-auditor,bbird923/home-services-conversion-auditor
```

## Notes and Caveats

- These workflows rely on public HTTP responses, public JSON endpoints (`/products.json`, `/wp-json`, public ATS APIs, WordPress.org Plugin Registry), and public DNS records (MX/TXT/SPF/DMARC).
- Websites running strict WAF challenges (Cloudflare 403) or firing ad pixels strictly server-side behind GTM may have partial visibility; unreachable or filtered domains are excluded from pay-per-event charges.

## License

The workflow JSON files and documentation in this repository are released under the MIT License.
