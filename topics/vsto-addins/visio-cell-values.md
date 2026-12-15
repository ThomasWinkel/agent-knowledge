---
title: Typed values in Visio ShapeSheet cells
description: Read when Visio code writes or reads text, numbers, booleans or dates in ShapeSheet cells (empty cells, errors, new rows, master instances, lists (show the item of a stored key), typed units, GUARD, read-only files, TextBkgnd).
---

# Typed values in Visio ShapeSheet cells

Write a literal with `FormulaU`, read the evaluated value with `Result*`. Measured with Visio Pro 2019 C2R x64, COM from PowerShell, save as `.vsdx` and reopen. Region effects (`ResultStr`, lists): [visio-region-settings](visio-region-settings.md). Long text: [visio-cell-string-length](visio-cell-string-length.md).

| Type | Write `FormulaU` | Read | After save + reopen |
|---|---|---|---|
| Text | `"` + text with `"` doubled + `"` | `ResultStr(visNoCast)` | same, except CR LF -> LF |
| Number | `v.ToString("R", CultureInfo.InvariantCulture)` | `Result(visNumber)` | same double |
| Bool | `TRUE` / `FALSE` | `Result(visNumber)`: 1 / 0 | same |
| Date | `DATETIME(<OADate>)` | `DateTime.FromOADate(Result(visDate))` | whole seconds |

- Text: tab, LF, `"`, umlauts, euro sign, emoji (surrogate pair) come back unchanged. CR LF comes back as LF after save; normalize to `\n` before writing.
- Text without quotes is a formula: `007` gives the number 7. Always quote text.
- `""` gives an empty string (not the same as a missing row).
- Number: the `FormulaU` getter shows ~14 significant digits (`0.33333333333333`), but the value keeps the full double, also after save.
- Number: exponents work as `"R"` writes them (`1E+300`, `1.5E-05`, `double.MaxValue`; the getter shows `1e300`). Denormal doubles (`double.Epsilon` = `4.94065645841247E-324`) fail: COM exception `#VALUE!`. NaN/infinity have no formula: check before writing.
- Bool: comparisons give the same 1 / 0 (`1>0` -> 1). `ResultStr` gives `TRUE` / `FALSE`. `FormulaForceU = "True"` is stored as `TRUE`.
- Bool kept as text: `"TRUE"` (`Units` 231) still acts as true in `IF(...)` and `NOT(...)`, a Boolean Shape Data field (`Type` 3) on it by `SETATREF` shows it checked, and a write into that field replaces the text by the Boolean `FALSE`. So text is harmless, but code that copies a value as a constant must not quote a Boolean: write `ResultStrU(visNoCast)` unquoted when `Units != 231` and it is `TRUE`/`FALSE` (a `SETATREF` to a Boolean has `Units` 32). Code that tells constants from formulas must count `TRUE`/`FALSE` as constants: a Boolean field writes them through `SETATREF`. Measured Visio 2019 build 20527.
- Date: Visio counts days since 1899-12-30, as OLE dates. `DATETIME("2026-10-18 13:45:30")` also works. `Result(visDate)` keeps milliseconds in memory; after save the date is rounded to whole seconds (the formula keeps only that). `ResultStr` formats it by region (`18.10.2026 13:45:30` in de-DE). `DATETIME` takes one argument: `DATETIME(2026,10,1)` gives no error and means `DATETIME(2026)` = 1905-07-18; use `DATE(2026,10,1)+TIME(13,30,0)`.

## Empty cells, types and errors on read

`Result*` never says "empty" or "wrong type": check first.

| Check | How | Seen |
|---|---|---|
| Empty | `FormulaU.Length == 0` | empty formula: `Result` 0, `ResultStr` `0,0000`, `Units` 32 |
| Error | `Cell.Error != 0` | `1/0` -> 39, `ResultStr` `#DIV/0!`; `NA()` -> 74, `#N/A`. `Units` is not reliable then. |
| Type | `Cell.Units` | text 231 (`visUnitsString`); number and TRUE/FALSE 32 (`visNumber`, no unit for bool); `3 mm` 70; `3 in` 65; date 40 (`visDate`) |

