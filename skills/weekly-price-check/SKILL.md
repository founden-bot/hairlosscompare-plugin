---
name: weekly-price-check
description: Check once a week whether a hair-loss treatment, blood panel, or FDA-cleared laser cap dropped in price or gained a better promo code in the reader's state, and report only when something changed.
---

# Weekly hair-loss price check

For someone already paying cash for hair-loss treatment who wants a weekly check for lower renewal pricing or new verified codes.

## Set it up

Ask for the treatment (e.g. oral finasteride 1 mg, oral minoxidil, 2-in-1 spray, or a specific laser cap), their two-letter US state, and what they currently pay per month. Prices update at most daily, so once a week (Monday morning) is sufficient.

## Each run

1. Call `compare_oral_vs_topical` or `calculate_treatment_cost` with their treatment, state, and `current_monthly_usd`.
2. For laser caps or blood tests, call `find_laser_devices` or `find_blood_tests`.
3. Compare against last week's saved lowest 12-month all-in total and current monthly spend.

## What to report

- **Changed:** provider name, new price and billing cycle, old price, consult/shipping fees, check date, and the HairLossCompare `clinic_page` link returned by the tool.
- **Unchanged:** one short line, or stay quiet if requested.
- Never present a 12-month prepaid rate as a drop from a month-to-month plan without stating the plan length.
- Remind readers that compounded formulas are not FDA-approved and changing prescriptions requires a licensed clinician.
