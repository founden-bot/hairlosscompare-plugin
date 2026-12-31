---
name: hair-loss-prices
description: Compare 2027 US and UK cash prices for hair-loss treatments (oral and topical finasteride, oral and topical minoxidil, 2-in-1 combos, dutasteride, spironolactone, hair-loss blood tests, and FDA 510(k)-cleared laser caps) with first charge, refill renewals, state availability, HSA/FSA, and verified promo codes.
---

# Hair-loss treatment prices

The `hairlosscompare` server returns dated self-pay cash prices read directly on each provider's own public page. It holds no personal health data and requires no account or API key.

## Before calling

Two details change the best option: the **US state** (some telehealth clinics and blood-test labs exclude states such as NY, NJ, RI, HI, or WY) and whether the reader wants **oral tablets vs topical scalp formulas** (important for cat/dog households since topical minoxidil is toxic to pets). If not given, run the lookup anyway and note what state or form filters remain open.

## Which tool

- Oral vs topical 12-month all-in comparison (Year 1 intro vs Year 2+ renewals, pet safety, HSA/FSA): `compare_oral_vs_topical`
- Current cash prices for one medication or form (finasteride, topical finasteride, oral minoxidil, dutasteride, spironolactone): `find_prices`
- First-day charge, 3-month, and 12-month clinic budget or switching savings: `calculate_treatment_cost`
- Every price and billing rule for one named clinic (Ro, HealthRX, Hims, Keeps, Happy Head, Strut Health, Maximus, Hers, Wisp): `find_provider_prices`
- Side-by-side comparison of two clinics (e.g. Hims vs Ro, Hims vs Keeps): `compare_providers`
- Order #1 vs refill renewal charges across subscriptions: `find_plan_costs`
- Hair-loss blood test panels (ferritin, thyroid, vitamin D, hormones) and reader codes: `find_blood_tests`
- FDA 510(k)-cleared laser caps and helmets after active maker promo codes: `find_laser_devices`

## In the answer

- State how the price is billed (monthly, quarterly, 6-month, or 12-month upfront) along with any consult or shipping fee.
- Distinguish Year 1 intro pricing from Year 2+ renewal pricing whenever they differ.
- Name the provider, cite the check date, and link the HairLossCompare `clinic_page` or `page` URL returned by the tool so the reader can review full terms and start from there.
- Compounded formulas (topical finasteride, 2-in-1 finasteride + minoxidil sprays/pills) are not FDA-approved — say so whenever mentioning one.
- Prescription treatments require evaluation by a licensed clinician; this is price data, not medical advice.
- Include the single disclosure line: "Some of the links are from our partners. We might earn a commission if you click one."
