# Restricted Stock Units (RSUs)

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Restricted Stock Units (RSUs) are a form of equity compensation where employees receive the right to company shares upon meeting certain vesting conditions, typically continued employment over a specified period. Unlike stock options, RSUs have value even if the stock price declines (as long as it remains above zero). RSUs have become the dominant form of equity compensation at many public companies due to their simplicity. Their value is not guaranteed: it moves with the stock price, and unvested units are normally forfeited if you leave.

## Key Benefits

- Retain value while the stock has value (options can finish underwater)
- Simpler than stock options—no exercise decision needed
- Automatic income recognition at vesting
- Alignment with company performance
- No cash outlay required by employee
- Predictable taxation timing

## How RSUs Work

### Basic Structure

```
┌─────────────┐                    ┌─────────────┐                    ┌─────────────┐
│   Grant     │                    │   Vesting   │                    │   Ownership │
│   Date      │ ──── Time ────────►│   Date      │ ──── Shares ──────►│   (Taxable) │
│             │                    │             │                    │             │
│ No shares   │                    │ Shares      │                    │ Employee    │
│ No tax      │                    │ Delivered   │                    │ owns stock  │
│ No rights   │                    │ Income tax  │                    │ Can sell    │
└─────────────┘                    └─────────────┘                    └─────────────┘
```

### Tax Timeline

| Event | Tax Consequence |
|-------|-----------------|
| Grant | None |
| Vesting | Ordinary income = FMV of shares |
| Sale (within 1 year) | Short-term capital gain/loss |
| Sale (after 1 year) | Long-term capital gain/loss |

## Tax Treatment

### At Vesting (Taxable Event)

**Income Recognition:**
- FMV of shares on vesting date = W-2 income
- Subject to federal income tax
- Subject to state income tax
- Subject to FICA (Social Security and Medicare)
- Subject to additional Medicare tax (if applicable)
- If settlement is deferred past vesting, FICA can apply at vesting and income tax at settlement

**Withholding Methods:**

| Method | Description | Shares Received |
|--------|-------------|-----------------|
| Sell-to-cover | Employer sells shares to cover taxes | Net after tax shares |
| Net settlement | Employer withholds shares for taxes | Net after tax shares |
| Cash payment | Employee pays tax in cash | All shares |

### At Sale

**Basis Calculation:**
- Tax basis = FMV at vesting (amount taxed as income)
- Gain/loss = Sale price - Vesting FMV
- Character depends on holding period from vesting

**Example:**
- RSUs vest: 100 shares at $50/share = $5,000 income
- Sell later at $70/share = $7,000
- Capital gain: $7,000 - $5,000 = $2,000

## RSU Variants

### Time-Based RSUs
- Vest based on continued employment
- Typical schedule: 4 years with annual or monthly vesting
- Most common type
- Straightforward planning

### Performance RSUs (PSUs)
- Vest based on achieving performance metrics
- Targets: revenue, EPS, stock price, relative TSR
- May vest at 0% to 200%+ of target
- Uncertain tax outcomes until performance determined

### Double-Trigger RSUs
- Common in private companies
- Require two events: time-based vesting + liquidity event
- No tax until both conditions met
- IPO, acquisition, or direct listing triggers taxation

## Requirements

### Grant Requirements
- Written plan document
- Board/shareholder approval
- Proper documentation
- Compliance with securities laws

### Tax Requirements
- Income recognized at vesting (not grant)
- No Section 83(b) election for RSUs (unlike restricted stock)
- Private-company employees may in narrow cases elect up to 5 years of income tax deferral under Section 83(i), if the employer offers it
- Employer withholding required
- Proper W-2 reporting

### 409A Considerations
- Standard RSUs generally exempt from 409A
- Deferred settlement RSUs may be 409A plans
- Must meet exemption or comply with 409A
- Penalties for non-compliance are severe (income inclusion, 20% additional tax, and interest)

## Client Fit Criteria

### Planning Opportunities
- High-income executives with large RSU grants
- Those with concentrated stock positions
- Employees at companies with volatile stock
- Individuals with charitable giving goals
- Those planning major life changes (retirement, relocation)

### Tax Planning Triggers
- Large vesting events
- Change in tax residence
- Approaching retirement
- Charitable giving intent
- Estate planning needs

## Tax Planning Strategies

### Strategy 1: Withholding Optimization

**Problem**: Default supplemental withholding (22% federal on the first $1 million of supplemental wages in the year, 37% above that; 10.23% in California for stock awards) may be insufficient for high earners.

**Solutions:**

