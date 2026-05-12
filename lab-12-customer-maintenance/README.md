# Customer File Maintenance

An interactive **5250 maintenance program** for **CloudServices24x7, Inc.** that lets a user add, change, or delete customers in the `CUSTFILE` master file.

## What the program does

The program drives two display-file formats:

1. **Action screen** — prompts for a customer number and an action code: `A` (Add), `C` (Change), or `D` (Delete).
2. **Detail screen** — displays the customer record (name, address, phone, last-order date, balance owed).

Based on the action code, the program routes to one of three subroutines:

- **AddRecord** — auto-generates the next customer number (current max + 1) via `SETLL *HIVAL` / `READPE`, clears all fields, prompts for new values, and writes the record.
- **ChangeRecord** — `CHAIN`s to the existing record, lets the user edit fields, and updates the record. Reports an error if the customer is not found.
- **DeleteRecord** — `CHAIN`s to the record and deletes it, but only if `BALDUE = 0`. If the customer still owes a balance, the program refuses the delete with an error message.

Function keys F3 (Exit) and F12 (Cancel) are handled via an **indicator data structure** so the program can detect them without legacy numbered indicators.

## Concepts demonstrated

- **Interactive RPG** with `Exfmt` against a display file (DSPF)
- **Externally-described disk file** (`Usage(*Update:*Delete:*Output)`, `Keyed`, `Usropn`)
- **Indicator data structure** for clean function-key handling
- **File operations** — `CHAIN`, `READPE`, `SETLL`, `WRITE`, `UPDATE`, `DELETE`
- **Subroutines** (`BegSr`/`EndSr`) for separation of concerns
- **Business rules** — auto-numbering, refusing to delete a customer with a balance, friendly error messages

## Screenshots

| Description | Image |
|-------------|-------|
| Customer record displayed (Change view) | [01-customer-record-display.png](./screenshots/01-customer-record-display.png) |
| Action selection screen | [02-action-selection-screen.png](./screenshots/02-action-selection-screen.png) |
| Adding a new customer | [03-add-new-customer.png](./screenshots/03-add-new-customer.png) |
| Source — main routine and action dispatch | [04-rpg-source-main.png](./screenshots/04-rpg-source-main.png) |
| Source — Add / Change / Delete subroutines | [05-rpg-source-subroutines.png](./screenshots/05-rpg-source-subroutines.png) |

## Files

- Original lab document: [`Lab12_screenshots_ayech.docx`](./Lab12_screenshots_ayech.docx)
- Screenshots: [`screenshots/`](./screenshots/)
