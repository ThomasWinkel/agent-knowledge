---
title: Excel table formulas by COM
description: "Read when writing Excel table formulas by COM for Excel without dynamic arrays: MMULT without CSE, separators, column overwrite, escapes, SUMIFS on text keys, lists without FILTER, row height, pivots."
---

# Excel table formulas by COM

Formulas that must run on Excel without dynamic arrays (Excel 2019 and older): matrix math per table row, helper rows, what a calculated column does when written by code. Writing values into tables: [excel-write-table](excel-write-table.md).

## Excel without dynamic arrays

- Test: `Range.Formula2` refused (`0x800A03EC`), `=SEQUENCE(3)` gives `#NAME?`.
- Matrix math works in a table calculated column **without CSE**, written by `Range.Formula` (one formula for the column, results equal the CSE entry):

```text
=SUMPRODUCT((MMULT(((MMULT((MyTable[@[Opt1]:[Opt30]]="x")*1,MyMatrixA)+MyEmptyA)>0)*1,MyMatrixB)>0)*MyValues)
```

  - The row slice `MyTable[@[First]:[Last]]` is a 1xN array; comparisons, `*1`, `ABS(...)` and `MMULT` inside `SUMPRODUCT` are evaluated as arrays.
  - `MyMatrixA` etc. are defined names over plain ranges on a helper sheet. Keep them row-oriented (1xN rows times NxM matrices), so no `TRANSPOSE` is needed.
- A helper row needs no multi-cell CSE either: one plain formula per cell, e.g. `=--(MMULT(MyRow,INDEX(MyMatrix,0,7))>0)` (1xN times column 7). Inside `MMULT`, pass ranges or names, not `range*1`: an operator on a range in a plain single-cell formula is implicit intersection.
- Speed (Excel 2019 build 16.0.20625, German region): 41 table rows, each with 3 formulas doing 1x30·30x600 and 1x600·600x300, plus a 10,000-row table looking up the result row: about 200 ms per recalculation after any input change. With one boolean column per result instead of matrices (`=OR(AND(...))`, 300 columns): about 70 ms, but it needs 300 columns in the table and writing them took 6.8 s by COM.

## Gotchas

- `Range.FormulaArray` set from PowerShell (late-bound) with German region settings parses with the region's list separator: `=MMULT(A1:C1,A3:C5)` throws "Unable to set the FormulaArray property of the Range class", `=MMULT(A1:C1;A3:C5)` is accepted and stored as `,`. Formulas without a comma work. Setting the thread culture to `en-US` did not help. `Range.Formula` takes `,` as usual. Early-bound C# not checked for `FormulaArray`; `Range.Formula` (also an `object[,]` of formulas) took English from C#.
- `Workbook.Names.Add(Name, RefersTo)` parses `RefersTo` in the region's language, also early-bound from C# (PIA) and late-bound from PowerShell: with German region settings `=INDEX(T[V],MATCH("x",T[K],0))` throws `0x800A03EC` ("There's a problem with this formula"), the `;` form is accepted. A formula without a list separator (`=T[V]`, `='My Sheet'!$B$1:$D$1`) works either way. The property `Name.RefersTo` is English: add the name with a placeholder, then set it:

```csharp
var name = workbook.Names.Add(Name: "MyName", RefersTo: "=0", Visible: false);
name.RefersTo = "=INDEX(MyTable[[Value]],MATCH(\"Key\",MyTable[[Field]],0))"; // English, "," between arguments
```

