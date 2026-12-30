# Alternative Minimum Tax (AMT) Planning

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

The Alternative Minimum Tax (AMT) is a parallel tax system designed to ensure high-income taxpayers pay at least a minimum amount of tax by limiting certain deductions and preferences. While the Tax Cuts and Jobs Act (TCJA) of 2017 significantly reduced the number of taxpayers subject to AMT, it remains a concern for certain situations, particularly those involving incentive stock options (ISOs), large state tax deductions, and significant itemized deductions.

The One Big Beautiful Bill Act (OBBBA, P.L. 119-21), signed July 4, 2025, made the higher TCJA-era AMT exemptions permanent, but starting in **tax year 2026** it lowered the income level where the exemption phases out ($500,000 single / $1,000,000 joint) and **doubled the phase-out rate from 25% to 50%**. More high-income taxpayers, and ISO exercisers in particular, are exposed to AMT in 2026 than in 2025. The SALT cap also rose ($40,000 in 2025, $40,400 in 2026, $40,804 in 2027) with a phase-down to a $10,000 floor at higher incomes.

## Key Concepts

### How AMT Works

```
┌─────────────────────────────────────────────────────────────┐
│                    Regular Tax Calculation                   │
│  Gross Income - Deductions = Taxable Income                 │
│  Taxable Income × Tax Rates = Regular Tax                   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      AMT Calculation                         │
│  Regular Taxable Income                                      │
│  + AMT Preference Items                                      │
│  + AMT Adjustments                                          │
│  = AMT Income (AMTI)                                        │
│  - AMT Exemption                                            │
│  × AMT Rates (26%/28%)                                      │
│  = Tentative Minimum Tax                                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    TAX OWED = Greater of:                    │
│              Regular Tax OR Tentative Minimum Tax            │
└─────────────────────────────────────────────────────────────┘
```

### AMT vs. Regular Tax Comparison

| Feature | Regular Tax | AMT |
|---------|-------------|-----|
| Tax rates | 10%-37% | 26%-28% |
| Standard deduction | Yes | No |
| Personal exemptions | No longer applicable | No |
| State/local tax deduction | $40,400 cap (2026)* | Not allowed |
| Mortgage interest | Acquisition debt only | Same |
| Medical expenses | 7.5% AGI floor | 7.5% AGI floor |
| Miscellaneous deductions | Not allowed | Not allowed |
| ISO exercise spread | Not taxable | Preference item |

*The cap falls by 30% of MAGI above $505,000 (2026; $500,000 in 2025, $510,050 in 2027) but never below $10,000. It is scheduled to return to $10,000 for everyone in 2030.

## AMT Exemption and Phase-Out (2025-2027)

### Exemption Amounts

| Year | Filing Status | Exemption | Phase-Out Begins | Phase-Out Rate | Exemption Eliminated |
|------|---------------|-----------|------------------|------|---------------------|
| 2025 | Single | $88,100 | $626,350 | 25% | $978,750 |
| 2025 | MFJ | $137,000 | $1,252,700 | 25% | $1,800,700 |
| 2026 | Single | $90,100 | $500,000 | **50%** | $680,200 |
| 2026 | MFJ | $140,200 | $1,000,000 | **50%** | $1,280,400 |
| 2026 | MFS | $70,100 | $500,000 | **50%** | $640,200 |
| 2027 | Single | $93,000 | $515,950 | 50% | $701,950 |
| 2027 | MFJ | $144,700 | $1,031,900 | 50% | $1,321,300 |

