# IBM i RPG IV Portfolio

A collection of business applications written in **Free-Format RPG IV** for the **IBM i** platform ( AS/400 / iSeries). These projects were developed as part of my coursework and exercise the full stack of skills used in real-world IBM i shops: embedded SQL, interactive 5250 display files, printer reports, modular service programs, file maintenance, and error handling.

**Author:** Anuar Vazquez
**Contact:** anuarayech@gmail.com

---

## About this portfolio

Each project lives in its own folder and includes:

- The original Word document with annotated screenshots
- Extracted PNG screenshots showing source code and program output
- A `README.md` describing what the program does and which RPG/IBM i concepts it demonstrates

The programs were written using **RPG IV in fully free-format syntax** — the modern dialect used in current IBM i development — and tested against DB2 for i tables on a live IBM i system.

---

## Projects

| # | Project | Summary | Key Concepts |
|---|---------|---------|--------------|
| 1 | [Airplane Work Orders Report](./lab-10-airplane-workorders/) | Lists all airplanes with pending maintenance work orders for Pyxis Global Airline | Embedded SQL cursor, JOIN across two tables, printer file with page overflow |
| 2 | [Student Grade Report](./lab-11-student-grades/) | Generates a grade report for Wibaux University including per-student averages, letter grades, and class statistics | SQL cursor, runtime arrays, letter-grade assignment, class totals & averages |
| 3 | [Customer File Maintenance](./lab-12-customer-maintenance/) | Interactive Add / Change / Delete program over a CloudServices24x7 customer master file | Display file (DSPF), indicator data structure, CHAIN/READPE/UPDATE/DELETE, business rule validation |
| 4 | [Customer Call Report (Modular)](./lab-13-call-report-service-programs/) | Formatted call-log report that calls three external service programs for name casing, time conversion, and day-of-week lookup | External procedure prototypes (`Extpgm`), modular programming, reusable service programs |
| 5 | [Multi-Currency Inventory Valuation](./lab-14-inventory-multi-currency/) | Inventory valuation report converting USD costs to Deutsche Mark and Euro using a runtime exchange-rate table | Service program with `%Lookup` array, per-currency totals, summary page |
| 6 | [Flight Scheduling Report](./lab-15-flight-scheduling-report/) | Interactive date-range entry that submits a printed flight schedule with status totals | Display file + printer file in one program, SQL parameterized by user input, service program callout |
| 7 | [Inventory Report with Error Handling](./lab-16-inventory-with-error-handling/) | The multi-currency report (Lab 14) hardened with file information data structures, structured error handling, and a program-status subroutine | `INFDS`, `Monitor`/`On-Error`, `*PSSR` |
| 8 | [Aircraft Maintenance Log System](./final-project-maintenance-log/) | Final project — a two-program subsystem combining an interactive maintenance-log inquiry screen with a complete printed log report | Full inquiry + reporting workflow, externally-described files, error handling, end-to-end design |

---

## RPG / IBM i concepts demonstrated across the portfolio

- **Free-Format RPG IV (`**FREE`)** — modern syntax used throughout
- **Embedded SQL** with cursors, parameterized queries, and joins across DB2 for i tables
- **Display files (DSPF)** for interactive 5250 screens, including subfiles, indicator data structures, and function-key handling
- **Printer files (PRTF)** with page overflow, headers/footers, and multi-page summary output
- **Externally-described files** keeping data structures synchronized with database definitions
- **Service programs / external procedures** — modular design with `dcl-pr`/`Extpgm` and `CallP`
- **Runtime arrays** with `%Lookup`, `Dim`, and parallel arrays for lookup tables
- **Built-in functions** — `%Trim`, `%Char`, `%Date`, `%Diff`, `%Rem`, `%SubDT`, `%Found`, `%EOF`
- **Error handling** — `Monitor`/`On-Error`, `INFDS` file information data structure, `*PSSR` program-status subroutine
- **File operations** — `CHAIN`, `READ`, `READPE`, `SETLL`, `UPDATE`, `WRITE`, `DELETE`

---

## How to read each project

Open the project's folder and start with its `README.md`. The README explains what the program does, the business problem it solves, and which RPG concepts it demonstrates, with inline links to the relevant screenshots. The original `.docx` is kept as the source of truth, and PNGs of every screen and source listing are in `screenshots/`.

---

*Built with attention to clean structure, readable source code, and the conventions used in production IBM i shops. Feedback and opportunities welcome — anuarayech@gmail.com.*
