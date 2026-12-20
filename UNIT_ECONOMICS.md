# Unit economics

No actual customer revenue, hosting bill, database invoice, acquisition cost or active-user count was supplied. The current app has no documented billing integration. The following is an accounting model to populate using verified data, not a forecast or measurement.

| Input | Actual status |
|---|---|
| Paying users (P) | Unknown / not measured |
| Monthly active users (A) | Unknown / not measured |
| Monthly price per paying user (R, INR) | Not set |
| Monthly hosting, DB and CI costs (H, D, C, INR) | Unverified |
| Monthly variable payment fees (F, INR) | Unverified; no payment implementation |
| AI cost (M, INR) | No current documented runtime inference; actual spend not verified |
| Acquisition spend and new paying customers | Unverified |

## Calculation framework

- Monthly revenue = P × R
- Monthly direct cost = H + D + C + F + M
- Direct cost per active user = monthly direct cost / A (if A > 0)
- Gross contribution = revenue − direct cost
- Gross margin = gross contribution / revenue × 100% (if revenue > 0)
- CAC = attributable acquisition spend / new paying customers (if denominator > 0)
- Break-even paying users = fixed cost / (price − variable cost per paying user), rounded up if contribution is positive.

Track support, security, maintenance, taxes and payment-processing costs if commercialization proceeds. Use current official pricing links in PRICING_SOURCES.md and actual usage/billing evidence. With unavailable inputs, all calculated results remain unknown rather than zero.
