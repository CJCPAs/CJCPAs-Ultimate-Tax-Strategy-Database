# Asset vs. Stock Sales (Section 338 Elections)

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

When selling a business, one of the most important tax decisions is whether to structure the transaction as an asset sale or a stock sale. This choice significantly impacts both the buyer and seller's tax consequences. For C-corporations, Section 338 elections can allow parties to achieve asset sale treatment while legally selling stock. Understanding these options is critical for optimizing after-tax proceeds in any M&A transaction.

## Effective Dates & Key Law Changes

| Provision | Current Law | 2026 and Beyond |
|-----------|-------------|-----------------|
| Corporate Tax Rate | 21% | 21% (no change scheduled) |
| Capital Gains Rate (Individual) | 0%/15%/20% + 3.8% NIIT | Same |
| Ordinary Income Rate (max) | 37% | 37% (TCJA rates permanent - OBBBA 2025) |
| QSBS Exclusion (Section 1202) | 100% after 5 years for stock issued by July 4, 2025 (and after Sept 27, 2010) | Stock issued after July 4, 2025: 50% / 75% / 100% at 3 / 4 / 5 years |
| Section 338(h)(10) | Available | No change expected |
| Section 336(e) | Available | No change expected |
| Bonus Depreciation | 100% for property acquired after Jan 19, 2025 | 100% (permanent) |

## Asset Sale vs. Stock Sale Basics

### Comparison Overview

