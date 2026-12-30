# Grantor Retained Annuity Trusts (GRATs)

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

A Grantor Retained Annuity Trust (GRAT) is an irrevocable trust that allows a grantor to transfer appreciating assets to beneficiaries with minimal or no gift tax. The grantor retains an annuity payment for a specified term, and any growth above the IRS assumed rate (Section 7520 rate) passes to beneficiaries tax-free. For 2026 the federal exclusion is $15,000,000 per person ($15,480,000 for 2027), so GRATs mainly help people whose estates are, or may grow, above that amount, or who live in a state with its own estate tax.

## Key Benefits

- Transfer appreciation above 7520 rate gift-tax-free
- "Zeroed-out" GRAT eliminates gift tax entirely
- Grantor retains income stream during trust term
- No use of lifetime gift tax exemption (if properly structured)
- Particularly effective in low interest rate environments
- Can be "rolled" into successive GRATs
- Failed GRAT returns assets to the grantor; the cost is legal, appraisal and administration fees

## How GRATs Work

### Basic Structure

```
┌─────────────┐     Assets      ┌─────────────┐
│   Grantor   │ ───────────────►│    GRAT     │
└─────────────┘                 └─────────────┘
       ▲                               │
       │         Annuity               │
       │◄──────────────────────────────┤
       │         Payments              │
       │                               │
       │                               ▼
       │                        ┌─────────────┐
       │                        │ Beneficiaries│
       │                        │(Remainder)   │
       │                        └─────────────┘
```

### Key Components

| Component | Description |
|-----------|-------------|
| Grantor | Creates and funds the trust |
| Annuity | Fixed payment returned to grantor each year |
| Term | Duration of annuity payments (typically 2-10 years) |
| Remainder | Amount passing to beneficiaries at end of term |
| 7520 Rate | IRS assumed growth rate (changes monthly) |

### Section 7520 Rate

| Month | 7520 Rate |
|-------|-----------|
| January 2024 | 5.2% |
| January 2025 | 5.2% |
| November 2026 | 6.2% |
| December 2026 | 6.0% |
| January 2027 | 6.0% |

