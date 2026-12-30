# Installment Sales (IRC Section 453)

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

An installment sale allows taxpayers to defer recognition of capital gains by receiving payments over multiple years rather than in a lump sum. This strategy spreads the tax liability across the years payments are received, potentially reducing the overall tax burden through bracket management and deferral benefits. Installment sales are particularly valuable for real estate sales, business sales, and other large transactions.

## Effective Dates & Key Law Changes

| Provision | Current Law | 2026 and Beyond |
|-----------|-------------|-----------------|
| Capital Gains Rate | 0%/15%/20% + 3.8% NIIT | No change expected |
| Installment Method | Automatic for eligible sales | No change expected |
| Interest Charge (Sec 453A) | >$5M threshold | Same; $5M is **not** indexed |
| Depreciation Recapture (Sections 1245/1250 ordinary) | Recognized in year of sale | No change expected |
| Related Party Rules | 2-year rule | No change expected |

## Key Benefits

- Spread gain recognition over multiple years
- Potential bracket management (stay in lower tax brackets)
- Defer tax, allowing reinvestment of deferred amounts
- Interest income on deferred payments
- Flexibility in structuring transactions
- Can support an estate freeze (but heirs get **no** basis step-up on the note; see below)
- Seller financing can facilitate sales
- Avoid bunching income in single year

## How Installment Sales Work

### Basic Mechanics

