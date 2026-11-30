# Changelog

Workbook and data-model changes are recorded below, newest first. See [README.md](README.md) for the current model and workbook structure.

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
