# Flight Scheduling Report

An interactive program for **Pyxis Global Airlines** that prompts a user for a start and end date and produces a printed flight-schedule report covering every flight in that window, including totals by flight status.

## What the program does

The program is unusual in that it combines **interactive 5250 input** with **batch-style report output** in a single piece of code:

1. The display file `FLTSCH` is shown, prompting the user for a starting and ending date.
2. The dates are passed as host variables into an embedded SQL cursor that selects every flight row from the flight table where the departure date falls in the chosen range.
3. For each flight, the program calls the `DAYOFWK` service program to print the departure and arrival days of the week alongside their dates.
4. A `Select` block counts each flight by status (`OT` = on time, `CAN` = cancelled, etc.) and accumulates running totals.
5. At end-of-data the report writes a totals line and a confirmation screen ("Flight Report has been submitted") is shown back to the user.

## Concepts demonstrated

- **Hybrid interactive + report program** — one RPG module driving both DSPF and PRTF
- **SQL parameterized by user input** — date range from the screen is bound into the cursor
- **Service-program callout** (`DAYOFWK`) for day-name formatting
- **Status counting** with `Select`/`When` and per-status accumulators
- **Field-level keyword handling** in DDS — `DSPATR`, `COLOR`, edit codes for date formatting
- **Indicator data structure** for function-key detection

## Screenshots

| Description | Image |
|-------------|-------|
| Date-range prompt screen | [01-date-range-prompt.png](./screenshots/01-date-range-prompt.png) |
| "Report has been submitted" confirmation | [02-report-submitted-confirmation.png](./screenshots/02-report-submitted-confirmation.png) |
| Printed flight report | [03-flight-report-output.png](./screenshots/03-flight-report-output.png) |
| Flight report — totals line | [04-flight-report-totals.png](./screenshots/04-flight-report-totals.png) |
| Source — declarations | [05-rpg-declarations.png](./screenshots/05-rpg-declarations.png) |
| Source — SQL fetch loop | [06-rpg-sql-fetch-loop.png](./screenshots/06-rpg-sql-fetch-loop.png) |
| Source — totals and detail write | [07-rpg-totals-detail.png](./screenshots/07-rpg-totals-detail.png) |
| Source — additional logic | [08-rpg-additional.png](./screenshots/08-rpg-additional.png) |
| DDS display-file layout (SDA view) | [09-dds-display-file-layout.png](./screenshots/09-dds-display-file-layout.png) |

## Files

- Original lab document: [`Lab15_screenshots_ayech.docx`](./Lab15_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
