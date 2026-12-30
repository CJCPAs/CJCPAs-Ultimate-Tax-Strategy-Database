# Trust Taxation Deep Dive

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Trusts are separate taxpaying entities with their own set of tax rules, rates, and planning opportunities. The most striking feature of trust taxation is the highly compressed tax brackets—trusts reach the top 37% rate at just $16,000 of taxable income in 2026, compared to $640,600 for single individuals. This compression creates both challenges and planning opportunities that every advisor should understand.

## Effective Dates & Key Law Changes (Post-OBBBA)

| Provision | 2025 | 2026 | 2027 |
|-----------|------|------|------|
| 37% bracket starts above | $15,650 | $16,000 | $16,500 |
| 20% capital gains rate starts above | $15,900 | $16,250 | $16,750 |
| 0% capital gains rate up to | $3,250 | $3,300 | $3,400 |
| 3.8% NIIT applies above (AGI) | $15,650 | $16,000 | $16,500 |
| Standard Deduction | None | None | None |
| Personal Exemption | $100/$300 | $100/$300 | $100/$300 |
| Section 199A | 20% | 20% (permanent) | 20% (permanent) |

Sources: [Rev. Proc. 2024-40](https://www.irs.gov/pub/irs-drop/rp-24-40.pdf), [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf), [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf). The exemption is $300 for a trust required to distribute all income, $100 for others (an estate gets $600).

**OBBBA Update:** TCJA rates were made permanent, and Section 199A was made permanent at 20% (not 23%, which was a House proposal that did not become law). Trust income planning remains important due to compressed brackets.

## Trust Tax Basics

### Compressed Tax Brackets

**Trust and Estate Tax Brackets:**

| Tax Rate | 2026 | 2027 |
|----------------|----------|----------|
| 10% | $0 - $3,300 | $0 - $3,400 |
| 24% | $3,300 - $11,700 | $3,400 - $12,100 |
| 35% | $11,700 - $16,000 | $12,100 - $16,500 |
| 37% | Over $16,000 | Over $16,500 |

**Comparison to Individual (Single, 2026 taxable income, marginal rate):**

| Income Level | Trust Rate | Individual Rate |
|--------------|------------|-----------------|
| $10,000 | 24% | 10% |
| $50,000 | 37% | 12% |
| $100,000 | 37% | 22% |
| $500,000 | 37% | 35% |

**Key Point:** A single individual needs about 40 times as much taxable income as a trust to reach the 37% rate in 2026 ($640,600 compared with $16,000).

### Types of Trusts for Tax Purposes

| Trust Type | Taxation | When Used |
|------------|----------|-----------|
| **Grantor Trust** | Income taxed to grantor | GRATs, IDGTs, revocable trusts |
| **Simple Trust** | Must distribute all income; taxed to beneficiaries | Income trusts |
| **Complex Trust** | May accumulate income; may have charitable beneficiaries | Discretionary trusts |
| **Grantor Retained Trusts** | Usually drafted so the grantor is taxed (grantor trust) | GRATs, QPRTs |

### Trust Accounting Income vs. Taxable Income

**Key Distinction:**

| Concept | Definition | Use |
|---------|------------|-----|
| **Trust Accounting Income (TAI)** | Income under trust document and state law | Determines required distributions |
| **Distributable Net Income (DNI)** | Modified taxable income | Limits deduction for distributions |
| **Taxable Income** | Income after deductions | Actual tax calculation |

## Grantor Trusts

### Definition

A grantor trust is one where the grantor retains certain powers or interests that cause the trust income to be taxed to the grantor personally, not the trust.

### Grantor Trust Triggers (Section 671-679)

| Trigger | Code Section |
|---------|--------------|
| Power to revoke | 676 |
| Reversionary interest >5% | 673 |
| Power over beneficial enjoyment | 674 |
| Administrative powers (grantor benefit) | 675 |
| Power to substitute assets | 675(4)(C) |
| Income for grantor/spouse benefit | 677 |
| Power to add beneficiaries | 674(a) |

### Tax Treatment

**Grantor Trust:**
- All income, deductions, credits flow to grantor
- Trust files Form 1041 (informational) or uses an optional reporting method; a revocable trust using the grantor's SSN usually files nothing
- Grantor reports on personal return
- No compressed brackets (uses grantor's brackets)

### Planning Implications

**Advantages:**
- Avoid compressed trust brackets
- Grantor paying tax is not treated as a gift (Rev. Rul. 2004-64), so more stays in the trust
- No gain on sales between grantor and trust (Rev. Rul. 85-13)

**Trade-offs:**
- The grantor owes the tax even without receiving the income; plan for cash flow and a way to turn the status off
- Assets kept out of the grantor's estate get no basis step-up at death (Rev. Rul. 2023-2)

**When Intentional:**
- IDGTs (Intentionally Defective Grantor Trusts)
- GRATs
- Installment sales to trusts

## Simple Trusts

### Requirements

1. Must distribute all income currently
2. Does not distribute principal that year
3. No charitable beneficiaries
4. (For that year—same trust can be complex in other years)

### Taxation

**Income Distribution Deduction:**
- Trust gets deduction for distributions
- Beneficiaries report income received
- Character of income flows through (DNI)

### Calculation Example

| Item | Amount |
|------|--------|
| Interest income | $50,000 |
| Dividends | $20,000 |
| Capital gains (allocated to principal) | $30,000 |
| Trust Accounting Income | $70,000 |
| Required distribution | $70,000 |
| Distribution deduction | $70,000 |
| Exemption (simple trust) | $300 |
| Trust taxable income | $29,700 (capital gains only) |

## Complex Trusts

### Characteristics

- May accumulate income
- May distribute principal
- May have charitable beneficiaries
- Most discretionary trusts are complex

### Distributable Net Income (DNI)

**DNI Calculation:**

```
Taxable Income (before the distribution deduction)
+ Tax-exempt interest (net of allocable expenses)
+ Personal exemption
- Capital gains (allocated to principal)
- Extraordinary dividends (simple trusts only, if allocated to principal)
= DNI
```

**DNI Limits:**
1. Trust's deduction for distributions cannot exceed DNI
2. Beneficiary's inclusion cannot exceed DNI

### Distribution Deduction

**For Complex Trust:**
```
Distribution Deduction = Lesser of:
(1) Actual distributions, or
(2) DNI

Both are figured without tax-exempt income.
```

Specific gifts paid in three or fewer installments, and most in-kind distributions beyond basis, follow special rules (Sections 663(a), 643(e)).

### Tier System for Distributions

| Tier | Priority | Consists Of |
|------|----------|-------------|
| **Tier 1** | First | Required income distributions |
| **Tier 2** | Second | All other distributions |

**DNI allocated first to Tier 1, then to Tier 2**

## The 65-Day Rule (Section 663(b))

### Overview

Trustee can elect to treat distributions made within first 65 days of year as made on last day of prior year.

### Application

**Example:**
- Trust year-end: December 31, 2025
- Distribution made: February 15, 2026
- With 663(b) election: Treated as made December 31, 2025
- Result: Reduces 2025 trust income

### Requirements

- Must elect on timely filed return (including extensions); the election is made each year
- Distribution must be made within 65 days of year-end: March 6, or March 5 in a leap year
- Available to complex trusts and estates
- Cannot exceed greater of TAI or DNI

### Strategic Use

| Situation | 65-Day Rule Benefit |
|-----------|---------------------|
| Unexpected year-end income | Distribute to lower-bracket beneficiaries |
| Tax planning opportunity | Shift income to better year |
| Forgot to distribute | May still shift a discretionary distribution to the prior year |

## Capital Gains in Trusts

### Default Treatment

**General Rule:** Capital gains allocated to principal (corpus), not DNI

**Result:** Trust pays tax on capital gains at compressed rates (up to 23.8%)

### Including Capital Gains in DNI

**Can include capital gains in DNI if:**
1. The trust document or state law allocates them to income, **or**
2. They are allocated to principal but consistently treated by the trustee as part of distributions, **or**
3. They are actually distributed, or used to determine the amount distributed

Any of these must be permitted by the governing instrument and local law, or be a reasonable and impartial exercise of the trustee's discretion (Treas. Reg. 1.643(a)-3(b)). Capital gains are normally in DNI in the trust's final year.

**Why Include?**
- Shift capital gains to lower-bracket beneficiaries
- Reduce compressed bracket impact
- Better overall tax result

## Trust Tax Planning Strategies

### Strategy 1: Distribute Income (The Primary Strategy)

**Avoid Compressed Brackets:**
| Distribution Level | Trust Tax | Beneficiary Tax* | Total |
|--------------------|-----------|------------------|-------|
| $0 (accumulate $16,000) | $3,851 | $0 | $3,851 |
| $16,000 (distribute) | $0 | $1,600 | $1,600 |
| **Savings** | | | **$2,251** |

*2026 brackets, ignoring exemptions; assumes the beneficiary stays in the 10% bracket. For a child under the kiddie tax, unearned income above $2,700 (2026) is taxed at the parents' rate. Taxes are only one factor: the trust terms, creditor protection, benefits eligibility and the beneficiary's readiness for money come first.*

### Strategy 2: Use 65-Day Rule

**Year-End Planning:**
1. Review trust income after year-end
2. Decide on and pay distributions by March 6 (March 5 in leap years)
3. Make election on Form 1041
4. Reduce prior year trust tax

### Strategy 3: Elect Grantor Trust Status

**For new trusts:**
- Include grantor trust power
- Tax at the grantor's rates, which reach 37% much later
- Grantor pays the tax without making a further gift

### Strategy 4: Invest for Tax Efficiency

**In Accumulated Trusts:**
| Investment | Trust Treatment |
|------------|-----------------|
| Growth stocks | Deferred gains |
| Municipal bonds | Tax-exempt |
| Qualified dividends | 20% max rate |
| Index funds | Low turnover |
| REITs | Ordinary income (less a 20% Section 199A deduction on qualified REIT dividends) |

### Strategy 5: Charitable Deductions

**Complex trusts can deduct (Section 642(c)):**
- Amounts paid to charity **as the trust document directs or authorizes**
- From gross income
- No percentage-of-income limit, but no deduction for amounts paid from principal, and OBBBA's 35% cap on the value of itemized deductions may affect trusts in the top bracket; confirm current IRS guidance

### Strategy 6: QSST and ESBT for S-Corp Stock

**Qualified Subchapter S Trust (QSST):**
- One income beneficiary
- All income distributed
- Taxed to beneficiary

**Electing Small Business Trust (ESBT):**
- Multiple beneficiaries allowed
- S-Corp income taxed at the highest individual rate (37%), with a Section 199A deduction possible
- More flexible but worse tax treatment

## Trust Tax Calculations

### Complete Trust Tax Example

**The Williams Family Trust (Complex Trust), 2026:**

**Income:**
| Item | Amount |
|------|--------|
| Interest | $30,000 |
| Dividends (nonqualified, for simplicity) | $20,000 |
| Capital gains (long-term, allocated to principal) | $50,000 |
| Rental income | $25,000 |
| **Total** | **$125,000** |

**Expenses:**
| Item | Amount |
|------|--------|
| Trustee fees | $5,000 |
| Tax preparation | $2,000 |
| Investment management | $3,000 (not deductible) |
| **Deductible total** | **$7,000** |

*Costs that arise only because property is in a trust (trustee and trust return fees) are deductible under Section 67(e). Ordinary investment advisory fees are miscellaneous itemized deductions, now permanently disallowed.*

**Distributions:**
| Beneficiary | Amount |
|-------------|--------|
| Child 1 | $30,000 |
| Child 2 | $30,000 |
| **Total** | **$60,000** |

**Tax Calculation:**

**Step 1: Calculate DNI**
| Item | Amount |
|------|--------|
| Total income | $125,000 |
| Less: Capital gains | ($50,000) |
| Less: Deductible expenses | ($7,000) |
| **DNI** | **$68,000** |

**Step 2: Distribution Deduction**
| Item | Amount |
|------|--------|
| Actual distributions | $60,000 |
| DNI | $68,000 |
| **Distribution deduction** | **$60,000** |

**Step 3: Trust Taxable Income**
| Item | Amount |
|------|--------|
| Total income | $125,000 |
| Less: Distribution deduction | ($60,000) |
| Less: Expenses | ($7,000) |
| Less: Exemption | ($100) |
| **Taxable income** | **$57,900** |

**Step 4: Trust Tax (2026 brackets)**
| Component | Amount | Tax |
|-----------|--------|-----|
| Ordinary ($57,900 - $50,000 CG): $3,300 at 10%, $4,600 at 24% | $7,900 | $1,434 |
| Capital gains: $8,350 at 15%, $41,650 at 20% | $50,000 | $9,583 |
| NIIT: 3.8% of AGI above $16,000 | $41,900 | $1,592 |
| **Total trust tax** | | **$12,609** |

**Beneficiary Reporting:**
| Child | Share of DNI | Tax (est. 24%) |
|-------|--------------|----------------|
| Child 1 | $30,000 | $7,200 |
| Child 2 | $30,000 | $7,200 |
| **Total** | **$60,000** | **$14,400** |

**Total Family Tax: $27,009** (assumes neither child owes NIIT)

### What If Trust Accumulated All?

| Item | Amount |
|------|--------|
| Taxable income ($125,000 - $7,000 - $100) | $117,900 |
| Tax on ordinary ($67,900) | $23,054 |
| Tax on capital gains (20%) | $10,000 |
| NIIT (3.8% × $101,900) | $3,872 |
| **Total trust tax** | **$36,926** |

**Savings from distributing: about $9,900**

## Reporting Requirements

### Form 1041

**Due Date:** April 15 (calendar year) or 15th day of 4th month after year-end

**Key Schedules:**
| Schedule | Purpose |
|----------|---------|
| Schedule B | Income distribution deduction |
| Schedule D | Capital gains and losses |
| Schedule E | Rental income |
| Schedule G | Tax computation |
| Schedule K-1 | Beneficiary allocations |

### Schedule K-1 (Form 1041)

**Reports to beneficiaries:**
- Share of income by type
- Deductions passed through
- Credits allocated
- Alternative minimum tax items

### State Filings

**Trust residency varies by state:**
| Factor | States Using |
|--------|--------------|
| Grantor residence | CA, NY, others |
| Trustee residence | Some states |
| Beneficiary residence | Some states |
| Administration location | Some states |
| No tax on accumulated income for many nonresident-beneficiary trusts | DE, NV, SD (often chosen for this; NV and SD have no income tax) |

Moving a trust or its trustee does not always end tax in the original state.

**May owe tax in multiple states!**

## Common Mistakes

| Mistake | Consequence | Prevention |
|---------|-------------|------------|
| Accumulating income unnecessarily | Compressed bracket tax | Distribute to beneficiaries |
| Missing 65-day election | Higher prior year tax | Mark calendar |
| Wrong DNI calculation | Incorrect distribution deduction | Follow formula carefully |
| Ignoring NIIT | Unexpected 3.8% tax | Include in projections |
| Not allocating expenses | Overstated DNI | Properly allocate |
| Forgetting K-1s | Beneficiary penalties | File timely |

## Key Tax Code References

- **IRC Section 641**: Imposition of trust tax
- **IRC Section 643**: DNI definition
- **IRC Section 651-652**: Simple trusts
- **IRC Section 661-663**: Complex trusts
- **IRC Section 671-679**: Grantor trust rules
- **IRC Section 1(e)**: Trust tax rates
- **IRC Section 1411**: Net Investment Income Tax
- **IRC Section 199A**: QBI deduction for trusts
- **Form 1041**: U.S. Income Tax Return for Estates and Trusts
- **Schedule K-1 (1041)**: Beneficiary's Share

## Related Strategies

- [Dynasty Trusts](dynasty-trusts.md)
- [GRATs](grats.md)
- [IDGTs](idgts.md)
- [SLATs](slats.md)
- [Charitable Lead Trusts](charitable-lead-trusts.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
*Trusts Hit 37% Above $16,000 (2026)—Consider Distributions When the Trust's Purpose Allows*