```
┌─────────────────────────────────────────────────────────────────┐
│               ASSET SALE VS. STOCK SALE COMPARISON               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ASSET SALE                         STOCK SALE                   │
│  ──────────                         ──────────                   │
│                                                                  │
│  What's sold:                       What's sold:                 │
│  • Individual assets                • Ownership interests        │
│  • Buyer picks which assets         • All assets AND liabilities │
│  • Liabilities usually stay         • Entity continues           │
│                                                                  │
│  Buyer's basis:                     Buyer's basis:               │
│  • FMV (stepped up)                 • Carryover (no step-up)     │
│  • New depreciation                 • Old depreciation continues │
│                                                                  │
│  Seller's tax:                      Seller's tax:                │
│  • Corporate level (if C-Corp)      • Shareholder level only     │
│  • Character depends on asset       • Usually capital gain       │
│  • Ordinary recapture common        • More favorable             │
│                                                                  │
│  BUYER PREFERS: Asset Sale          SELLER PREFERS: Stock Sale   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Tax Treatment Summary

| Entity Type | Asset Sale Treatment | Stock Sale Treatment |
|-------------|---------------------|---------------------|
| **C-Corporation** | Double tax (corp + shareholder) | Single tax (shareholder) |
| **S-Corporation** | Single tax (shareholder) | Single tax (shareholder) |
| **Partnership/LLC** | Single tax (partners) | Single tax (partners); ordinary income on "hot assets" under Section 751 |
| **Sole Proprietorship** | Single tax (owner) | N/A (no stock) |

## Asset Sale Tax Treatment

### For Sellers

**C-Corporation Asset Sale:**
1. Corporation recognizes gain/loss on each asset
2. Character depends on asset type (ordinary vs. capital)
3. Corporation pays tax at 21%
4. Liquidating distribution to shareholders
5. Shareholders pay tax on distribution (capital gain)

**Result: Double taxation**

**S-Corporation/Partnership Asset Sale:**
1. Entity recognizes gain/loss (flows to owners)
2. Character passes through
3. Single level of tax at owner rates
4. Ordinary income recapture still applies

### Asset Allocation (Section 1060)

**Required Allocation Classes (Residual Method):**

| Class | Assets | Seller Character (typical) |
|-------|--------|-----------|
| I | Cash and general deposit accounts | None |
| II | Actively traded securities, CDs | Capital |
| III | Accounts receivable and other debt instruments | Ordinary |
| IV | Inventory | Ordinary |
| V | All other tangible assets (equipment, land, buildings) | 1245/1250 recapture, then 1231 |
| VI | Section 197 intangibles (except goodwill and going concern) | Capital or 1231; recapture if amortized. Self-created patents and similar are ordinary (Section 1221(a)(3)) |
| VII | Goodwill and going concern | Capital; recapture if amortized |

**Allocation impacts character of gain/loss**

### Common Ordinary Income Items

| Asset | Recapture Type | Rate |
|-------|----------------|------|
| Inventory | Full ordinary | Up to 37% |
| Accounts receivable | Ordinary | Up to 37% |
| Depreciated equipment | Section 1245 | Up to 37% |
| Depreciated building | Unrecaptured Section 1250 | Up to 25% (individuals); C corporations: 20% ordinary under Section 291 |
| Covenant not to compete | Ordinary | Up to 37% |
| Consulting agreements | Ordinary | Up to 37% |

## Stock Sale Tax Treatment

### For Sellers

**Individual Selling Stock:**
- Capital gain (usually long-term)
- Maximum federal rate: 20% + 3.8% NIIT = 23.8%
- Simple calculation: Proceeds - Basis = Gain

**C-Corporation Shareholder:**
- No corporate-level tax
- All gain at shareholder level
- May qualify for QSBS exclusion (Section 1202)

### For Buyers

**Stock Purchase Challenges:**
- No basis step-up in assets
- Continue seller's depreciation schedules
- Inherit all liabilities (known and unknown)
- Inherit tax attributes (NOLs, credits)
- Due diligence critical

## Section 338 Elections

A regular **Section 338(g)** election is made by a corporate buyer alone. For a domestic C corporation target it usually creates a corporate-level tax on top of the seller's stock-sale tax, so it is rarely used outside foreign targets or targets with large NOLs.

### Section 338(h)(10) Election

**Purpose:** Treat stock sale as asset sale for tax purposes

**Requirements:**
- Target must be an S corporation or a subsidiary member of a consolidated or affiliated group
- Buyer must be a corporation that **purchases at least 80%** of the stock within 12 months. Rollover equity above 20% disqualifies the election
- Joint election; **every** S corporation shareholder must sign, including those not selling
- Form 8023 is due by the 15th day of the 9th month after the month of acquisition
- If the target's S election was ever invalid, the 338(h)(10) election fails too

**Effect:**
- Legal form: Stock sale
- Tax form: Asset sale
- Buyer gets stepped-up basis
- Seller recognizes gain as if assets sold

### When to Use 338(h)(10)

| Factor | Favors 338(h)(10) | Favors Straight Stock |
|--------|-------------------|----------------------|
| Buyer wants step-up | ✓ | |
| Target is S-Corp | ✓ | |
| Low ordinary income assets | ✓ | |
| Large intangible value | ✓ | |
| Buyer is corporation | ✓ | |
| High ordinary recapture | | ✓ |
| Significant built-in gains tax | | ✓ |
| Contract/license non-assignable | ✓ | |

### Section 336(e) Election

**Broader Application:**
- Allows deemed asset sale treatment
- Works for stock sales to any buyer (not just corporations)
- Can apply to qualified stock dispositions
- More flexible than 338(h)(10)

**Requirements:**
- Dispose of 80%+ of target stock
- Within 12-month period
- Written agreement and an election statement with the return (no Form 8023)
- Seller must be a domestic corporation or S corporation shareholders

## Tax Calculations

### C-Corporation Asset Sale (Double Tax)

**Sale Price:** $10,000,000

**Asset Allocation:**
| Class | Asset | Value | Basis | Gain |
|-------|-------|-------|-------|------|
| IV | Inventory | $500,000 | $300,000 | $200,000 |
| V | Equipment | $1,500,000 | $500,000 | $1,000,000 |
| V | Building | $3,000,000 | $1,000,000 | $2,000,000 |
| VII | Goodwill | $5,000,000 | $0 | $5,000,000 |
| | **Total** | **$10,000,000** | **$1,800,000** | **$8,200,000** |

**Corporate Tax:**
| Gain Type | Amount | Rate | Tax |
|-----------|--------|------|-----|
| Ordinary (inventory, equipment) | $1,200,000 | 21% | $252,000 |
| Capital (building, goodwill) | $7,000,000 | 21% | $1,470,000 |
| **Corporate Tax** | | | **$1,722,000** |

**Shareholder Tax (Liquidation):**
| Item | Amount |
|------|--------|
| Liquidating distribution | $8,278,000 |
| Shareholder basis | $500,000 |
| Gain | $7,778,000 |
| Tax (23.8%) | $1,851,164 |

**Total Tax: $3,573,164** (35.7% effective rate)

### Stock Sale (Same Transaction)

**Shareholder Tax Only:**
| Item | Amount |
|------|--------|
| Sale proceeds | $10,000,000 |
| Shareholder basis | $500,000 |
| Capital gain | $9,500,000 |
| Tax (23.8%) | **$2,261,000** |

**Tax Savings from Stock Sale: $1,312,164**

### Section 338(h)(10) Example (S-Corp)

**S-Corp Sale - $10,000,000** (same assets as above; shareholder stock basis $500,000; $500,000 of the building gain is unrecaptured Section 1250 gain):

*Both columns assume a passive shareholder who owes the 3.8% NIIT on all gain. A shareholder who materially participates generally owes little or no NIIT on either structure.*

**Without 338(h)(10) (Stock Sale):**
| Item | Amount | Tax (23.8%) |
|------|--------|-------------|
| Gain | $9,500,000 | $2,261,000 |

**With 338(h)(10) (Deemed Asset Sale):**
| Gain Type | Amount | Rate | Tax |
|-----------|--------|------|-----|
| Ordinary (inventory, equipment recapture) | $1,200,000 | 40.8% | $489,600 |
| Unrecaptured Section 1250 | $500,000 | 28.8% | $144,000 |
| Other capital (building, goodwill) | $6,500,000 | 23.8% | $1,547,000 |
| Deemed liquidation gain ($10,000,000 - $8,700,000 adjusted stock basis) | $1,300,000 | 23.8% | $309,400 |
| **Total** | **$9,500,000** | | **$2,490,000** |

**Result:** Total gain is the same $9,500,000, but the character shift costs the seller $229,000 more. The buyer gets $8,200,000 of additional depreciable basis, so there is usually room to negotiate a higher price that covers the seller's extra tax.

## Purchase Price Allocation Strategy

### Buyer Preferences

| Asset Class | Buyer Priority | Why |
|-------------|----------------|-----|
| Section 179 property | High | Immediate deduction |
| 5-year property | High | Fast depreciation |
| Buildings | Moderate | Depreciation + potential sale |
| Goodwill (15-year) | Lower | Slowest amortization |
| Covenant not to compete | Depends | 15-year, but certain deduction |

### Seller Preferences

| Asset Class | Seller Priority | Why |
|-------------|-----------------|-----|
| Goodwill | High | Capital gain |
| Building | Moderate | Capital/1250 gain |
| Equipment | Lower | Ordinary recapture |
| Inventory | Lowest | All ordinary |
| Covenant not to compete | Lowest | All ordinary |

### Negotiating Allocation

**Conflicting Interests:**
- Buyer wants more to depreciable assets
- Seller wants more to capital gain assets
- Total must equal purchase price

**Resolution Methods:**
- Independent appraisals
- Negotiate allocation in purchase agreement
- Binding allocation in the agreement. Both parties are generally held to it; the IRS is not

## Special Considerations

### Built-In Gains Tax (S-Corporations)

**If converted from C-Corp within 5 years:**
- Asset sale triggers BIG tax (21%)
- On net recognized built-in gain
- Plus shareholder-level tax
- A true stock sale generally avoids BIG tax; a 338(h)(10) or 336(e) election triggers it

### QSBS (Section 1202)

**Stock Sale Advantage:**
- Up to 100% gain exclusion (50% / 75% / 100% after 3 / 4 / 5 years for stock issued after July 4, 2025; 5 years required for earlier stock)
- Must be C-Corp stock acquired at original issue
- Per-issuer cap: greater of $10M ($15M for stock issued after July 4, 2025) or 10x basis
- Qualified small business
- An asset sale adds corporate-level tax that Section 1202 does not exclude. Shareholder gain on a later liquidating distribution may still qualify

### Installment Sales

**Asset Sale:**
- Can use installment method
- Defer gain over payment period
- Depreciation recapture is taxed in the year of sale even if no cash is received (Section 453(i)); inventory does not qualify

**Stock Sale:**
- Installment method available
- May be simpler (one asset)
- Watch related party rules

## Case Study

### Scenario

TechCo (S-Corporation):
- Founded 2018, always S-Corp
- Selling for $15,000,000
- Shareholder basis: $1,000,000
- Asset basis: $700,000

**Asset Values:**
| Asset | FMV | Basis |
|-------|-----|-------|
| Equipment | $1,000,000 | $200,000 |
| IP/Software | $4,000,000 | $500,000 |
| Customer contracts | $2,000,000 | $0 |
| Goodwill | $8,000,000 | $0 |
| **Total** | **$15,000,000** | **$700,000** |

*Simplifying assumptions: NIIT applies to all gain (passive owner), and the IP is a capital asset with no recapture. Self-created patents, and software whose cost was amortized or expensed, can produce ordinary income and raise the cost of Option 2.*

**Buyer: Private Equity (Corporation)**

### Option 1: Stock Sale (No 338)

**Seller Tax:**
| Item | Amount |
|------|--------|
| Sale price | $15,000,000 |
| Basis | $1,000,000 |
| Gain | $14,000,000 |
| Tax (23.8%) | **$3,332,000** |

**After-Tax Proceeds:** $11,668,000

**Buyer:** No step-up, continues old depreciation

### Option 2: 338(h)(10) Election

**Seller Tax (Deemed Asset Sale):**
| Asset | Gain | Character | Rate | Tax |
|-------|------|-----------|------|-----|
| Equipment | $800,000 | Ordinary recapture | 40.8% | $326,400 |
| IP/Software | $3,500,000 | Capital | 23.8% | $833,000 |
| Customer contracts | $2,000,000 | Capital | 23.8% | $476,000 |
| Goodwill | $8,000,000 | Capital | 23.8% | $1,904,000 |
| Deemed liquidation ($15,000,000 - $15,300,000 stock basis) | ($300,000) | Capital loss | 23.8% | ($71,400) |
| **Total** | **$14,000,000** | | | **$3,468,000** |

**After-Tax Proceeds:** $11,532,000

**Buyer Benefit:**
- Step-up of $14,300,000 over existing asset basis
- $800,000 on equipment (100% bonus eligible) and $13,500,000 amortized over 15 years
- NPV of step-up: about $1,786,000 (21% tax rate, 8% discount rate, buyer has income to use the deductions)

### Negotiating the Difference

| Scenario | Seller After-Tax | Buyer Benefit |
|----------|------------------|---------------|
| Stock sale | $11,668,000 | $0 |
| 338(h)(10) | $11,532,000 | $1,786,000 |
| **Difference** | **($136,000)** | **$1,786,000** |

**Solution:** Buyer pays about $15,180,000 with 338(h)(10) election (extra $180,000 allocated to goodwill)
- Seller after-tax: about $11,669,000 (whole)
- Buyer benefit after the higher price: about $1,628,000
- Both sides are at least as well off, before deal costs and state tax

## Common Mistakes

| Mistake | Consequence | Prevention |
|---------|-------------|------------|
| Not modeling both structures | Leave money on table | Run both scenarios |
| Ignoring allocation | Suboptimal tax result | Negotiate allocation |
| Missing 338 election deadline | Lose step-up opportunity | File Form 8023 by the 15th day of the 9th month after the acquisition month |
| Forgetting BIG tax | Unexpected tax | Calculate pre-sale |
| Not considering QSBS | Miss exclusion | Evaluate before structuring |
| Inconsistent buyer/seller allocation | IRS adjustment | Form 8594 consistency |

## Key Tax Code References

- **IRC Section 338**: Stock purchase treated as asset acquisition
- **IRC Section 336(e)**: Deemed asset sale election
- **IRC Section 1060**: Purchase price allocation
- **IRC Section 197**: Amortization of intangibles
- **IRC Section 1245**: Depreciation recapture (personal property)
- **IRC Section 1250**: Depreciation recapture (real property)
- **IRC Section 1374**: Built-in gains tax
- **IRC Section 1202**: QSBS exclusion
- **Form 8594**: Asset acquisition statement
- **Form 8023**: Section 338 election

## Related Strategies

- [Exit Planning](exit-planning.md)
- [QSBS](qsbs.md)
- [Installment Sales](installment-sales.md)
- [Entity Structuring](entity-structuring.md)
- [S-Corp Reasonable Compensation](s-corp-reasonable-compensation.md)
- [Key Figures 2025-2027](key-figures-2025-2027.md)

---

*Last Updated: December 2026*
*Model BOTH Structures Before Finalizing Any Business Sale*