- Fast empty check, same result as `FormulaU.Length == 0 ? "" : ResultStr(visNoCast)`: `FormulaU` costs ~5x `ResultStr` ([measured](visio-scan-shapes.md#cost-per-cell-call)), so read `ResultStr(visNoCast)` first. An empty cell reads `0,0000` (number cell, de-DE), `""` (string cell: `Prompt`, `Label`) or `FALSE` (empty Boolean cell, seen in `Prop` columns 9-13); read `FormulaU` only if the result has no letter or is `FALSE`. Checked alike on 1,646 cells (`User` rows with numbers, units, text, Booleans, dates, errors; `Prop` rows of every type, empty and filled, all columns). Visio 2019, 2026-11.
- Without the type check: `Result(visNumber)` of the text `"5"` gives 5, of `"abc"` 0; of `3 mm` gives inches (0.118...).
- Row added by `AddNamedRow` (sections `User`, `Prop`): its value formula is `0`, not empty. Set it to `""` if a new row should read as "no value".
- `CellsU["User.X"]` of a missing row: COM exception `Unexpected end of file.` (does not name the cell). Check `CellExistsU(name, 0)` first.
- `CellExistsU("User.X.Prompt", 0)` is true when the row `User.X` exists.
- `PageSheet`: `Type` 1 (`visTypePage`), `NameU` `ThePage`, `ContainingPage` = the page. `DocumentSheet`: `Type` 6 (`visTypeDoc`), `NameU` `TheDoc`. Use the page or document name in messages.
- An invalid formula set by code (unknown function, `AlertResponse` not set, invisible instance) opened a modal Visio dialog instead of throwing: the automation call hangs. With `AlertResponse = 1` (invisible instance, events off, Visio 2019 build 20527) it throws a COM exception `Unknown function name.` instead.
- A number kept as text (e.g. a code in a `Prompt` cell) read by a formula: compare it, `User.X.Prompt>0`, gives 0 for `""`, `"0"` and an empty formula, true for `"1"`, `"2"` (also for an unquoted `1`). Arithmetic (`*1`, `+0`, `INT()`) and `IF(User.X.Prompt,...)` work for digits but give `#VALUE!` (Error 47) for `""`. `VALUE()` does not exist in the ShapeSheet (`Unknown function name.`). Measured Visio 2019 build 20527.
- Empty test for a cell that holds a number or `""` (e.g. a quantity the user may leave empty): `LEN(User.X&"")=0`; `&""` turns the number into text (`3` -> length 1, `""` -> 0). Example, a field text that hides an empty quantity: `IF(LEN(User.Qty&"")=0,"",User.Qty&" x ")&User.Name`. `LEN()` exists (also `LEN(TRIM(...))`). Visio 2019 build 20625, 2026-12.

## Fixed list chosen by the user

Measured with Visio 2019 C2R x64 build 20527, choices made in the Shape Data window by window messages ([visio-shape-data-window-test](visio-shape-data-window-test.md)).

- A choice in a fixed list (`Prop.X.Type = 1`) writes the **position**, not the text: `INDEX(n,Prop.X.Format)`. Through `Prop.X = SETATREF(User.Y.Prompt)` it lands as `User.Y.Prompt = INDEX(n,Prop.X.Format)`; same on a page sheet. One Undo step. A COM write of the text (`Prop.X.FormulaU = "\"B\""`) stores the text.
- So the value follows the list: with `Format = TheDoc!User.MyList`, reorder `A;B` -> `B;A` turns the chosen `B` into `A`; an item inserted in front shifts it; a list too short gives `""`. No error. A shape copied to another document likely picks the item at that position of the target's list (_unverified_). If the list may change, store the text yourself (replace the `INDEX` formula by the text it shows, e.g. in a `CellChanged` handler) and convert existing ones before you rewrite the list.
- Long lists are slow in the Shape Data window (build 20625, items of ~36 chars, list as a constant in `Format`): 50 / 500 / 5000 / 20000 items -> in-place combo appears after 115 / 58 / 810 / 11225 ms, choice + Enter written after 74 / 92 / 3647 / 45245 ms; the combo holds all items. `INDEX`/`LOOKUP` over 20000 items by COM: no measurable cost. Above a few hundred items use an own picker (search box) instead of a fixed list.
- The editor is a drop-down list: the user cannot type or clear the value (`WM_SETTEXT ""`, posted Del, a text not in the list: nothing written; real keyboard Del: _unverified_). To let the user go back to "nothing", give the list an empty first item: `Format = ";"&TheDoc!User.MyList`; choosing it writes `INDEX(0,...)` = `""`.
- A value that is no item (e.g. a key where the items read `key description`) shows as **empty** in the Shape Data window, and the combo opens on item 0; choosing the item already selected writes nothing (build 20625, 2026-12). To store a key and show its item: [Show the item of a stored key](#show-the-item-of-a-stored-key).
- Through a `SETATREF` chain into another shape (`Prop.X = SETATREF(User.Y)`, `User.Y = SETATREF(User.L)`, `User.L = SETATREF(Other!User.Y)`, which again ends in its own `User.L`) the choice lands at the end of the chain: `Other`'s `User.L = INDEX(2,<shape name>!Prop.X.Format)` (build 20625, 2026-12).

## Variable list chosen by the user

Measured with Visio 2019 C2R x64 build 20527 (2026-11), two shapes selected, Shape Data window by window messages.

- A choice or a typed value in a variable list (`Prop.X.Type = 4`) also writes the **position**: `INDEX(n,Prop.X.Format)`. With several shapes selected, every shape gets it; one Undo step each (Format change included).
- To store a value that is not in the list (typed, or the current value, e.g. `""` when the list has no empty item), Visio **replaces `Format` by a constant** with the value appended: `TheDoc!User.MyList` -> `"a;b;c;"` after the first choice, `"a;b;c;;BU/WH"` after typing `BU/WH`. The shape then no longer follows the document list. Choices of items already in the list keep the formula (`Format = ";"&TheDoc!User.MyList`, value `""`).
- The combo lists such a current value as an extra last item (items `a;b`, current value `x`: `a`, `b`, `x`; build 20625, 2026-12).
- The open list shows **7 rows** without scrolling (more items: a scroll bar; fewer: all), as wide as the value column (long items cut). Typing neither completes nor selects; only while the list is open does it scroll so that the first item starting with the typed text is the top row (a prefix, not a word inside an item); opening the list after typing completes the text to that item, not selected. So users find an item of a long list only by its first characters. Measured build 20625 (2026-12), item height 20 px on a 1536 x 960 screen, typed by posted `WM_CHAR`; real keys _unverified_.
- Fix in a `CellChanged` handler: replace the `INDEX` formula by its text first, then give `Format` its formula back (`FormulaU = ""` in a master instance to inherit again); same Undo step when written inside the event.
- Number-like items show with the region's decimal separator (`1.5` as `1,5` in de-DE). Typing `1,5` stores the item `1.5`; a typed value not in the list stays as typed (`3,3`).

## Show the item of a stored key

Store a short key (an article number), offer `key description` items, show the item in the field. Measured with Visio 2019 C2R x64 build 20625 (2026-12), Shape Data window by window messages, VSTO add-in loaded.

- Field = display formula, not `SETATREF`, `Type = 4`; `L` = `(";"&User.Items&";")`, items `;`-separated:
  ```
  IF(LEN(User.Key)=0,"",IFERROR(MID(L,FIND(";"&User.Key&" ",L)+1,FIND(";",L,FIND(";"&User.Key&" ",L)+1)-FIND(";"&User.Key&" ",L)-1),User.Key))
  ```
  Shows the item of the key, or the key itself if it has no item (a fixed list would show that as empty).
- Items from another sheet (a document list): write that reference into `L` and `Format` themselves, not through a helper cell like `User.Items = TheDoc!...`: in a master instance with a local key the field then keeps its old text when the list changes ([inherited chain](visio-cross-shape-references.md)).
- The combo selects the matching item and lists no extra item. A choice writes `INDEX(n,Prop.X.Format)` into the field itself: `Format` stays, nothing passes on. A typed value makes `Format` a constant with the value appended (above).
- Write-through in the field's `CellChanged` handler (not when undoing): map the chosen text to its key (typed text: the key itself), write the key cell, then `FormulaU = ""` on the field and on `Format` if not inherited (a master instance inherits the master formulas again). Done by COM in one undo scope: one Undo takes it all back.
- Keys compared ignoring case: give the first `FIND` (the key search, all three times) the arguments `,1,TRUE`: `FIND(";"&User.Key&" ",L,1,TRUE)`; without them `FIND` is case-sensitive and a key typed `ab-1` shows bare instead of the item `AB-1 ...` (measured, same build).
- Gotcha: a key with a space that is the head of another key (`A` vs `A 7`) shows the other key's item.
- Rejected: a `SETATREF` field showing the key in a variable list: each choice makes Visio append the key to `Format` (constant) and the combo shows the bare key as an extra item.

## Number-like list items and the region

Measured Visio 2019 build 20527 (2026-11), fixed (`Type 1`) and variable (`Type 4`) list behave the same, list `0.14;1.5;1,5;AWG 18;2x1.5;1.000`, regions with `,` and `.` as decimal symbol (recipe: [visio-region-settings](visio-region-settings.md)).

- The drop-down formats items that read as numbers with `.` in the region's format: with `,` decimal it shows `0,14`, `1,5`, `1,5`, `AWG 18`, `2x1.5`, `1,000` (`1.000` looks like one thousand to a German reader). With `.` decimal every item shows as stored (`1,5` stays `1,5`, not 15).
- A choice still writes the position; the result is the item text as stored, so the stored value is the same on every PC.
- Two items that look equal in the region (`1.5` and `1,5` with `,` decimal): choosing the second writes the position of the **first** (`INDEX(2,...)` = `1.5`). Keep such lists free of look-alikes: store numbers with `.` (e.g. write them with `InvariantCulture` when a dialog edits the list) and treat `1,5` and `1.5` as duplicates.
- A fixed list does not avoid this display; it only stops typed values.

## Number with unit typed by the user

Measured with Visio 2019 C2R x64 build 20527 (2026-11), region de-DE, number row (`Prop.X.Type = 2`), Shape Data window by window messages ([visio-shape-data-window-test](visio-shape-data-window-test.md)).

- Text with a unit is stored as typed: `2 m`, `150 cm`, `1500 mm`; `1,5 km` -> `1.5 km` (`Cell.Units` 71, 69, 70, 72). Convert with `Result("m")`.
- A number without unit takes the unit of the current value: `2,5` after `150 cm` -> `2.5 cm`. If the current value is `""` or has no unit, it stays unitless (`Units` 32 = `visNumber`) and unit conversions read it as inches: `2` -> `Result("m")` = 0.0508.
- Clearing the field deletes the formula: the value reads `0` (unitless), also when it was `""` before.
- The decimal separator follows the region: `2.5` and `abc` in de-DE give a dialog `Field validation error: Entry must be a number.` (OK / Cancel).
- `FORMAT(Prop.X,"0.## u")`: `2.5 m` -> `2,5 m`, unitless `2` -> `2 `, `""` -> ` `.
- Fix in a `CellChanged` handler (same Undo step): unitless number -> `<number> <default unit>`, empty formula -> `""`.
- Code per item (names in the list, codes aligned in its `Prompt`): `INDEX(LOOKUP(Prop.X,TheDoc!User.MyList),TheDoc!User.MyList.Prompt,";",Prop.X)`; `LOOKUP` ignores case (`Black` finds `black`), a value not in the list gives the value itself (4th argument of `INDEX`).

## Master instances

- `FormulaU = string.Empty` (also `FormulaForceU`) on a cell of a master instance does not empty it: it removes the local formula, the cell inherits again (`IsInherited` true, later master changes arrive). On a shape without master it empties the cell. To clear a value in an instance, write the formula `""` (two quote characters = empty text; C# `"\"\""`): the cell turns local (`IsInherited` false) with an empty result; a later `FormulaU = ""` makes it inherit again (User row Prompt cell, Visio 2019 build 20527, 2026-11-16).
- Clearing a number field (`Prop.X.Type = 2`, `Prop.X = SETATREF(User.X)`) in the Shape Data window (text deleted + Enter) on a shape **without master** removes both formulas: `Prop.X` and `User.X` have no formula (`IsInherited` true), result 0, the field shows 0, and the `SETATREF` link is gone: a number typed later lands in `Prop.X` only, `User.X` stays 0. Re-write the `SETATREF` after a clear (`CellChanged` with `IsInherited` true). On a **master instance** whose cells inherit, clearing changes nothing (field shows the master's value again). `User.X = ""` (formula two quotes) shows an empty field (`Units` 231, `ResultStr` empty); a number typed there goes through the `SETATREF` into `User.X` (Visio 2019 build 20625, 2026-12-15).
- Exception, `SETATREF`: `FormulaU = ""` on a local cell whose formula is `SETATREF(User.Y)` (same formula as the master's) makes it inherit, but Visio also passes the empty value on to the target: `User.Y` = `""` (local), its old value lost (a `Prop` field of a master instance, Visio 2019 build 20625, 2026-12-05). Read the target before and write it back, or leave such cells local.
- `Shape.DeleteRow` on a row the instance inherits removes the row from the instance for good: it stays gone when the master changes later.
- Adding a row to a section of an instance (`AddNamedRow`), or deleting a row it inherits, copies the whole section into the instance: every row there turns local (`IsInherited` false), and later master changes of any cell in that section no longer arrive. Setting one cell makes only that cell local. Deleting the added row again does not bring inheritance back (Undo does); `FormulaU = ""` on each value cell does for these cells (other columns not checked).
  - Rows that instances fill in (e.g. an ID per instance): add them to the master, empty; the instance only sets the value.
- Renaming a master row (`Cell.RowNameU = "NewName"` in the master opened by `Master.Open()`) rewrites the references to it in the master and its sub-shapes (`Sheet.5!Prop.Name` -> `Sheet.5!Prop.NewName`); instances keep their local values of that row (seen 2026-10-28, `Prop` rows, 7 instances). The instance row takes the new name too, and a local formula that names the row follows (`INDEX(1,Prop.Old.Format)` -> `INDEX(1,Prop.New.Format)`); same after save + reopen (Visio 2019 build 20527, 2026-11-13, 5 instances). So a document master's row is renamed for all instances by one `RowNameU` on the master, no per-instance step. A sync that instead deletes the old row and adds the new one loses the local values.
- Measured with `User` and `Prop` rows, master in the document stencil, master changed by `Master.Open()`/`Close()` (section copy: 2026-10, Visio 2019 C2R x64).

## Text background (`TextBkgnd`)

Value = color + 1; `0` = no background (transparent). Measured 2026-11, Visio 2019 C2R x64, PNG export:

| Formula | Result |
|---|---|
| `RGB(255,255,255)+1` | white |
| `2` | white (palette index 1 + 1) |
| `IF(<cond>,RGB(255,255,255),0)`, `IF(<cond>,RGB(254,254,254),0)`, `IF(<cond>,THEMEGUARD(RGB(255,255,255)),0)` (no `+1`) | grey (`ResultStr` `RGB(128; 128; 128)` / `RGB(127; 127; 127)`) |

- A background only for some text (e.g. a mark shown by a text field): set `TextBkgnd = RGB(255,255,255)+1` constant and let the field formula return `""` when hidden: empty text draws no box.
- The box covers the text plus `LeftMargin`/`RightMargin`, not the whole `TxtWidth`.

## Read-only documents

A document opened read-only (`Documents.OpenEx(path, visOpenRO)`, `Document.ReadOnly` = -1) accepts cell writes: `AddNamedRow` + `FormulaU` on its `DocumentSheet` work, no exception, no dialog; Undo/Redo work. Whether the change counts as unsaved depends on the document:

- **Stencil in its own window:** `Document.Saved` stays `True`. The change is not marked as unsaved, and closing loses it without a prompt.
- **Drawing** (measured with Visio 2019, build 20625): code writes set `Saved` to `False`, the same as in a drawing opened for editing and the same as a user's arrow-key nudge. This covers a `DocumentSheet` `User` row, a shape cell (`PinX`) and `Shape.Text`. So Visio treats them like the user's own edits: it asks at close, and the save goes through Save As. The prompt itself was not raised in the test.
- Check `Document.ReadOnly` yourself if a write into a stencil must fail or warn.

## GUARD

[Microsoft](https://learn.microsoft.com/en-us/office/vba/api/visio.cell.formulau) only says to use `FormulaForceU` for guarded cells. Measured:

| Call on a cell with `GUARD(...)` | Effect |
|---|---|
| `FormulaU = ...` | COM exception `Cell is guarded.`, formula unchanged |
| `ResultIU = ...` | COM exception `Cell is guarded.` |
| `FormulaForceU = ...` | written, `GUARD` is gone |
| `Shape.SetFormulas(..., visSetUniversalSyntax)` | COM exception `Cell is guarded.` |
| `Shape.SetFormulas(..., visSetUniversalSyntax + visSetBlastGuards)` | written |

- No silent failure: catch the exception (or test `GUARD` in `FormulaU` first) to skip guarded cells.
- `FormulaForceU` replaces the whole formula, `GUARD` included; write `GUARD(...)` again if the cell should stay protected.
- User edit in the Shape Data window (Visio 2019 C2R x64, typed by window messages, [visio-shape-data-window-test](visio-shape-data-window-test.md)): a guarded `Prop` row ignores the new value **silently**: no message, no dialog, formula unchanged. Same for `Prop.X = GUARD(SETATREF(User.W))` (target not guarded) and for `Prop.X = SETATREF(User.U)` with `User.U = GUARD(...)`. Tell the user yourself if a field can be locked. _Unverified:_ whether the in-place editor opens at all for such a row.
