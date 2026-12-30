# Cryptocurrency Tax Planning

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Cryptocurrency is treated as property for U.S. federal tax purposes, meaning every sale, exchange, or use of crypto is a potentially taxable event. With the IRS significantly increasing enforcement and reporting requirements, understanding crypto tax rules is essential for anyone holding or transacting in digital assets. Proper planning can minimize tax liability while ensuring compliance.

## Effective Dates & Key Law Changes

| Provision | 2025 | 2026 | 2027 |
|-----------|---------------------|-----------------|------|
| Property Classification | Yes | Yes | Yes |
| Capital Gains Rates | 0%/15%/20% + 3.8% NIIT | Same | Same |
| Wash Sale Rules | **Not applicable** | **Not applicable** under enacted law | Watch H.R. 10357 |
| Broker Reporting (1099-DA) | Gross proceeds | Gross proceeds **and basis** for covered assets | Same |
| Basis tracking | Wallet by wallet from January 1, 2025 | Same | Same |
| Staking Income | Taxable when you gain control | Same | Same |

**Year-End 2026 Alert:** H.R. 10357, which would apply wash-sale rules to digital assets, cleared committee on September 16, 2026 and as reported would reach back to about **September 14, 2026**. It had not been enacted as of late December 2026. A same-day sell-and-rebuy is lawful today but carries real retroactivity risk. [Status summary](https://cryptocpadirectory.com/crypto-wash-sale-rule/).

**Form 1099-DA:** Brokers report gross proceeds for 2025 sales and add basis for covered assets (generally acquired in the account from 2026) sold in 2026. [Form 1099-DA instructions](https://www.irs.gov/instructions/i1099da). Rules that would have treated many DeFi front ends as brokers were repealed by Congress in 2025. You owe tax whether or not a form arrives.

## Key Concepts

### What is a Taxable Event?

| Event | Taxable? | Tax Type |
|-------|----------|----------|
| Buying crypto with USD | No | None |
| Selling crypto for USD | Yes | Capital gain/loss |
| Trading crypto for crypto | Yes | Capital gain/loss |
| Using crypto to buy goods/services | Yes | Capital gain/loss |
| Receiving payment in crypto | Yes | Ordinary income |
| Mining crypto | Yes | Ordinary income |
| Staking rewards | Yes | Ordinary income |
| Airdrops | Yes | Ordinary income |
| Hard forks (received new coin) | Yes | Ordinary income |
| Gifting crypto | Generally no | May use gift exclusion |
| Donating crypto | No gain | Deduction available |
| Transferring between own wallets | No | None |

### Capital Gains Treatment

| Holding Period | Tax Rate | Classification |
|----------------|----------|----------------|
| 1 year or less | Up to 37% | Short-term |
| More than 1 year | 0%/15%/20% | Long-term |

**Plus:** 3.8% Net Investment Income Tax if applicable

### Cost Basis Methods

| Method | Description | Best For |
|--------|-------------|----------|
| **Specific Identification** | Choose which lots to sell, recorded **before** the sale | Tax optimization |
| **FIFO** | First in, first out | Default if you do not identify lots |
| **LIFO** | Allowed only as a form of specific identification | May minimize gain |
| **HIFO** | Allowed only as a form of specific identification | Minimize gain |
| **Average Cost** | Average of all purchases | Not allowed |

**Notes:**
- Since January 1, 2025, basis is tracked **separately for each wallet or account** (Rev. Proc. 2024-28). A "universal" pool across wallets is no longer allowed.
- For assets held at a broker, identification normally must be given to the broker. [Notice 2026-20](https://www.irs.gov/pub/irs-drop/n-26-20.pdf) lets taxpayers identify lots in their own records through **December 31, 2026**. After that, plan on giving instructions to the broker before each sale.

## Requirements

### Record Keeping (Critical)

**Must Track For Each Transaction:**
- Date acquired
- Cost basis (USD value at acquisition)
- Date sold/exchanged
- Proceeds (USD value at disposition)
- Fees (add to basis or reduce proceeds)
- Which specific units sold (if specific ID)

**Challenge:** Many exchanges don't provide complete records

### IRS Reporting

| Form | Purpose | Who Files |
|------|---------|-----------|
| Schedule D | Capital gains/losses summary | All with gains/losses |
| Form 8949 | Transaction details | All with sales |
| Form 1040, page 1 | Digital asset question (Yes/No) | All taxpayers |
| Schedule 1 | Staking, airdrop, hobby mining income | Those with such income |
| Schedule C | Mining as business | Miners |
| FBAR (FinCEN 114) | Foreign accounts over $10K in total | Accounts holding reportable assets. FinCEN has said an account holding **only** virtual currency is not currently reportable (Notice 2020-2) but intends to change this |
| Form 8938 | Foreign assets (FATCA) | If threshold met |

### Form 8949 Reporting

**Required Information:**
- Description of property (e.g., "2.5 BTC")
- Date acquired
- Date sold
- Proceeds
- Cost basis
- Gain or loss

**Boxes for digital assets (Form 8949 from 2025):**
- G / H / I: Short-term, by whether a 1099-DA was received and basis was reported to the IRS
- J / K / L: Long-term equivalents
- Boxes A-F are for securities and other property. Check the form instructions for the exact match

## Client Fit Criteria

### Who Needs Crypto Tax Planning?

| Situation | Priority |
|-----------|----------|
| Active trader (100+ transactions) | Critical |
| Large unrealized gains | High |
| Uses crypto for payments | High |
| Miners/stakers | High |
| HODLer with occasional sales | Moderate |
| Small holder, no sales | Low (still report) |
| DeFi user | Very High (complex) |

### Red Flags for IRS Attention

| Indicator | Risk Level |
|-----------|------------|
| Not answering the digital asset question correctly | High |
| Large Coinbase user (1099 issued) | Moderate |
| Major gains not reported | Very High |
| Foreign exchange use only | Moderate (Form 8938 / FBAR analysis) |
| Inconsistent reporting | High |

## Planning Strategies

### Strategy 1: Tax-Loss Harvesting (No Wash Sale... Yet)

**Crypto Advantage:**
- Wash sale rules don't currently apply
- Can sell at loss
- Immediately repurchase
- Harvest loss for deduction

**Example:**
| Action | Date | Price | Tax Effect |
|--------|------|-------|------------|
| Buy 1 BTC | Jan 1 | $50,000 | Basis established |
| Sell 1 BTC | Dec 15 | $35,000 | $15,000 loss |
| Buy 1 BTC | Dec 15 | $35,000 | New basis $35,000 |
| Net effect | | | $15,000 capital loss + same position |

- The loss is short-term here and offsets capital gains first, then up to **$3,000** a year of other income; the rest carries forward
- The new lot starts a new holding period and has a lower basis, so part of the benefit is deferral

**Warning:** H.R. 10357 could disallow this retroactively for sales after about September 14, 2026 if enacted as reported. Even without it, a repurchase within seconds with no market exposure invites an economic-substance challenge.

### Strategy 2: Specific Identification (HIFO)

**Minimize gains by selling highest-cost lots:**

**Example Portfolio:**
| Lot | Date | Quantity | Cost | Per Unit |
|-----|------|----------|------|----------|
| 1 | Jan 2023 | 1 BTC | $20,000 | $20,000 |
| 2 | Jun 2023 | 1 BTC | $30,000 | $30,000 |
| 3 | Dec 2023 | 1 BTC | $40,000 | $40,000 |

**Sell 1 BTC at $45,000:**
| Method | Cost Basis | Gain |
|--------|------------|------|
| FIFO | $20,000 | $25,000 |
| LIFO | $40,000 | $5,000 |
| HIFO | $40,000 | $5,000 |
| Specific ID (Lot 3) | $40,000 | **$5,000** |

**Tax Savings:** $20,000 less gain × 23.8% = **$4,760 saved**

### Strategy 3: Long-Term Holding

**Hold more than 1 year for lower rates:**

| 2026 Taxable Income (Single) | Short-Term Rate | Long-Term Rate | Savings |
|-----------------------|-----------------|----------------|---------|
| Up to $49,450 | 10%-12% | 0% | 10%-12% |
| $49,451-$545,500 | 12%-35% | 15% | Up to 20% (little or none in the 12% bracket) |
| Over $545,500 | 35%-37% | 20% | 15%-17% |

*2027 long-term breakpoints (single): $51,050 and $563,200. Source: [IRS Topic 409](https://www.irs.gov/taxtopics/tc409).*

**Strategy:** Time sales after 1-year holding period when possible

### Strategy 4: Charitable Donations

**Donate appreciated crypto:**

**Benefits:**
- Deduction for full FMV
- No capital gains tax
- Must hold >1 year for full benefit
- Donor-advised funds accept crypto
- **A qualified appraisal is required for crypto gifts over $5,000.** An exchange price is not enough (IRS Chief Counsel Advice 202302012); without the appraisal the deduction can be lost
- Deduction limit is 30% of AGI, above a 0.5%-of-AGI floor from 2026

**Example:**
| Item | Cash Donation | Crypto Donation |
|------|---------------|-----------------|
| Amount donated | $50,000 | $50,000 FMV |
| Cost basis | N/A | $10,000 |
| Capital gains avoided | $0 | $40,000 |
| Deduction | $50,000 | $50,000 |
| Tax savings (2026: 35% cap on deduction value; 23.8% on gain; floor ignored) | $17,500 | $17,500 + $9,520 = **$27,020** |

### Strategy 5: Opportunity Zone Investment

**Different rules apply to investments made after December 31, 2026:**
1. Realize capital gain from crypto sale
2. Invest the gain in a Qualified Opportunity Fund within 180 days
3. **Investment made by December 31, 2026:** the deferred gain is taxed in 2026 anyway, so there is no real deferral
4. **Investment made after December 31, 2026:** gain deferred for up to 5 years, with a 10% basis increase at 5 years (30% for rural funds)
5. Hold QOF 10+ years for exclusion of appreciation

A gain realized in the second half of 2026 may still be inside its 180-day window in early 2027.

**See [Opportunity Zones](opportunity-zones.md) for details**

### Strategy 6: Gift to Lower-Bracket Family

**Shift gains to lower tax brackets:**

| Recipient | Tax Rate | Benefit |
|-----------|----------|---------|
| Child over 18 | Their rate | If lower bracket |
| Parents | Their rate | If lower bracket |
| Under 19 (or student under 24) with kiddie tax | Parent's rate above a small threshold | Little benefit |

**Annual Exclusion:** $19,000 (2025 and 2026) / $20,000 (2027). The recipient takes your basis and holding period. Do not gift crypto worth less than its basis; the loss can be wasted.

### Strategy 7: Mining/Staking Structure

**If significant activity:**
- Consider entity structure (LLC)
- Deduct business expenses
- Equipment depreciation
- Self-employment tax considerations
- Retirement plan contributions

**Income Classification:**
| Activity | Classification | SE Tax? |
|----------|----------------|---------|
| Hobby mining | Other income; hobby expenses not deductible | No |
| Business mining | Self-employment | Yes |
| Staking (passive) | Other income | Likely no |
| Staking (active business) | Self-employment | Possibly |

## DeFi Tax Considerations

### Yield Farming/Liquidity Pools

**Tax Issues:**
- Adding liquidity = taxable exchange?
- LP token received = new asset
- Removing liquidity = taxable exchange?
- Impermanent loss = not deductible until realized

**Current Position (Uncertain):**
- IRS has not provided clear guidance
- Conservative: Treat as taxable events
- Track everything meticulously

### Wrapped Tokens

**Example:** BTC → WBTC

| Position | Tax Treatment |
|----------|---------------|
| Conservative | Taxable exchange |
| Unsupported | Like-kind exchange (not available for crypto after 2017) |
| Practical | Similar to exchange |

**Recommendation:** Treat as taxable until IRS clarifies

### NFTs

| Transaction | Tax Treatment |
|-------------|---------------|
| Mint NFT | No event (unless sold immediately) |
| Sell NFT | Capital gain (collectible rate if art?) |
| Buy NFT with crypto | Crypto sale + NFT purchase |
| Receive NFT as payment | Ordinary income |

**Collectibles Issue:** Some NFTs may be collectibles taxed at up to 28% (vs. 20% max). Notice 2023-27 looks through to the underlying asset.

## Compliance & Reporting

### The Digital Asset Question

**Form 1040 asks, in substance:**
Whether at any time during the year you received a digital asset as a reward, award, or payment for property or services, or sold, exchanged, or otherwise disposed of a digital asset (or a financial interest in one).

**Must Answer:**
- The return is signed under penalties of perjury
- Answer "Yes" if you only received payment in crypto
- Buying with dollars and holding, or moving between your own wallets, is generally a "No"

### Software Solutions

**Examples of Tax Software (not endorsements; confirm current features and pricing):**
- CoinTracker
- Koinly
- CoinLedger (formerly CryptoTrader.Tax)
- ZenLedger

**Features Needed:**
- Multiple exchange import
- DeFi support
- Specific identification
- Form 8949 generation
- Audit trail

### IRS Enforcement

**Recent Actions:**
- John Doe summons to exchanges
- Operation Hidden Treasure
- Form 1099-DA matching, starting with 2025 sales

**Voluntary Disclosure:** Consider if prior years unreported

## Case Study

### Scenario

Sarah, single, active crypto trader in **2025** (standard deduction $15,750):
- Salary: $150,000
- 150+ crypto transactions
- Mix of short and long-term
- Used various exchanges and DeFi

### Transaction Summary

| Category | Gains | Losses |
|----------|-------|--------|
| Short-term gains | $45,000 | |
| Short-term losses | | ($15,000) |
| Long-term gains | $80,000 | |
| Long-term losses | | ($5,000) |
| Mining income | $10,000 | |

### Tax Calculation

**Capital Gains:**
| Type | Amount | Rate | Tax |
|------|--------|------|-----|
| Net short-term | $30,000 | 24% | $7,200 |
| Net long-term | $75,000 | 15% | $11,250 |
| **Total** | | | **$18,450** |

**Mining Income (treated as a business):**
| Item | Amount | Rate | Tax |
|------|--------|------|-----|
| Income tax (net of half of SE tax) | $9,294 | 24% | $2,230 |
| SE tax | $10,000 × 92.35% | 15.3% | $1,413 |
| **Total mining tax** | | | **$3,643** |

**Net Investment Income Tax:** MAGI of $264,294 exceeds $200,000 by $64,294, which is less than her $105,000 of investment income: $64,294 × 3.8% = **$2,443**

**Total Crypto Tax:** about $24,536 (QBI deduction and mining expenses ignored)

### Tax-Loss Harvesting Opportunity

**Before Year-End:**
- Identify positions with unrealized losses
- Sell to realize losses (an immediate rebuy is lawful under enacted law, but see the H.R. 10357 warning above)
- Offset short-term gains first

**If harvest additional $30,000 short-term loss:**
- Net short-term: $0 (vs. $30,000)
- Saves: $30,000 × (24% + 3.8% NIIT) = **$8,340**

## Common Mistakes

| Mistake | Consequence | Prevention |
|---------|-------------|------------|
| Not reporting | IRS notice, penalties | Report everything |
| Wrong basis method | Over/underpayment | Choose and be consistent |
| Ignoring staking/mining | Unreported income | Track all receipts |
| Lost records | Can't prove basis | Use tracking software |
| Treating like-kind | Incorrect | Crypto-to-crypto is taxable |
| Missing FBAR or Form 8938 | $10,000 or higher penalties | Review foreign accounts each year |
| Ignoring DeFi | Unreported transactions | Track all protocols |

## Key Tax Code References

- **IRC Section 61**: Gross income includes crypto
- **IRC Section 1001**: Recognition of gain/loss
- **IRC Section 1222**: Capital gains definitions
- **IRC Section 170**: Charitable contributions
- **IRS Notice 2014-21**: Crypto as property
- **Rev. Rul. 2019-24**: Hard forks, airdrops
- **Rev. Rul. 2023-14**: Staking rewards taxed on dominion and control
- **Rev. Proc. 2024-28**: Move to wallet-by-wallet basis
- **Notice 2026-20**: Temporary lot-identification relief through December 31, 2026
- **T.D. 10000 (2024)**: Broker reporting regulations
- **Infrastructure Act 2021**: Broker reporting requirements

## Related Strategies

- [Tax Loss Harvesting](tax-loss-harvesting.md)
- [Opportunity Zones](opportunity-zones.md)
- [Charitable Strategies](charitable-strategies.md)
- [Capital Gains Planning](capital-gains-planning.md)
- [International Tax Compliance](international-tax-compliance.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
*Form 1099-DA: Gross Proceeds From 2025 Sales, Basis From 2026 Sales*
