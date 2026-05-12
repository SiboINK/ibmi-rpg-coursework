# Airplane Work Orders Report

A printed report that lists every airplane in the **Pyxis Global Airline** fleet that has a *pending* maintenance work order, together with the plane model, manufacturer, maximum flight distance, last maintenance date, work-order status, and start date.

## What the program does

The program opens an SQL cursor that joins two DB2 for i tables — `AIRPLANE` and `WORKORDER` — filters to rows where the work-order status is `'PENDING'`, and writes the result to a printer file (`PYXISAIR2`) one detail line at a time. Page headers and totals are managed via an overflow subroutine and a printer-file overflow indicator.

## Concepts demonstrated

- **Free-Format RPG IV** (`**FREE`)
- **Embedded SQL** — `DECLARE CURSOR`, `OPEN`, `FETCH … INTO`, `CLOSE`
- **Two-table SQL join** with a filter condition
- **Printer file output** with overflow indicator (`OflInd`) and header/total subroutines
- **Host variables** for moving SQL result columns into RPG fields

## Screenshots

| Description | Image |
|-------------|-------|
| Printed report — page 1 | [01-spooled-file-output-page1.png](./screenshots/01-spooled-file-output-page1.png) |
| Printed report — page 2 (right side) | [02-spooled-file-output-page2.png](./screenshots/02-spooled-file-output-page2.png) |
| RPG source code | [03-rpg-source-code.png](./screenshots/03-rpg-source-code.png) |

## Files

- Original lab document: [`Lab10_screenshots_ayech.docx`](./Lab10_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
