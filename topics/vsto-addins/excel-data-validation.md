---
title: Excel data validation by COM
description: Read when code adds Excel data validation (drop-downs, custom formulas), duplicate marks or a fill by cell value by COM - list separator, 255-char limit, booleans, case, list from a table column, crash.
---

# Excel data validation by COM

```csharp
var sep = (string)excel.International[Excel.XlApplicationInternational.xlListSeparator];
var items = string.Join(sep, new[] { "In", "Out", "Bus" });
if (items.Length <= 255)
{
    range.Validation.Delete();
    range.Validation.Add(Excel.XlDVType.xlValidateList, Excel.XlDVAlertStyle.xlValidAlertStop,
        Excel.XlFormatConditionOperator.xlBetween, items);
    // Suggestion only (other values allowed, no message): range.Validation.ShowError = false;
}
```

## Gotchas

- **`Formula1` is read in the user's local format.** A typed list needs Excel's list separator (`International[xlListSeparator]`, `;` with German region settings): `a,b,c` there is *one* item `a,b,c`. Custom formulas too: `=AND(ISLOGICAL(A1);TRUE)` worked, the same with `,` threw `0x800A03EC`; function names follow the UI language (English UI: `ISLOGICAL` ok, `ISTLOG` refused). Locale-proof custom formula: write it with `Range.Formula` into a spare cell and read `FormulaLocal` _(unverified)_.
- **A typed list over 255 characters (items plus separators) is accepted by `Validation.Add` and kept in memory, but the saved file no longer opens**: `Workbooks.Open` fails with `Unable to get the Open property of the Workbooks class`, also with `CorruptLoad`. 255 reopened fine. Check the length before `Add`; longer lists need a cell range as source (`=Lists!$A$1:$A$300`).
- The saved file stores a typed list with `,` whatever the region: `Add(..., "TRUE;FALSE")` with `;` region settings wrote `<formula1>"TRUE,FALSE"</formula1>` into the sheet XML. So a workbook or template made in one region keeps its items in another _(opening in a `,` region: unverified)_.
- An item cannot contain the list separator. Kept literally: spaces inside, `"` (item `"q"` accepts `"q"`, not `q`), `,` when the separator is `;`. An item with leading/trailing spaces (` a `) accepted neither `a` nor ` a `: leave such lists without validation.
- Case: a typed list matches case-sensitive (list `Abc` rejects `abc` and `ABC`); a list from a cell range ignores case (range `USD` accepts `usd` and `Usd`).
- The cell value is parsed before the check, like a typed entry: list `1;2;3` in a General cell holds `2` as a number, in a `@` cell as text; both pass.
- Booleans: list `TRUE;FALSE` in a General cell: typed `TRUE`/`true` -> `bool`, passes; in a `@` cell `TRUE` stays text and passes, `true` fails. `WAHR` is text in an English-UI Excel and fails. List from a range of two `bool` cells (`=Lists!$A$1:$A$2`): typed `TRUE` passes as `bool`; the drop-down shows the UI language's words. Custom `=ISLOGICAL(<cell>)` passes only `bool` (no drop-down). Same in every UI language, with drop-down: `@` cells + list `TRUE;FALSE` (text; Visio turns it into a real Boolean on link: [visio-data-linking](visio-data-linking.md)).
- Any number: `xlValidateDecimal`, `xlBetween`, `"-1E+307"`, `"1E+307"` (no decimal sign: works in every region). Rejects text.
- Any date: `xlValidateDate`, `xlGreaterEqual`, `"1"` (1900-01-01; `Formula1` reads back as a local date). `"0"` throws `0x800A03EC`. Rejects text, negative numbers and a time alone (`0.5`); a date with time passes.
- `Validation.Value` (read-only, `bool`) tells whether the cell's current value passes; handy in tests.
- Alert style `xlValidAlertWarning`/`Information` still show a message on a wrong value; `ShowError = false` shows none.
- Validation does not stop paste; a value set by code is not checked.

## List from a table column or a hidden sheet

```csharp
// "=Table1[Name]" as Formula1 throws 0x800A03EC: go through a defined name, given as RefersToR1C1 (see below).
workbook.Names.Add("MyList", RefersToR1C1: "=Table1[Name]");
range.Validation.Add(Excel.XlDVType.xlValidateList, Excel.XlDVAlertStyle.xlValidAlertStop,
    Excel.XlFormatConditionOperator.xlBetween, "=MyList");
```