- Calculated column: a formula written by COM into **one cell** replaces the formula of the whole column while `Application.AutoCorrect.AutoFillFormulasInLists` is true (the default). With it false the cell stays an exception, flagged by `Errors.Item(9).Value` (`xlInconsistentListFormula`) true. Writing the column formula back into that cell clears the flag.
- `AutoFillFormulasInLists` is a persisted user setting: it stays changed in later sessions. Turn it off only inside `try` and restore the old value in `finally` (a crashed script left it false).
- Better than an exception cell: write the whole column in one call as an `object[,]` of formulas. With one shared formula in all rows but the last, Excel made the column calculated with the shared formula (a new row got it) and did not flag the differing cell (`Errors.Item(9)` false).
- A formula cell among value cells in a plain table column (not calculated): no flag.
- Structured references to odd column names: put `'` before `[`, `]`, `#`, `'` and `@` (`[@['#All]]`, `[@[A'@B]]`, `[@[x'[1']]]`). Spaces, `,`, `:`, `%`, umlauts and a leading space work inside `[@[...]]` as they are. An unescaped `@` is refused.
- `MATCH`, `COUNTIFS` (and the other `*IFS`) give `#VALUE!` for a lookup text longer than 255 characters (255 found, 256 not); in a `SUMIFS(...,Shown,TRUE)` such a row silently counts nowhere. They also read `* ? ~` in the lookup text as patterns (escape with `~`). Comparing by `=` has neither limit, no CSE needed: `=MATCH(TRUE,INDEX(MyKeys=[@[Key]],0),0)` (also over a row-shaped name). It compares every key, so use it only where a key can be that long or hold `* ? ~`.
- **`SUMIFS`/`COUNTIFS` match number-like texts by value, even when both sides are text cells (`@`)**: criterion `123` also counts `00123`, ` 123`, `123 `, `+123`; `1000` counts `1E3`; with German region settings also `123,0`, `1.000`, `1` = `100%`, `1/2` = `01.02.2026`. The text `<5`, `>`, `=` or `TRUE` as criterion does not match its own cell, `=x` matches `x`, `<>x` everything else. So never sum by a text key (article number, ID) this way. `MATCH(...,0)` keeps number-like texts apart (patterns and the 255 limit stay). Exact, case ignored:
  - `=SUMPRODUCT((Data[[Key]]=[@[Key]])*(Data[[On]]=TRUE),Data[[Value]])`: simple, but slow: 500 keys x 10,000 rows x 9 columns about 1.5 s per recalculation (16 threads).
  - Helper sheet with a numeric key index per data row, `=SUMIFS(MyValues,MyKeyIndex,MATCH(TRUE,INDEX(MyKeys=[@[Key]],0),0),MyOn,1)`: same size about 0.24 s.
- List the rows of a table that meet a condition without `FILTER` and without CSE, in the n-th cell of a plain block (empty beyond the last hit): `=IFERROR(INDEX(T[[Key]],AGGREGATE(15,6,(ROW(T[[Key]])-ROW(T[[#Headers],[Key]]))/(LEFT(T[[Key]],2)="A:"),ROWS(A$1:A1))),"")`.
- A row never grows to a formula's result: a wrapped (`WrapText`) formula cell keeps the row at one line when its result gets longer or gains line breaks (after `Calculate`, after a source change, in a visible or hidden instance, also after save and reopen). A value written into a wrapped cell (typed or by COM, also an array into a table column) does fit the row; `Rows.AutoFit()` fits a formula row once (not merged cells: they never fit). So a live list of multi-line texts by formula (e.g. the `AGGREGATE` list above) cuts them; show such texts where the values are written, with `WrapText` and `VerticalAlignment = xlTop` on the column, and link there.
- Conditional format by formula over a table's body (`=$C2=(1=0)`, first body cell selected when adding it): `ListColumns.Add`, `DataBodyRange.Delete`, `Resize` and `ListRows.Add` carry it to every new row and column, also in a workbook made from a template. Set on whole columns it works too, but the range splits. `(1=0)` instead of `FALSE` avoids a translated word in the formula.
- A pivot on a table does not follow formula results in that table: after an input change it shows the old values until `Workbook.RefreshAll()` (10,000 rows: 20 ms). `SUMIFS` over the same table follows at once.
- A workbook made from a template (`Workbooks.Add(path)`) keeps defined names (also hidden ones), data validation by a defined name, calculated columns (a new row is filled), CSE arrays and very hidden sheets. `Workbooks.Add(path)` throws "Unable to get the Add property of the Workbooks class" while that template file is open in the same instance.
- Formulas on a very hidden sheet (`Visible = 2`) and names with `Visible = false` keep working, also as a validation list source.

Verified with Excel 2019 build 16.0.20625 (no dynamic arrays), German region settings, own hidden instance from PowerShell 5.1 (2026-12).
