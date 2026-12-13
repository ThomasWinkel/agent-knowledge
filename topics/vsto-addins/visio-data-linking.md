---
title: Linking Visio shapes to data rows and refreshing
description: Read when Visio code links shapes to data rows, unlinks them or refreshes - primary key, row matching, conflicts, shape data matching, edited values + GUARD, columns, copies, link events, External Data window menu.
---

# Linking Visio shapes to data rows and refreshing

Measured with Visio Pro 2019 C2R x64, German region settings, COM from PowerShell, recordsets from `.xlsx` via ACE (connection: [visio-data-recordsets](visio-data-recordsets.md)). Calls with `out` arrays (`GetLinkedDataRecordsetIDs`, `GetShapesLinkedToData*`, `GetPrimaryKey`) fail in PowerShell late binding; call them from C# (`Add-Type -ReferencedAssemblies` the interop DLL from `C:\Windows\assembly\GAC_MSIL\Microsoft.Office.Interop.Visio`). Signature: `GetPrimaryKey(out VisPrimaryKeySettings, out System.Array)` (`out string[]` does not compile).

## Primary key: set it

`DataRecordsets.Add` gives no primary key: rows match **by position** on refresh (saved as `RowOrder='1'`). Sort or insert a row in the source and every linked shape silently shows another row's data. Set a key column right after `Add`:

```csharp
recordset.SetPrimaryKey(Visio.VisPrimaryKeySettings.visKeySingle, new[] { "ID" });  // enum: RowOrder 1, Single 2, Composite 3
```

Saved as `<PrimaryKey ColumnNameID='ID'><RowKeyValue RowID='1' Value='a1'/>...`. With a key, reordered source rows keep their Visio row IDs and links.

Key matching on `Refresh()`:

| Source change | Result |
|---|---|
| Rows reordered | links kept |
| Key changes case only (`a1` -> `A1`) | same row, link kept: matching ignores case |
| Two keys differ only in case (`abc`, `ABC`) | both shapes lose their link, already on an unchanged refresh |
| Key duplicated (second row `a1`) | shape linked to `a1` loses its link; not restored when the duplicate is removed again |
| One row with empty key | treated as key `""`, link kept |
| Two rows with empty key | the linked shape loses its link |
| Two rows with no value at all (blank rows, key `DBNull`), no shape linked to them | no conflict, links of the other rows kept |
| Row removed | shape loses its link, keeps its values |
| Key `0007`, `1E3`, `-5`, `12.3` in text cells | kept as text, matched |

- Refresh time with a key grows about with the square of the row count (8 text columns, unchanged data, no linked shapes, `Refresh()` by COM): 1,000 rows 394 ms, 2,500 rows 1,935 ms, 5,000 rows 7,221 ms, 10,000 rows 29,683 ms. Same 10,000 rows without key: 711 ms (`Add` 747 ms). `SetPrimaryKey` itself: a few ms.
- Visio row IDs are never reused (a removed or failed row burns its ID).
- A shape that lost its link stays in `DataRecordset.GetAllRefreshConflicts()`; `GetMatchingRowsForRefreshConflict(shape)` gives the competing rows (duplicate key) or nothing (row removed). `Refresh()` by code shows no conflict UI. Relink: `shape.LinkToData(recordsetId, rowId, false)`.

## Linking

