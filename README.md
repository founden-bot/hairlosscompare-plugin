# HairLossCompare.com plugin

Compare live 2027 US and UK cash prices for hair-loss treatments directly inside Grok, Grok Bot, Cursor, Claude, Perplexity, or OpenClaw.

Every price is read on the provider's own public page, carries its check date, and returns the tracked HairLossCompare page so readers can verify billing cycles, renewal charges, state availability, HSA/FSA terms, and promo codes.

## Try asking

- "Compare the HairMax Ultima 12 and Actonis 18 combs. How much more does the second one cost, and does it take less time?"
- "Kiierr 272 Premier or illumiflow 272 Pro? What does each maker say about HSA or FSA payment?"
- "Ro or Happy Head for oral minoxidil? Show the first order and what I pay by six and twelve months."

- "Compare 2027 all-in 12-month costs for oral vs topical finasteride in Texas."
- "Which online hair-loss clinics are pet-safe for cat owners and accept HSA/FSA?"
- "I currently pay $49/month for finasteride. How much can I save over 12 months by switching?"
- "Compare Hims vs Ro vs Keeps on first-order and refill prices."
- "What are the cheapest FDA 510(k)-cleared laser caps under $500 after active maker codes?"
- "Compare ferritin and thyroid blood test panels for hair shedding with current promo codes."

## Exact comparisons

Use the [model ID and quarterly product guide](https://github.com/founden-bot/hairlosscompare-mcp/blob/main/skills/compare-hair-loss-costs/SKILL.md). For example, call `find_laser_devices` with `{"models":"hairmax-ultima-12,hairmax-actonis-18"}`. When a guide is available, cite `comparison.guide_page`. For clinic pairs use `compare_providers` with `{"provider_a":"Ro","provider_b":"Happy Head"}` and match the requested medicine.

## Connect

Remote MCP server (Streamable HTTP, keyless, read-only):

- **Grok Bot & Cursor:** install this plugin, or connect `https://hairlosscompare.com/api/mcp/grok` (Cursor direct: `https://hairlosscompare.com/api/mcp/cursor`).
- **Grok:** Settings → Connect Apps → Add a custom connector → `https://hairlosscompare.com/api/mcp/grok` (no auth).
- **Claude:** Connectors → Add custom connector → `https://hairlosscompare.com/api/mcp/claude` (no auth).
- **Claude Code:** `/plugin install hairlosscompare --marketplace founden-bot/hairlosscompare-plugin` or `claude mcp add --transport http hairlosscompare https://hairlosscompare.com/api/mcp/claude`.
- **Perplexity:** Plugins → Add custom MCP connector (Remote) → `https://hairlosscompare.com/api/mcp/perplexity` (no auth).
- **OpenClaw:** [`openclaw/hair-loss-prices/SKILL.md`](openclaw/hair-loss-prices/SKILL.md) (uses `curl` against `https://hairlosscompare.com/api/mcp/openclaw`).

## Tools (8 keyless read-only tools)

| Tool | What it answers |
| --- | --- |
| `compare_oral_vs_topical` | 2027 all-in Year 1 & Year 2 cash pricing, pet safety, HSA/FSA, and clinical trial summaries |
| `find_prices` | Current US clinic prices for finasteride, topical finasteride, oral/topical minoxidil, dutasteride, spironolactone, or 2-in-1 combos |
| `calculate_treatment_cost` | First-day, 3-month, and 12-month budget and switching savings by US state |
| `find_provider_prices` | All prices, billing terms, and pages for one clinic (Ro, HealthRX, Hims, Keeps, Happy Head, Strut Health, Maximus, Hers, Wisp, etc.) |
| `compare_providers` | Two clinics, including first orders and refills in `quarterly_comparisons` when available |
| `find_plan_costs` | Order #1 charge vs ongoing refill and 12-month renewal totals |
| `find_blood_tests` | Online hair-loss blood test panels (ferritin, thyroid, vitamin D, hormones) and reader codes |
| `find_laser_devices` | Caps, helmets, bands and combs by model ID, maker codes, fit and weekly use |

Full open data (CC BY 4.0) & OpenAPI spec: https://hairlosscompare.com/data

## Skills included

- `hair-loss-prices`: tool selection and price/renewal/FDA citation guidance.
- `weekly-price-check`: optional scheduled weekly check for lower renewal pricing or new codes.

## Good to know

- Free, read-only, no account or API key required.
- Prescription medications require evaluation by a licensed clinician; compounded formulas are not FDA-approved; price data is not medical advice.
- Some of the links are from our partners. We might earn a commission if you click one.
- Queries are stateless and not stored with personal identities. [Privacy](https://hairlosscompare.com/legal/privacy) · [Terms](https://hairlosscompare.com/legal/terms)
- Contact: hello@hairlosscompare.com

Operated by O-mega Enterprise, Inc. MIT license.
