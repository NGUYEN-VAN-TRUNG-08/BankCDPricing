# Changelog

Workbook and data-model changes are recorded below, newest first. See [README.md](README.md) for the current model and workbook structure.

## 2026-12-17 — Whole-VND Monetary Values

- Round `Pricing` Model Price and `Portfolio_Tracker` Current Value upward to whole VND. Round allocated maturity values and other calculated monetary amounts to nearest VND, including negative amounts with half ties away from zero.
- Calculate valuations and profit from rounded amounts and sum rounded position values for portfolio totals. Preserve fractional precision for rates, yields, and returns.
- Display all monetary fields without decimals and add whole-number Stop validation to monetary inputs. Extend existing tracker/cash diagnostics to flag relevant pasted fractional inputs; Excel validation can still be bypassed by pasting.
- Round seven historical `Order_History` asking prices upward, as confirmed by the user to match the amounts entered in the selling app. Recalculate linked realized sale prices, profits, and returns.
- Preserve the current opening cash balance, macro-enabled format, existing VBA, tables, and named ranges. Formula changes use Excel 2016-compatible functions.

## 2026-12-17 — Portfolio Cash Tracking

- Added Invested (active holdings at purchase cost), Cash, and Total (book value plus cash) to `Portfolio_Tracker`; moved the capacity indicator to `T2`.
- Added `Cash_Log` with opening balance, deposit, withdrawal, and balance reset events, starting 17 December 2026. The initial cash amount is left for user entry.
- Cash uses the latest checkpoint plus subsequent external flows, purchase debits, and sale proceeds net of taxes and fees. Historical movements through a checkpoint are covered by that balance.
- Extended confirmed-closed exceptions with recorded-at timestamps and cash reconciliation status. A missing sale can be reconciled using actual cash without inventing its original sale details.
- Added checks for incomplete inputs, ambiguous checkpoint-day dates, missing sale matches, duplicate sales, unresolved exceptions, post-checkpoint maturities, and capacity limits. Cash and Total remain blank while reconciliation is required.
- Preserved the macro-enabled workbook and original VBA; implementation uses Excel 2016-compatible formulas.

## v2.5

Add portfolio tracker to moniter CDs holding, including total aquisition costs, current value

### Pricing and Purchase Costs

- Documented manually entered purchase costs in `Buy_History`, including costs for purchased portions.
- Pricing scales maturity value by total buy cost divided by observed listing Price, with checks for positive costs and a total no greater than the observed Price. Unpurchased listings retain their full maturity value.
- Nominal ROI uses total buy cost for purchased listings and observed Price otherwise.
- Remaining Days uses the current date, floored at zero.
- Confirmed Liquidity Spread as `Original Yield - Pricing Yield`, resolving the documentation discrepancy for the current workbook.

### Trade_Results

- Documented Capital-Weighted Return per Hour in `T2`: total eligible net profit divided by total eligible capital-hours, multiplied by 10,000.
- Documented unique purchase and order match requirements and exclusion of invalid hourly-return rows from the aggregate.

### Portfolio_Tracker

- Added `Portfolio_Tracker`, an active-holdings view with purchase-scaled maturity values, model valuations, unrealized profit and ROI, data-quality flags, yield sources, and latest order references.
- Valuations use Pricing Yield with an Original Buy YTM fallback; aggregate valuation requires a numeric value for every displayed position.
- Excludes sold IDs, manually confirmed closed IDs, and positions maturing today or earlier.
- Includes confirmed-closure reconciliation notes and a capacity warning beyond 498 prepared buy rows. Partial disposals are unsupported.

### Data Entry

- Documented prepared-row entry instructions and workbook notes describing automatic IDs and timestamps. VBA execution was not verified during this documentation update.

## v2.4.3

### Trade_Results

- Added Baseline Return (bps/h) in column Q, calculated as `10000 * ((1 + Original Yield)^(1 / 8760) - 1)`.
- Retrieved Original Yield directly from Effective YTM in `Raw_Observations` using Listing ID for the baseline calculation.
- Added Excess Return (bps/h) in column R, calculated as Net Return per Hour minus Baseline Return (`P - Q`).

## v2.4.2

The supplied release notes repeat the v2.4.1 changes below; no distinct additional change was specified for v2.4.2.

### Pricing

- Column E, Original Yield: retrieved from Effective YTM in `Raw_Observations`.
- Column F, Baseline Return (bps/h): calculated as `10000 * ((1 + Original Yield)^(1 / 8760) - 1)`.
- Column G, Liquidity Spread: release notes specify `Pricing Yield - Original Yield`. **Reconciliation needed:** the v2.4.2 workbook calculates the reverse, `Original Yield - Pricing Yield`.
- Column I, Nominal ROI (bps): converted from percentage to basis points.
- Removed Corresponding Rate, Entry Spread, and Intraday Effective Return from `Pricing`.

### Trade_Results

- Converted ROI to basis points.
- Updated Net Return per Hour to prevent double conversion to basis points: divide ROI (bps) by actual holding hours.
- Updated linked Liquidity Spread values.

## v2.4.1

### Pricing

- Column E, Original Yield: retrieved from Effective YTM in `Raw_Observations`.
- Column F, Baseline Return (bps/h): calculated using the effective hourly equivalent of Original Yield.
- Column G, Liquidity Spread: specified in the release notes as `Pricing Yield - Original Yield`.
- Column I, Nominal ROI (bps): converted from percentage to basis points.
- Removed Corresponding Rate, Entry Spread, and Intraday Effective Return from `Pricing`.

### Trade_Results

- Converted ROI to basis points.
- Updated Net Return per Hour to prevent double conversion to basis points.
- Updated linked Liquidity Spread values.

## v2.4

### Pricing

- Swapped the positions of Pricing Yield and Liquidity Spread.
- Converted Pricing Yield to a manual input, preserving all 86 existing values.
- Changed Liquidity Spread to a calculated field: `Pricing Yield - Corresponding Rate`.
- Updated Model Price and all affected formula references for the revised field layout and input logic.

### Trade_Results

- Added Order Timestamp in column F, retrieved from `Order_History` using Listing ID and the matched Order ID.
- Added Time to Match in column N, calculated as Sell Timestamp minus Order Timestamp.
- Removed the minimum one-day holding period assumption from Holding Period (Days) in column O.
- Updated Effective Annual Return in column P to use the actual fractional holding period: `EAR = (1 + ROI)^(365 / Holding Period (Days)) - 1`.

## 2026-10-27 — Data Model Update

- Removed the CD ID field across all sheets because CD IDs are inconsistent and cannot reliably identify or track the same CD across observations. Collecting them also slowed down data collection.
- Removed reliance on CD ID for linking records across sheets or tracking individual CDs over time. Analyses requiring reliable CD-level tracking need a validated alternative identifier.
