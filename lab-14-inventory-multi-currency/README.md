# Multi-Currency Inventory Valuation Report

A printed inventory valuation report for **CloudServices 24x7, Inc.** that shows each part's current cost, average cost, and selling price in **three currencies** — US Dollars, Deutsche Mark, and Euro — with running totals and a summary page.

## What the program does

The driver program reads every record from the inventory parts list (`CSINVPL`) and, for each part, calls a separate **currency-conversion service program** `CSCONV` to translate USD amounts into the two target currencies. The conversion happens three times per row (current cost, average cost, selling price) for each of the two target currencies. Per-currency accumulators are updated for each row, and at end-of-file a separate summary page is written totalling every currency stream.

The service program `CSCONV` accepts a 3-character abbreviation (`'USD'`, `'DEM'`, `'EUR'`), the USD amount, and returns the converted amount. It loads its rates into two parallel runtime arrays — `CurrAbbrev` and `CurrRate` — and uses `%Lookup` to find the right rate by abbreviation. Multiplying by 1.00000 short-circuits the USD-to-USD case.

## Concepts demonstrated

- **Service program design** — a reusable `CSCONV` helper called many times per row
- **Runtime arrays** with `%Lookup` for tabular lookups (parallel arrays for keys and values)
- **Externally-described printer file** with multiple record formats (detail + summary)
- **Accumulators** for per-currency totals
- **Precise numeric handling** with packed and zoned decimal types (`Zoned(9:2)`, `Packed(20:5)`)

## Screenshots

| Description | Image |
|-------------|-------|
| Inventory report — page 1 | [01-inventory-report-page1.png](./screenshots/01-inventory-report-page1.png) |
| Inventory report — page 2 | [02-inventory-report-page2.png](./screenshots/02-inventory-report-page2.png) |
| Summary page with multi-currency totals | [03-summary-page.png](./screenshots/03-summary-page.png) |
| Source — file declarations and totals | [04-rpg-declarations.png](./screenshots/04-rpg-declarations.png) |
| Source — conversion loop and detail write | [05-rpg-conversion-loop.png](./screenshots/05-rpg-conversion-loop.png) |
| Source — summary-page totals | [06-rpg-totals.png](./screenshots/06-rpg-totals.png) |
| `CSCONV` service program | [07-csconv-service-program.png](./screenshots/07-csconv-service-program.png) |

## Files

- Original lab document: [`Lab14_screenshots_ayech.docx`](./Lab14_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
