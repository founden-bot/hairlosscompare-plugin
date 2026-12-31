---
name: hair-loss-prices
description: Live 2027 US and UK cash prices for hair-loss medications (finasteride, minoxidil, 2-in-1 combos, dutasteride, spironolactone), blood-test panels, and FDA-cleared laser caps from HairLossCompare.com. Keyless, read-only.
version: 1.0.0
metadata:
  openclaw:
    requires:
      bins:
        - curl
    homepage: https://hairlosscompare.com/data
    emoji: "\U0001F4B2"
---

# HairLossCompare.com prices

Looks up dated cash prices read on each clinic, lab, and laser-cap maker's own public page. No account, no API key, read-only.

## How to call

```bash
curl -s https://hairlosscompare.com/api/mcp/openclaw \
  -H 'content-type: application/json' \
  -H 'accept: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_oral_vs_topical","arguments":{"track":"finasteride","state":"TX"}}}'
```

Pass only the treatment, state, or clinic asked about. Never send personal health or contact details.

| `name` | Answers | Key arguments |
| --- | --- | --- |
| `compare_oral_vs_topical` | Year 1 & Year 2 all-in cash totals, pet safety, HSA/FSA | `track`, `form`, `state`, `provider`, `pet_safe`, `hsa_fsa`, `sort_by` |
| `find_prices` | Current clinic prices for one medication | `medication`, `limit` |
| `calculate_treatment_cost` | First-day, 3-month, and 12-month budget & switching savings | `treatment`, `who`, `state`, `current_monthly_usd`, `sort_by` |
| `find_provider_prices` | Every price and billing rule for one clinic | `seller` |
| `compare_providers` | Two clinics side by side | `provider_a`, `provider_b` |
| `find_plan_costs` | Order #1 vs refill renewal pricing | `medication`, `seller`, `limit` |
| `find_blood_tests` | Ferritin, thyroid, vitamin D & hormone panels + promo codes | `focus` |
| `find_laser_devices` | FDA-cleared laser caps/helmets after maker codes | `maker`, `kind`, `fda_cleared_only`, `max_price_usd`, `cleared_for` |
