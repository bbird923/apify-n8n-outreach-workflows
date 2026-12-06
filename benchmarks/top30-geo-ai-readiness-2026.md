# 2026 GEO & AI Search Readiness Benchmark (Top Tech, SaaS, DTC & Media Sites)

Audited **23 reachable domains** out of 30 tested in **57.17 seconds** using pure async HTTP + DNS (zero headless browser, zero LLM tokens).

## Key Findings
- **Have `/llms.txt`**: 18/23 (78%)
- **Spec-compliant `/llms.txt`** (not soft-404 HTML): 14/23 (61%)
- **Block at least 1 AI training bot** (`GPTBot`, `ClaudeBot`, `CCBot`, `Google-Extended`): 4/23
- **Block at least 1 AI search bot** (`OAI-SearchBot`, `PerplexityBot`, `ChatGPT-User`): 0/23
- **Client-side JS-only SPA shells** (low SSR readability): 0/23

## Full Results Table

| Domain | GEO Score | Grade | AI Search Access % | Blocked Search Bots | Blocked Training Bots | `/llms.txt` | Compliant | SSR Words | DMARC |
| :--- | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| `zapier.com` | **96** | A | 100.0% | None | None | Yes | Yes | 4264 | `reject` |
| `datadoghq.com` | **93** | A | 100.0% | None | None | Yes | Yes | 1868 | `reject` |
| `postman.com` | **92** | A | 100.0% | None | Bytespider | Yes | Yes | 1210 | `quarantine` |
| `apify.com` | **88** | B | 100.0% | None | None | Yes | Yes | 1578 | `reject` |
| `supabase.com` | **88** | B | 100.0% | None | None | Yes | Yes | 1356 | `reject` |
| `cloudflare.com` | **87** | B | 100.0% | None | None | Yes | Yes | 1170 | `reject` |
| `stripe.com` | **87** | B | 100.0% | None | None | Yes | Yes | 2025 | `reject` |
| `webflow.com` | **86** | B | 100.0% | None | None | Yes | Yes | 2828 | `reject` |
| `sentry.io` | **85** | B | 100.0% | None | None | Yes | Yes | 2593 | `reject` |
| `notion.com` | **82** | B | 100.0% | None | None | Yes | No | 378 | `reject` |
| `brooklinen.com` | **81** | B | 100.0% | None | None | Yes | No | 770 | `quarantine` |
| `colourpop.com` | **81** | B | 100.0% | None | None | Yes | No | 4044 | `reject` |
| `n8n.io` | **80** | B | 100.0% | None | None | Yes | Yes | 1475 | `reject` |
| `shopify.com` | **78** | B | 100.0% | None | None | Yes | Yes | 1100 | `reject` |
| `allbirds.com` | **75** | C | 100.0% | None | None | Yes | No | 14836 | `quarantine` |
| `github.com` | **72** | C | 100.0% | None | Bytespider | Yes | Yes | 1200 | `quarantine` |
| `linear.app` | **72** | C | 100.0% | None | None | Yes | Yes | 1475 | `reject` |
| `slack.com` | **72** | C | 100.0% | None | None | Yes | Yes | 1985 | `reject` |
| `anthropic.com` | **71** | C | 100.0% | None | None | No | No | 324 | `reject` |
| `techcrunch.com` | **68** | C | 100.0% | None | GPTBot, ClaudeBot, anthropic-ai, CCBot, Bytespider | No | No | 1765 | `reject` |
| `figma.com` | **65** | C | 100.0% | None | GPTBot, ClaudeBot, Google-Extended, CCBot, Bytespider | No | No | 648 | `quarantine` |
| `airtable.com` | **61** | D | 100.0% | None | None | No | No | 1182 | `reject` |
| `openai.com` | **54** | D | 100.0% | None | None | No | No | 506 | `reject` |

## Reproduce or Run on Your Own Domain List
- Raw CSV dataset: [`top30-geo-ai-readiness-2026.csv`](top30-geo-ai-readiness-2026.csv)
- Free n8n workflow template: [`../workflows/geo-ai-readiness-audit.json`](../workflows/geo-ai-readiness-audit.json)
- Interactive toolkit page: https://bbird923.github.io/apify-n8n-outreach-workflows/
- Apify Actor ($4 / 1,000 sites, free monthly tier covers testing): https://apify.com/bbird923/geo-ai-readiness-batch-auditor
