# Global Intangible Low-Taxed Income (GILTI) Planning

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Global Intangible Low-Taxed Income (GILTI) is a category of income introduced by the Tax Cuts and Jobs Act of 2017 that requires U.S. shareholders of Controlled Foreign Corporations (CFCs) to include certain foreign earnings in their U.S. taxable income annually, regardless of whether those earnings are distributed. GILTI represents a fundamental shift from a deferral system to a current-inclusion system for certain foreign income.

## Effective Dates & Key Law Changes

For tax years beginning after December 31, 2025, OBBBA (P.L. 119-21) renamed GILTI **"net CFC tested income" (NCTI)** and changed the math. Use the column that matches the shareholder's tax year.

| Provision | Tax years through 2025 (GILTI) | Tax years beginning after 12/31/2025 (NCTI) |
|-----------|------------------------|------------------------|
| Annual inclusion | Required | Required |
| Section 250 deduction (C corporations, and individuals who elect Section 962) | 50% | **40%** |
| Corporate rate before foreign tax credits | 10.5% | **12.6%** |
| Deemed-paid foreign tax credit | 80% of tested foreign taxes | **90%** |
| QBAI exclusion | 10% of QBAI (net of interest) | **Repealed** |
| Individual without a Section 962 election | Ordinary rates, no deduction, no deemed-paid credit | Same |

At a 90% credit, the foreign effective rate that leaves no residual U.S. corporate tax is about 14% (12.6% / 90%), before expense allocation.

