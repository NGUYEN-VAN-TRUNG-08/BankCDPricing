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

Pricing Yield is a manual input. The Corresponding Rate is the bank's comparable rate i.

Liquidity Spread = Pricing Yield - Corresponding Rate

Model Price (target Resell Price) = Payment / ((1 + Pricing Yield)^(Days to Maturity / 365))

*Liquidity Spread affects liquidity; the higher the spread, the easier it is to sell the CD.*

Effective Annual Return (EAR) = (1 + ROI)^(365 / Holding Period (Days)) - 1

For the price-based model, ROI = Resell Price / Asking Price - 1. Realized EAR uses the trade's ROI and actual fractional holding period, without a minimum one-day assumption.

## 4. Trading Rule

Entry Spread = YTM - i

Select CDs with the highest entry spread, where the spread is greater than or equal to 1%.

Enter the Pricing Yield to target the desired annualized return for an assumed holding period, then calculate the Model Price. Liquidity Spread is derived from that yield and the Corresponding Rate. For the trades made, the annualized return was greater than or equal to 20%. Historically, we initially set the spread high and lowered it if we felt the price was too high; the same adjustment is now made through Pricing Yield.

## 5. Data

Data are collected from actual listings and realized trades (currency in VND).

Current workbook: `Bank_CD_Research_Data_v2.4.xlsm`. See [CHANGELOG.md](CHANGELOG.md) for version history.

### Workbook Structure

The `Pricing` sheet uses a manually entered Pricing Yield to calculate Model Price. Liquidity Spread is calculated as Pricing Yield minus Corresponding Rate, as defined in the pricing model above.

The `Trade_Results` sheet includes:

| Column | Field | Definition |
| --- | --- | --- |
| F | Order Timestamp | Retrieved from `Order_History` using Listing ID and the matched Order ID. |
| N | Time to Match | Sell Timestamp minus Order Timestamp. |
| O | Holding Period (Days) | Actual fractional holding period, with no minimum one-day assumption. |
| P | Effective Annual Return | Uses `(1 + ROI)^(365 / Holding Period (Days)) - 1` with the actual fractional holding period. |

Time to Match measures the interval from order placement to sale; it is distinct from the investment holding period used to annualize ROI.

### Record Identification

The model does not use CD ID to link records across sheets or track individual CDs over time because CD IDs are inconsistent. Analyses requiring reliable CD-level tracking need a validated alternative identifier.

## 6. Results

- Number of trades:
- Average holding period:
- Maximum holding period:
- Average ROI per trade:
- Maximum ROI per trade:
- Total annualized return:

## 7. Risks and Limitations

- The sample size is small and requires more time to collect data.
- Annualization is sensitive to very short holding periods: small returns can produce very large EAR values. The EAR formula requires a positive holding period; zero or negative periods need validation before interpreting results.
- Liquidity risk: there is no guarantee of a buyer, so we may have to hold CDs longer. Although we can simply hold the CD to maturity and suffer no nominal loss, we still suffer an opportunity cost.
- Potential low capacity: the market for a specific bank's CDs can be very small. Even if this strategy proves profitable, we cannot scale up.
- Changes in trading rules and regulations: in the future, the bank may choose to charge fees, and trading profits may be taxed.

## 8. Future Work

- Continue to collect data and expand the sample size.
- Perform spread/return regressions, liquidity analysis, and sensitivity tests.
