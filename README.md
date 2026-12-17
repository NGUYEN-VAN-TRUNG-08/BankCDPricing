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

Liquidity Spread = Original Yield - Pricing Yield, as implemented in v2.5 (`Pricing!G2`). Earlier release notes specified the reverse sign; the current documentation follows the workbook formula.

Model Price (target Resell Price) = Payment / ((1 + Pricing Yield)^(Days to Maturity / 365))

For a fixed maturity payment and remaining term, increasing Pricing Yield lowers Model Price. For a fixed Original Yield, a higher Liquidity Spread means a lower Pricing Yield and a higher Model Price.

Baseline Return (bps/h) = 10,000 × ((1 + Original Yield)^(1 / 8,760) - 1)

Nominal ROI (bps) = 10,000 × (Model Price / Pricing Cost Basis - 1)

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

Current workbook: `Bank_CD_Research_Data_v2.5.xlsm`. See [CHANGELOG.md](CHANGELOG.md) for version history.

### Workbook Structure

The `Pricing` sheet uses a manually entered Pricing Yield in column B to calculate Model Price in column H.

| Column | Field | Definition |
| --- | --- | --- |
| E | Original Yield | Effective YTM from `Raw_Observations`, matched by Listing ID. |
| F | Baseline Return (bps/h) | Effective hourly equivalent of Original Yield, multiplied by 10,000. |
| G | Liquidity Spread | Original Yield minus Pricing Yield. |
| I | Nominal ROI (bps) | Model Price divided by Pricing Cost Basis, minus one, multiplied by 10,000. |

Corresponding Rate, Entry Spread, and Intraday Effective Return are no longer fields in `Pricing`.

Pricing Cost Basis is the sum of manually entered buy costs in `Buy_History` for the Listing ID, or the observed listing Price when no buy record exists. Value at Maturity in `Pricing` is scaled by this cost basis divided by the observed Price for purchased listings. Every matching buy cost must be positive, and the total must not exceed the observed Price; otherwise the maturity value is blank. Remaining Days is `MAX(0, Maturity Date - TODAY())`. These values change with the valuation date.

Enter each purchased portion's cost manually in `Buy_History!B`. Purchase-scaled pricing does not imply support for partial disposals in the portfolio tracker.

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

### Aggregate Trade Return

`Trade_Results!T2` reports Capital-Weighted Return per Hour (bps/h):

`10000 * SUM(Net Profit) / SUM(Original Buy Price * Holding Hours)`

Both sums include only rows with a numeric Net Return per Hour. This weights returns by capital and time committed; it is not a simple average of individual hourly returns. Trades with missing or nonpositive holding periods or invalid ROI are excluded. Buy lookups require one matching Listing ID; order lookups require one matching Listing ID and Order ID. Invalid or ambiguous matches leave dependent metrics blank.

### Portfolio Tracker

`Portfolio_Tracker` displays purchased listings with a maturity date after `TODAY()`, excluding IDs present in `Sell_History` or the manual confirmed-closed list in `T9:T506`. Positions maturing today or already matured are excluded; this is an active-holdings view rather than a complete reconciliation of all purchases.

- Columns A through H identify the position, buy cost, maturity, original buy YTM, and purchase-scaled maturity value.
- Columns I through P show unrealized profit, status, valuation yield, current value, data quality, unrealized ROI (bps), yield source, and latest Order ID by order-history row order.
- Current value discounts the purchase-scaled maturity value using a valid Pricing Yield greater than -100%. If that input is unavailable, it uses Original Buy YTM calculated from the purchase cost, allocated maturity value, and buy date. The yield source identifies this fallback.
- Summary cells show open-position count, cost basis, current model value, unrealized profit, and unrealized ROI. Aggregate valuation and related returns remain blank unless every displayed position has a numeric current value.
- Enter confirmed closed Listing IDs without recorded sale details in column T, with reconciliation notes in column U. These exclusions do not create realized trade records.
- The tracker covers 498 prepared buy rows and flags when the buy table exceeds that capacity. Partial disposals are unsupported; duplicate buy IDs, incomplete data, and missing valuations are flagged in column M.

### Invested, Cash, and Total