- `Shape.LinkToData(recordsetId, rowId, applyDataGraphic)` and `Page.LinkShapesToDataRows(recordsetId, rowIds, shapeIds, applyDataGraphic)` link directly, no matching field needed.
- `Selection.AutomaticLink(recordsetId, columnNames, fieldTypes, fieldNames, flags, out shapeIds)` matches by value, e.g. column `Name` = shape data label `Name` (`visAutoLinkCustPropsLabel` = 2, flags `visAutoLinkSelectedShapesOnly` 1 + `visAutoLinkNoApplyDataGraphic` 4). Returns the number of linked shapes.
- A column fills the existing shape data row whose **label** equals the column name. The row name does not count: column `Sig3` and a row `Prop.Sig3` with label `Signal 3` give a new row `Prop._VisDM_Sig3`. Columns without a matching label become new rows `Prop._VisDM_<column>`. A row with an empty label is never matched: column `NoLabel` next to `Prop.NoLabel` (label empty) gives `Prop._VisDM_NoLabel`. The label match is **case-sensitive**: column `Signal Name` next to label `signal name` gives `Prop._VisDM_Signal_Name` (space -> `_`); the own row keeps its value and is not linked.
- Linking writes values over formulas (`Prop.F = Prop.A&"!"` becomes `"99"`).
- A row whose formula is `SETATREF(User.X)` passes the linked value on like a typed entry: column `Name` -> `Prop.Name = SETATREF(User.Name)` -> `User.Name` holds the value (measured: `Shape.LinkToData`, Visio 2019 build 20625; whether `Prop.Name` keeps its formula: unverified).
- Into typed rows: Number (type 2): `12` from `5 mm` -> unit lost; text `7,5` is parsed with the region (`7.5`). Date (type 5): text `2026-10-22` and `22.10.2026` -> `DATETIME(46317)`. Boolean (type 3): text `TRUE`/`FALSE` (column of text cells, ACE gives `string`) -> formula `TRUE`/`FALSE`, the same as from a `bool` column.
- Visio types each data column itself: `DataColumn.GetProperty(1)` (`visDataColumnPropertyType`) = `visPropType*` value, e.g. text 0, number 2, date 5.
- **Fixed list** (type 1): the value is written as `INDEX(n,Prop.X.Format)` only when it is in the list the row's `Format` gives at that moment, case-sensitive (`Y` does not match `y`). A `Format` formula (`IF(STRSAME(Prop.T,"In"),"x;y","z")`, `User.L`, `"x;"&"y"`, `GUARD("x;y")`) works like a constant. Value not in the list: **not written, no warning**; the cell keeps what it had (a literal, or the `INDEX(n,...)` of an earlier link, which looks like "first entry" when n is 0); an empty cell gets `0`. A later refresh with a valid value wrote it again (seen once; once, right after such a failed link, a refresh with another valid value did not: cause not isolated).
- **Dependent list** (`Format` refers to another linked row, e.g. a type column): when both change in one link or refresh, the value is checked against the **old** list, whatever the column order: not written, or an existing `INDEX(n,...)` stays and now points into the new list (wrong or empty value, silently).
- **Variable list** (type 4, `Format` `"a;b"`), empty data value: written as `INDEX(2,Prop.X.Format)` (one past the last item, shows empty; measured once).
- **Duration** (type 6): never written, by link or refresh: number column `5`, texts `5 min`, `5 Min.`, `5 em.`, `5 ed.`, `0:05`, `1,5`, also after `DataColumn.SetProperty` type 6 + units `visElapsedMin` (4). The shape value is kept; an empty cell gets `0`. An empty data value clears the local formula (an instance shows its master's value again); a fixed list keeps its value then.
- `DataColumn.SetProperty(1, 6)` (column type Duration) is accepted, `SetProperty(1, 1)` (fixed list) fails with `Invalid parameter`. After setting Duration, `Refresh()` + `LinkToData` still did not write the Duration row, and the shape's Number, Duration and Currency rows (`Prop.Channel`, `Prop.Wait`, `Prop.Price`) were replaced by `Prop._VisDM_*` rows: formulas referring to them break. Cause not isolated; do not change column types on a recordset with linked shapes.
- Is a row linked? Every shape data row has a cell `Prop.<row>.DataLinked` that formulas can read: `FALSE` before, `TRUE` after `LinkToData`, `FALSE` again after `BreakLinkToData` (the values stay). A frame color by link state without code: `IF(NOT(Prop.Kind.DataLinked),0,...)`. The cell is hidden: no column in the ShapeSheet window, not offered by formula autocomplete (user report); type it. Only shape data rows take linked values; a `User` cell cannot. Measured Visio 2019 build 20625.
- Test recordset without a data file: `doc.DataRecordsets.AddFromXML(xml, 0, "<name>")` with an ADO rowset XML (`<s:Schema id='RowsetSchema'>` with one `<s:AttributeType name='Signal_x0020_Pin' rs:name='Signal Pin'>` per column, `<rs:data><z:row ID='a1' Signal_x0020_Pin='P1'/>...`); `GetDataRowIDs("")` gives the row IDs for `LinkToData`. An attribute left out of a `z:row` reads as empty.
- A shape data row with `Invisible = TRUE` and a matching label is filled like any other and stays hidden; no dialog appeared, neither by code (`AlertResponse` 0 and 1) nor when the user dragged the row from the External Data window onto the shape.
- Locked layers are no obstacle: `LinkToData`, `LinkShapesToDataRows` (one call with free and locked shapes) and `Refresh()` work on shapes on hidden + locked layers, on hidden pages (`UIVisibility` = 1) and background pages.
- Time (COM from another process, shapes of one master with 8 shape data rows, 8 columns + `ID`, 5 pages, one undo scope): `LinkShapesToDataRows` once per page: 100 shapes 508 ms, 300 shapes 1,579-1,727 ms, 1,000 shapes 6,703 ms; `EndUndoScope` after it 92 / 290-303 / 1,202 ms. `LinkToData` per shape: 926 / 2,522 / 10,572 ms, `EndUndoScope` 5 ms. Grows linearly. Map key -> Visio row ID by `GetRowData` per row: 1,000 rows 451 ms.
- One shape linked to two recordsets with the same column name (e.g. both have `ID`) shares one shape data row: the second link overwrites the first one's value.
- Find multi-links: `Shape.GetLinkedDataRecordsetIDs(out ids)` (recordsets of a shape), `Page.GetShapesLinkedToDataRow(recordsetId, rowId, out shapeIds)` (shapes of a row), `Page.GetShapesLinkedToData(recordsetId, out shapeIds)`. Free / once / more per row: `GetShapesLinkedToDataRow` per row and page (COM out of process: 128 calls 464 ms). PowerShell: pass `[ref]` to `[int[]]@()`; `[ref]$null` throws `Object reference not set to an instance of an object`.
- External Data window: `Window.Windows.ItemFromID(2044)` (`visWinIDExternalData`), `.Visible = $true`. Linked rows show a chain icon; a row linked to two shapes looks the same as one linked once.

## Refresh and linked shapes

- Changed values reach linked shapes; the row is matched by key (above).
- A linked value the user edits in the shape (shape data window or `FormulaU`) is **kept** on refresh; the shape's other linked values still update. Typing in the shape data window turns that cell's `Prop.X.DataLinked` to `FALSE` (only that cell). `recordset.RefreshSettings = visRefreshOverwriteAll` (1) overwrites edited values too: the value comes back and `DataLinked` is `TRUE` again, also when the source row did not change. Default `RefreshSettings` = 0.
- **`GUARD` does not protect a linked value.** `Prop.X = GUARD("x")` before the link: the link leaves `x` (`DataLinked` `TRUE`, no message), and no refresh writes it, also with `visRefreshOverwriteAll`. `GUARD(...)` written after the link: `DataLinked` turns `FALSE`, refreshes never write it again. `GUARD` does block typing in the shape data window (value stays, no dialog). A fixed list holding only the current value blocks the next linked value as well (fixed list rule above). Protection that works: `visRefreshOverwriteAll` (edits last until the next refresh). Repair one shape: `LinkToData` to the same row again restores the row's values, and later refreshes update them again (`BreakLinkToData` first is not needed).
- Column added in the source: appears in the recordset and as a new shape data row in every linked shape. Column removed: its shape data row is removed. Column renamed: = removed + added (`_VisDM_X` gone, `_VisDM_Y` new).
- Hidden column (`DataColumn.SetProperty(visDataColumnPropertyVisible, false)` before linking): no shape data row is created. Made visible later: the row appears at once with the current value, but refresh does not update it until the shape is linked again (`LinkToData`).
- Text of 400 characters came through ACE complete (2 rows; longer text below 8 short rows not tested, ACE guesses types from the first rows).

## Relative Data Source

- `DataRecordsets.Add` with `Data Source=data.xlsx` (also `.\data\x.xlsm`, `..\other\x.xlsx`) resolves against the **document folder** (saved document).
- `DataRecordset.Refresh()` and Data > Refresh All in the UI resolve it against the **current folder of the Visio process**. Wrong folder: `Unable to connect to the data.` (UI: `Error 80004005: ... could not find the object '...\AppData\Local\Temp\VSO<hex>.xlsx'`), or silently another folder's `data.xlsx`.
- The current folder depends on how documents were opened: the File Open dialog sets it to the document's folder; Visio started by COM, and a running Visio that got a document by double-click in Explorer, stayed at `C:\WINDOWS\system32`. `VISIO.EXE "<file>"` started by a process keeps that process's current folder (`Start-Process -WorkingDirectory`), it does not switch to the file's folder. With documents from two folders open, the last File Open decides. Once a `Refresh()` succeeded although the folder was `system32` (not reproduced, cause unknown).
- Workaround in a VSTO add-in (measured Visio 2019 C2R x64): keep the current folder on the folder of the active drawing. The add-in runs in Visio's process, so `Directory.SetCurrentDirectory` sets the folder ACE uses. Document untouched (not dirty). Same test with the add-in off: every refresh silently read the other folder's file. Measured with `DataRecordset.Refresh()` by COM; the UI's Refresh All should follow (same folder rule), _unverified_. Call it also right before an own `Refresh()`.
  ```csharp
  Application.VisioIsIdle += app =>
  {
      var doc = app.ActiveWindow?.Document;   // may throw COMException: catch
      if (doc?.Type != Visio.VisDocumentTypes.visTypeDrawing || doc.Path.Length == 0)
          return;                              // stencil, unsaved drawing: leave it
      if (!string.Equals(doc.Path.TrimEnd('\'), Directory.GetCurrentDirectory().TrimEnd('\'), StringComparison.OrdinalIgnoreCase))
          Directory.SetCurrentDirectory(doc.Path);   // Path ends with '\'; may throw (URL, deleted folder)
  };
  ```
  Without an add-in: set `DataConnection.ConnectionString` to the absolute path, `Refresh()`, set the relative string back (changes the document). Each `Add` gets its own `DataConnection` (setting one does not change the other).
- The error looks random (works after save, close, reopen; works in a copied folder; the Link Data wizard works only after browsing to the file): all match the current folder rule. `DataConnection.FileName` (read-only) is empty for `Add` by code and set by the wizard; setting it in `connections.xml` did not change the error (VisGuy forum thread "DatarecordSet with relative path to Excel worksheet", 2022). _Unverified:_ that the wizard's browse dialog sets the current folder; behavior of Visio before 2019.
- Tests: read another process's current folder from its PEB (x64: `NtQueryInformationProcess` -> `PEB+0x20` ProcessParameters -> `+0x38` CurrentDirectory); set it inside Visio with `doc.ExecuteLine("ChDir ""<path>""")`. A whole `Refresh` in a wrong folder in one call (no idle between): `doc.ExecuteLine("ChDir ""<path>"": ThisDocument.DataRecordsets(1).Refresh")`. Start Visio in a given folder: `Start-Process VISIO.EXE '"<file>"' -WorkingDirectory <folder>` (add-ins load), then `GetActiveObject`. `Documents.Open`/`OpenEx` by COM from PowerShell hung on one machine; `doc.ExecuteLine("Documents.Open ""<file>""")` opened the second document.

## External Data window

- `Window.Windows.ItemFromID(2044)` (`visWinIDExternalData`) shows it. Right click on a row: `Link to Selected Shapes`, `Unlink`, `Linked Shapes`, `Link Data...`, `Refresh Data...`, `Configure Refresh...`, `Column Settings...` (Visio 2019 English UI). `Link to Selected Shapes` links the selected shapes to that row; no new shape, no master at the cursor (unlike dragging a row, which shows the stencil's selected master at the cursor). Tests: the grid is no UI Automation element (only its tab, class `AfxWnd140u`); the menu is a Net UI menu: no `#32768` window, its items are UIA `MenuItem`s (find by name, `InvokePattern`).

## Copies, events, unlinking

Measured Visio 2019 build 20625, COM from PowerShell, a master instance linked by `LinkToData` to an `AddFromXML` recordset, a VSTO add-in loaded.

- A copy keeps the link: `Selection.Copy` + `Page.Paste`, `Selection.Duplicate`, `Page.Duplicate()` (whole page) give a second shape linked to the **same row** (`GetShapesLinkedToDataRow` counts both). The copy has no `UniqueID` ([visio-shape-uniqueid](visio-shape-uniqueid.md)). Cut + paste (same page, other page) keeps link and `UniqueID` (none if it had none). Delete + Undo keeps both. `Page.Paste` of a linked shape into another drawing threw `Cancel.` by COM (cause not isolated).
- Link events live on `Application`, `Documents`, `Pages`, `Page` and `Shape`, **not** on `Document`: `ShapeLinkAdded(Shape, DataRecordsetID, DataRowID)`, `ShapeLinkDeleted(...)`. Fired by `LinkToData`, `BreakLinkToData`, and by Undo/Redo of them. **Not** fired by copy, duplicate, page duplicate, cut + paste, or delete of a linked shape. Out of process (PowerShell STA) the handlers ran only while the script pumped messages (`[System.Windows.Forms.Application]::DoEvents()`).
- Linking that adds `Prop._VisDM_*` rows makes the instance's whole `Prop` section local (inherited `Format` cells turn `IsInherited` false; [visio-cell-values](visio-cell-values.md)); unlinking and deleting those rows again does not bring inheritance back. Without `_VisDM_*` rows (every column matches a label of the master) only the linked value cells (+ their `DataLinked`) turn local: the section stays inherited, a master edit afterwards (new label, new row) reaches the linked instance, also after a refresh. So give the master a row for every column it should take.
- No way back to an inherited section in place: `Shape.DeleteSection(visSectionProp)` on such an instance removes all its `Prop` rows, and the master's rows do not come back (not after a master edit either; `Undo` restores). `ReplaceShape` is no way out ([visio-master-versions](visio-master-versions.md)).
- Linked rows of a shape: `Shape.GetCustomPropertiesLinkedToData(recordsetId, out indices)` (row indices of the `Prop` section; read them before `BreakLinkToData`, it returns none after). Full unlink that leaves the master's values: per recordset of `GetLinkedDataRecordsetIDs`: read the indices, `BreakLinkToData`, delete the `_VisDM_*` rows (by name, rows move), `FormulaU = ""` on the shape's own linked rows (they inherit again). One undo scope = one Undo step, Undo links again with the old values (measured with Visio events off, see below).
- A linked `SETATREF(User.X)` row (`Prop.Name = SETATREF(User.Name)`, column `Name`): after the link both cells are local (`User.Name` holds the value); `FormulaU = ""` on the `Prop` row after `BreakLinkToData` made **both** inherit again (`User.Name` = master value); writing `User.Name.FormulaU = ""` as well changed nothing.
- Undo with an add-in's live handlers on (`Application.EventsEnabled` 1): shape renamed by `FormulaU` before the link, link, unlink recipe in one undo scope, `Undo()`: it took back the unlink **and** the link (state as before `LinkToData`, events `added` then `deleted`); with `EventsEnabled` 0 the same steps undid only the unlink. Not isolated; whether an add-in handler's own undo step merged in is open.

## Undo

`Add` (with `SetPrimaryKey`), `Refresh()` and `Delete()` inside one undo scope ([visio-undo-scopes](visio-undo-scopes.md)) are one Undo step: `Undo()` removes the added recordsets, puts the old values back into the recordset and the linked shapes, and brings a deleted recordset back with its key; `Redo()` does it all again (measured by COM, VSTO add-in held the scope).

`Refresh()` + `LinkShapesToDataRows` in one undo scope: one `Undo()` removes the links and the `Prop._VisDM_*` rows the link made, puts back the formulas the link overwrote (`5 mm`) and the recordset's old rows; `Redo()` links again. The source file is not touched.

## Source open in Excel

- ACE reads a workbook open in Excel: it gets the **saved** state; unsaved edits are not seen.
- While Excel has it open, another process cannot open the file for writing (sharing violation); reading works.
- Another process holding the file open, even read-only with `FileShare.ReadWrite | FileShare.Delete`: `DataRecordsets.Add` failed with `Unable to connect to the data.` (measured once). Close own readers of the file before Visio reads it.