**Sources:** [Rev. Proc. 2024-40](https://www.irs.gov/pub/irs-drop/rp-24-40.pdf) (2025), [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026), [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027). The last column is computed.

### Rates
- 26% on AMTI above the exemption up to $244,500 in 2026, then 28% ([Tax Foundation 2026 table](https://taxfoundation.org/data/all/federal/2026-tax-brackets/))
- Long-term capital gains and qualified dividends keep their 0%/15%/20% rates under the AMT

### Phase-Out Mechanics
- 2025: exemption reduced by 25 cents for each $1 over the threshold, creating effective marginal rates of 32.5% and 35%
- 2026 and later: reduced by **50 cents** for each $1, creating effective marginal rates of **39% and 42%** inside the phase-out range
- Complete phase-out at elimination amount

## Common AMT Triggers

### 1. Incentive Stock Option (ISO) Exercise

**The #1 AMT trigger for many taxpayers**

| Item | Regular Tax | AMT |
|------|-------------|-----|
| ISO Exercise spread | Not taxable | Preference item |
| Result | May owe no regular tax | May owe significant AMT |

**Example:**
- Exercise 10,000 ISOs
- Strike price: $10
- FMV at exercise: $50
- Spread: $40 × 10,000 = $400,000
- AMT preference: $400,000
- Potential AMT: roughly $104,000-$112,000 before counting the exemption and any cushion below regular tax; more if the spread phases out the exemption
- **Exception:** if you sell the shares in the same calendar year you exercised, there is no AMT adjustment

### 2. State and Local Tax (SALT) Deduction

**Regular tax**: $40,400 cap in 2026
- Reduced by 30% of MAGI above $505,000
- Falls to the **$10,000 floor** at about $606,333 of MAGI. It does not disappear

**AMT**: Not deductible at all

For high SALT taxpayers:
- A larger SALT deduction lowers regular tax but not AMT, so it makes AMT **more** likely, not less
- Above the phase-down range, only $10,000 of SALT is added back, so SALT matters less as a trigger
- State taxes paid by a pass-through entity under a PTET election reduce entity income and are not an individual SALT add-back

### 3. Large Itemized Deductions

**Items to check:**
- Certain depreciation methods
- Interest from specified private activity bonds
- State and local taxes, the most common add-back
- Investment interest expense (may need a separate AMT computation)

### 4. Long-Term Capital Gains

**Not a preference item, but:**
- Can push AMT income into phase-out range
- In 2026 and later, each $1 of gain inside the exemption phase-out range also removes $0.50 of exemption, adding about 13-14 percentage points to the effective rate on that gain
- May trigger AMT by reducing regular tax below AMT

### 5. Miscellaneous Situations

- Large exercised employee stock options
- Passive activity losses
- Net operating loss limitations
- Accelerated depreciation
- Certain tax shelter investments

## Requirements

### Form 6251 Filing

Required if:
- Claiming AMT adjustment or preference items
- AMT liability exists
- Claiming AMT credit
- Certain ISO exercises

### AMT Credit Tracking

**Minimum Tax Credit (MTC):**
- AMT from "timing" differences creates credit
- Credit used when regular tax exceeds AMT in future years
- Can carry forward indefinitely
- ISOs are primary source of AMT credit

## Client Fit Criteria

### Who Needs AMT Planning?

| Situation | AMT Risk |
|-----------|----------|
| ISO holders planning exercise | High |
| High SALT taxpayers (MAGI under $505K, 2026) | Moderate: full add-back of up to $40,400 |
| High SALT taxpayers (MAGI above ~$606K, 2026) | Lower from SALT alone ($10,000 add-back), but the exemption may be phasing out |
| Private activity bond investors | Moderate |
| Large investment interest expense | Moderate |
| Tax shelter participants | High |
| High income + large capital gains | Moderate |

### Post-OBBBA Reality (2026 Onward)

**What still limits AMT:**
- Exemptions remain far above pre-TCJA levels ($140,200 MFJ in 2026) and are now permanent
- No personal exemptions to lose

**What increases AMT exposure from 2026:**
- Lower phase-out thresholds ($500,000 single / $1,000,000 joint) and a 50% phase-out rate
- Larger SALT deductions for regular tax that are fully added back

**Most affected:**
- ISO exercisers (primary AMT population)
- Taxpayers with income in or above the phase-out range
- Those with specific preferences (private activity bonds, etc.)

## Planning Strategies

### Strategy 1: ISO Exercise Optimization

**Goal**: Exercise ISOs without triggering excessive AMT

**AMT Crossover Calculation:**
1. Calculate regular tax without ISOs
2. Calculate AMT without ISO preference
3. Difference = "AMT cushion"
4. Exercise ISOs up to cushion amount

**Example:**
| Item | Amount |
|------|--------|
| Regular tax (without ISO) | $150,000 |
| AMT (without ISO preference) | $120,000 |
| AMT cushion | $30,000 |
| Can exercise ISOs with spread of | ~$115,000 |
| (Generates ~$30,000 AMT) | |

**Multi-Year Strategy:**
- Spread ISO exercises across years
- Stay within AMT cushion each year
- Avoid large one-time AMT hit
- May require modeling multiple scenarios

### Strategy 2: AMT Credit Recovery Planning

**If you've paid AMT, you may have credits to recover**

**How MTC Works:**
| Year | Regular Tax | AMT | Tax Paid | Credit Generated |
|------|-------------|-----|----------|------------------|
| 2024 | $100,000 | $150,000 | $150,000 | $50,000 MTC |
| 2025 | $150,000 | $120,000 | $120,000 | Use $30,000 MTC |
| 2026 | $180,000 | $130,000 | $160,000 | Use $20,000 MTC |

**Accelerating Credit Recovery:**
- Realize more regular tax income
- Reduce AMT adjustments
- Plan timing of preference items
- Consider Roth conversions (increase regular tax, use MTC)

### Strategy 3: Income Timing

**Accelerate or defer income based on AMT situation:**

| Scenario | Strategy |
|----------|----------|
| Deep in AMT this year | Defer income to next year |
| Close to AMT threshold | May accelerate income (pay at regular rates) |
| Large ISO exercise planned | Defer other income if possible |
| Have MTC to use | Accelerate income to use credits |

### Strategy 4: Deduction Timing

**Some deductions have different AMT/regular treatment:**

| Deduction | Regular Tax | AMT | Strategy |
|-----------|-------------|-----|----------|
| SALT | $40,400 cap in 2026, reduced to a $10,000 floor | $0 | Limited timing benefit |
| Charitable | Deductible | Deductible | Neutral |
| Mortgage interest | Deductible (acquisition debt) | Generally the same | Neutral |
| Investment interest | Deductible | Deductible | Neutral |

### Strategy 5: Investment Selection

**Avoid AMT preference items in taxable accounts:**
- Private activity bonds (interest is AMT preference)
- Tax shelter investments
- Certain oil/gas investments with IDCs

**Consider instead:**
- Regular municipal bonds (AMT-free)
- Index funds (tax-efficient)
- Growth stocks (defer gains)

### Strategy 6: Same-Day Sale for ISOs

**If AMT is concern, consider disqualifying disposition:**

| Approach | Tax Treatment |
|----------|---------------|
| Exercise and hold | AMT on spread |
| Exercise and sell same day (or by December 31 of the exercise year) | Ordinary income on gain up to the spread, no AMT adjustment |

**When Same-Day Makes Sense:**
- Very large spread relative to income
- Uncertainty about stock performance
- Need liquidity
- Cannot afford AMT payment

## AMT Calculation Example

### Scenario
Jennifer and Mike file jointly for **2026** and have the following situation:
- Salary: $400,000
- Long-term capital gains: $100,000
- State/local taxes: $50,000
- Mortgage interest: $30,000
- Jennifer exercises ISOs: $200,000 spread

### Regular Tax Calculation

| Item | Amount |
|------|--------|
| Salary | $400,000 |
| Capital gains | $100,000 |
| AGI | $500,000 |
| SALT (capped at $40,400; MAGI is under $505,000) | ($40,400) |
| Mortgage interest | ($30,000) |
| Taxable income | $429,600 |
| Regular tax (ordinary $329,600; $100,000 gain at 15%) | $79,300 |

### AMT Calculation

| Item | Amount |
|------|--------|
| Regular taxable income | $429,600 |
| Add back: SALT deduction | $40,400 |
| Add: ISO spread | $200,000 |
| AMTI | $670,000 |
| Less: Exemption (no phase-out under $1,000,000) | ($140,200) |
| Amount taxed | $529,800 |
| $100,000 capital gain at 15% | $15,000 |
| First $244,500 at 26% | $63,570 |
| Remaining $185,300 at 28% | $51,884 |
| Tentative minimum tax | $130,454 |

### Tax Owed
- Regular tax: $79,300
- Tentative minimum tax: $130,454
- **AMT owed: $130,454 - $79,300 = $51,154 additional**

(NIIT is separate and left out.)

**Note:** With a $10,000 SALT deduction, regular tax would be $86,596 and AMT $43,858. The larger SALT deduction saves $7,296 of regular tax and adds the same amount of AMT, so for this couple in an ISO year it is worth nothing.

### Minimum Tax Credit
- Without the ISO exercise there would be no AMT ($74,748 tentative minimum tax is below $79,300), so all of the AMT comes from the ISO timing item
- MTC generated: $51,154
- Can use in future years when regular tax > tentative minimum tax
- When part of the AMT comes from SALT or other permanent items, that part generates no credit

## Risks & Considerations

### AMT Traps

**ISO Exercise Timing:**
- Exercising too many ISOs in one year
- Not modeling AMT before exercising
- Market decline after exercise (still owe AMT)

**Year-End Planning:**
- A January exercise leaves until December 31 to decide whether to sell and undo the AMT adjustment; a December exercise leaves only days
- Model the exercise before year-end and again before the sale deadline

### Stock Price Decline After ISO Exercise

**The "AMT Trap":**
- Exercise ISOs when stock at $100
- Pay AMT on $100 value
- Stock drops to $30
- Still owe AMT, but stock worth much less
- **The credit carries forward, but recovery can take many years**

### Planning Complexity

**AMT calculations require:**
- Projection of all income items
- Understanding of AMT adjustments
- Modeling of exemption phase-out
- Coordination with state AMT (if applicable)

## State AMT Considerations

**States with an individual AMT as of 2026** ([Harness summary](https://www.harness.co/articles/what-is-the-alternative-minimum-tax/)):
- California (7% flat rate)
- Colorado
- Connecticut
- Minnesota

Wisconsin repealed its AMT starting in 2019. Older lists still show Iowa; confirm with the state.

**Planning implications:**
- State AMT may be triggered independently
- ISO exercises affect state AMT
- Coordinate federal and state planning

## Case Study

### Scenario
Robert, single, has the following for **2026** (standard deduction $16,100):
- Base salary: $300,000
- Has 50,000 ISOs: Strike $10, current FMV $30
- Wants to exercise before IPO

### Analysis: Full Exercise

**If exercises all 50,000 ISOs:**
- Spread: $20 × 50,000 = $1,000,000
- AMT preference: $1,000,000
- Regular tax on salary: about $68,100
- AMTI of $1,300,000 wipes out the exemption entirely
- Estimated AMT: **about $291,000**, on top of regular tax
- Risk: he also pays $500,000 to exercise. If the stock drops to $15, he holds $750,000 of stock after about $791,000 of exercise cost and AMT

### How Much Can He Exercise With No AMT?

About $50,900 of spread, or roughly **2,545 shares**, before tentative minimum tax passes his regular tax.

### Phased Exercise

**Year 1:** Exercise 15,000 shares
- Spread: $300,000
- AMT generated: about $83,700 (AMTI of $600,000 already cuts the exemption to $40,100)
- MTC created: most of that amount

**Year 2:** Exercise 15,000 shares
- Spread: $300,000 (assuming same price)
- AMT generated: about $83,700

**Year 3:** Exercise remaining 20,000 shares
- About $123,000 of AMT if held (same price)
- If IPO happens, may do disqualifying disposition in the same year instead

### What Phasing Does and Does Not Do
- Total AMT is about the same as a single exercise (about $290,000) because each year is far above the no-AMT amount. Phasing at this size **spreads** the tax; it does not eliminate it
- Real AMT savings require exercising near the no-AMT amount each year, or selling in the year of exercise
- Reduces concentration risk
- Flexibility to adjust based on stock performance
- If the share price rises between exercises, later spreads and AMT rise too

## Key Tax Code References

- **IRC Section 55**: Alternative minimum tax imposed
- **IRC Section 56**: Adjustments to taxable income
- **IRC Section 57**: Items of tax preference
- **IRC Section 58**: Denial of certain losses
- **IRC Section 59**: Other definitions and special rules
- **IRC Section 53**: Minimum tax credit
- **Form 6251**: Alternative Minimum Tax—Individuals

## Related Strategies

- [Stock Options](stock-options.md)
- [Section 83(b) Elections](section-83b-elections.md)
- [Roth Conversions](roth-conversions.md)
- [Tax Loss Harvesting](tax-loss-harvesting.md)
- [Charitable Strategies](charitable-strategies.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
