# Student Grade Report

A printed grade report for **Wibaux University** that, for each student, prints their ID, formatted name, five exam scores, computed average, and a letter grade. The bottom of the report prints class-wide totals and per-exam averages.

## What the program does

The program declares an SQL cursor over the `WUEXAM` table (sorted by last name, first name), fetches each student row, and:

1. Builds a properly-formatted `"Last, First"` name string with `%Trim`.
2. Computes the student's exam average.
3. Looks up the matching letter grade from an 8-element `GradeArr` array using cutoff thresholds (`A`, `B+`, `B`, `C+`, `C`, `D+`, `D`, `F`).
4. Accumulates per-exam totals and a student count.
5. Writes a detail line to the printer file.

After the loop, the program divides each running total by the student count to produce per-exam class averages and an overall class average, and writes the summary line.

## Concepts demonstrated

- **Free-Format RPG IV** with embedded SQL
- **Runtime arrays** for letter-grade lookup
- **String handling** with `%Trim` for name formatting
- **Accumulators** for per-column class totals and averages
- **Printer file overflow** with header/total subroutines

## Screenshots

| Description | Image |
|-------------|-------|
| Final grade report output | [01-grade-report-output.png](./screenshots/01-grade-report-output.png) |
| Source — declarations and grade array | [02-rpg-source-declarations.png](./screenshots/02-rpg-source-declarations.png) |
| Source — main logic / grade assignment | [03-rpg-source-main-logic.png](./screenshots/03-rpg-source-main-logic.png) |
| Source — overflow subroutine | [04-rpg-source-overflow.png](./screenshots/04-rpg-source-overflow.png) |

## Files

- Original lab document: [`Lab011_screenshots_ayech.docx`](./Lab011_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
