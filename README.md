## 1. Research Question

Can bank CDs trading at YTMs above the issuing bank's comparable rate generate short-term relative-value opportunities?

## 2. Market Mechanism

Users can now sell CDs before maturity to other users instead of selling to the bank and forfeiting interest payments. CDs can be split into smaller CDs.

CDs are listed on the TransferD mini app within the MBB app. Listings include the asking price, maturity length, and payment at maturity. If another user agrees to the asking price, they pay the amount and receive the CD. A listing can expire before anyone buys it.

## 3. Pricing Model

Because CDs only pay the total principal and interest at maturity, they can be priced similarly to zero-coupon bonds.

Payment = Principal × (1 + Annualized Rate)^(Duration in days / 365)

From the listing, we know the asking price and the final payment. We can calculate the YTM for this CD.

Asking Price = Payment / ((1 + YTM)^(Days to Maturity / 365))

The value of YTM satisfies the equation above.

The bank is selling new CDs at interest rate i for the same duration. If i is smaller than YTM, we can expect YTM to converge to i, which would increase the price. We price the CD using the equation:

Pricing Yield is a manual input. Original Yield is retrieved from Effective YTM in `Raw_Observations`, matched by Listing ID.

Liquidity Spread definition needs reconciliation: the v2.4.1/v2.4.2 release notes specify `Pricing Yield - Original Yield`, while the v2.4.2 workbook (`Pricing!G2`) calculates `Original Yield - Pricing Yield`.

Model Price (target Resell Price) = Payment / ((1 + Pricing Yield)^(Days to Maturity / 365))

For a fixed maturity payment and remaining term, increasing Pricing Yield lowers Model Price. The interpretation of a higher Liquidity Spread depends on the sign convention above.

Baseline Return (bps/h) = 10,000 × ((1 + Original Yield)^(1 / 8,760) - 1)

Nominal ROI (bps) = 10,000 × (Model Price / Asking Price - 1)

Realized ROI (bps) = 10,000 × Net Profit / Original Buy Price

Net Return per Hour (bps/h) = ROI (bps) / Holding Period (Hours)

Excess Return (bps/h) = Net Return per Hour (bps/h) - Baseline Return (bps/h)

In `Trade_Results`, Baseline Return uses Original Yield retrieved directly from Effective YTM in `Raw_Observations`, matched by Listing ID. Positive Excess Return indicates that realized net return per hour exceeds this baseline; negative values indicate underperformance.

One basis point is 0.01 percentage points; divide a return in basis points by 10,000 to obtain its decimal equivalent. Net Return per Hour uses ROI already expressed in basis points, so no additional conversion is applied. Baseline Return is an effective hourly equivalent using 365 × 24 = 8,760 hours per year; realized Net Return per Hour is the net ROI divided by actual elapsed hours.

## 4. Trading Rule

The research entry criterion selects CDs with YTM at least one percentage point above the bank's comparable rate. Corresponding Rate and Entry Spread remain in `Raw_Observations`; they are no longer fields in `Pricing`.

Enter Pricing Yield to set the target Model Price, then assess Nominal ROI and the expected holding period. Liquidity Spread compares Pricing Yield with Original Yield. Earlier trades targeted annualized returns of at least 20%; the current workbook reports realized performance as Net Return per Hour in basis points.

## 5. Data

Data are collected from actual listings and realized trades (currency in VND).

Current workbook: `Bank_CD_Research_Data_v2.4.3.xlsm`. See [CHANGELOG.md](CHANGELOG.md) for version history.

### Workbook Structure

The `Pricing` sheet uses a manually entered Pricing Yield in column B to calculate Model Price in column H.

| Column | Field | Definition |
| --- | --- | --- |
| E | Original Yield | Effective YTM from `Raw_Observations`, matched by Listing ID. |
| F | Baseline Return (bps/h) | Effective hourly equivalent of Original Yield, multiplied by 10,000. |
| G | Liquidity Spread | Difference between Pricing Yield and Original Yield; see the sign discrepancy above. |
| I | Nominal ROI (bps) | Model Price divided by Asking Price, minus one, multiplied by 10,000. |

Corresponding Rate, Entry Spread, and Intraday Effective Return are no longer fields in `Pricing`.

The `Trade_Results` sheet includes:

| Column | Field | Definition |
| --- | --- | --- |
| F | Order Timestamp | Retrieved from `Order_History` using Listing ID and the matched Order ID. |
| J | Liquidity Spread | Linked from `Pricing` column G by Listing ID. |
| M | ROI (bps) | Net Profit divided by Original Buy Price, multiplied by 10,000. |
| N | Time to Match | Sell Timestamp minus Order Timestamp. |
| O | Holding Period (HH:MM) | Sell Timestamp minus Buy Timestamp, stored as fractional days and displayed as elapsed time; no minimum one-day assumption. |
| P | Net Return per Hour (bps/h) | ROI (bps) divided by Holding Period × 24, converting stored days to hours. Blank for nonpositive holding periods. |
| Q | Baseline Return (bps/h) | `10000 * ((1 + Original Yield)^(1 / 8760) - 1)`, using Original Yield retrieved directly from Effective YTM in `Raw_Observations` by Listing ID. |
| R | Excess Return (bps/h) | Net Return per Hour (column P) minus Baseline Return (column Q). |

Time to Match measures the interval from order placement to sale; it is distinct from the investment holding period used to calculate Net Return per Hour.

### Record Identification

The model does not use CD ID to link records across sheets or track individual CDs over time because CD IDs are inconsistent. Analyses requiring reliable CD-level tracking need a validated alternative identifier.

## 6. Results

- Number of trades:
- Average holding period:
- Maximum holding period:
- Average ROI per trade (bps):
- Maximum ROI per trade (bps):
- Capital-weighted return per hour (bps/h):

## 7. Risks and Limitations

- The sample size is small and requires more time to collect data.
- Net Return per Hour is sensitive to very short holding periods: small returns can produce large hourly values. It requires a positive holding period; zero or negative periods need validation before interpreting results.
- Liquidity risk: there is no guarantee of a buyer, so we may have to hold CDs longer. Although we can simply hold the CD to maturity and suffer no nominal loss, we still suffer an opportunity cost.
- Potential low capacity: the market for a specific bank's CDs can be very small. Even if this strategy proves profitable, we cannot scale up.
- Changes in trading rules and regulations: in the future, the bank may choose to charge fees, and trading profits may be taxed.

## 8. Future Work

- Continue to collect data and expand the sample size.
- Perform spread/return regressions, liquidity analysis, and sensitivity tests.