*Sources: [P.L. 119-21](https://www.congress.gov/119/plaws/publ21/PLAW-119publ21.pdf); [Gibson Dunn summary](https://www.gibsondunn.com/tax-highlights-of-the-one-big-beautiful-bill-act/); [EisnerAmper summary](https://www.eisneramper.com/insights/tax/us-international-tax-provisions-obbba-0725/). Treasury announced several final international regulation packages in late December 2026 ([overview](https://www.currentfederaltaxdevelopments.com/blog/2026/12/28/treasury-finalizes-three-international-tax-regulatory-packages-under-the-obbba-technical-analysis-of-td-10066-td-10065-and-td-10063)); check their effective dates before filing.*

## What is GILTI?

### Basic Concept

**Through 2025:** GILTI = Net CFC Tested Income - Net DTIR, where Net DTIR = (10% × Qualified Business Asset Investment) - certain interest expense

**After 2025:** NCTI = Net CFC Tested Income (no QBAI reduction)

**In Plain English (through 2025):**
- Earnings from CFCs above a "normal" return on tangible assets
- "Normal return" = 10% of tangible asset basis
- Excess treated as intangible income
- Included in U.S. shareholder's income currently

After 2025 there is no "normal return" carve-out. All net tested income is included.

### GILTI Components

| Term | Definition |
|------|------------|
| **Tested Income** | CFC gross income minus: Subpart F, ECI, FPHCI, high-tax excluded, related dividends |
| **Tested Loss** | If CFC has loss under tested income rules |
| **Net Tested Income** | Sum of tested income - tested losses from all CFCs |
| **QBAI** (through 2025) | Quarterly average of adjusted basis in CFC's depreciable tangible property |
| **Net DTIR** (through 2025) | (10% × QBAI) - specified interest expense |
| **GILTI Inclusion** (through 2025) | Net Tested Income - Net DTIR |
| **NCTI Inclusion** (after 2025) | Net Tested Income |

### GILTI Calculation Example

**U.S. individual owns 100% of CFC (no interest expense):**

| Item | 2025 (GILTI) | 2026+ (NCTI) |
|------|--------|--------|
| CFC Tested Income | $1,000,000 | $1,000,000 |
| CFC Tested Loss (from other CFC) | $0 | $0 |
| Net Tested Income | $1,000,000 | $1,000,000 |
| QBAI (tangible assets) | $2,000,000 | Not used |
| QBAI Exclusion (10%) | $200,000 | $0 |
| **Inclusion** | **$800,000** | **$1,000,000** |

## Requirements

### Who is Subject to GILTI?

**U.S. Shareholders of CFCs:**
- U.S. person (citizen, resident, domestic entity)
- Owns 10%+ of CFC voting power OR value
- On any day during CFC's tax year

**Controlled Foreign Corporation:**
- Foreign corporation
- U.S. shareholders own >50% vote or value
- Looking at 10%+ shareholders only

### What is Tested Income?

**Included:**
- Gross income from active business
- Certain services income
- Manufacturing income abroad

**Excluded:**
- Subpart F income (taxed separately)
- Effectively connected income
- Dividends from related CFCs
- Foreign oil and gas income
- High-taxed income (election available)

### Qualified Business Asset Investment (QBAI): Tax Years Through 2025 Only

**Counts as QBAI:**
- Tangible depreciable property
- Used in CFC's trade or business
- Quarterly average of adjusted basis
- Uses alternative depreciation system (ADS)

**Doesn't Count:**
- Inventory
- Land
- Intangible property
- Property not in trade or business

## Tax Treatment

### Corporate vs. Individual Shareholders

| Aspect | Corporate Shareholder | Individual Shareholder |
|--------|----------------------|------------------------|
| GILTI Inclusion | Yes | Yes |
| Section 250 Deduction | 50% (through 2025); 40% (after 2025) | **None** without a Section 962 election |
| Effective Rate before credits | 10.5% (through 2025); 12.6% (after 2025) | Up to 37% |
| Foreign Tax Credit | 80% (through 2025); 90% (after 2025), with limitations | **No credit for taxes the CFC paid** without a Section 962 election |
| Section 962 Election | N/A | Available |

### The Individual GILTI Problem

**Without Section 962 Election:**
- Full GILTI at ordinary rates (up to 37%)
- No credit for foreign taxes paid by the CFC (the Section 960 deemed-paid credit goes to C corporations and Section 962 electors)
- No Section 250 deduction
- Potentially taxed twice (U.S. + foreign + distribution)

**Example:**

| Item | Amount |
|------|--------|
| Inclusion (CFC income after $100,000 of foreign tax) | $500,000 |
| Individual Tax Rate | 37% |
| U.S. Tax | $185,000 |
| Credit for the CFC's $100,000 foreign tax | $0 |
| **Net U.S. Tax** | **$185,000** |
| Combined foreign and U.S. tax on $600,000 of pre-tax income | $285,000 (47.5%) |

### Section 962 Election

**Allows individuals to be taxed like corporations on GILTI:**
- Claim Section 250 deduction
- Use corporate rates
- Enhanced foreign tax credit

**Trade-off:**
- Subsequent distribution taxed as dividend
- Potential double taxation
- Must analyze total tax impact

**Section 962 Example (same facts, 2026 rules, simplified):**

| Item | Without 962 | With 962 |
|------|-------------|----------|
| Inclusion | $500,000 | $500,000 |
| Section 78 gross-up for foreign tax | None | $100,000 |
| Section 250 deduction (40%) | None | ($240,000) |
| Taxable | $500,000 | $360,000 |
| Rate | 37% | 21% |
| Tax before credit | $185,000 | $75,600 |
| FTC (90% × $100,000 = $90,000, capped at the tax) | $0 | ($75,600) |
| **Net U.S. tax now** | **$185,000** | **$0** (but dividend tax later) |

Unused credits in this category cannot be carried back or forward. The example ignores expense allocation, which can reduce the credit limit.

## Client Fit Criteria

### Who Needs GILTI Planning?

| Situation | GILTI Exposure |
|-----------|----------------|
| U.S. individual owns foreign operating company | High |
| U.S. corporation with foreign subsidiaries | High |
| U.S. person in foreign partnership owning CFC | High |
| Passive foreign investment | Usually PFIC, not GILTI |
| Foreign corporation with U.S. owner <10% | None |

### High GILTI Risk Indicators

| Characteristic | Why High Risk |
|----------------|---------------|
| Service business abroad | High tested income (and low QBAI through 2025) |
| IP-intensive business | High tested income (and few tangible assets through 2025) |
| Asset-heavy business | New exposure after 2025, because the QBAI exclusion is gone |
| High-margin operations | More tested income |
| Low foreign tax jurisdiction | Less FTC available |
| Individual (not corporate) owner | No Section 250 |

## Planning Strategies

### Strategy 1: Section 962 Election

**For individual shareholders:**
1. Make Section 962 election on return
2. Compute tax at corporate rates with Section 250
3. Claim foreign tax credit
4. Plan for future distribution taxation

**Best When:**
- High GILTI inclusion
- Significant foreign taxes paid
- Plan to retain earnings in CFC

### Strategy 2: High-Tax Exclusion Election

**Exclude high-taxed CFC income from tested income:**

**Requirements (Final Regulations 2020):**
- Foreign effective tax rate above 18.9% (90% of the 21% corporate rate)
- Calculated separately for each tested unit of each CFC
- Election made year by year, but it applies to **all** CFCs in the controlling shareholder's group (no cherry-picking CFCs)
- Excluding income also gives up the credits and QBAI tied to it

**Threshold Calculation:**
90% × 21% maximum corporate rate = 18.9% (the Section 250 deduction does not enter this test)

**Example:**
| CFC | Pre-Tax Tested Income | Foreign Tax | Rate | Exclude? |
|-----|---------------|-------------|------|----------|
| CFC 1 | $1,000,000 | $200,000 | 20% | Yes (>18.9%) |
| CFC 2 | $500,000 | $50,000 | 10% | No (<18.9%) |

### Strategy 3: Increase QBAI (Tax Years Through 2025 Only)

**This no longer works for tax years beginning after December 31, 2025.** The information below is for 2025 and earlier returns, amended returns, and exams.

**More QBAI = Lower GILTI (through 2025):**

| QBAI Increase | GILTI Reduction |
|---------------|-----------------|
| $1,000,000 | $100,000 |
| $5,000,000 | $500,000 |
| $10,000,000 | $1,000,000 |

**Ways to Increase QBAI:**
- Invest in tangible assets (equipment, buildings)
- Lease vs. buy analysis (owned = QBAI)
- Manufacturing vs. contract manufacturing
- Relocate tangible operations to CFC

### Strategy 4: Check-the-Box Planning

**Elective entity classification:**
- Elect CFC as disregarded entity → Branch income
- May avoid GILTI (but other issues)
- Elect subsidiary as corporation → Separate CFC analysis

**Caution:** Complex anti-abuse rules apply

### Strategy 5: Restructure for Tested Losses

**If have multiple CFCs:**
- Tested losses offset tested income
- Structure loss-generating activities in CFCs
- Consider consolidation of entities

### Strategy 6: Domestic C-Corporation Ownership

**If currently individual owner:**
- Contribute CFC stock to domestic C-Corp
- Corporation gets Section 250 deduction
- 12.6% effective rate before foreign tax credits (10.5% for tax years through 2025)
- Dividends to individual taxed at up to 20% + 3.8%

**Analysis Required:**
- Corporate-level tax on GILTI
- Dividend tax on distributions
- Total vs. individual direct ownership

## Tax Compliance

### Reporting Requirements

| Form | Purpose | Due Date |
|------|---------|----------|
| Form 8992 | GILTI computation | With return |
| Form 5471 | CFC information | With return |
| Form 8993 | Section 250 deduction | With return |
| Schedule I-1 (Form 5471) | Tested income | With return |
| Form 1118 | Foreign tax credit (corporations and Section 962 electors) | With return |
| Section 962 Statement | Election | With return |

### Form 8992 Overview

- **Part I:** Net CFC tested income
- **Part II:** Calculation of the inclusion
- **Schedule A:** CFC-by-CFC information supporting Parts I and II

The Section 250 deduction is computed on Form 8993, not Form 8992. Use the form version for the tax year being filed, because the QBAI lines apply only through 2025.

### Estimated Tax Considerations

**GILTI is includible income:**
- Must include in estimated tax payments
- Consider quarterly projections
- Foreign tax credit limitations

## Case Study

### Scenario

Dr. Martinez, U.S. citizen, owns 100% of MedTech Ltd (Irish company):
- Active medical device business
- CFC income before tax: $2,000,000
- Irish tax rate: 12.5%
- Irish tax paid: $250,000
- Tested income after Irish tax: $1,750,000
- QBAI (equipment, building): $3,000,000
- No interest expense; the same facts in 2025 and 2026

### Inclusion Calculation

| Item | 2025 (GILTI) | 2026 (NCTI) |
|------|--------|--------|
| Tested Income | $1,750,000 | $1,750,000 |
| QBAI Return (10% × $3,000,000) | ($300,000) | Repealed |
| **Inclusion** | **$1,450,000** | **$1,750,000** |

### Option 1: No Section 962 Election

| Item | 2025 | 2026 |
|------|--------|--------|
| Inclusion | $1,450,000 | $1,750,000 |
| Tax Rate | 37% | 37% |
| Credit for the CFC's Irish tax | $0 | $0 |
| **Net U.S. Tax** | **$536,500** | **$647,500** |

### Option 2: Section 962 Election

| Item | 2025 | 2026 |
|------|--------|--------|
| Inclusion | $1,450,000 | $1,750,000 |
| Section 78 gross-up* | $207,143 | $250,000 |
| Section 250 deduction (50% / 40%) | ($828,571) | ($800,000) |
| Taxable | $828,571 | $1,200,000 |
| Tax at 21% | $174,000 | $252,000 |
| FTC (80% × $207,143 / 90% × $250,000) | ($165,714) | ($225,000) |
| **Net U.S. Tax** | **$8,286** | **$27,000** |

*For 2025, only the share of Irish tax tied to the inclusion counts: $1,450,000 / $1,750,000 × $250,000. Simplified; expense allocation can reduce the credit.

**Future Distribution (2026 facts):**
- Earnings distributed: $1,750,000, less $27,000 of U.S. tax already paid under Section 962 = $1,723,000 taxable
- $1,723,000 × 20% = $344,600 if the dividend is "qualified" (an Irish treaty company can meet this; a company in a non-treaty country may not, and its dividend could be taxed at up to 37%)
- Plus 3.8% NIIT: $65,474
- **Total if distributed: ~$410,000**

**Takeaway:** Section 962 gives significant deferral when earnings stay in the CFC, but plan for the eventual distribution tax.

### Option 3: High-Tax Exclusion

| Item | Analysis |
|------|----------|
| Irish rate | 12.5% |
| Threshold | 18.9% |
| Qualifies? | **No** (12.5% < 18.9%) |

Ireland's rate is below threshold—high-tax exclusion not available.

## Common Mistakes

| Mistake | Consequence | Prevention |
|---------|-------------|------------|
| Ignoring GILTI for individuals | Unexpected tax bill | Annual CFC review |
| Claiming a QBAI exclusion after 2025 | Understated income | Use the current-year rules and form |
| Assuming an individual gets credit for the CFC's taxes | Unexpected tax bill | Model Section 962 |
| Missing Section 962 election | Higher tax | Analyze annually |
| Wrong FTC limitation | Lost credits | Separate basket rules |
| Failing to file Form 5471 | $10,000+ penalties | Timely compliance |
| Ignoring high-tax exclusion | Unnecessary GILTI | Calculate effective rate |

## Key Tax Code References

- **IRC Section 951A**: GILTI / NCTI inclusion
- **IRC Section 250**: Section 250 deduction (corporations)
- **IRC Section 962**: Election for individuals
- **IRC Section 904**: Foreign tax credit limitations
- **IRC Section 951**: Amounts included by U.S. shareholders
- **IRC Section 960**: Deemed-paid foreign tax credit
- **IRC Section 957**: CFC definition
- **Treas. Reg. 1.951A-1 through 1.951A-7**: GILTI regulations
- **Treas. Reg. 1.250(a)-1**: Section 250 deduction regulations

## Related Strategies

- [Foreign Tax Credit](foreign-tax-credit.md)
- [Subpart F Income](subpart-f-income.md)
- [International Tax Compliance](international-tax-compliance.md)
- [Entity Structuring](entity-structuring.md)
- [Exit Planning](exit-planning.md)
- [Transfer Pricing](transfer-pricing.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
*Section 250 deduction is 40% and the QBAI exclusion is repealed for tax years beginning after 12/31/2025*