| Approach | Pros | Cons |
|----------|------|------|
| Increase withholding | Avoid underpayment penalty | Less immediate cash |
| Estimated taxes | More control | Requires discipline; the prior-year safe harbor is 110% of last year's tax if AGI exceeded $150,000 |
| Year-end withholding adjustment | Simple | May miss safe harbor |
| Sell additional shares | Covers actual liability | More shares sold |

### Strategy 2: Tax Bracket Management

**Multi-Year Vesting Planning:**
- Project vesting over multiple years
- Coordinate with other income sources
- Consider income bunching vs. spreading
- Plan for bracket changes

**Example (MFJ, 2026 brackets and $32,200 standard deduction held constant):**
| Year | Salary | RSU Vesting | Total Income | Taxable Income | Marginal Rate |
|------|-------:|------------:|-------------:|---------------:|--------------:|
| 2026 | $300,000 | $500,000 | $800,000 | $767,800 | 35% |
| 2027 | $300,000 | $200,000 | $500,000 | $467,800 | 32% |
| 2028 | $300,000 | $300,000 | $600,000 | $567,800 | 35% |

### Strategy 3: Diversification Planning

**Concentration Risk Management:**
1. Sell immediately at vesting
2. Systematic sales over time
3. 10b5-1 plan for insiders
4. Hedging strategies (collars, prepaid forwards)
5. Exchange funds

**Common Rules of Thumb (judgment calls, not standards):**
- Single stock < 10% of liquid net worth (conservative)
- Single stock < 20% of liquid net worth (moderate)
- Single stock < 30% of liquid net worth (aggressive)

### Strategy 4: Charitable Giving with RSUs

**Donate Appreciated Shares:**
1. Let RSUs vest (pay income tax)
2. Hold shares for 1+ year
3. Donate to charity or DAF
4. Deduct FMV, avoid capital gains (deduction for appreciated stock is generally limited to 30% of AGI for public charities and DAFs)
5. From 2026, only gifts above 0.5% of AGI count, and the benefit of itemized deductions is capped near 35% for taxpayers in the 37% bracket

**Example:**
- RSUs vest at $50/share (paid tax on $50)
- Stock appreciates to $100
- Donate to charity
- Deduction: $100/share
- Capital gains avoided: $50/share × 23.8% = $11.90

### Strategy 5: Tax-Loss Harvesting

**After Stock Decline:**
- If stock drops after vesting, consider selling
- Recognize capital loss
- Can offset capital gains
- Up to $3,000 against ordinary income
- Carryforward unlimited losses

**Wash Sale Caution:**
- Cannot acquire substantially identical shares within 30 days **before or after** the loss sale
- RSU vestings inside that window, dividend reinvestment, and purchases in an IRA or by a spouse can all trigger it
- Plan around vesting dates

### Strategy 6: State Tax Planning

**Multi-State Allocation:**
- RSUs typically sourced where services performed
- Vesting during move may split between states
- Some states (CA, NY) have aggressive sourcing rules
- Document work location carefully

