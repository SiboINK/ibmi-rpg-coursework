# Final Project — Aircraft Maintenance Log System

The capstone project for the course: a two-program **maintenance log subsystem** that combines an **interactive inquiry screen** for looking up individual maintenance logs with a **printed report** that lists every log in the database, grouped totals included.

## What the program does

The subsystem is built around the `MAINTLOG` master file in the `FLIGHT2022` library and consists of two cooperating programs.

### 1. Interactive Inquiry (`MAINTSRCH` display + RPG driver)

- Prompts the user for a **log number** on the `MAINTSRCH` screen.
- Uses `CHAIN` against the keyed `MAINTLOG` file to look up that record.
- If found, the program populates the `MAINTDTL` (detail) screen with: log number, plane number, task ID, start date, end date, status (Open / Closed), and maintenance cost — and presents it to the user.
- If not found, an error message in red — `"Log number not found. Please try again."` — appears at the bottom of the search screen so the user can re-enter.
- F3 = Exit and F12 = Back are handled via an indicator data structure.

### 2. Maintenance Log Report

- Reads every record in `MAINTLOG` from start to end.
- Writes a printer detail line for each log with all fields edited for readability (dates in `*USA` format, currency edited with floating dollar).
- Maintains a running record counter and writes a `Total Records: nnnn` line at the end.
- Uses an externally-described printer file (`MAINTPF`) so that field definitions stay in sync with the database.

## Concepts demonstrated

The final project rolls together skills from every earlier lab into one coherent application:

- **Multi-program subsystem design** — separate inquiry and reporting programs sharing the same master file
- **Externally-described files** for disk, workstation, and printer (`Disk(*Ext)`, `Workstn`, `Printer`)
- **Keyed `CHAIN` access** with `%Found` handling and user-facing error messaging
- **Multiple display-file formats** (search vs. detail) driven from one RPG loop
- **Indicator data structure** for function-key handling
- **Editing and formatting** for production-style report output

## Screenshots

| Description | Image |
|-------------|-------|
| Inquiry — search screen with "not found" error | [01-search-with-error.png](./screenshots/01-search-with-error.png) |
| Inquiry — RPG source code | [02-inquiry-rpg-source.png](./screenshots/02-inquiry-rpg-source.png) |
| Inquiry — blank search prompt | [03-search-prompt.png](./screenshots/03-search-prompt.png) |
| DDS layout for the display file | [04-dds-display-file.png](./screenshots/04-dds-display-file.png) |
| Detail screen for a found log | [05-log-detail-screen.png](./screenshots/05-log-detail-screen.png) |
| Report program — RPG source code | [06-report-rpg-source.png](./screenshots/06-report-rpg-source.png) |
| Printed maintenance report | [07-printed-maintenance-report.png](./screenshots/07-printed-maintenance-report.png) |

## Files

- Original final-project document: [`finalProject_screenshots_ayech.docx`](./finalProject_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