```
┌────────────────────────────────────────────────────────────────┐
│                 INSTALLMENT SALE STRUCTURE                      │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Year 0 (Sale)           Years 1-10 (Payments)                 │
│  ────────────           ─────────────────────                  │
│  • Sale closes           • Annual payments received             │
│  • Recognize:            • Recognize portion of gain            │
│    - Depreciation recapture  each year                         │
│    - Any boot received   • Interest income on balance          │
│    - Down payment gain   • Principal reduces gain portion      │
│                                                                 │
│  Formula per payment:                                          │
│  ┌─────────────────────────────────────────────────────┐       │
│  │ Gain Recognized = Payment × Gross Profit Ratio      │       │
│  │                                                      │       │
│  │ Gross Profit Ratio = Gross Profit / Contract Price  │       │
│  └─────────────────────────────────────────────────────┘       │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Gross Profit Ratio Calculation

**Key Terms:**
- **Gross Profit:** Selling price - Adjusted basis
- **Contract Price:** Selling price - buyer-assumed debt, up to the seller's basis (debt above basis is treated as a payment in the year of sale)
- **Gross Profit Ratio:** Gross Profit ÷ Contract Price

**Example Calculation:**

| Item | Amount |
|------|--------|
| Selling Price | $1,000,000 |
| Adjusted Basis | $400,000 |
| **Gross Profit** | **$600,000** |
| Contract Price | $1,000,000 |
| **Gross Profit Ratio** | **60%** |

**Each $100,000 Payment:**
- Principal portion: $100,000
- Gain recognized: $100,000 × 60% = $60,000
- Return of basis: $100,000 × 40% = $40,000

### Payment Components

| Payment Component | Tax Treatment |
|-------------------|---------------|
| Interest | Ordinary income |
| Principal - Gain portion | Capital gain (usually) |
| Principal - Basis portion | Tax-free return of capital |

## Requirements

### Eligible Sales

**Qualifies for Installment Method:**
- Real property
- Personal property (non-inventory)
- Business sales
- At least one payment after year of sale

**Does NOT Qualify:**
- Inventory sales
- Dealer property (held for sale to customers)
- Publicly traded securities
- Depreciation recapture (recognized immediately)

### Related Party Rules (Section 453(e))

**Related Party Definition:**
- Family members (spouse, siblings, children, grandchildren, parents)
- Controlled corporations (>50%)
- Controlled partnerships
- Trusts where taxpayer is beneficiary

**2-Year Disposition Rule:**
If related party sells property within 2 years:
- Seller's deferred gain accelerated
- Exceptions for involuntary conversions, death, and sales without a tax-avoidance purpose

**Depreciable property sold to a controlled entity (Section 453(g)):** the installment method is generally not available at all, and Section 1239 turns the gain into ordinary income.

### Minimum Interest Requirements

**Applicable Federal Rate (AFR):**
Must charge at least AFR or imputed interest applies

| Term | AFR, January 2027 |
|------|----------------------|
| Short-term (≤3 years) | 4.71% |
| Mid-term (over 3, up to 9 years) | 4.91% |
| Long-term (>9 years) | 5.36% |

*Source: Rev. Rul. 2027-2 ([summary](https://www.crowdfundedwealth.com/articles/applicable-federal-rate-afr-2027)). Rates change monthly, and a sale can use the lowest of the current and two prior months. For an amortizing note, use the weighted average maturity to pick the term.*

**Below-market loans:** Interest imputed, potential gift consequences

### Depreciation Recapture

**Section 1245 Property (Equipment):**
- ALL depreciation recapture recognized in year of sale
- Cannot defer under installment method

**Section 1250 Property (Real Estate):**
- Any "additional" depreciation above straight-line is ordinary and recognized in year of sale (rare for post-1986 buildings; cost-segregated components follow the Section 1245 rule)
- Unrecaptured Section 1250 gain (straight-line depreciation, up to 25% rate) **can** be spread over the payments
- It is reported first, before the 0/15/20% gain (Treas. Reg. 1.453-12)

## Client Fit Criteria

### Ideal Candidates

| Characteristic | Why Favorable |
|----------------|---------------|
| Large gain in single year | Avoid bracket spike |
| Retiring business owner | Spread income over retirement |
| Real estate investor | Common transaction type |
| Need seller financing | Creates terms for buyer |
| Estate planning goals | Freeze value; heirs keep reporting the deferred gain |
| Expecting lower future income | Recognize gain when rates lower |

### Installment Sale Suitability

| Gain Amount | Installment Benefit |
|-------------|---------------------|
| Under $100,000 | Minimal (costs may exceed benefit) |
| $100,000 - $500,000 | Moderate (bracket management) |
| $500,000 - $2,000,000 | Significant (substantial deferral) |
| Over $2,000,000 | High (but consider 453A interest) |

### When NOT to Use Installment

| Situation | Recommendation |
|-----------|---------------|
| Need all cash immediately | Can't use installment |
| Loss on sale | No benefit (losses recognized immediately) |
| Low gain, simple transaction | Administrative burden |
| Very large sale (>$5M deferred) | Section 453A interest charge |
| Related party planning to resell | 2-year rule issues |
| Depreciation recapture is most of gain | Can't defer anyway |

## Implementation Steps

### Phase 1: Pre-Sale Analysis

1. **Calculate Gain Structure**
   - Total gain
   - Depreciation recapture portion
   - Capital gain portion
   - State tax considerations

2. **Determine Optimal Payment Structure**
   - Payment period
   - Payment amounts
   - Interest rate (at least AFR)
   - Down payment amount

3. **Evaluate Buyer Credit Risk**
   - Financial strength
   - Collateral available
   - Personal guarantees
   - Security interest in property

### Phase 2: Transaction Structuring

1. **Draft Installment Agreement**
   - Payment schedule
   - Interest rate and calculation
   - Security provisions
   - Default remedies
   - Acceleration clauses

2. **Secure the Obligation**
   - Mortgage/deed of trust
   - Security agreement
   - UCC financing statements
   - Personal guarantees if needed

3. **Address Related Party Issues**
   - Document business purpose
   - Avoid resale within 2 years
   - Consider exceptions

### Phase 3: Closing

1. **Document Everything**
   - Sales agreement
   - Promissory note
   - Security documents
   - Fair market value support

2. **Calculate First-Year Recognition**
   - Down payment
   - Depreciation recapture
   - Any boot received
   - Installment portion

### Phase 4: Ongoing Compliance

1. **Annual Reporting**
   - Form 6252 each year
   - Track payments received
   - Allocate interest vs. principal
   - Monitor related party rules

2. **Interest Charge (if applicable)**
   - Calculate Section 453A interest
   - Report as additional tax on Schedule 2 (Form 1040), or the corporate return's other-taxes line

## Tax Calculations

### Complete Example

**Sale of Commercial Building:**

| Item | Amount |
|------|--------|
| Selling Price | $2,000,000 |
| Original Cost | $1,500,000 |
| Accumulated Depreciation | $500,000 |
| Adjusted Basis | $1,000,000 |
| Total Gain | $1,000,000 |
| - Unrecaptured 1250 Gain | $500,000 |
| - Capital Gain | $500,000 |

**Terms:**
- Down payment: $200,000
- Balance: $1,800,000 over 10 years
- Interest: 5% annually
- Annual principal payment: $180,000

**Gross Profit Ratio:**
$1,000,000 ÷ $2,000,000 = **50%**

**Year 1 Recognition:**

| Item | Amount | Tax Rate |
|------|--------|----------|
| Down payment | $200,000 | |
| × Gross profit ratio | 50% | |
| = Gain recognized | $100,000 | |
| - Unrecaptured 1250 | ($100,000) | 25% |
| - Capital gain | $0 | 20% |

**Years 2-11 Recognition:** each $180,000 principal payment × 50% = $90,000 of gain, with unrecaptured Section 1250 gain used up first.

| Year | Gain | Unrecaptured 1250 (25%) | Other Capital Gain (20%) |
|------|--------|----------|----------|
| 1 (from above) | $100,000 | $100,000 | $0 |
| 2-5 (each) | $90,000 | $90,000 | $0 |
| 6 | $90,000 | $40,000 | $50,000 |
| 7-11 (each) | $90,000 | $0 | $90,000 |
| **Total** | **$1,000,000** | **$500,000** | **$500,000** |

**Interest Income:** Taxed as ordinary income each year

### Comparison: Lump Sum vs. Installment

**$1,000,000 Gain, Federal Tax Only, Same Rates Every Year (25% / 20%, plus 3.8% NIIT):**

| Method | Year 1 Tax | Later Tax | Total Tax | Present Value at 5% |
|--------|------------|----------------|-----------|------------|
| Lump sum | $263,000 | $0 | $263,000 | $263,000 |
| Installment | $28,800 | $25,920 (Years 2-5), $23,420 (Year 6), $21,420 (Years 7-11) | $263,000 | ~$211,700 |

**Deferral Benefit:** about $51,300 in present value. The benefit is larger if smaller yearly gains fall in the 15% bracket, and smaller if rates rise or the buyer defaults. AMT is ignored here: from 2026 a lump-sum gain that pushes AMT income past $500,000 (single) or $1,000,000 (joint) starts to phase out the AMT exemption and can add tax, so model both methods (see [AMT Planning](amt-planning.md)). Tax on the interest income is separate.

## Special Rules

### Warning: Monetized Installment Sales

Promoters offer to route a sale through an intermediary that gives you a long-term note, while a related lender hands you a loan for nearly the full price. The pitch is cash today and tax in 30 years. The IRS says these do not work and [proposed in August 2023](https://www.journalofaccountancy.com/news/2023/aug/prop-regs-identify-monetized-installment-sales-as-listed-transactions/) to make them **listed transactions**. No final rule was found as of December 2026. See [Reportable Transactions](reportable-transactions.md).

### Section 453A Interest Charge

**Applies When:**
- Sale price of the property is over $150,000, and
- Face amount of all such obligations that arose during the year and are still outstanding at year-end exceeds $5,000,000 (not indexed; tested per partner or shareholder for pass-throughs)
- Exceptions include personal-use property and property used in farming
- **Pledge rule:** borrowing against a note covered by these rules is treated as a payment on it

**Interest Charge Calculation:**
- On deferred tax attributable to obligations over $5M
- Interest rate = Section 6621 underpayment rate for the month the year ends (7% for Q4 2026; [8% for Q1 2027](https://www.irs.gov/newsroom/interest-rates-increase-for-the-first-quarter-of-2027))
- Reported annually while the obligation is outstanding
- Source, with a worked example: [IRS Publication 537](https://www.irs.gov/publications/p537)

**Planning:** Sales closed in different tax years, or notes held by separate owners, are tested separately. Splitting one sale artificially does not work

### Electing Out of Installment Method

**When to Elect Out:**
- Expecting higher tax rates in future
- Need to use losses in current year
- Want to recognize gain for other purposes
- AMT planning

**How to Elect:**
- Report full gain on return for year of sale
- Revocable only with IRS consent
- Must be made on timely filed return (including extensions)

### Contingent Payment Sales

**When sale price depends on future events:**
- Maximum selling price rule
- No maximum price rule
- Fixed payment period rule

**Complex rules—consult specialist**

### Disposition of Installment Obligations

| Disposition | Tax Treatment |
|-------------|---------------|
| Sale of note | Gain/loss recognized |
| Gift of note | Gain recognized by donor |
| Bequest at death | **No step-up.** The deferred gain is income in respect of a decedent (Sections 691, 1014(c)); heirs report it as they collect. If the note passes to the buyer, the gain is triggered |
| Cancellation | Gain recognized |
| Default/repossession | Special rules apply |

## Estate Planning Applications

### Installment Sale to Grantor Trust (IDGT)

**Powerful combination:**
1. Sell appreciated asset to IDGT
2. Receive installment note
3. No gain or interest income while the trust is a grantor trust
4. Asset appreciation outside estate
5. Note payments reduce estate further

**See [IDGTs](idgts.md) for details**

### Self-Canceling Installment Note (SCIN)

**Structure:**
- Installment note that cancels at seller's death
- Premium interest rate or price for mortality risk
- If seller dies, the unpaid balance is generally not in the estate
- But the remaining deferred gain **is taxed for income tax purposes** when the note cancels (Section 691(a)(5); *Frane v. Commissioner*, 998 F.2d 567 (8th Cir. 1993))
- If seller lives, the family has paid a premium and may be worse off

**Risk:** The IRS challenges SCINs made by sellers in poor health or priced without a real mortality premium. Treat as an aggressive technique needing an appraisal of the note and specialist counsel.

### Private Annuity (Limited Use Post-2006)

**Note:** Regulations *proposed* in 2006 would tax the gain upfront
- They were never finalized, but most advisers treat upfront gain as the working assumption
- Limited planning applications remain

## Case Study

### Scenario

James, age 62, sells his manufacturing business:
- Sale price: $5,000,000
- Adjusted basis: $1,000,000
- Gain: $4,000,000
- Retiring, will have lower income going forward
- Buyer requests seller financing

### Installment Structure

**Terms:**
- Down payment: $500,000 (10%)
- Balance: $4,500,000 over 10 years (under the $5,000,000 Section 453A threshold)
- Interest: 5% (meets AFR)
- Annual payments: $450,000 + interest

**Gross Profit Ratio:** $4,000,000 ÷ $5,000,000 = **80%**

### Tax Analysis (Year of Sale Plus 10 Payment Years)

Assumptions: married filing jointly, 2026 brackets, no recapture or inventory. Yearly gain falls in the 15% capital gains bracket (which runs to $613,700 of taxable income for 2026) and interest is taxed at 24% (a rounded-up assumption; with no other income, interest would fall in the 22% bracket or lower). The 3.8% NIIT is added to everything for simplicity; James may owe less, because gain from a business he actively ran is largely exempt from NIIT.

| Year | Principal | Interest | Gain (80%) | Federal Tax* |
|------|-----------|----------|------------|------|
| 1 | $500,000 | $0 | $400,000 | $75,200 |
| 2 | $450,000 | $225,000 | $360,000 | $130,230 |
| 3 | $450,000 | $202,500 | $360,000 | $123,975 |
| 4 | $450,000 | $180,000 | $360,000 | $117,720 |
| 5 | $450,000 | $157,500 | $360,000 | $111,465 |
| 6 | $450,000 | $135,000 | $360,000 | $105,210 |
| 7 | $450,000 | $112,500 | $360,000 | $98,955 |
| 8 | $450,000 | $90,000 | $360,000 | $92,700 |
| 9 | $450,000 | $67,500 | $360,000 | $86,445 |
| 10 | $450,000 | $45,000 | $360,000 | $80,190 |
| 11 | $450,000 | $22,500 | $360,000 | $73,935 |
| **Total** | **$5,000,000** | **$1,237,500** | **$4,000,000** | **$1,096,025** |

*Gain at 18.8% ($752,000 in total) plus interest at 27.8% ($344,025 in total)

### Lump Sum Comparison

**If All Cash at Sale:**
- Gain: $4,000,000
- **Year 1 federal tax (20% + 3.8%): about $952,000**
- State tax would apply under either method

**Installment Advantages:**
1. Tax on the gain drops from about $952,000 to about $752,000 because yearly gain stays in the 15% bracket
2. That tax is spread over 11 years
3. Interest income: $1,237,500 (about $893,000 after federal tax)
4. Retirement income stream

**Trade-offs:** James carries the buyer's credit risk for ten years, future tax rates are unknown, and his heirs get no step-up on the note.

## Common Mistakes

| Mistake | Consequence | Prevention |
|---------|-------------|------------|
| Below-AFR interest | Imputed interest, gift issues | Use at least AFR |
| No security | Buyer default risk | Mortgage, UCC filings |
| Related party resale | Gain acceleration | Document and advise |
| Forgetting Form 6252 | IRS inquiry | File annually |
| Ignoring Section 453A | Interest charges | Monitor $5M threshold |
| Not recognizing recapture | Penalties | Recognize ordinary recapture in Year 1, even if no cash is received |

## Key Tax Code References

- **IRC Section 453**: Installment method
- **IRC Section 453(e)**: Related party sales
- **IRC Section 453A**: Interest on deferred tax
- **IRC Section 453B**: Disposition of obligations
- **IRC Section 1274**: Imputed interest
- **IRC Section 7872**: Below-market loans
- **Treas. Reg. 15a.453-1**: Installment method rules

## Related Strategies

- [Exit Planning](exit-planning.md)
- [IDGTs](idgts.md)
- [1031 Exchanges](1031-exchanges.md)
- [Opportunity Zones](opportunity-zones.md)
- [Charitable Strategies](charitable-strategies.md)
- [Capital Gains Planning](capital-gains-planning.md)
- [Listed and Reportable Transactions](reportable-transactions.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
*File Form 6252 for the year of sale and each year a payment is received*
