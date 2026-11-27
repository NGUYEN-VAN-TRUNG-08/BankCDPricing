# Changelog

Workbook and data-model changes are recorded below, newest first. See [README.md](README.md) for the current model and workbook structure.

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
