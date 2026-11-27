# UPI Spend Signals

What 25 billion UPI payments a month say about how Indians spend, and what to build or sell into that flow.

An analysis of NPCI's public UPI statistics (monthly totals from April 2016 to October 2026, plus October 2026 merchant category, state, district, app, bank and credit-line tables).

**Read the full write-up with charts:** open [`upi-spend-signals.html`](upi-spend-signals.html) in a browser.

## Key numbers (October 2026)

| Metric | Value |
|---|---|
| UPI payments | 25,467 million in the month, up 23% year on year |
| Value | ₹31.5 lakh crore, up 16% year on year |
| Average payment | ₹1,238, down from about ₹1,860 at the 2020 peak |
| Average merchant (P2M) payment | ₹603, down from ₹731 in October 2022 |
| Merchant share | 63% of payments but only 31% of value |
| App concentration | PhonePe 45% and Google Pay 32% of volume (77% together) |

## Findings

1. **UPI has become India's cash for small daily purchases.** Volume grows faster than value every year, so the average payment keeps shrinking. Each new wave of users brings smaller, more frequent payments.
2. **Groceries, dairies, digital gold and loan EMIs are growing fastest.** Groceries alone are 4.15 billion payments a month at ₹217 each (26% of merchant UPI, +27%). Dairies +70%, bakeries +92%, digital gold +123% (at a ₹112 average), and loan EMI collections +75% (249 million payments worth ₹88,360 crore).
3. **Bills, recharges and electronics are flat or falling on UPI.** Telecom recharges −3%, utilities −9%, electronics −2%.
4. **Usage is concentrated but the East and Northeast are catching up.** The top 100 of 780 districts make up 60% of location-tagged volume. Tripura +38%, Assam +35%, Meghalaya +33%, West Bengal +29%.
5. **Credit on UPI is early and concentrated.** Paytm handles 74% of credit-line value and one bank issues 75%. Credit-led apps are the fastest movers: Navi +122%, KreditBee from 0.5 to 15.5 million payments. Payments declined on the payer's side (low balance, wrong PIN, limits) rose to about 11% at the five largest payer banks.

## What to build or sell

Ranked by size of the flow, growth, and how open the market is.

1. **Small credit at the moment of payment (₹500 to ₹5,000).** Offer a small credit line when a UPI payment would fail or a balance is low, sold through kirana and daily-needs checkouts.
2. **Software for kirana and daily-needs shops, earning through loans based on their UPI sales.** Billing, customer credit ledger (khata), reordering and supplier payments, monetised through working-capital loans underwritten on the shop's UPI inflows.
3. **Micro saving and investing in ₹10 to ₹100 steps.** Round-ups and daily auto-saves into gold, silver, liquid funds or recurring deposits for first-time savers outside the metros.
4. **Collections and repayment tools for lenders.** UPI-first EMI collection for NBFCs, MFIs and small finance banks.
5. **Any of the above, built for the East and Northeast** in local languages with assisted onboarding.
6. **Loyalty and ordering tools for small eateries** that already take UPI but have no customer data.

**Where not to play:** a new consumer payments app. PhonePe and Google Pay already hold 77% of volume.

## Repository contents

| File | What it is |
|---|---|
| `upi-spend-signals.html` | Full write-up with interactive charts (self-contained, open in any browser) |
| `data/upi_monthly_raw.txt` | Monthly UPI volume and value, April 2016 to October 2026 |
| `data/p2p_p2m_monthly.csv` | Person-to-person vs person-to-merchant volume and value, January 2022 to October 2026 |
| `data/mcc_oct.csv` | Top merchant categories, October of 2023 to 2026 |
| `data/states_oct.csv` | State-wise volume and value, October 2025 and 2026 |
| `data/district_notes.txt` | District concentration summary, October 2026 |
| `data/apps_oct.csv` | UPI app volume and value, October 2025 and 2026 |
| `data/payer_psp_oct.csv` | Approval and decline rates (%) at the largest payer banks, October 2025 and 2026 |
| `data/credit_line_oct26.csv` | Credit line on UPI: share by app and issuer, October 2026 |

CSV files use `|` as the separator. Volume is in millions of transactions and value in ₹ crore.

## Source and caveats

- **Data source: [NPCI (National Payments Corporation of India)](https://www.npci.org.in/) public UPI Product Statistics and Ecosystem Statistics**, downloaded 27 November 2026. All credit for the underlying data goes to NPCI.
- NPCI publishes only the top ~30 merchant categories each month, so a category that drops out of the list has no growth figure.
- 44% of October 2026 volume has no state tag, so state numbers are relative. Per-person figures use approximate 2026 population projections that are not NPCI data.
- Payer-side decline rates include wrong PINs and limit breaches, not only low balances. The opportunities are interpretations of the trends, not claims made by NPCI.

This is an independent analysis and is not affiliated with or endorsed by NPCI.
