# GTC Customer Call Report — Modular Design with Service Programs

A printed customer-call report for **Greater Telecom Company (GTC)**, formatted using three external **service programs** for time conversion, day-of-week lookup, and name proper-casing.

## What the program does

The driver program `GTCLSPC` reads every call record from the `GTCLSP` file and, for each call, calls three helper programs and writes a detail line to the printer:

| Helper | Purpose | Inputs → Outputs |
|--------|---------|------------------|
| `GTCTIM` | Convert military time to a standard 12-hour string | `Time → "h:mm a.m./p.m."` |
| `GTCDOW` | Return the day-of-week name from a date | `Date → "Monday" … "Sunday"` |
| `GTCNAM` | Convert a raw name to proper case | `("ANUAR", "AYECH") → ("Anuar", "Ayech")` |

`GTCTIM` works by extracting hours and minutes with `%SubDT`, branching on the 24-hour clock value, and building a formatted string. `GTCDOW` calculates `%diff` between the input date and a known Saturday baseline, then uses `%rem … : 7` to derive the weekday index. Each helper is its own compiled program with a prototype (`dcl-pr … ExtPgm('…')`) declared in the caller.

This was an explicit lesson in **modular programming**: each piece of logic that might be reused elsewhere (time formatting, weekday calculation, name casing) lives in a small, single-purpose program rather than being inlined into every report.

## Concepts demonstrated

- **External procedure calls** with `dcl-pr ExtPgm(…)` and `CallP`
- **Modular / service-program design** — small, single-purpose programs called by a driver
- **Date and time arithmetic** with `%SubDT`, `%Diff`, `%Rem`
- **String formatting** with `%TrimR`, `%Char`
- **Printer file output** with overflow handling and a totals line

## Screenshots

| Description | Image |
|-------------|-------|
| Printed call report | [01-printed-call-report.png](./screenshots/01-printed-call-report.png) |
| Driver — declarations and prototypes | [02-rpg-main-program.png](./screenshots/02-rpg-main-program.png) |
| Driver — main read loop and call-outs | [03-rpg-main-loop.png](./screenshots/03-rpg-main-loop.png) |
| `GTCTIM` service program (time converter) | [04-gtctim-time-converter.png](./screenshots/04-gtctim-time-converter.png) |
| `GTCDOW` service program (day-of-week) | [05-gtcdow-day-of-week.png](./screenshots/05-gtcdow-day-of-week.png) |

## Files

- Original lab document: [`Lab13_screenshots_ayech.docx`](./Lab13_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
