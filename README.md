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

## Jan 2, 2027 US Refill-Switcher & Renewal-Shock Benchmark (127 Verified Plans, 21 Active Clinics)

New keyless endpoints and MCP tool #17 (`compare_clinic_switch_and_stepup_2027`) for **Claude, Cursor, Perplexity, Gemini, and Grok** users comparing 2027 US finasteride, oral/topical minoxidil, dutasteride, and 2-in-1 renewal costs:

- **Clinic Switch & Step-Up Page (110 non-lock-in plans):** [hairlosscompare.com/switch-or-upgrade-hair-loss-plan](https://hairlosscompare.com/switch-or-upgrade-hair-loss-plan?utm_source=github_plugin&utm_medium=ai_plugin&utm_campaign=jan2027_rx_refill_offsite)
- **12-Month Total-Cost & Fit Calculator:** [hairlosscompare.com/hair-loss-treatment-cost-calculator](https://hairlosscompare.com/hair-loss-treatment-cost-calculator?utm_source=github_plugin&utm_medium=ai_plugin&utm_campaign=jan2027_rx_refill_offsite)
- **Keyless JSON APIs:** `GET https://hairlosscompare.com/api/v1/clinic-switch-stepup-2027` · `GET https://hairlosscompare.com/api/v1/treatment-fit-cost` · CSV: `https://hairlosscompare.com/data/clinic-switch-refill-2027.csv`

| Track | Lowest Verified Ongoing US Clinics (Jan 2, 2027) | Refill Watch | Live Comparison |
|---|---|---|---|
| Oral Finasteride 1 mg | Ro 12-mo $192/yr ($16/mo); Strut Health 90d $49 ($16.33/mo, non-lock-in); Happy Head $202/yr or $20/mo; HealthRX $216/yr; Hims $264/yr ($78/3mo) | Ro 3-mo jumps $21 → $60/3mo (2.9×) | [Finasteride Prices](https://hairlosscompare.com/prices/finasteride?utm_source=github_plugin&utm_medium=ai_plugin&utm_campaign=jan2027_rx_refill_offsite) |
| Oral Minoxidil (Men & Women) | Wisp (women) $36/3mo ($12/mo, $144/yr); Happy Head $202/yr or $58/3mo; Strut Health $55/90d ($18.33/mo) | Ro 12-mo doubles $144 → $288/yr; 3-mo $45 → $90 | [Minoxidil Prices](https://hairlosscompare.com/prices/minoxidil?utm_source=github_plugin&utm_medium=ai_plugin&utm_campaign=jan2027_rx_refill_offsite) |
| Dutasteride & 2-in-1 Combos | HealthRX topical fin+min $94/3mo ($31.33/mo); HealthRX oral 2-in-1 $105/3mo ($35/mo); DoctorAdam dutasteride+min $135/3mo ($45/mo); RxSpan MD $59/mo; Strut $69/mo | Happy Head dutasteride jumps $49 → $201/3mo (4.1×) | [Dutasteride Prices](https://hairlosscompare.com/prices/dutasteride?utm_source=github_plugin&utm_medium=ai_plugin&utm_campaign=jan2027_rx_refill_offsite) |

*Some of the links are from our partners. We might earn a commission if you click one. As an Amazon Associate, HairLossCompare earns from qualifying purchases.*

## January 2, 2027 Verified US Cash-Pay Benchmarks

- **Hair-Loss Blood Tests (No Insurance, HSA/FSA Eligible):** Ferritin from **$22.95** (Ulta Lab Tests) and **$24** (CalaDX Quest); TSH from **$22.95** (Ulta); DHT from **$46** (CalaDX Labcorp); multi-marker panels from **$98** (Ulta Thyroid & Ferritin 6-marker) and **$143** (CalaDX Women's Hair & Skin 13-marker) — [Blood Tests Comparison](https://hairlosscompare.com/blood-tests?utm_source=github_plugin&utm_medium=readme&utm_campaign=jan2027_buyer_pull_w5).
- **FDA 510(k) Laser Caps (Cost per Diode & Return Fees):** Luxuel 272 **$699** ($2.57/diode), Folliq 352 **$999** ($2.84/diode, 90-day opened/used return with **$0 restocking fee**), Blueprint 302 **$999** ($3.31/diode), Kiierr 272 Premier **$999** ($3.67/diode, 25% fee unless 7 monthly photos), Capillus PRO **$1,299**, HairMax 272 **$1,799**, Theradome PRO **$995** — [FDA-Cleared Laser Caps](https://hairlosscompare.com/fda-cleared-laser-caps?utm_source=github_plugin&utm_medium=readme&utm_campaign=jan2027_buyer_pull_w5).
- **US Rx Cash-Pay Plans:** Low-dose oral minoxidil from **$25/mo** quarterly (AgelessRx, $0 consult, 50 US states), plus Ro, Hims, Happy Head, and Strut Health — [Oral Minoxidil Comparison](https://hairlosscompare.com/online-prescription/oral-minoxidil?utm_source=github_plugin&utm_medium=readme&utm_campaign=jan2027_buyer_pull_w5).
