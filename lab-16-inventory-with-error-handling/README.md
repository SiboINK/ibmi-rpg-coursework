# Inventory Valuation Report — with Structured Error Handling

This program is the same multi-currency inventory valuation report as [Lab 14](../lab-14-inventory-multi-currency/), hardened with **production-quality error handling**. Where Lab 14 demonstrates the business logic, Lab 16 demonstrates how to keep that logic resilient when something goes wrong at runtime.

## What was added

Three error-handling mechanisms are layered into the program:

1. **File Information Data Structure (`INFDS`)** — attached to the input file with `Infds(FileDS)`. It exposes `*Status`, the failing operation code (`Pos(38)`), and the file name (`Pos(83)`) so that any read/open/close error can be inspected programmatically rather than just crashing.
2. **`Monitor` / `On-Error`** — the conversion loop is wrapped in a `Monitor` block. If any `CallP` or arithmetic raises an exception, control passes to the `On-Error` handler instead of an unhandled message-queue inquiry message.
3. **`*PSSR` — Program Status Subroutine** — a last-resort catch-all that fires for unmonitored exceptions. It sets `*INLR = *On` and returns gracefully so the user does not see a runtime dump.

The rest of the program (currency conversion, totals, summary page) is unchanged from Lab 14.

## Concepts demonstrated

- **`INFDS` file information data structure** for runtime file-status introspection
- **`Monitor` / `On-Error` block** for structured exception handling
- **`*PSSR` program-status subroutine** as a safety net
- **Defensive programming** — predictable behaviour on bad data instead of escape messages

## Screenshots

| Description | Image |
|-------------|-------|
| Inventory report output | [01-inventory-report-page.png](./screenshots/01-inventory-report-page.png) |
| Summary page | [02-summary-page.png](./screenshots/02-summary-page.png) |
| Source — file declarations + `INFDS` | [03-rpg-file-info-data-structure.png](./screenshots/03-rpg-file-info-data-structure.png) |
| Source — `Monitor`/`On-Error` block | [04-rpg-monitor-on-error.png](./screenshots/04-rpg-monitor-on-error.png) |
| Source — `*PSSR` subroutine | [05-rpg-pssr-subroutine.png](./screenshots/05-rpg-pssr-subroutine.png) |

## Files

- Original lab document: [`Lab16_screenshots_ayech.docx`](./Lab16_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