`Portfolio_Tracker!G5` shows **Invested**: the original purchase cost of the active holdings displayed in the tracker, without accrued interest. `D5` shows **Cash** and `T5` shows **Total = Invested + Cash**. Current model value and unrealized returns remain separate measures. Tracker capacity is displayed in `T2`.

Cash tracking starts on **17 December 2026**. In `Cash_Log`, set the Opening Balance row's **Recorded At** to the date and time of your actual cash snapshot and enter available cash in **Amount (VND)**. That balance must already include all activity completed through the checkpoint timestamp. Cash and Total stay blank until setup and reconciliation checks pass.

Use the log's event types as follows:

| Event type | Amount and effect |
| --- | --- |
| Opening Balance | Initial actual available cash, zero or greater. |
| Deposit | Positive external transfer into the portfolio. |
| Withdrawal | Positive external transfer out of the portfolio. |
| Balance Reset | Actual available cash after reconciling missing activity, zero or greater. Replaces the previous cash checkpoint. |

Cash equals the latest opening/reset balance, plus deposits, minus withdrawals and purchase costs, plus sale proceeds net of tax and fees, **strictly after that checkpoint**. Transactions at or before the checkpoint are already covered. Blank sale tax and fee inputs mean zero. Buys and sales are linked from existing histories and `Trade_Results`; do not enter them again as deposits or withdrawals. A reset corrects cash only and does not create missing trade records or repair realized performance.

For an unrecorded closure, enter its Listing ID in `Portfolio_Tracker!T9:T506`, an optional note in U, and the **time the exception was recorded** in V. This removes the holding from Invested. Column W flags the exception until an opening/reset checkpoint at or after the recorded-at time reconciles actual cash. The original sale date, order, and sale price are not required. The existing confirmed closure is assigned to the initial opening checkpoint. A cash reset without a Listing ID cannot remove an incorrectly retained holding.

Enter date and time for checkpoints and subsequent trades. Date-only trade entries on a checkpoint's calendar day are ambiguous and block cash calculations until corrected. Missing or invalid cash-flow inputs, unmatched sale orders, duplicate sales, future timestamps, unresolved exceptions, and formula capacity limits also block Cash and Total; inspect the status in `D6`, the log's Validation column, and the buy/sell diagnostics to the right of the log. A holding that matures on a later calendar day after a checkpoint requires a cash reset confirming the receipt; maturity proceeds are not automatically assumed received. Maturities on the checkpoint day are assumed included in that cash snapshot.

The cash log prepares 500 rows, with diagnostics for 498 buy rows and 500 sale rows. Formulas and controls use Excel 2016-compatible functions; no new VBA is introduced.

### Data Entry and Automation

All monetary amounts use whole VND. `Pricing` Model Price and `Portfolio_Tracker` Current Value round upward with `ROUNDUP(...,0)`. Allocated maturity values and other calculated monetary amounts round to the nearest VND with `ROUND(...,0)`; negative half ties round away from zero. Valuations use the rounded maturity allocation, profits use rounded individual prices, and portfolio totals sum the rounded positions. Rates, yields, ROI, and return-per-hour metrics retain their existing precision and use these whole-VND amounts.

Enter positive whole-VND observed prices, maturity payments, purchase costs, and asking prices. Taxes, fees, and cash-log amounts accept zero or positive whole VND; deposits and withdrawals must be positive. Blank tax and fee inputs still mean zero. Monetary cells display zero decimals, and Stop data validation rejects fractional amounts during normal entry. Pasting can bypass validation: the tracker flags fractional purchase costs and observed price/maturity inputs, while existing cash diagnostics block fractional log amounts and post-checkpoint purchase costs, sale prices, taxes, or fees. These checks do not provide a universal paste guard; VBA remains unchanged.

Seven historical asking prices were rounded upward to match the prices entered in the selling app. Linked realized sale prices, profit, and return metrics reflect those corrected amounts.

The macro-enabled workbook instructs users to use the next unused prepared row. `Raw_Observations` notes that Listing IDs and timestamps populate when a positive Price is entered; `Order_History` notes that Order IDs follow Listing ID entry and timestamps follow Asking Price entry. These are workbook entry instructions; VBA execution has not been verified as part of this documentation update.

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