- **`Names.Add(name, "=Table1[Name]")` (as `RefersTo`) throws `0x800A03EC` "There's a problem with this formula" while the table's sheet is the active sheet** (with another sheet active it works, so it fails only sometimes). Also refused then: `=Table1[[#Data],[Name]]`, `='Book.xlsx'!Table1[Name]`, setting `Name.RefersTo` afterwards. The same text as `RefersToR1C1` works with any sheet active; `RefersTo` then reads `=Table1[Name]`, grows with the table and works as list source.
- The name grows with the table (`ListRows.Add()`, a value written right below it) and follows a table rename (`RefersTo` becomes `=Renamed[Name]`).
- `=INDIRECT("Table1[Name]")` is accepted too, but after a table rename the list silently rejects every value.
- A source range on a hidden or very hidden sheet (`Visible = xlSheetVeryHidden`, not offered by Unhide) works: lists can be kept out of the user's sight.
- A list of only some rows of a table (e.g. the values of one key) needs `FILTER` (Excel 2021 / Microsoft 365). Excel 2019 lacks it, also as Click-to-Run with current builds: `Range.Formula = "=FILTER(...)"` (and `SORT`) throws `0x800A03EC` instead of giving `#NAME?`; `TEXTJOIN` works. Without it: copy each list into its own range and point the validation there.

## Mark duplicates

```csharp
// Replace an older rule first: a second run would add a second one.
for (var i = range.FormatConditions.Count; i >= 1; i--)
{
    dynamic old = range.FormatConditions.Item(i);
    if ((int)old.Type == (int)Excel.XlFormatConditionType.xlUniqueValues)   // unique or duplicate rule
        old.Delete();
}
var rule = (Excel.UniqueValues)range.FormatConditions.AddUniqueValues();
rule.DupeUnique = Excel.XlDupeUnique.xlDuplicate;
rule.Interior.Color = 0xCEC7FF;   // BGR: Excel's preset light red fill
rule.Font.Color = 0x06009C;       // dark red text
```

- Excel's built-in rule needs no formula, so no relative reference to get right by COM (a `COUNTIF` rule's relative references are read from the active cell _(unverified)_). On a table column it grows with the table. It ignores case (`x` and `X` are marked).
- **Reading `DupeUnique` of an existing rule crashed Excel** (`0xc0000005` in `EXCEL.EXE`), with a typed cast to `UniqueValues` and late bound alike, in the second run over a table column that also had data validation; the same calls alone in PowerShell worked. Tell the rule by `Type` only.
- A typed cast of any `FormatConditions.Item(i)` to `UniqueValues` succeeds: not a type test.
- Cost: 10,000-row table, rule on the key column: 100 single-cell writes by COM 5.7-5.9 s, without the rule 0.3-0.4 s (about 55 ms more per write, i.e. per typed entry); one array write of 10,000 values 0.12 s.

## Fill a cell by its value

```csharp
// One rule per value: a color column shows its color, live while the user types, without code running.
body.FormatConditions.Delete();   // only if every rule of the column is yours
var rule = (Excel.FormatCondition)body.FormatConditions.Add(Excel.XlFormatConditionType.xlCellValue,
    Excel.XlFormatConditionOperator.xlEqual, "=\"Blue\"");
rule.Interior.Color = 0xC06515;   // BGR: red + green * 256 + blue * 65536
rule.Font.Color = 0xFFFFFF;
```

- `xlCellValue` + `xlEqual` compares the cell itself: no relative reference to get right (an `xlExpression` formula's relative references are read from the active cell _(unverified)_). A string constant has no separator or function name, so it works in every region and UI language.
- Ignores case (`blue` gets the rule of `"Blue"`), not outer spaces. On a table column the rules grow with the table (a value written right below it got them).
- Tests read the shown color by `Range.DisplayFormat.Interior.Color`; `Interior.Color` gives the cell's own fill, not the rule's.
- A value without a rule (a new `#RRGGBB`) shows nothing until code adds its rule. Rejected: a `SheetChange` handler that sets `Interior` (code writing to a sheet clears Excel's Undo stack _(unverified)_; nothing shows without the add-in).

Verified with Excel 2019 C2R x64 (version 16.0, UI language 1033, German region settings), by COM from PowerShell (2026-10; list sources, range case, `FILTER`, table names by `RefersToR1C1` and fill by value: build 16.0.20625, 2026-12), values set with `Range.FormulaLocal` like a typed entry; number and date rules by C# (embedded PIA, thread culture `de-DE` and `en-US`), values set with `Value2`. _Unverified:_ a pick from the drop-down stores the same as typing; a German-UI Excel (`WAHR`, local function names).