*The rate is 120% of the federal mid-term rate, rounded to the nearest 0.2%, and changes monthly. Sources: [IRS prior-year rates](https://www.irs.gov/Businesses/Small-Businesses-&-Self-Employed/Section-7520-Interest-Rates-for-Prior-Years); [Rev. Rul. 2027-2](https://www.irs.gov/pub/irs-drop/rr-27-02.pdf).*

*The examples below use an illustrative 5.0%. At 6.0% the hurdle is higher and the remainder smaller.*

## GRAT Mathematics

### Zeroed-Out GRAT Calculation

**Goal**: Structure annuity so present value equals contributed assets (zero taxable gift)

**Formula:**
```
Annuity Payment = FMV of Assets ÷ Annuity Factor

Where Annuity Factor = [1 - (1 + r)^-n] ÷ r
r = Section 7520 rate
n = Trust term in years
```

**Example: $1,000,000 GRAT, 5.0% rate, 2-year term**
- Annuity factor: 1.8594
- Annual annuity: $1,000,000 ÷ 1.85941 = $537,805
- Total annuity payments: $1,075,610
- Taxable gift: ~$0

### GRAT Success Scenario

If assets grow at 10% (above 5% 7520 rate):

| Year | Beginning Value | Growth (10%) | Annuity Payment | Ending Value |
|------|---------------:|-------------:|----------------:|-------------:|
| 1 | $1,000,000 | $100,000 | ($537,805) | $562,195 |
| 2 | $562,195 | $56,220 | ($537,805) | $80,610 |

**Result**: $80,610 passes to beneficiaries gift-tax-free. With a 6.0% Section 7520 rate the annuity would be $545,437 and the remainder about $64,583.

### GRAT Failure Scenario

If assets grow at only 3%:

| Year | Beginning Value | Growth (3%) | Annuity Payment | Ending Value |
|------|---------------:|------------:|----------------:|-------------:|
| 1 | $1,000,000 | $30,000 | ($537,805) | $492,195 |
| 2 | $492,195 | $14,766 | ($506,961)* | $0 |

*Adjusted payment to exhaust trust

**Result**: Nothing passes to beneficiaries, but no harm done—assets return to grantor

## Requirements

### Legal Requirements
- Irrevocable trust
- Fixed annuity amount (each year's payment may be no more than 120% of the prior year's)
- Annuity must be paid at least annually
- Term must be fixed (not tied to grantor's life for zeroed-out GRAT)
- Cannot be commuted (prepaid)
- Trust document must bar using notes to pay the annuity and bar additional contributions

### IRS Requirements
- Trust must meet IRC Section 2702 requirements
- Annuity must be "qualified interest"
- Cannot have "retained interest" beyond annuity
- Gift tax return (Form 709) required

### Mortality Risk
- If grantor dies during term, assets included in estate
- For zeroed-out GRAT, roughly no worse than not doing GRAT (aside from costs)
- Short terms reduce mortality risk
- Consider life insurance to hedge

## Client Fit Criteria

### Ideal Candidates
- Owners of appreciating assets
- Those expecting returns above 7520 rate
- Individuals with existing estate tax exposure
- Business owners anticipating liquidity event
- Those with concentrated stock positions
- Individuals in good health (for longer-term GRATs)

### Ideal Assets for GRATs
- Pre-IPO stock
- Closely-held business interests
- Real estate expected to appreciate
- Growth stocks
- Assets about to increase in value
- S corporation stock (with planning)

### Less Ideal Candidates
- Those needing asset income for living expenses
- Individuals in poor health
- Assets not expected to outperform 7520 rate
- Those with simple estates below exemption

## Implementation Steps

### Phase 1: Planning and Design

1. **Asset Selection**
   - Identify high-growth potential assets
   - Obtain qualified appraisal if needed
   - Ensure assets can satisfy annuity payments
   - Consider liquidity for annuity payments

2. **Term Selection**
   - Balance growth opportunity vs. mortality risk
   - Shorter terms (2-3 years) reduce risk
   - Longer terms (8-10 years) increase growth potential
   - Consider rolling GRAT strategy

3. **Rate Analysis**
   - Monitor Section 7520 rates
   - Lower rates = lower hurdle = better
   - The rate is the one for the month the GRAT is funded. The two-month look-back in Section 7520(a) is only for transfers with a charitable deduction, so it does not apply to GRATs

4. **Annuity Structure**
   - Level annuity (most common)
   - Increasing annuity (up to 20% annual increase)
   - Front-loaded returns more to grantor
   - Back-loaded maximizes wealth transfer

### Phase 2: Trust Creation

1. **Draft Trust Document**
   - Work with qualified estate attorney
   - Include qualified annuity language
   - Name beneficiaries and trustees
   - GRATs are a poor fit for grandchildren: GST exemption generally cannot be allocated until the annuity term ends (the "ETIP" rule, Section 2642(f)), so consider a non-GST-exempt trust for children as remainder beneficiary

2. **Administrative Setup**
   - Obtain EIN for trust
   - Open trust bank account
   - Establish record-keeping system
   - Set annuity payment schedule

### Phase 3: Funding

1. **Transfer Assets**
   - Deed real estate to trust
   - Re-register securities
   - Assign business interests
   - Document fair market value

2. **File Gift Tax Return**
   - Form 709 required even for zeroed-out GRAT
   - Report transfer and valuation
   - Adequate disclosure starts limitations period

### Phase 4: Administration

1. **Annual Requirements**
   - Make annuity payments timely
   - Can be cash or in-kind distributions
   - Document fair market value of in-kind payments
   - Maintain trust accounting

2. **Tax Reporting**
   - Grantor trust = no separate income tax return
   - Income reported on grantor's Form 1040
   - Grantor pays income tax (further reduces estate)

3. **Term Completion**
   - Distribute remainder to beneficiaries
   - Or pour into continuing trust
   - File final accounting

## Advanced GRAT Strategies

### Rolling GRATs

**Concept**: Fund successive short-term GRATs to manage mortality risk while capturing appreciation

**Structure:**
```
Year 1: Fund GRAT #1 (2-year term)
Year 2: Fund GRAT #2 (2-year term)
Each year: Annuity payments received from earlier GRATs → fund a new 2-year GRAT
At end of each term: Remainder (if any) → beneficiaries or continuing trust
(Continue rolling)
```

**Benefits:**
- Reduces mortality risk
- Captures short-term appreciation events
- Failed GRATs restart fresh
- One strong year is not offset by a later weak one

### Shark-Fin GRAT

**Structure**: Back-loaded annuity in which each payment is up to 120% of the prior year's

**Warning:** A true "shark-fin" schedule (tiny payments, then one balloon) does **not** qualify. Treas. Reg. 25.2702-3(b)(1)(ii) disregards any part of a payment above 120% of the prior year's, which could turn most of the transfer into a taxable gift.

**Example ($1,000,000, 10-year zeroed-out term, 5.0% rate, payments rising 20% a year):**
- Year 1: about $53,549
- Year 10: about $276,299
- Level alternative: about $129,505 every year
- If assets grow 10% a year, the remainder is about $667,000 with rising payments versus about $530,000 with level payments

**Benefits:**
- Maximizes growth time before large payment
- Greater wealth transfer potential
- Higher risk if assets underperform

### GRAT with Life Insurance

**Strategy**: Use annuity payments to fund life insurance trust

**Structure:**
1. Create GRAT with annual annuity
2. Create ILIT for life insurance
3. Gift annuity payments to ILIT (using annual exclusion)
4. ILIT purchases life insurance on grantor
5. If grantor dies during GRAT term, insurance proceeds replace lost transfer

### Sale to IDGT Combined with GRAT

**Strategy**: Maximize wealth transfer using both techniques

**Structure:**
1. Fund GRAT with appreciating asset
2. GRAT remainder pours into IDGT
3. Sell additional assets to IDGT for note
4. Watch GST tax: a GRAT remainder usually is not GST-exempt, so do not mix it with a GST-exempt IDGT without advice

## Risks & Considerations

### Mortality Risk
- Death during term = estate inclusion
- Zeroed-out GRAT: no worse than no planning
- Short terms mitigate risk
- Consider health status

### Investment Risk
- Assets must outperform 7520 rate
- Underperformance = no wealth transfer
- Diversified assets reduce but don't eliminate risk
- Concentrated positions increase both risk and reward

### Interest Rate Risk
- Higher 7520 rates = higher hurdle
- Monitor rates when planning
- Fund in the month with the more favorable published rate
- Consider waiting for rate decreases

### Legislative Considerations (Post-OBBBA)
- OBBBA did not eliminate or restrict GRATs
- Zeroed-out GRATs remain valid planning tool
- No minimum term requirements enacted
- Monitor for future legislative proposals

### Administrative Complexity
- Annual annuity payments required
- In-kind payments require valuation
- Trust accounting necessary
- Professional administration recommended

### State Law Considerations
- Some states have estate tax
- GRAT effectiveness varies by state
- Consider state of trust situs
- State income tax on trust varies

## Case Study

### Scenario
Margaret, age 60, owns $5 million in pre-IPO stock (basis: $500,000). The company plans to go public in 18 months at an expected valuation of $15 million for her shares.

### GRAT Strategy

**Structure:**
- 2-year zeroed-out GRAT
- Section 7520 rate: 5.0%
- Annual annuity: $2,689,024
- Taxable gift: ~$0

**Valuation caution:** The appraisal must reflect facts known at funding, including a planned IPO or sale. In Chief Counsel Advice 202152018 the IRS argued that a GRAT funded on an appraisal that ignored a pending deal failed entirely as a qualified annuity. The earlier in the process, the better.

### Projected Outcomes

**If IPO successful (stock worth $10M after year 1, $15M after year 2):**

| Year | Beginning Value | Growth | Annuity Payment | Ending Value |
|------|---------------:|-------:|----------------:|-------------:|
| 1 | $5,000,000 | $5,000,000 | ($2,689,024) | $7,310,976 |
| 2 | $7,310,976 | $3,655,488 | ($2,689,024) | $8,277,439 |

**Result:**
- Remainder to beneficiaries: $8,277,439
- Gift tax: $0
- Estate tax saved (40%, if Margaret's estate exceeds her exclusion): up to $3,310,976
- Trade-off: beneficiaries take Margaret's low carryover basis, so a later sale can trigger capital gains tax that a step-up at death would have avoided

**If IPO fails (stock worth $4M after year 1, $3M after year 2):**

| Year | Beginning Value | Growth | Annuity Payment | Ending Value |
|------|---------------:|-------:|----------------:|-------------:|
| 1 | $5,000,000 | ($1,000,000) | ($2,689,024) | $1,310,976 |
| 2 | $1,310,976 | ($327,744) | ($983,232)* | $0 |

*Trust exhausted

**Result:**
- Remainder to beneficiaries: $0
- Margaret receives the assets back through the annuity; she is out the setup and appraisal costs

### Alternative: Rolling GRAT Approach

Instead of a single GRAT, Margaret could stagger four 2-year GRATs (the annuity is paid at least annually, and practitioners rarely go shorter than two years):
- GRAT 1: $1,250,000 (January Year 1)
- GRAT 2: $1,250,000 (July Year 1)
- GRAT 3: $1,250,000 (January Year 2)
- GRAT 4: $1,250,000 (July Year 2)

**Benefits:**
- Spreads mortality risk
- Captures appreciation at multiple points (but stock moved after the IPO misses the earlier growth)
- Failed GRATs can be re-funded

## GRAT vs. Other Techniques

| Technique | Gift Tax | Estate Inclusion Risk | Income Tax | Complexity |
|-----------|----------|----------------------|------------|------------|
| GRAT | Zero (if zeroed-out) | If die during term | Grantor pays | Medium |
| IDGT Sale | Seed gift uses exemption | Low if structured properly; the unpaid note stays in the estate | Grantor pays | High |
| FLP/LLC | Discounted gift | Yes, Section 2036 if control or enjoyment is kept | Pass-through | High |
| Outright Gift | Full value | None | Carryover basis | Low |

## Key Tax Code References

- **IRC Section 2702**: Special valuation rules for transfers to family
- **IRC Section 7520**: Valuation tables (actuarial)
- **IRC Section 2036**: Estate inclusion for retained interests
- **IRC Section 2039**: Estate inclusion for annuities
- **Treas. Reg. 25.2702-3**: Qualified interests
- **IRC Section 2642(f)**: Estate tax inclusion period (GST)
- **Monthly AFR revenue rulings**: Section 7520 rates (January 2027: Rev. Rul. 2027-2)

## Related Strategies

- [IDGTs](idgts.md)
- [Lifetime Gift Tax Strategies](lifetime-gift-tax-strategies.md)
- [Family Limited Partnerships](family-limited-partnerships.md)
- [Dynasty Trusts](dynasty-trusts.md)
- [Exit Planning](exit-planning.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