**State Arbitrage:**
- Moving to a low/no income tax state helps mainly for the share of the grant-to-vest period worked **after** the move. California, for example, taxes nonresidents on the California-workday portion ([FTB Pub. 1004](https://www.ftb.ca.gov/forms/misc/1004.html))
- CA: up to 13.3% state tax (the 13.3% rate applies only above $1 million of taxable income)
- TX, FL, NV: 0% state income tax. Washington has none on wages today but taxes large long-term capital gains and enacted a 9.9% tax on income above $1 million starting in 2028 ([WA DOR](https://dor.wa.gov/income-tax))
- Must establish bona fide residence

### Strategy 7: Estate Planning

**RSUs and Estate:**
- Unvested RSUs that pay out at death are included in the estate and are income in respect of a decedent: no basis step-up, and the recipient owes income tax (with a possible Section 691(c) deduction)
- Vested shares do receive a basis step-up
- Death may accelerate vesting (plan dependent)
- Consider life insurance to cover tax liability
- Plan for liquidity needs

## Double-Trigger RSU Planning

### Private Company Considerations

**Challenges:**
- No market to sell shares
- Tax due at vesting but no liquidity
- Uncertain timing of liquidity event
- Potential for large concentrated position

**Strategies:**
1. Build cash reserves for anticipated tax
2. Consider tender offer opportunities
3. Plan for 409A valuation increases
4. Secondary market sales (if permitted)

### IPO Planning

**Before IPO:**
- Understand vesting acceleration terms
- Project tax liability
- Plan for lockup period (typically 180 days)
- Set up 10b5-1 plan if possible (directors, officers and most other insiders face mandatory cooling-off periods before trading starts)

**After IPO:**
- Consider immediate diversification (after lockup)
- Implement systematic selling
- Manage state tax implications
- Charitable giving opportunities

## Risks & Considerations

### Tax Risks
- **Underwithholding**: Large tax bill in April
- **State sourcing**: Multi-state complexity
- **AMT**: RSUs don't create AMT preference, but high income may trigger
- **NIIT**: Additional 3.8% on investment income over threshold

### Investment Risks
- **Concentration**: Too much in single stock
- **Volatility**: Value can swing significantly
- **Company risk**: All eggs in one basket
- **Liquidity**: May not be able to sell (private company, blackout periods)

### Planning Risks
- **Vesting loss**: Leave company, forfeit unvested RSUs
- **Clawback provisions**: Misconduct may require forfeiture
- **Dividend equivalents**: May create tax before vesting
- **Death/disability**: Various outcomes depending on plan

## Case Study

### Scenario
Michael is a Senior Director at a public tech company with the following situation:

**Current RSU Holdings:**
- Year 1: 5,000 shares vesting (current FMV: $100/share)
- Year 2: 5,000 shares vesting
- Year 3: 5,000 shares vesting
- Year 4: 5,000 shares vesting

**Other Income:**
- Base salary: $250,000
- Annual bonus: $100,000
- Spouse income: $150,000

### Tax Analysis (Year 1)

| Item | Amount |
|------|-------:|
| Salaries | $400,000 |
| Bonus | $100,000 |
| RSU vesting (5,000 × $100) | $500,000 |
| **Total income** | **$1,000,000** |
| Federal tax bracket (top dollar) | 37% |
| California rate assumed on the RSUs | 10.3% |
| Medicare (including 0.9% additional) | 2.35% |

*Married filing jointly, 2026 brackets, standard deduction. The $500,000 of RSU income straddles the 32%, 35% and 37% brackets, so multiplying it all by 37% would overstate the tax. The 10.3% California figure is a simplifying assumption; run the actual FTB schedule. California SDI, which has no wage cap, is ignored.*

**Tax on RSU Vesting:**
- Federal: $44,650 × 32% + $256,250 × 35% + $199,100 × 37% = $177,643
- California: $500,000 × 10.3% = $51,500
- Medicare: $500,000 × 1.45% = $7,250
- Additional Medicare: $500,000 × 0.9% = $4,500
- **Total tax: ~$240,893 (48.2% of the RSU income)**

### Withholding Shortfall

| Tax Type | Required | Withheld (Default) | Shortfall |
|----------|----------|-------------------|-----------|
| Federal | $177,643 | $110,000 (22%) | $67,643 |
| California | $51,500 | $51,150 (10.23%) | $350 |
| Medicare | $11,750 | $11,750 | $0 |
| **Total** | **$240,893** | **$172,900** | **$67,993** |

### Recommended Strategy

1. **Increase withholding**: Ask whether the employer allows a rate above 22% on RSUs (about 14 points more would close this gap); if not, raise regular-pay withholding on Form W-4
2. **Make estimated payments**: Cover remaining shortfall quarterly
3. **Sell-to-cover plus**: Sell additional shares at vesting
4. **Diversification**: Sell 50% of net shares within 60 days
5. **Charitable giving**: Donate appreciated shares to DAF
6. **Track basis**: Maintain records for future sales

### Four-Year Projection

| Year | RSU Income | Cumulative Tax | Shares Owned (if held) |
|------|------------|----------------|------------------------|
| 1 | $500,000 | $240,893 | ~2,591 net |
| 2 | $500,000 | $481,785 | ~5,182 net |
| 3 | $500,000 | $722,678 | ~7,773 net |
| 4 | $500,000 | $963,570 | ~10,364 net |

*Assumes a $100 price at every vest and the same tax each year.*

**If the stock is then 50% higher ($150):**
- Value of shares: ~$1,554,600
- But still concentrated in single stock, and the reverse is equally possible: tax was paid at $100 even if the price later falls

**Recommended**: Systematic diversification of 50-75% of vested shares

## Key Tax Code References

- **IRC Section 83**: Property transferred for services
- **IRC Section 409A**: Nonqualified deferred compensation
- **IRC Section 3401**: Wage withholding
- **IRC Section 3101**: FICA taxes
- **IRC Section 1411**: Net Investment Income Tax
- **Treas. Reg. 1.83-1 through 1.83-8**: Section 83 regulations

## Related Strategies

- [Stock Options](stock-options.md)
- [Section 83(b) Elections](section-83b-elections.md)
- [Tax Loss Harvesting](tax-loss-harvesting.md)
- [Charitable Strategies](charitable-strategies.md)
- [State Tax Residency Planning](state-tax-residency.md)
- [ESPPs](espps.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
