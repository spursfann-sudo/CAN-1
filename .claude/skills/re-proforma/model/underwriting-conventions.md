# Underwriting Conventions

Canyon's default assumptions and go/no-go thresholds for SFR residential deals.

---

## Deal Type Selection

Always ask Canyon which scenario to model: Flip, BRRRR/Hold, or both.
If he doesn't know, run both and present them side by side.

---

## Rehab Categories & Hold Periods

| Category | Definition | Flip Hold | BRRRR Hold |
|---|---|---|---|
| Light | Cosmetic only | < 4 months | N/A |
| Moderate | Cosmetic + some systems | < 6 months | N/A |
| Heavy | Major systems or gut rehab | < 12 months | ~6 months to stabilized |

BRRRR deals are almost always heavy rehab. Default to 6 months for BRRRR carry.

---

## Rehab

- Estimate by **line item** (each trade or scope of work), not per SF
- Add **5% contingency** on top of total rehab estimate (standard)
- Do not pad individual line items -- put all risk buffer in the contingency line

---

## Carry Costs

Carry = loan interest + insurance + property taxes + utilities + other holding costs.

**Carry costs are real inputs, not rule-of-thumb estimates.**
- Look up actual tax record for property taxes
- Get an insurance quote or use a comparable from Canyon's existing portfolio
- Estimate utilities based on property size and condition
- Future: use the `research` skill to pull these numbers automatically

Do not estimate carry as a % of purchase price. Use actual numbers.

---

## Financing

- **Preferred:** Hard money (Canyon has a pool of lenders)
- **BRRRR refi:** DSCR loan
- **Rate assumption:** Pull current market rates at time of analysis (web search)
- Do not use stale rate assumptions -- always note the rate and date sourced

---

## ARV (After Repair Value)

- Method: **comparable sales** (sold comps, not list price)
- Pull 3+ comps: similar SF, bed/bath, condition, within 1 mile, sold within 6 months
- Flag the comps used in the Assumptions table
- Future: integrate MLS data agent for automated comp pulls

---

## Selling Costs (Flip Exit)

| Item | Default | Note |
|---|---|---|
| Agent commission | 5–6% | May save ~1% via Canyon's agent network |
| Title | 1.5% | Standard |
| Concessions | Variable | Ask Canyon; flag if unknown |

---

## Go/No-Go Threshold (Flip)

- **Minimum profit margin: 20%** of total basis (purchase + rehab + carry)
- This is also Canyon's primary lender's threshold
- Flag clearly: PASS (≥20%) or FAIL (<20%)

---

## Vacancy (Hold)

- **5%** of gross rent (Huntsville SFR standard)

---

## Operating Expenses (Hold)

All expenses are calculated as % of Effective Gross Income (EGI = gross rent minus vacancy).

| Expense | Default | Note |
|---|---|---|
| Property management | 10% | Innkeeper Services (Canyon/Chris entity) |
| Maintenance | 8% | Standard for value-add SFR |
| CapEx reserve | 7% | Standard for older stock properties |
| Insurance | Real input | Look up or estimate from portfolio |
| Property taxes | Real input | Pull from tax record |
| Utilities | Real input | Estimate from property size/condition |

Total reserves (maintenance + CapEx): **15% of EGI** -- slightly conservative for older Huntsville stock.
Tighten as actual cost history is built.

---

## BRRRR Success Criteria

A BRRRR deal passes if:
1. **100% of invested capital is returned** via the DSCR cash-out refi
2. **Any positive cash flow** remains after debt service

Long-term thesis: Huntsville is a rapidly growing market. Asset appreciation carries the hold.
Cash flow is a bonus, not the primary driver on hold decisions.

BRRRR Status labels:
- **Full pull** -- 100%+ of capital out, positive cash flow
- **Partial** -- <100% capital out but positive cash flow; flag how much left in
- **Not achieved** -- negative cash flow or capital trapped; flag and explain why

---

## Return Metrics by Deal Type

| Deal Type | Primary Metric | Secondary Metrics |
|---|---|---|
| Flip | Cash-on-cash return (deal) | Gross profit, profit margin % |
| BRRRR / Hold | Monthly cash flow + cash left in deal | CoC return (annual), DSCR ratio |
| Stabilize & Sell | Cap rate | NOI, projected sale price |

**Cash-on-cash return is the single metric that applies to all deal types.**

---

## Future Capability Uplift (not yet built)

- **Research skill:** Auto-pull current hard money rates, insurance estimates, and tax records for carry cost inputs
- **MLS comp agent:** Pull comparable sales data for ARV directly from MLS
